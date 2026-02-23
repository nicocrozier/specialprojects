# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

**specialprojects** is a collection of iOS projects built with Swift and SwiftUI. Currently contains one project: `bio hacking lite`, a nascent iOS app.

- **Platform**: iOS (iPhone + iPad)
- **Language**: Swift 5.0
- **UI Framework**: SwiftUI
- **Xcode version**: 26.1.1 (objectVersion 77)
- **iOS Deployment Target**: iOS 26.1
- **Bundle ID**: `Spells.bio-hacking-lite`

## Repository Structure

```
specialprojects/
├── CLAUDE.md                          # This file
├── README.md                          # Minimal project readme
└── bio hacking lite/                  # iOS app project (note: space in name)
    ├── bio hacking lite.xcodeproj/    # Xcode project file
    │   └── project.pbxproj
    ├── bio hacking lite/              # App source code
    │   ├── bio_hacking_liteApp.swift  # App entry point (@main)
    │   └── ContentView.swift          # Root SwiftUI view
    ├── bio hacking liteTests/         # Unit tests
    │   └── bio_hacking_liteTests.swift
    └── bio hacking liteUITests/       # UI tests
        ├── bio_hacking_liteUITests.swift
        └── bio_hacking_liteUITestsLaunchTests.swift
```

> **Important**: Directory and file names contain spaces (e.g., `bio hacking lite`). Always quote paths in shell commands.

## Build and Test

This is an Xcode-managed iOS project. All build and test operations require Xcode or `xcodebuild` on macOS with the iOS SDK installed. The Linux CI environment cannot build or run this project natively.

### Build (macOS only)

```bash
xcodebuild build \
  -project "bio hacking lite/bio hacking lite.xcodeproj" \
  -scheme "bio hacking lite" \
  -destination "platform=iOS Simulator,name=iPhone 16"
```

### Run Unit Tests (macOS only)

```bash
xcodebuild test \
  -project "bio hacking lite/bio hacking lite.xcodeproj" \
  -scheme "bio hacking lite" \
  -destination "platform=iOS Simulator,name=iPhone 16"
```

### Run UI Tests (macOS only)

```bash
xcodebuild test \
  -project "bio hacking lite/bio hacking lite.xcodeproj" \
  -scheme "bio hacking liteUITests" \
  -destination "platform=iOS Simulator,name=iPhone 16"
```

## Architecture and Key Conventions

### App Entry Point

`bio_hacking_liteApp.swift` uses the `@main` attribute and `App` protocol. The root scene is a `WindowGroup` wrapping `ContentView`.

```swift
@main
struct bio_hacking_liteApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

### SwiftUI Conventions

- All UI is built with SwiftUI — do not introduce UIKit unless absolutely necessary for a capability SwiftUI cannot provide.
- Views are structs conforming to `View`.
- Use `#Preview` macros for Xcode previews.
- The project enables `ENABLE_PREVIEWS = YES` in both Debug and Release build configurations.

### Swift Concurrency

The project is configured with strict concurrency settings:

- `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` — all types default to `@MainActor` isolation.
- `SWIFT_APPROACHABLE_CONCURRENCY = YES` — use `async/await` and actors for all concurrent work.
- Avoid `DispatchQueue` and completion-handler-based APIs; prefer `async/await`.
- Mark any code that genuinely needs to run off the main thread with an explicit actor or `Task.detached`.

### Upcoming Swift Features

The project opts into:

- `SWIFT_UPCOMING_FEATURE_MEMBER_IMPORT_VISIBILITY = YES` — module members must be explicitly imported; do not rely on transitive imports.

### Naming Conventions

- **Types**: `UpperCamelCase` — `ContentView`, `bio_hacking_liteApp`
- **Properties/variables**: `lowerCamelCase`
- **Files**: Match the primary type name they contain (e.g., `ContentView.swift` for `struct ContentView`)
- The app module name is `bio_hacking_lite` (underscores replace spaces for the Swift module identifier)

### Device Support

- **TARGETED_DEVICE_FAMILY = "1,2"** — targets both iPhone and iPad.
- Support portrait and landscape orientations on iPad; portrait + landscape on iPhone.
- Design UI to adapt to all screen sizes using SwiftUI's adaptive layout system.

### Localization

- `LOCALIZATION_PREFERS_STRING_CATALOGS = YES` — use `.xcstrings` String Catalogs (not legacy `.strings` files) for all user-facing strings.
- `SWIFT_EMIT_LOC_STRINGS = YES` — Xcode automatically extracts localization keys from SwiftUI views.

### Asset Catalogs

- App icon: `AppIcon`
- Accent color: `AccentColor`
- `ASSETCATALOG_COMPILER_GENERATE_SWIFT_ASSET_SYMBOL_EXTENSIONS = YES` — use the generated Swift symbols for asset access (e.g., `Image(.myImage)`) rather than string literals.

## Testing

### Unit Tests — Swift Testing Framework

Unit tests use Apple's modern **Swift Testing** framework (imported as `import Testing`), not XCTest.

```swift
import Testing
@testable import bio_hacking_lite

struct bio_hacking_liteTests {
    @Test func exampleTest() async throws {
        #expect(someValue == expectedValue)
    }
}
```

- Use `@Test` to mark test functions.
- Use `#expect(...)` for assertions.
- Test structs do not need to subclass anything.
- Use `@testable import bio_hacking_lite` to access internal types.

### UI Tests — XCTest

UI tests use XCTest and `XCUIApplication`.

```swift
import XCTest

final class bio_hacking_liteUITests: XCTestCase {
    override func setUpWithError() throws {
        continueAfterFailure = false
    }

    @MainActor
    func testExample() throws {
        let app = XCUIApplication()
        app.launch()
        // assertions here
    }
}
```

- Set `continueAfterFailure = false` in `setUpWithError`.
- Mark test methods `@MainActor`.
- `bio_hacking_liteUITestsLaunchTests` runs for each target device UI configuration (`runsForEachTargetApplicationUIConfiguration = true`).

## Git Workflow

- Default development branch: `master`
- Feature work is done on branches prefixed with `claude/` (e.g., `claude/add-claude-documentation-O91qy`).
- Commit messages should be clear and descriptive.
- Push with: `git push -u origin <branch-name>`

## Project Build Settings Reference

| Setting | Value |
|---|---|
| `SWIFT_VERSION` | 5.0 |
| `IPHONEOS_DEPLOYMENT_TARGET` | 26.1 |
| `PRODUCT_BUNDLE_IDENTIFIER` | `Spells.bio-hacking-lite` |
| `MARKETING_VERSION` | 1.0 |
| `CURRENT_PROJECT_VERSION` | 1 |
| `CODE_SIGN_STYLE` | Automatic |
| `DEVELOPMENT_TEAM` | `9SYPZ9UN9N` |

## Notes for AI Assistants

- The project is in its earliest stage (boilerplate). All feature implementation is pending.
- When adding new SwiftUI views, create a new `.swift` file in `bio hacking lite/bio hacking lite/` and add a `#Preview` block.
- When adding new unit tests, add test functions to `bio_hacking_liteTests.swift` or create new files in `bio hacking liteTests/` using the Swift Testing framework.
- Never modify `project.pbxproj` manually; use Xcode to add/remove files from the project.
- Because `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, all new code is implicitly `@MainActor`. Annotate exceptions explicitly (e.g., `nonisolated` or a custom actor).
- No third-party Swift packages are currently used. To add dependencies, use Swift Package Manager via Xcode (`File > Add Package Dependencies`).
