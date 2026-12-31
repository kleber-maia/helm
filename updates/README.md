# Publishing Helm updates

Helm uses Sparkle 2.10.1. It checks hourly while open and on demand via
**Helm → Check for Updates…**. Updates require user confirmation before
installation and relaunch; running terminal processes are not restored.
The signed appcast on this branch is the index, and ZIPs come from tagged
GitHub Releases, including prereleases. GitHub's `/releases/latest` omits betas.

There are two ways to publish:

- **Signed update:** the full workflow below. It needs the Sparkle key and
  updates the appcast, so installed copies offer the release.
- **[GitHub-only release](#github-only-release-without-the-sparkle-key):** no
  Sparkle signature or appcast entry. Users download and install it manually.
  v1.0b25 was published this way.

## Terminal preflight

Use Terminal and GitHub CLI (`gh`) for this workflow. Reuse a working login.
If `gh` is missing, install it with an available package manager or download
the matching macOS architecture from the [official CLI releases][gh]. Verify
the archive against the published SHA-256 checksums before running it. A local
installation under ignored `build/tools/` is sufficient; add its `bin` directory
to the current shell's PATH or use its full executable path in the commands below.

```bash
gh auth status --hostname github.com
```

If authentication is needed:

```bash
gh auth login --hostname github.com --git-protocol ssh --skip-ssh-key --web
```

Give the user the fresh device code and `https://github.com/login/device`
printed by the command. Let them authenticate in their browser, then wait for
the CLI to confirm success. Do not send them looking for an in-app browser tab.
The SSH key that permits `git push` does not authenticate release uploads.
`--skip-ssh-key` avoids creating or uploading another key. Confirm `gh auth status`
uses the system keyring; do not paste tokens into chat or export credentials.

Check the live state before choosing a version or making changes:

```bash
git status --short
git ls-remote origin refs/heads/main 'refs/tags/v*'
gh release list --repo kleber-maia/helm --limit 10
```

Preserve unrelated work, including untracked `.claude/`. Stage only intended
files. An explicit release request authorizes the normal release steps within
its scope; do not ask for the same general approval repeatedly. Actual tool
approval denials and authentication prompts still need to be resolved directly.

Keep notes, logs and verification evidence under `build/release-review/<tag>/`.
Do not rely on `/private/tmp` files or waiting processes surviving a reboot.

## Prepare a release

1. Increase `CURRENT_PROJECT_VERSION` (a strictly increasing integer across
   all release channels) and update `MARKETING_VERSION` in the app target
   configurations. Choose the next unused version from the remote tags,
   releases and current appcast, not just the local project. The tag is `v`
   plus the marketing version. Set shell variables for the selected version;
   the version below is only an example and must still be unused:

   ```bash
   helm_version=1.0b24
   helm_tag="v${helm_version}"
   helm_review_dir="build/release-review/${helm_tag}"
   helm_release_dir="build/releases/${helm_tag}"
   helm_sparkle="$PWD/build/tools/Sparkle-2.10.1"
   mkdir -p "$helm_review_dir"
   ```

2. Complete the required user review, existing tests and code review. Commit
   only the intended source and version changes. Check the intended author
   identity before committing rather than accepting a generated Mac hostname
   identity. Record the exact source commit to tag:

   ```bash
   xcodebuild -project Helm.xcodeproj -scheme Helm -configuration Debug \
     -derivedDataPath build/DerivedData -destination 'platform=macOS' test
   ```

   After the reviewed source/version commit:

   ```bash
   helm_source_commit="$(git rev-parse HEAD)"
   xcodebuild -project Helm.xcodeproj -scheme Helm -configuration Release \
     -derivedDataPath build/DerivedData \
     -destination 'platform=macOS,arch=arm64' build \
     > "$helm_review_dir/release-build.log" 2>&1
   codesign --verify --deep --strict \
     build/DerivedData/Build/Products/Release/Helm.app
   lipo -archs build/DerivedData/Build/Products/Release/Helm.app/Contents/MacOS/Helm
   ```

   Verify the built version, app launch and update behavior using test copies.
   Preserve active sessions and report GUI checks separately from build success.
   For plugin trust or a stale precompiled-header error, use the focused
   [build recovery instructions](../CONTRIBUTING.md#package-updates-and-plugin-trust).
   Keep all package/plugin validation enabled.

3. Use the [official Sparkle 2.10.1 tools][sparkle]. The full
   `Sparkle-2.10.1.tar.xz` distribution has `Sparkle.framework` and `bin/` at its
   root, as expected by the preparation script. Verify its published checksum
   and extract it to `helm_sparkle` above. The SwiftPM archive has a different
   framework layout.

   Use the existing login Keychain signing account `group.soft.HelmIDE`.
   The script checks that its public key matches the built app. Keep the private
   key in Keychain; do not export it, generate a replacement, or change access
   rules. If `sign_update` or `generate_appcast` waits for Keychain access, name
   the exact tool and account for the user and let them complete the prompt
   (Allow once where offered). This is separate from GitHub authentication.

   Developer ID signing/notarization and Sparkle's ZIP/feed signatures are
   separate. Retain the project's established signing settings. If the release
   uses the existing ad-hoc distribution, describe that accurately in its notes;
   do not change signing settings or claim notarization.

4. Write `notes.html` for the embedded appcast notes and `notes.md` for GitHub
   under `helm_review_dir`, then prepare the signed artifacts:

   ```bash
   python3 -u scripts/prepare-release.py \
     --app build/DerivedData/Build/Products/Release/Helm.app \
     --sparkle "$helm_sparkle" --account group.soft.HelmIDE \
     --tag "$helm_tag" --notes "$helm_review_dir/notes.html" \
     > "$helm_review_dir/prepare-release.log" 2>&1
   ```

   Wait for successful completion, including any Keychain prompts. The script
   stages and verifies the ZIP and signed appcast in `helm_release_dir`, keeps
   previous feed entries, and refuses to overwrite an existing output directory.
   It does not build or publish; those are separate steps in this workflow.

   ```bash
   (cd "$helm_release_dir" && \
     shasum -a 256 "Helm-${helm_version}-arm64.zip" > SHA256SUMS)
   ```

## Publish and verify

Run each stage only after its preceding checks succeed. If a release was
interrupted, inspect the existing remote tag, release, assets and public feed
first; resume the missing steps rather than recreating or overwriting them.

1. Confirm the intended source commit and remote main, create an annotated tag
   at that source commit, and push the approved source and tag. The tag must not
   move to the later appcast-only commit:

   ```bash
   git tag -a "$helm_tag" "$helm_source_commit" -m "Helm ${helm_version}"
   git push --atomic origin "${helm_source_commit}:refs/heads/main" \
     "refs/tags/${helm_tag}"
   gh release create "$helm_tag" \
     "$helm_release_dir/Helm-${helm_version}-arm64.zip" \
     "$helm_release_dir/SHA256SUMS" \
     --repo kleber-maia/helm --verify-tag --prerelease --latest=false \
     --title "Helm ${helm_version}" --notes-file "$helm_review_dir/notes.md"
   ```

2. Verify the [GitHub release][releases] is public, marked as a prerelease, and
   has the intended assets. Download the ZIP publicly and compare it with the
   exact prepared archive, whose EdDSA signature the script already verified:

   ```bash
   gh release view "$helm_tag" --repo kleber-maia/helm \
     --json url,isDraft,isPrerelease,assets
   mkdir -p "$helm_review_dir/public"
   curl --fail --location \
     "https://github.com/kleber-maia/helm/releases/download/${helm_tag}/Helm-${helm_version}-arm64.zip" \
     -o "$helm_review_dir/public/Helm-${helm_version}-arm64.zip"
   cmp "$helm_release_dir/Helm-${helm_version}-arm64.zip" \
     "$helm_review_dir/public/Helm-${helm_version}-arm64.zip"
   ```

3. Only after that comparison succeeds, copy the generated appcast here
   **byte-for-byte**, review and commit only that file, and push it to `main`:

   ```bash
   cp "$helm_release_dir/appcast.xml" updates/appcast.xml
   git diff -- updates/appcast.xml
   git add -- updates/appcast.xml
   git commit -m "Publish the signed Helm ${helm_version} update feed"
   git push origin HEAD:refs/heads/main
   curl --fail --location \
     https://raw.githubusercontent.com/kleber-maia/helm/main/updates/appcast.xml \
     -o "$helm_review_dir/public/appcast.xml"
   cmp "$helm_release_dir/appcast.xml" "$helm_review_dir/public/appcast.xml"
   "$helm_sparkle/bin/sign_update" --account group.soft.HelmIDE --verify \
     "$helm_review_dir/public/appcast.xml"
   ```

   Do not hand-edit or format signed XML. Do not overwrite published archives
   or retag a released version; correct a faulty release with a higher build
   and a new tag. If the raw feed is still cached, wait and recheck the public
   bytes before reporting success.

4. Check that the current build reports no update and an older updater-enabled
   build finds the prerelease. Sparkle's `checkForUpdateInformation` can perform
   these checks with disposable host bundles without installing anything.
   Require successful appcast signature validation, use unique test bundle IDs,
   disable automatic checks only in those test bundles, and clean up their own
   preferences. Do not change the installed app or restart user terminal work.

   Report information-only probes separately from actual UI/install checks.
   For an install smoke test, use disposable copies and a test signing key;
   never publish fixtures or bad signatures. Include rejected downloads,
   install/relaunch and session restoration as appropriate.

## GitHub-only release without the Sparkle key

Use this only when the maintainer explicitly chooses to release without the
`group.soft.HelmIDE` key. "Unsigned" here means no Sparkle signature: the app
keeps its ad-hoc code signature and is not notarized.

1. Follow [Prepare a release](#prepare-a-release) steps 1 and 2, including the
   tests, Release build, `codesign` and `lipo` checks. Skip step 3 and
   `prepare-release.py`, which require the key.
2. Package the built app and write `notes.md`. State in the notes that the
   release has no Sparkle signature, is not offered by the in-app updater and
   must be installed manually:

   ```bash
   mkdir -p "$helm_release_dir"
   ditto -c -k --sequesterRsrc --keepParent \
     build/DerivedData/Build/Products/Release/Helm.app \
     "$helm_release_dir/Helm-${helm_version}-arm64.zip"
   (cd "$helm_release_dir" && \
     shasum -a 256 "Helm-${helm_version}-arm64.zip" > SHA256SUMS)
   ```

3. Follow [Publish and verify](#publish-and-verify) steps 1 and 2. Skip steps 3
   and 4, and leave `updates/appcast.xml` unchanged: installed copies reject
   unsigned feeds and archives, and any edit invalidates the feed's signature.

The version and build number are then used. Do not replace the ZIP or retag to
add a signature later; publish the next signed update with a higher build.

## Signing requirements

Helm requires signature verification for the feed and for the ZIP before
extraction. A new key cannot simply replace the existing key for clients that
already trust it. If the private key is lost, the current ad-hoc distribution
requires users to install a new trusted build manually.

[sparkle]: https://github.com/sparkle-project/Sparkle/releases/tag/2.10.1
[releases]: https://github.com/kleber-maia/helm/releases
[feed]: https://raw.githubusercontent.com/kleber-maia/helm/main/updates/appcast.xml
[gh]: https://github.com/cli/cli/releases
