# UI Testing

Implementation guide for writing UI tests: the end-to-end tests of this project. They run the entire app as a black box in the simulator, tapping and typing as a user would.

They are slow, so have few of them: the main path of each feature, plus anything that only shows up in the full app, like data surviving a restart. Test the variations in unit tests.

## Running

Run from the project root:

```bash
make ui-test                                                    # run every test
make ui-test FILTER=GreetingUITests                             # run one class
make ui-test FILTER=GreetingUITests/testShowsErrorForEmptyName  # run one test
make ui-test SIMULATOR='<name>'                                 # use another simulator
```

## How a UI test is built

- Tests are in `UITests/<Feature>UITests.swift`. UI tests require XCTest: a class extending `XCTestCase`, with functions starting with `test`.
- Use the same Given / When / Then comments as unit tests, written from the user's point of view.
- The test can't see the app's code or data, only the screen. Don't import `AppCore`.

### Starting in a known state

`launchApp` in `LaunchApp.swift` starts the app with its own data file, so tests can run in any order. When a feature needs another setting (ex. a fake server), add an environment variable to `AppConfig` with a safe default, and a parameter to `launchApp`.

UI tests must never talk to a production system.

### Finding elements

- Find controls by `accessibilityIdentifier`, so that rewording a label doesn't break the test. ex. `app.buttons["greeting.greetButton"]`
- Find results by the text the user should see. ex. `app.staticTexts["Hello, Alice!"]`

### Waiting

- Use `waitForExistence(timeout:)` for anything that appears after an action. Never `sleep`.
- A test that only passes sometimes is a bug. Find the cause, don't add retries.

## Adding a new test

1. Add an `accessibilityIdentifier` to each control the test uses.
2. Write the test from the template below.
3. Run it alone, then `make ui-test`.

### Template

```swift
import XCTest

@MainActor
final class GreetingUITests: XCTestCase {
    override func setUp() async throws {
        continueAfterFailure = false
    }

    func testShowsErrorForEmptyName() {
        // Given: a fresh install, with no name typed
        let app = launchApp(greetingsFileName: "\(UUID().uuidString).json")

        // When: the user taps Greet
        let greetButton = app.buttons["greeting.greetButton"]
        XCTAssertTrue(greetButton.waitForExistence(timeout: 10))
        greetButton.tap()

        // Then: they are asked for a name
        XCTAssertTrue(app.staticTexts["Please enter a name."].waitForExistence(timeout: 5))
    }
}
```
