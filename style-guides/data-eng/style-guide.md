# Style Guide


## Project Setup
- Use `uv` for package and environment management (`uv add`, `uv run`)
- Use `pytest` for unit tests, added as a dev dependency (`uv add --dev pytest`)
- Set `pythonpath = ["src"]` under `[tool.pytest.ini_options]` in `pyproject.toml`, and always import from `src` as the root. ex. `from operations.transform.parse_transactions import parse_transactions`. Avoid relative imports, they get messy.
- Run scripts from the project root, ex. `uv run python src/pipeline.py`

## Codebase Organization and Design
- Where files go: see `codebase-organization.md`. The source / transform / sink layers, data models and pipeline structure: see `design-patterns.md`.

## Writing Functions
- Functions should be pure, with all required inputs passed in as keyword arguments
- Function names should be descriptive, and avoid using abbreviations, to reduce the amount of knowledge a reader needs to understand them
- Function names should be verb-first and in the active voice, and should describe what the function does to the data. ex. `remove_before_date`, `parse_transactions`, `write_transactions_csv`. Avoid vague names like `process_data` or `handle_records`.
- Functions should all start with a google-style comment like below:
    ```
    def remove_before_date(*, records: list[Any], date: str) -> list[Any]:
        """
        Remove any records from the dataset with a date before the given Date

        Args:
            records: A list of event records, each with a 'date' field in an ISO8601 string
            date: An ISO8601 date string to filter by. ex. "2020-01-01"

        Returns:
            The same list of records, with any rows before the given date removed

        Raises:
            ValueError: If any record has a missing or malformed 'date' field
        """
    ```
- The `Raises:` section is optional. Include it only when the function deliberately raises errors that a caller should know about.
- Functions should be short and simple enough to be easily readable by a human in a prose-like manner.
- If a function is too long, use sub-functions to replace entire blocks with a human-readable call. 
- Within a file, start with the top-level, exposed functions, and follow up with the inner sub-functions
- Within a file, functions that are meant only for internal usage should start with a "_", to indicate that they're private implementation details.
- As a general rule, define only 1 top-level exposed function per file. Unless a set of functions are very closely related, and will almost always be used together. 



## Pipeline Files
- Every pipeline file (`pipeline.py` or equivalent) must start with a big block comment (a module docstring) at the very top, before the imports, describing what the pipeline does. It must include these four sections:
    - **Description:** what the pipeline does and why, in a sentence or two
    - **Input sources:** where the data comes from (paths, systems, formats)
    - **Key Transformations:** the important steps the data goes through, in order
    - **Output data:** where the data ends up, and its format and columns

    ```
    """
    Description:
        Converts Chase Sapphire statement text files into a single, date-sorted transactions CSV.

    Input sources:
        - data/chase-sapphire-YYYY-MM.txt: one plain-text file per monthly statement,
          one transaction per line, e.g. "01/04 GEICO *AUTO 800-841-3000 DC 2,669.66"

    Key Transformations:
        1. Drop header, footer, and blank lines that aren't transactions
        2. Parse each line into a Transaction, inferring the year from the statement closing date
        3. Combine all statements and sort by date

    Output data:
        - out/transactions.csv with columns: date (ISO 8601), description, amount (decimal)
    """
    ```


## Testing
- Every function in `operations/` has unit tests, in a `<module>_test.py` file next to the source file. See `unit-testing.md`.
- The whole pipeline is tested end-to-end by cases in `e2e/`, run with `uv run python e2e/run.py [case_name]`. See `e2e-testing.md`.


## Handling Bad Data
- Expected bad data (headers, footers, blank lines, etc.) should be removed deliberately, by an explicit, well-named filtering transform.
- Unexpected data should fail loudly. If a record passes the filter but cannot be parsed, raise an error that includes the offending value, rather than skipping it silently.


## Data Type Conventions
- Money is always `Decimal`, never `float`
- Dates are `datetime.date` in models, and ISO 8601 strings in sinks like CSVs
- Data models are frozen dataclasses
