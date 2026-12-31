# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Project Overview

Helm (pronounced "exit") is a native macOS Git client written in Swift. It provides a visual interface for viewing and managing Git repositories, with a focus on stability, scalability with large repositories, and a well-organized codebase.

The app is a hybrid **AppKit/SwiftUI** application that uses **libgit2** (via a C bridging header) for Git operations. It has a hostless XCTest target for worktree/session lifecycle and workspace-event batching and extensive protocol-oriented fake implementations for repository behavior.

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Swift 5.0 |
| Platform | macOS 26.0+ |
| UI Frameworks | AppKit (primary), SwiftUI (dialogs/panels) |
| Git Operations | libgit2 (C library, static link) |
| Reactive State | Combine |
| Terminal | SwiftTerm (Swift Package) |
| Test Fakes | FakedMacro (Swift Package) |
| Web Assets | CodeMirror 6 bundled with esbuild |

## Project Structure

```
Helm/
├── Actions/                    # Custom user actions
├── Document/                   # NSDocument, window controllers, title bar
│   ├── RepoDocument.swift
│   ├── HelmWindowController.swift
│   ├── RepositoryUIAccessor.swift
│   └── ...
├── FileView/                   # File list and preview components
│   ├── File List/              # Staging/workspace/commit file list controllers
│   └── Previews/               # Diff, blame, text, QuickLook viewers
├── HistoryView/                # Commit history table and graph
├── Operations/                 # Multi-step operation controllers (stash, reset, etc.)
├── Preferences/                # Settings panels (Accounts, General, Previews)
├── Repository/                 # Core Git repository abstraction
│   ├── HelmRepository.swift    # Main libgit2 wrapper
│   ├── RepositoryProtocols.swift # All capability protocols
│   ├── RepositoryController.swift # Business logic, caching, watchers
│   ├── RepositorySelection.swift # Selection abstraction
│   ├── Fakes.swift             # Fake implementations for testing
│   ├── FakeRepo.swift          # Pre-built fake repository
│   └── Git*.swift              # libgit2 primitive wrappers
├── Services/                   # Auth services, pull request cache
├── Sidebar/                    # Branch/remote/tag/stash/submodule sidebar
├── Terminal/                   # Embedded terminal (SwiftTerm)
├── Utils/                      # Extensions and helpers
│   ├── Extensions/             # Swift/Foundation/AppKit extensions
│   └── SwiftUI/                # Reusable SwiftUI components
├── Helm.icon/                  # App icon assets
├── html/                       # Bundled HTML/CSS/JS for diff/blame/text views
├── html-build/                 # Node.js/esbuild setup for CodeMirror bundle
├── images/                     # Image resources
├── Helm-Bridging-Header.h      # Objective-C / libgit2 imports for Swift
├── Helm-Info.plist             # App bundle configuration
├── Helm.entitlements           # Sandbox entitlements (currently empty)
├── Defaults.plist              # Default user preferences
└── MainMenu.xib                # Application menu

libgit2/                        # Git submodule: libgit2 source
libgit2-mac.a                   # Prebuilt static library
build_libgit2.sh               # Build script for libgit2

Xcode-config/
├── Shared.xcconfig             # Common build settings
└── DEVELOPMENT_TEAM.xcconfig   # Developer-specific code-signing (gitignored)
```

## Build System & Configuration

The project is an **Xcode project** (`Helm.xcodeproj`). It uses Xcode's modern `fileSystemSynchronizedGroups` feature (Xcode 16+) to automatically sync directory contents into the build.

### Targets

| Target | Type | Purpose |
|--------|------|---------|
| Helm | Application | Main app target |
| Periphery | Aggregate | Dead code detection (runs Periphery tool) |
| libgit2 | Aggregate | Builds `libgit2-mac.a` from the `libgit2/` submodule |
| HelmTests | Unit tests | Hostless worktree/session lifecycle, process CWD and workspace-event tests |

### Build Commands

```bash
# Initialize the libgit2 submodule
git submodule update --init --recursive

# Build libgit2 from source (if needed)
./build_libgit2.sh

# Build the app from the repository root
./build.sh

# Run the hostless unit tests
xcodebuild -project Helm.xcodeproj -scheme Helm -configuration Debug \
  -derivedDataPath build/DerivedData -destination 'platform=macOS' test

# Lint (runs automatically during Xcode build if SwiftLint is installed)
swiftlint lint Helm/
```

### Build Output & UI Verification

- Use `./build.sh` for local Debug builds. It resolves the repository root and
  always builds into `build/DerivedData`, even when called from another directory.
  When invoking `xcodebuild` directly, use `-derivedDataPath build/DerivedData`
  from the repository root. The canonical Debug app is
  `build/DerivedData/Build/Products/Debug/Helm.app`
  relative to the repository root. `Xcode-config/Shared.xcconfig` also pins
  `CONFIGURATION_BUILD_DIR` to this checkout's
  `build/DerivedData/Build/Products/$(CONFIGURATION)` for all configurations,
  so Xcode and direct builds use the same app location even without the flag.
  Keep the flag for consistent intermediate-file and package-cache locations.
  Do not override the configured product directory or change this convention.
- A successful build does not update an already-running process. For UI
  verification, quit the existing Helm instance after preserving any active
  terminal work, then launch the exact app built above:

  ```bash
  open "$PWD/build/DerivedData/Build/Products/Debug/Helm.app"
  ```

- Verify the running executable path from the command line before checking
  behavior, for example with `ps -axo pid,ppid,comm`. It must point to the
  exact built app. Do not use Activity Monitor to inspect or stop task apps.
  Command-line builds do not need the Xcode GUI. Quit task-owned apps normally
  after preserving sessions, then confirm their process exited; do not stop
  unrelated work or force-discard unsaved documents.
- Report build success and observed UI verification separately. If the app
  was not relaunched and checked, say so; do not claim the running app contains
  the fix based only on a successful build or an isolated AppKit check.

### Setup Requirements

1. **libgit2**: Install via Homebrew (`brew install libgit2`) or build from source with `./build_libgit2.sh`.
2. **Code signing**: Preserve the checkout's configured signing settings. The current macOS build uses ad-hoc signing; Developer ID signing and notarization are separate capabilities. Change signing or team settings only with explicit instruction.
3. **Apple Silicon**: Set the build destination to "My Mac" (not Rosetta).
4. **Node.js**: Required only if modifying `Helm/html-build/` web assets.

### Web Asset Build

The diff/blame/text preview pane uses a CodeMirror 6 editor bundled into a single file:

```bash
cd Helm/html-build
npm install
npm run build   # Outputs ../html/codemirror-bundle.js
```

## Dependencies

Dependencies are managed via **Xcode's Swift Package Manager integration** (no `Package.swift` in the repo root):

| Package | Source | Purpose |
|---------|--------|---------|
| FakedMacro | `https://github.com/Uncommon/FakedMacro` (main branch) | Macro to generate fake test doubles |
| SwiftTerm | `https://github.com/migueldeicaza/SwiftTerm.git` (exactly 1.99.7) | Embedded terminal emulator |

Native dependencies:

| Library | Source | Purpose |
|---------|--------|---------|
| libgit2 | Git submodule + prebuilt `libgit2-mac.a` | Git operations |
| OpenSSL | Homebrew (`openssl@3` or `openssl`) | Native dependency used by libgit2 builds |

## Code Style & Conventions

### Swift

- **Braces**: End of line for control flow (`if`, `while`, etc.); on their own line for functions, classes, structs, etc.
- **Else**: Always starts a new line (both `if` and `guard`).
- **Blank lines**: Separate groups of `let`/`var` declarations, `guard` statements, and other statements.
- **Line length**: ~83 characters (enforced by SwiftLint).
- **Function length**: ~60 lines (enforced by SwiftLint).
- **Cyclomatic complexity**: Monitored by SwiftLint.

### SwiftLint Configuration

Rules are defined in `.swiftlint.yml`. Notable disabled rules include `opening_brace`, `force_cast`, `trailing_comma`, and `identifier_name`. Enabled opt-in rules include `yoda_condition`, `empty_count`, `let_var_whitespace`, and `implicit_return` (closures/getters only).

### C/Objective-C

Formatted with `.clang-format` (Google style, Stroustrup braces). Only the bridging header (`Helm-Bridging-Header.h`) and a small C utility file (`Helm/Utils/HelmQueueUtils.c`) are maintained in the project.

## Architecture Overview

The codebase follows a strict three-layer architecture:

```
UI Layer (AppKit/SwiftUI)
  RepoDocument, HelmWindowController, view controllers, SwiftUI dialogs
  RepositoryUIController  — UI coordination protocol (selection, window state)
        ↓
Controller Layer
  GitRepositoryController — task queue, caching, file watchers, Combine publishers
        ↓
Repository Layer (Helm/Repository/)
  HelmRepository — wraps libgit2's git_repository pointer
  Protocol hierarchy — capabilities split into focused protocols
```

### Protocol-Oriented Repository

Repository capabilities are split into composable protocols, all combined into `FullRepository`:

```swift
typealias FullRepository =
    BasicRepository & Branching & CommitStorage & CommitReferencing &
    FileDiffing & FileContents & FileStaging & FileStatusDetection &
    Merging & RemoteManagement & RepoConfiguring & Stashing &
    SubmoduleManagement & Tagging & WritingManagement & Workspace
```

All protocols are defined in `Helm/Repository/RepositoryProtocols.swift`.

The `@Faked` macro (from the `FakedMacro` package) auto-generates test doubles and "Empty" default implementations (`EmptyFileDiffing`, `EmptyFileStaging`, etc.) for annotated protocols. These provide no-op conformances so fakes only need to implement the capabilities under test.

### State Management

- `GitRepositoryController` holds a serial `TaskQueue` for repository writes and an LRU `RepositoryCache` for file changes.
- Repository state changes are broadcast via Combine `AnyPublisher<Void, Never>` publishers (`headPublisher`, `indexPublisher`, `refsPublisher`, `stashPublisher`, `workspacePublisher`, etc.).
- File system watchers (`RepositoryWatcher`, `WorkspaceWatcher`, `ConfigWatcher`) detect changes and trigger cache invalidation + publisher emissions.

### Thread Safety

- UI code runs on the main thread (`@MainActor` on UI protocols and controllers).
- `HelmRepository` writes use `performWriting()` + `isWriting` flag + `NSRecursiveLock`.
- `GitRepositoryController` uses a serial `TaskQueue` for repository writes and an `NSRecursiveLock` for cache access.
- The `@MutexProtected` property wrapper guards shared cache state.

### Selection Abstraction

`RepositorySelection` (in `Helm/Repository/RepositorySelection.swift`) represents what is currently selected — a commit, staging area, stash, etc. — and provides a unified file-list interface. All file view controllers work against this protocol rather than concrete types.

### Operations (Multi-step Workflows)

`Helm/Operations/` contains `OperationController` subclasses that encapsulate complex user workflows (stash, reset, merge, clean, clone, fetch, pull, push, etc.). The typical pattern is: dialog → model validation → `OperationController` execution.

## User Review Workflow

1. Implement the requested change and verify it visibly against the user's
   request. Present the current build and clearly identify any visual checks
   that remain blocked.
2. Wait for the user's approval before simplification, writing or running
   automated tests, and pre-commit code review. Existing test results do not
   substitute for request-based visual verification.
3. After that approval, simplify, test and review before any separately
   authorized commit or merge. Do not commit, merge, push or publish merely
   because the review build exists.

For documentation-only changes, check the text, links and command syntax;
an app build or UI handoff is not needed.

### Release requests

- For an explicit **update and release** request, carry the task through the
  authorized tests, review, version bump, Release build, signing, tag, push,
  publication and public verification. Later explicit user authorization
  supersedes earlier task restrictions within that scope; do not repeatedly
  request the same approval. Respect tool approval denials and surface the
  exact blocked action and reason rather than trying another publication route.
- Follow [updates/README.md](updates/README.md). Use Terminal and GitHub CLI
  (`gh`) for releases. If `gh` is missing, install an official, checksum-verified
  build locally under ignored `build/tools/` or use an available package manager.
  Reuse valid CLI authentication; otherwise start `gh auth login` and give the
  user its device URL and fresh code. Do not default to an in-app browser handoff.
- If the Sparkle key is unavailable, stop and tell the user. Publish without it
  only when they explicitly choose the GitHub-only release in
  `updates/README.md`; leave the signed appcast unchanged.
- Let the user complete actual GitHub authentication and Keychain prompts.
  Identify the requesting tool and existing signing account. Do not export keys,
  change Keychain access rules, or replace a scoped approval with a global bypass.
- For package-plugin validation failures and stale precompiled headers, use the
  focused recovery in [CONTRIBUTING.md](CONTRIBUTING.md#package-updates-and-plugin-trust).
  Keep package, plugin and macro validation enabled.
- Preserve unrelated changes, active apps and terminal sessions. Keep release
  notes, logs and verification evidence under ignored `build/`; temporary files
  and pending processes may disappear between sessions. Inspect existing local
  and public artifacts before resuming an interrupted release.

## Testing Strategy

**Current state:** `HelmTests` runs through the shared Helm scheme without
launching the app. It compiles the small production worktree models/catalog,
session store, documented close-callback bridge, owned-child CWD helper and
workspace batcher. Tests cover identity/inventory, primary ordering, safe
removal/transfer planning, unavailable-session retention, close cancellation,
restoration, colors and actual owned-child process-directory identity. Native
tab/controller adoption and real app Quit/relaunch require separate UI QA.
The batcher tests use a virtual scheduler, fake ignore rules and one real
main-queue scheduling check, covering both 250 ms and one-second windows.

Repository fakes are also
available:

- The `@Faked` macro generates fake implementations for most repository protocols.
- `Helm/Repository/Fakes.swift` and `FakeRepo.swift` provide manually maintained fake classes (`FakeRepo`, `FakeCommit`, `FakeLocalBranch`, `FakeRemoteBranch`, `FakeRemote`, etc.).
- "Empty" protocols (`EmptyCommitReferencing`, `EmptyFileStaging`, etc.) allow composing minimal fakes.

Keep focused unit tests in the **HelmTests XCTest target**. It is hostless and
shares only focused production models/helpers; do not duplicate that source
in test files. For future repository tests, inject fake repositories instead
of real `HelmRepository` instances. Include a happy-path test and at least one
edge-case test where practical.

## Security Considerations

- **Entitlements**: `Helm/Helm.entitlements` is currently empty (no sandbox restrictions or capabilities declared).
- **Password storage**: `Helm/Utils/PasswordStorage.swift` and `MemoryPasswordStorage.swift` handle credentials in memory. There is also a `NoOpKeychain` fallback.
- **Basic auth**: `Helm/Services/BasicAuthService.swift` handles HTTP basic authentication for remotes.
- **libgit2 callbacks**: SSH and HTTPS remote operations use libgit2 credential callbacks.
- Do not commit secrets, API keys, or provisioning profiles.
- Do not modify code signing or team settings in the Xcode project without explicit instruction.

## Key Files

| File | Purpose |
|------|---------|
| `Helm/Repository/RepositoryProtocols.swift` | All repository capability protocols |
| `Helm/Repository/HelmRepository.swift` + extensions | libgit2 wrapper implementation |
| `Helm/Repository/RepositoryController.swift` | Business logic, watchers, task queue |
| `Helm/Document/HelmWindowController.swift` | Main window coordinator |
| `Helm/Document/RepositoryUIAccessor.swift` | Convenience accessors for `RepositoryUIController` |
| `Helm/Repository/RepositorySelection.swift` | Selection abstraction |
| `Helm/Document/RepoDocument.swift` | NSDocument subclass that opens Git repos |
| `Helm/AppDelegate.swift` | App entry point (`@NSApplicationMain`) |
| `Helm/Operations/OperationController.swift` | Base class for multi-step operations |
| `Helm/Helm-Bridging-Header.h` | Objective-C/Swift bridging for libgit2 |

## Extending the Codebase

**New repository capability:**
1. Add the protocol to `RepositoryProtocols.swift` and annotate with `@Faked`.
2. Implement it in an `HelmRepository` extension.
3. Add it to the `FullRepository` typealias.
4. Create an `Empty<Capability>` protocol with no-op defaults if needed for fakes.

**New operation/dialog:**
1. Subclass `OperationController`.
2. Create a SwiftUI panel conforming to `SheetDialog` (or `DataModelView`).
3. Bridge to AppKit with `NSHostingController`.

**New UI panel/dialog:**
1. Create a SwiftUI view conforming to `DataModelView`.
2. Define a model conforming to `Validating`.
3. Use `SheetDialog` for modal presentation.

**New web preview feature:**
1. Modify sources in `Helm/html-build/`.
2. Run `npm run build` in `Helm/html-build/` to regenerate `codemirror-bundle.js`.

## Further Reading

- `README.md` — Project introduction and feature overview
- `ARCHITECTURE.md` — Detailed architecture guide
- `CONTRIBUTING.md` — Build walkthrough and code style details
- `updates/README.md` — Terminal release, authentication, signing and publication
- `Usage Notes.md` — Notes on in-progress features
