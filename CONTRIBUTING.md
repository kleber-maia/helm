## Building

The repository has a submodule, so you will need to clone the repository rather than downloading the source archive. To begin, get the submodule set up with `git submodule update --init --recursive` from the root of the project.

Helm uses libgit2 (currently version 1.3.0) for most Git operations, which it expects to find in /usr/local. You can install it there with [Homebrew]: `brew install libgit2`.

[Homebrew]: http://brew.sh

If you are building on an Apple Silicon computer (eg one with an M1 or M2 processor), you should have the build set to "My Mac" rather than "My Mac (Rosetta)" or "Any Mac". The Rosetta (Intel) build will only work if you also have the Intel versions of the Homebrew-installed libraries, and the libgit2 build script currently doesn't support a universal (Any Mac) build. 

Preserve the checkout's code-signing configuration. Its current macOS builds
use ad-hoc signing, so the absence of a Developer ID identity does not require
changing the project to build locally or follow the existing beta release
workflow. Developer ID signing and notarization are separate capabilities.
Change signing or team settings only when explicitly requested; the comments
in `Xcode-config/Shared.xcconfig` describe developer-specific configuration.

### Building and running the same app

Use the build script for local Debug builds. From the repository root:

```bash
./build.sh
```

The script resolves the repository root and fixes the output directory to
`build/DerivedData`, even when invoked by path from another directory. It runs
the equivalent of this command from the repository root:

```bash
xcodebuild -project Helm.xcodeproj -scheme Helm -configuration Debug \
  -derivedDataPath build/DerivedData build
```

This produces `build/DerivedData/Build/Products/Debug/Helm.app`.
`Xcode-config/Shared.xcconfig` pins `CONFIGURATION_BUILD_DIR` to this checkout's
`build/DerivedData/Build/Products/$(CONFIGURATION)`, so Xcode and direct
`xcodebuild` invocations produce the app in the same place even without
`-derivedDataPath`. Debug, Release, and coverage builds have separate folders.
No manual Xcode location setup is needed. The script also keeps intermediate
files and package checkouts in `build/DerivedData`; direct builds may use
Xcode's default cache locations for those files.

A successful build does not replace the code loaded by a running Helm process.
After the build succeeds, preserve any active terminal work, quit the existing
Helm instance, and launch the exact newly built app:

```bash
open "$PWD/build/DerivedData/Build/Products/Debug/Helm.app"
```

Avoid launching by app name (`open -a Helm`) or a Dock icon when verifying a
change, since either can select another copy. To confirm the running binary,
use `ps -axo pid,ppid,comm`. Its executable path must be this checkout's
`build/DerivedData/Build/Products/Debug/Helm.app/Contents/MacOS/Helm`.
Do not interrupt active terminal sessions to obtain a UI check; report the
remaining visual check if a safe relaunch is unavailable.

Reproduce the changed UI behavior in that newly launched app. Report build
success separately from UI verification; if you did not relaunch and check the
app, say so explicitly.

### Package updates and plugin trust

Verify the official upstream tag and full commit before updating a dependency.
Inspect changes to its manifest, plugins and generators before executing a
build. `Package.resolved` is ignored in this repository: update the project
requirement and verify the local resolved version and checkout revision.

SwiftTerm includes `SwiftTermBuildInfoPlugin`, which generates version and
terminal-capability information. A new package revision can require new trust
even when the plugin source is unchanged. If the build summary only says
`Validate plug-in` failed, inspect the detailed `.xcactivitylog` under
`build/DerivedData/Logs/Build/`; it can report the previous trusted fingerprint.

Xcode can enable the plugin through its UI. If that UI is unavailable, an
explicit user approval for the exact verified revision can instead be recorded
in the existing per-user plugin trust store. The [SwiftPM maintainer's guidance]
identifies `~/.swiftpm/security/plugins.json` and the parent package commit as
the fingerprint. On this Mac that path resolves to
`~/Library/org.swift.swiftpm/security/plugins.json`.

The project pins SwiftTerm to 1.99.7. Its upstream tag `v1.99.7` resolves to
`4e2b1d2a1f839d541c09868b84978a22144ccbd1`. Plugin approval is specific to
that package revision and requires separate authorization.

The following trust record is specific to SwiftTerm 1.99.5:

```json
{
  "fingerprint": "ec2cb009ad72ff56ef7046c5977278ea674f4f85",
  "packageIdentity": "swiftterm",
  "targetName": "SwiftTermBuildInfoPlugin"
}
```

Only record a revision the user has approved; do not ask again for an approval
already given in the session. Back up the existing store privately, preserve
its entries and file mode, and use atomic replacement after checking that the
original state has not changed. On Xcode 27.2, the first matching package and
target record took precedence: appending the new record after an older one
still failed validation. Place the approved active revision **before** older
records for the same package and target, retaining those older records.

Rerun the normal build with validation enabled. If validation still fails,
safely revert only your write and inspect the detailed error. Do not edit
`macros.json`, disable validation, or change global trust settings.

[SwiftPM maintainer's guidance]: https://forums.swift.org/t/how-do-i-get-xcode-to-programmatically-trust-a-specific-build-tool-plugin-for-ci/61331

### Stale precompiled headers after a package update

If Clang specifically reports that a module map changed since
`Helm-Prefix.pch.gch` was built, stop concurrent builds and move aside only the
generated precompiled-header cache, then rerun the same build command:

```bash
mkdir -p build/cache-backups
mv build/DerivedData/Build/Intermediates.noindex/PrecompiledHeaders \
  "build/cache-backups/PrecompiledHeaders-$(date +%Y%m%d-%H%M%S)"
```

This recovered the 1.0b23 Release build. Keep the package checkouts, normal
product directory and validation settings intact; do not start by deleting
all of DerivedData.

### Releasing

Follow [Publishing Helm updates](updates/README.md) for the Terminal workflow,
GitHub CLI authentication, existing Sparkle key and public verification. It
also covers GitHub-only releases made without the Sparkle key.

## Testing

Run the hostless XCTest suite through the shared Helm scheme:

```bash
xcodebuild -project Helm.xcodeproj -scheme Helm -configuration Debug \
  -derivedDataPath build/DerivedData -destination 'platform=macOS' test
```

The HelmTests target compiles the same internal workspace-event batcher used
by the app. It uses a virtual scheduler and fake ignore rules to check
coalescing, full rescans, cancellation and concurrency without sleeping,
opening repositories or launching Helm. A scheduler smoke check verifies
production delivery on the main queue. App builds and UI verification remain
separate checks.

The workspace watcher uses a fixed one-second batching window; the reusable
batcher retains a 250 ms default. Timing tests cover both configurations.
The window does not restart under continuous writes. FSEvents and queue
latency add to this delay, so it is not a strict one-second UI refresh bound.

## Finding tasks

If you're looking for a starter task, several issues have been marked "good first issue". These should provide a relatively easy intro to the code base.

For larger tasks, there are two options:

* Plenty of other ideas and plans have been written down in the [Issues] section. Feel free to comment and contribute there.
* Just run the app and see what bugs you!

[Issues]: https://github.com/Uncommon/Helm/issues

If you decide to start working on something, please add a note in the issue (file a new one if needed). When you're ready to share your work (final or not), please follow the usual procedure for a GitHub pull request.

## Coding style

Swift:

A SwiftLint settings file is included, and will be run every build if you have SwiftLint installed.

* Braces at the end of the line for control statements, and on their own line for functions, classes, etc.
* `else` always starts a new line, whether for `guard` or `if`.
* Use blank lines to separate groups of variable declarations (`let` or `var`), `guard` statements, and other statements.
* Otherwise, normal Swift style rules apply.
