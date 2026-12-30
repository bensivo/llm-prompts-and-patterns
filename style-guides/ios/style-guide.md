# Style Guide

## Project Setup
- Run everything through `make`, from the project root. See `make help`.
- `swift-format` (included with Xcode) owns formatting. Run `make format`; don't argue with it or format by hand.
- Swift 6 language mode is on, so thread-safety mistakes are compile errors. Warnings in the app target are errors too.
- Prefer Apple's frameworks over third-party packages. See "Add a dependency" in `development-guidelines.md`.

## Codebase Organization and Design
- Where files go: see `codebase-organization.md`. The layers and how they connect: see `design-patterns.md`.

## Use Current APIs
Much of the Swift code online is outdated. Use the left column:

| Use | Not |
|---|---|
| SwiftUI | UIKit, storyboards |
| `@Observable`, `@State`, `@Bindable` | `ObservableObject`, `@Published`, `@StateObject`, `@ObservedObject` |
| `async` / `await`, `actor` | Completion handlers, `DispatchQueue`, locks, Combine |
| `NavigationStack` | `NavigationView` |
| `.task { }` | `.onAppear { Task { } }` |
| Swift Testing (`@Test`, `#expect`) for unit tests | XCTest, except in `UITests/`, where it's required |

## Writing Functions
- Logic functions are pure, with every input passed as a parameter. That includes the current date and new UUIDs, so tests can control them.
- Keep argument labels at the call site: `generateGreeting(id: id, name: name, language: language)`. Omit the first label with `_` only when the function name already says what it is, as in `addGreeting(_ greeting:)`.
- Names are descriptive, without abbreviations, and start with a verb: `generateGreeting`, `loadGreetings`. Avoid vague names like `processData` or `handleItem`. Booleans read as a claim: `canGreet`, `isSaving`.
- Everything `public` has a `///` comment. For functions in `Logic/`, include the parameters, the result, and what it throws:
    ```swift
    /// Generate a greeting from a name typed by the user.
    ///
    /// - Parameters:
    ///   - id: The ID to give the new greeting
    ///   - name: The name as typed. Surrounding whitespace is removed. ex. " Alice "
    ///   - language: The language to greet in
    /// - Returns: A greeting whose message is "<greeting word>, <name>!"
    /// - Throws: `GenerateGreetingError` if the name is empty or too long
    ```
- Other comments explain why, not what.
- Keep functions short enough to read like prose. Replace long blocks with a well-named sub-function.
- Within a file, start with the exposed function or type, followed by the helpers, marked `private`.
- Exit early with `guard` rather than nesting `if`s.

## Writing Types
- Default to `struct` with `let` properties. Use `final class` only for view models and repositories, and `actor` for services with shared state.
- Mark things `public` in `AppCore` only if `App/` or a test needs them.
- `switch` over our own enums without a `default`, so that adding a case makes the compiler list every place to update.

## Writing Screens
- If `body` doesn't fit on one screen, split it into private computed properties, then into separate views.
- Use system fonts (`.headline`), colors (`.secondary`) and controls. They handle dark mode and text sizes for free. No hardcoded font sizes or RGB values.
- Brand colors are in `Assets.xcassets`, each with a dark version: `AccentColor` (used by `.tint`), `Attention` for what still needs doing, and `Splash`. Errors are `.red`.
- The logo is in `Assets.xcassets` too: `Logo` on normal backgrounds, `LogoOnSplash` on the splash color. Use it only to introduce or sign the app, not as a general icon.
- Icon-only buttons need an `accessibilityLabel`.
- Elements that UI tests use get an `accessibilityIdentifier`, named `<feature>.<element>`. ex. `greeting.nameField`

## Handling Errors
- Expected bad input (an empty name) is rejected in `Logic/` with a specific error, and explained to the user by the view model.
- Failures of outside systems (disk, network) are thrown by the service, passed on by the repository if there is one, and shown with a way to retry.
- Never hide an error. No empty `catch`, and no `try?` unless failure truly doesn't matter, with a comment saying why.
- Never crash on data. No force unwraps (`!`), `try!` or `as!`. `fatalError` is only for programmer mistakes that can't happen at runtime.
- Never overwrite saved data that failed to load. It may still be recoverable.

## Data Type Conventions
- Money is always `Decimal`, never `Double`
- Moments in time are `Date` in models, and ISO 8601 strings in JSON sent to other systems
- IDs are `UUID` when created by the app, and whatever type the server uses otherwise
- Files are `URL`, never a `String` path
