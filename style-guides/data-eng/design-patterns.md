# Design Patterns

The abstract concepts behind the codebase, and how code is split into layers. For where files and folders go, see `codebase-organization.md`. For how to write each function, see `style-guide.md`.

## 3-layer pipelines
- We use 3 abstract layers to organize functions in our codebase: source, transform, and sink.
  - source/ functions connect to a source system, extract data, and return it in modelled data structures
  - transform/ functions take in a data structure, perform some operation, and output a data structure
  - sink/ functions take in a data structure, and write it to some output system
- The structure of most pipelines is: read data from source systems using source, apply a series of transformations to them, then write them to the destination using a sink

## Data models
- DE projects care strongly about data models and types, so models are defined separate from the operations that use them.
- Define data models for structured data extracted from sources, and data written to sinks, in the models/ folder
- You can skip modelling inputs that are unstructured, like a raw text file. In that case, use plain types (ex. a `list[str]` of lines), and let the first transform produce the first real data model.
- You can also skip full modelling of very complex input data-types, if the pipeline itself only uses a small subset of fields. In some cases, you can skip modelling entirely on the inputs, and just make sure to type the output of the first source/ operation.
- Define data models for internal steps in transform/ if doing so significantly improves the readability of the code, or if the data models used within transform are significantly different than sources or sinks.

## Entrypoint vs main
- `pipeline.py` exposes a function (ex. `run_pipeline`) that takes every config (input folder, output path, etc.) as a keyword parameter, so E2E tests can point it at temp folders. `src/main.py` is the real entrypoint used in the deployed app, pulling configs from the environment and invoking the pipeline.
- The operations in `operations/` may be reusable across pipelines, but `pipeline.py` is almost always specific to an individual dataset.

## App configuration
- Any pipeline will have certain parameters that configure its behavior at runtime, either to make it testable, or for user-specific fields. 
- There are 3 types of configurations, each with its own method of definition.
  - static: values that dont' change between environmnets, but may change over time as the app develops. Should be defined in a constants file. Requires a code change and redeploy to update. 
  - env: values that configure the app, but aren't secret. Should be defined as either env variables, CLI args, or equivalent. 
  - secrets: secrets strings like DB connection strings or API Tokens. Should be pulled from a secure 3rd party secret manager, like keyvault or secret file. 
- Env and Secret configs should be declared in a single place in the app, like a config.py, initialized with an init() function in main, then referenced by all app code. Do NOT call init() beyond main.py, so that test harnesses can directly call pipelines with custom config values - without altering the environment. 


## Building a pipeline
At a high-level, when building any data pipeline, break it down into these steps:
1. Investigate the source system, and see what the data looks like in there
2. Build the 'source' operation, defining the data model for the extracted data, and implementing the function to extract it.
3. Define the transformations that have to happen to the dataset along the way. Implement each one as a pure transformation function in transform/
4. Build the 'sink' operation, defining the final data model written to the destination system, and implementing the function to write it.
5. Tie it all together in a top-level `pipeline.py` file (or something more descriptive, if there are multiple pipelines)
