# Design Patterns

The abstract concepts behind the codebase, and how code is split into layers. For where files and folders go, see `codebase-organization.md`. For how to write each function, see `style-guide.md`.

## Layers

| Layer | Job | May use |
|---|---|---|
| Models | Describe the data | Nothing |
| Logic | Pure functions: data in, data out | Models |
| Services | Read and write outside systems: files, network, device | Models |
| Repositories | Hold state shared by the whole app, and be the only place that changes it | Models, Logic, Services |
| View models | Hold a screen's state, and run its actions using logic, repositories and services | Models, Logic, Repositories, Services |
| Screens | Display the view model's state, and forward taps to it | View models, Models |

- Data flows one way: the user taps, the screen calls a view model action, the action updates state (its own, or the shared state in a repository), and every screen showing that state redraws.
- Keep decisions in Logic, where they are easiest to test. Services should be thin: fetch or save, and convert to a model.
- Services don't call repositories or view models, repositories don't call view models, and screens call only view models.

## Data models
- Models are immutable structs, separate from the code that uses them. They conform to `Equatable` and `Sendable`, plus `Identifiable` if shown in a list and `Codable` if saved.
- Use an enum when there is a fixed set of options. Avoid pairs of booleans that could contradict each other.
- If a server's JSON looks different from the model you want, define a private `Codable` struct inside the service that matches the JSON, and convert it. Don't let the server's shape leak into the app.

## Services
- Each service is a protocol (`GreetingStore`), with a real implementation (`FileGreetingStore`) and an in-memory one for tests and previews (`InMemoryGreetingStore`).
- Name the protocol for what it does, and the implementation for how it does it.
- Service functions are `async throws`. Make the implementation an `actor` if it holds or changes shared state.
- Pass services in through `init`. No singletons (`static let shared`) of our own.

## Repositories
A repository holds global state: data that several screens show or change, like the saved greetings or the signed-in user. See `GreetingRepository`.

When to use one:
- Data used by more than one screen, or that must outlive a screen, goes in a repository.
- State of a single screen (typed text, the current error, a button being busy) stays in its view model.
- One repository per kind of data. No catch-all `AppState`.

How it's built:
- A `@MainActor @Observable` `final class`. View models that read it update by themselves, with no notifications or callbacks.
- `AppEntrypoint` creates exactly one of each and passes it in through `init`. Two copies would mean two versions of the truth.
- No protocol and no fake. Tests and previews use the real repository with an in-memory service.

Rules that keep shared state safe:
1. **One owner.** Each piece of shared state lives in one repository, and only that repository uses the service behind it. Otherwise saved data changes without the screens knowing.
2. **Read anywhere, write in one place.** State is `public private(set)`, so the compiler rejects changes from outside.
3. **Ask for a change, don't hand over a result.** Offer specific actions like `addGreeting(_:)`, never `setGreetings(_:)` or `update { }`. A view model that computes the new list from what it read earlier can erase someone else's change.
4. **One operation at a time.** Every public function that changes state does all its work inside `queue.run { }` (see `SerialQueue`). `@MainActor` prevents two threads colliding, but at each `await` another operation can still slip in.
5. **Read, check and write inside the same `queue.run`.** Anything read before it may be out of date by the time it runs.
6. **Save first, then update memory.** If saving fails, throw and leave the state as it was, so screens never show something that isn't saved.
7. **Don't copy it.** View models expose shared state as computed properties (`var greetings: [Greeting] { greetingRepository.greetings.reversed() }`). A stored copy goes stale.
8. **Repositories don't call each other,** and a function never calls `queue.run` within `queue.run`: each could wait for the other forever. When an action needs two repositories, the view model calls one and then the other, and handles the second one failing.

## View models
- One per screen, marked `@MainActor @Observable`, as a `final class`.
- State is `public private(set)`, unless the user edits it directly (like a text field). Shared state is a computed property that reads the repository.
- Anything that loads has an explicit `LoadState`: loading, loaded, failed. The screen handles all of them, plus loaded but empty.
- Actions are verbs: `load()`, `greet()`. They catch errors from logic, repositories and services, and turn them into words for the user.
- Guard against double taps: ignore an action while the same one is running.

## Screens
- No business logic, formatting rules, or data access. An `if` on view model state is fine; an `if` that makes a decision isn't.
- Local `@State` is only for things that nobody else cares about, like whether a sheet is open.
- Every screen has a `#Preview` for each interesting state.

## Entrypoint
- `AppEntrypoint` is the only place that reads config, creates real services and repositories, and connects them to view models. Everything else receives what it needs.

## App configuration
- There are 4 types of configuration, each with its own place.
  - static: values that change only with a code change. Defined in `Constants.swift`.
  - env: values that vary per run, like the data file used by a UI test. Read by `loadAppConfig`, which only `AppEntrypoint` calls, so tests can pass their own values. Environment variables exist only when launched from Xcode or a test, so the defaults are what users get.
  - build: app name, bundle ID, version. Defined in `App.xcconfig`.
  - secrets: never in the app. See `development-guidelines.md`.

## Building a feature
Work from the inside out. Each step can be tested before the next begins:
1. Define the models in `Models/`.
2. Write the rules as pure functions in `Logic/`, with unit tests.
3. If it needs outside data, define the service protocol, then the in-memory and real implementations.
4. If several screens share the data, write its repository, with unit tests that use the in-memory service.
5. Write the view model, with unit tests that use the in-memory service.
6. Build the screen, with previews, and connect it from `AppEntrypoint` or its parent screen.
7. Add a UI test for the main path. Run the app and look at it.
