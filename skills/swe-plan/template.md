# Implementation Plan: <Short title of the change>

<!--
Template rules (delete this comment block in the real file):
- The "Summary" section is for the HUMAN reviewer. Plain language, max ~8 bullets, no jargon.
- Everything under "Details" is for the NEXT AI AGENT (the implement step). It must be specific enough that
  the agent can execute without making design decisions: exact paths, exact signatures, exact behavior.
- Follow `docs/impl-guidelines/style-guide.md`. Don't restate it; just apply it.
- The plan changes no code. Decisions go in "Decisions"; unresolved things go in "Open questions".
-->

## Summary (for the human)

- **Goal:** <one sentence>
- **Approach:** <2-3 sentences, plain language, how it will work>
- **New files:** <count + the short list of names>
- **Changed files:** <count + the short list, or "none">
- **Biggest decision:** <the main design choice made, and why>
- **Risks:** <what could go wrong, or "low risk">
- **Needs your answer:** <open questions that block implementation, or "nothing">
- **Next step:** review this, answer any questions, then run `/swe-implement <slug>`

---

## Details (for the next agent)

### Inputs
- Discovery: `discovery.md`

### Goal
<Restate from the discovery, 1-3 sentences.>

### Acceptance criteria
<Copied from the discovery. Implementation is done when all of these are true.>

- [ ] <criterion>

### Decisions
<Choices made while planning. Each states the alternative rejected and why.>

| Decision | Chosen | Alternative | Reason |
|---|---|---|---|
| <topic> | <...> | <...> | <...> |

### Target layout
<Tree of every file that will be created (+) or modified (~). Nothing is touched that isn't listed here.>

```
App/
    Features/
        Greeting/
            + GreetingScreen.swift
    ~ AppEntrypoint.swift
AppCore/
    Sources/AppCore/
        Models/
            + Greeting.swift
        Logic/
            + GenerateGreeting.swift
        Features/
            Greeting/
                + GreetingViewModel.swift
    Tests/AppCoreTests/
        Logic/
            + GenerateGreetingTests.swift
        Features/
            Greeting/
                + GreetingViewModelTests.swift
UITests/
    + GreetingUITests.swift
```

### Models
<Full definitions, ready to paste. Follow the style guide (immutable structs, Decimal for money, enums for fixed options).>

```swift
public struct Example: Equatable, Sendable {
    public let field: String
}
```

### Logic and services
<One entry per function. Enough detail to implement and test without guessing.>

#### `functionName` - `AppCore/Sources/AppCore/Logic/FunctionName.swift`
```swift
public func functionName(argument: String) throws -> Example
```
- **Behavior:** <what it does, step by step if non-trivial>
- **Edge cases:** <inputs that need special handling and what happens>
- **Throws:** <errors and when, or "nothing">

### Repositories
<One entry per repository: the shared state it owns, and what each action does to it. "None" if no state is shared between screens.>

#### `ExampleRepository` - `AppCore/Sources/AppCore/Repositories/ExampleRepository.swift`
- **State:** <property, type, starting value>
- **Used by:** <view models that read or change it>
- **Actions:** <name, what it does, what changes on success and on failure>

### View models
<One entry per view model: its state, and what each action does to it.>

#### `ExampleViewModel` - `AppCore/Sources/AppCore/Features/Example/ExampleViewModel.swift`
- **State:** <property, type, starting value>
- **Actions:** <name, what it does, what changes on success and on failure>

### Screens
<One entry per screen. What the user sees in each state, top to bottom.>

#### `ExampleScreen` - `App/Features/Example/ExampleScreen.swift`
- **Reached from:** <parent screen and gesture>
- **Loading / empty / loaded / failed:** <what is shown in each>
- **Controls:** <control, action it calls, accessibility identifier>

### Error messages
| What went wrong | What the user sees |
|---|---|
| <...> | <exact words> |

### Saved data
<What is saved, where, and how data from older versions is still read. "No change" if so.>

### Tests
<One entry per test file. List each test by behavior, in Given/When/Then form.>

#### `AppCore/Tests/AppCoreTests/Logic/FunctionNameTests.swift`
- <behavior 1>: Given <...> / When <...> / Then <...>
- <behavior 2>: ...

#### `UITests/ExampleUITests.swift`
- <main path>: Given <...> / When <...> / Then <...>

### Check in the simulator
<What to do by hand after `make run`, and what should be seen. Include dark mode and large text for a new screen.>

1. <do this> - expect <this>

### Implementation order
<Ordered steps. Each step is small, leaves the tests passing, and names the files it touches. The implement step follows this order and checks each off.>

1. <step> - files: `...`
2. <step> - files: `...`

### Dependencies and setup
<Packages to add to `AppCore/Package.swift` (each needs human approval), permissions, `App.xcconfig` or project changes.>

### Out of scope
- <explicitly not doing>

### Open questions
<Anything unresolved. Mark blocking ones; the implement step must stop and ask if a blocking one is still unanswered.>

- <question> (blocking: yes/no) - <default to use if the user doesn't answer>
