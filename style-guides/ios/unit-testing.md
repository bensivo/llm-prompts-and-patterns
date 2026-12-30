# Unit Testing

Implementation guide for writing unit tests: tests of the code in `AppCore`, using small inline inputs.

These are separate from UI tests, which drive the real app in a simulator. See `ui-testing.md`.

## Running

Run from the project root:

```bash
make test                                  # run every test
make test FILTER=GenerateGreetingTests     # run one suite, or any test with a matching name
```

They run on the Mac, not in a simulator. If a test needs an iOS-only API, hide that API behind a service protocol and test everything around it.

## Layout

Tests mirror the source folders, and are named `<File>Tests.swift`.

```
AppCore/Sources/AppCore/Logic/GenerateGreeting.swift
AppCore/Tests/AppCoreTests/Logic/GenerateGreetingTests.swift
```

## What to test
Many projects have trivial unit tests that add no value but greatly expand the codebase. Test where mistakes are likely:

| Layer | Test? |
|---|---|
| Logic | Always, including the edges |
| View models | Every action: success, bad input, and a failing service. Use the in-memory service |
| Repositories | Every action, plus: a failing service leaves the state unchanged, and overlapping calls lose nothing. Copy `GreetingRepositoryTests` |
| Services that use files | Yes, with a temp folder |
| Services that use the network or device | Only if there's real logic in the conversion. Move that into a pure function, and test it with sample JSON |
| Models | No, unless they have custom behavior |
| Screens | No. Use previews and UI tests |

- Only import `AppCore` normally, not with `@testable`. Test through the public functions, and private helpers get covered indirectly.

## How a unit test is built

We use Swift Testing. A test is a function marked `@Test`, inside a `struct` named after the file. Each has a Given, When and Then, marked with comments that describe the scenario in plain words.

- Given: Build the inputs, written inline in the test.
- When: Call the function under test.
- Then: Check the result with `#expect`.

Keep each comment to one line, and say what is true about the data or the result, not how the code works. If there's nothing to set up, say so (ex. `// Given: a store whose file doesn't exist yet`). If the call and the check fit on one line, combine them as `// When / Then:`.

- Write the expected values as literals. Never compute them with the same logic the function uses.
- Use realistic values, including awkward ones: accents, emoji, spaces, very long text.
- Never sleep, use the real network, or depend on the current date. Pass the date in.
- Tests run in parallel, so they must not share files or state. Use a new temp folder per test, as in `FileGreetingStoreTests`.
- To test a failure, write a small private fake at the bottom of the test file, as in `GreetingViewModelTests`.

## Adding a new test
1. Create `<File>Tests.swift` in the matching folder.
2. Write the happy path first, with a realistic input.
3. Add one test per behavior, so a failure points at a single cause. Name each for the behavior, verb first (ex. `failsOnEmptyName`).
   - Cover the edges: empty input, exact limits, one past the limit, ordering, whitespace.
4. Work out each expected value by hand, not by copying the function's output.
5. Run `make test FILTER=<File>Tests`, then `make test`.

### Template

```swift
import AppCore
import Foundation
import Testing

struct GenerateGreetingTests {
    @Test func removesWhitespaceAroundName() throws {
        // Given: a name with spaces around it, as autocomplete often adds
        // When: we generate a greeting
        let greeting = try generateGreeting(id: UUID(), name: "  Alice ", language: .english)

        // Then: the spaces are gone from the message
        #expect(greeting.message == "Hello, Alice!")
    }

    // Runs once per argument
    @Test(arguments: ["", "   ", "\n"])
    func failsOnEmptyName(name: String) {
        // Given: a name with no visible characters
        // When / Then: we get an empty name error
        #expect(throws: GenerateGreetingError.emptyName) {
            try generateGreeting(id: UUID(), name: name, language: .english)
        }
    }
}
```

View model and repository tests also need `@MainActor` above the `struct`.
