# Codebase Organization

- Code is split in two: `App/` is what needs a screen, `AppCore/` is everything else. Organize `AppCore` around the layers described in `design-patterns.md`:
    ```
    App/
        AppEntrypoint.swift  # entrypoint: loads config, creates services and repositories, shows the first screen
        Features/
            <Feature>/
                <Feature>Screen.swift  # a full screen
                <Name>View.swift  # a smaller piece, once a screen gets too long
        Shared/  # views used by several features (create when first needed)
        Assets.xcassets  # images, colors, app icon
    AppCore/
        Package.swift  # package definition, and the place for third-party dependencies
        Sources/AppCore/
            Models/  # immutable structs and enums used throughout the project
            Logic/  # pure functions
            Services/  # protocols and implementations that touch the outside world
            Repositories/  # state shared by the whole app, one repository per kind of data
            Features/
                <Feature>/
                    <Feature>ViewModel.swift  # state and actions for a screen
            Constants.swift  # static config: values that only change with a code change
            AppConfig.swift  # env config, read once by AppEntrypoint
        Tests/AppCoreTests/  # unit tests, with the same folders as Sources/AppCore
    UITests/
        <Feature>UITests.swift  # UI tests for one feature
        LaunchApp.swift  # utils for launching the app in a known state
    App.xcconfig  # app name, bundle ID, versions, minimum iOS version
    ```
- Why a separate package? The compiler enforces the split, since `AppCore` can't see anything in `App/`. And its tests run on the Mac in seconds, with no simulator.
- Unit tests sit in a parallel folder rather than next to the source, because Swift packages expect each target to have its own folder.
- One main type or exposed function per file, and the file is named after it: `Greeting.swift` for `Greeting`, `GenerateGreeting.swift` for `generateGreeting`.
- New files need no registration. Don't edit `App.xcodeproj` for them.
- Keep one `AppCore` package. Split it only when builds are slow or a second app needs part of it.
