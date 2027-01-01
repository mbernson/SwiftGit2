# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

SwiftGit2 is a Swift package providing Swift bindings to [libgit2](https://github.com/libgit2/libgit2).

## Commands

```sh
git submodule update --init   # required once after cloning: fetches the libgit2 submodule
swift build                   # build the package
swift test                    # run all tests
swift test --filter Repository # run one Suite (matches @Suite name or type)
```

Tests must run on macOS. CI (`.github/workflows/test.yml`) runs `swift test` on `macos-latest` and builds the package and its tests for the iOS Simulator, for all PRs and for pushes to `main`, `master` and `develop`.

Linting uses SwiftLint per `.swiftlint.yml` (mandatory trailing commas, many opt-in rules). Note `.editorconfig` mandates **tabs** for indentation in `.swift` files.

## Architecture

The public API surface is the `Sources/SwiftGit2/` Swift layer wrapping the C `Clibgit2` target. `Clibgit2` is the vendored `libgit2` submodule (`libgit2/`), compiled directly by SPM with an extensive set of `cSettings` defines in `Package.swift` (regex, SSH/HTTPS transport, CommonCrypto hashing). Editing `Package.swift`'s libgit2 build flags is delicate: sources, excludes, and header search paths are hand-maintained to mirror libgit2's CMake build.

Key design principles (see README "Design"):

- **Value types everywhere.** Git objects are immutable `struct`s/`enum`s (`Commit`, `Tree`, `Blob`, `Tag`, `Signature`, `OID`, `Pointer`) that never hold references to libgit2 objects. This makes them safe to use concurrently and free of disk access.
- **`Repository` is the only `class`** and the single entry point for all reads/writes. All failable, disk-touching, or mutating operations live here (`Sources/SwiftGit2/Repository.swift`, ~1000 lines).
- **APIs return `Result<T, NSError>`**, not throws. Errors are `NSError` in the `org.libgit2.libgit2` domain, built via `NSError(gitError:pointOfFailure:)` (`Errors.swift`). The libgit2 error code becomes the `NSError.code`.

### Lifecycle

The library must be explicitly initialized: call `SwiftGit2Init()` before use and `SwiftGit2Shutdown()` to clean up (`SwiftGit2.swift`). This is a change from older versions.

### libgit2 interop patterns

Bridging to the C API uses raw pointer allocation because libgit2's `*_INIT` option macros are unavailable in Swift. The pattern (see `checkoutOptions`/`fetchOptions`/`cloneOptions` in `Repository.swift`): allocate an `UnsafeMutablePointer`, call the C `git_*_init_options`, `move()` out the value, then `deallocate()`. Progress and credential callbacks pass Swift closures through libgit2's `payload` void pointer. `git_strarray` is bridged via extensions in `Libgit2.swift`.

## Tests

Tests use **Swift Testing** (`import Testing`, `@Suite`/`@Test`/`#expect`), not XCTest or Quick/Nimble, despite the `*Spec.swift` filenames.
The tests are written with an RSpec-style "spec" convention. Follow it when adding or editing tests:

- Create a nested `describe`/`context`/`it` grouping with nested `@Suite` types. The outer suite names the type under test; inner suites name a specific method or scenario.
- Each `it("should ...")` example becomes a `@Test("should ...")` function, keeping the behavioral, sentence-style description.

For example:

```swift
@Suite("Repository") class RepositorySpec {
    @Suite("Repository.Type.at(_:)") class At: FixturesSpec {
        @Test("should work if the repo exists") func exists() throws {
            let repo = try fixtures.simpleRepository()
            #expect(repo.directoryURL != nil)
        }
    }
}
```

Test git repositories are zipped fixtures in `Tests/SwiftGit2Tests/Fixtures/` (e.g. `simple-repository.zip`), unzipped via ZipArchive into a per-instance temp namespace by `Fixtures` (`Fixtures.swift`). Suites needing a repo subclass `FixturesSpec`.
