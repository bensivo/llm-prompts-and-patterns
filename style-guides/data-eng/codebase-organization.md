# Codebase Organization

- All source code lives in a top-level `src` folder.
- Organize the codebase around the source / transform / sink layers described in `design-patterns.md`:
    ```
    src/
        model/  # common data models used throughout the project
        operations/
            source/  # functions that source datasets from external systems
            transform/  # functions that transform datasets
            sink/  # functions that load datasets into external systems
            util/  # utility functions helping with formatting, debugging, etc. 
        pipeline.py  # ties all the functions together into a single pipeline function
        main.py  # entrypoint, loads configs and calls pipeline.py
    e2e/  # end to end tests
        run.py  # custom e2e test runner
        environment.py  # utils for test env setup and teardown
        cases/
            <name>/  # An individual test case
                data/  # fixture data for this test case
                case.py  # Implementation of this test case
    ```
- In many cases, a single project can implement multiple pipelines. In this case, you may choose to give each pipeline its own module, with its own set of functions. Or you can have a shared 'operations' folder, with different top-level pipeline files. The decision depends on how many operations are shared between pipelines.
