# E2E Testing

Implementation guide for writing e2e tests, where "e2e" here means the test runs the entire application as a black box, and uses realistic upstream and downstream integrations which have been seeded with test data. 

Note, these tests are separate from unit tests: the `*_test.py` files next to each source file, which are run by pytest. `e2e/` includes its own runner script.

## Running

Run from the project root:

```bash
uv run python e2e/run.py                       # run every case
uv run python e2e/run.py parses_transaction    # run one case (folder name under e2e/cases/)
```

- Prints `PASS <name> - <description>` or `FAIL <name> - <description>` plus the error.
- Exit code: `0` all passed, `1` any failed, `2` the named case doesn't exist.
- Cases run in alphabetical order. A failure in one doesn't stop the others, and all tests are independent.

## Layout

```
e2e/
    run.py            # runner: discovers e2e/cases/*/case.py, runs each, prints results
    e2e_test_case.py       # E2ETestCase base class
    environment.py    # setup_test_environment / teardown_test_environment
    cases/
        <case_name>/
            case.py   # one E2ETestCase subclass
            data/     # small input files for this case
```

## How a test case is built

All tests cases are built on a common `E2ETestCase` base class, which defines 3 functions: `setup()`, `run()`, and `teardown()`. Generally, each of these includes:
    - setup(): Initialize your application's dependencies, and seed test data
    - run(): Invoke the application, and assert on outputs
    - teardown(): destroy your dependencies, and clean up any leftover data

The test case runnner will invoke each of these functions in this order. `teardown()` will always be called, even if `run()` raises an exception. 

A case fails explicitly by raising `AssertionError` (a plain `assert`). However, any other exception will also fail the test case. 

### Environment Setup and Teardown

Many test cases will use the same setup() and teardown() code, so to save time, we've created common setup and teardown functions in environment.py. This file also defines a `TestEnvironment` data structure, with information about the environment - especially useful if using randomly-generated names and filepaths. 

## Adding a new case

1. Create `e2e/cases/<snake_case_name>/data/` and put small, hand-written input files in it.
   - Keep each case to one behavior, so a failure points at a single failing test case. Use a few lines per file.
   - Keep the test data as small as necessary needed to exercise the behavior you need to see.
2. Create `e2e/cases/<snake_case_name>/case.py` from the template below. The file must define exactly one `E2ETestCase` subclass.
3. Fill in the 3 functions, commmenting appropriately for legibility
4. Run `uv run python e2e/run.py <snake_case_name>`, then the whole suite.

The runner finds the cases automatically via the filesystem. No registration is needed.

### Template

```python
import csv

from e2e_test_case import E2ETestCase
from environment import setup_test_environment, teardown_test_environment
from pipeline import run_pipeline


class ParsesTransaction(E2ETestCase):
    description = "Date, description and amount are parsed out of each transaction line"

    def setup(self):
        # Given: a statement file with plain transaction lines
        self.environment = setup_test_environment(data_folders=["data"])

    def run(self):
        # When: we run the pipeline
        run_pipeline(
            input_folder=self.environment.input_folder,
            vendor_master_path=self.environment.vendor_master_path,
            output_path=self.environment.output_path,
            denormalized_output_path=self.environment.denormalized_output_path,
            vendor_master_output_path=self.environment.vendor_master_output_path,
        )

        # Then: each CSV row has the right ISO date, description and amount
        header, rows = _read_csv(path=self.environment.output_path)
        assert header == ["date", "description", "amount", "vendor_id"]
        assert rows == [
            {"date": "2026-03-05", "description": "COFFEE SHOP DENTON TX", "amount": "4.75", "vendor_id": ""},
        ]

    def teardown(self):
        teardown_test_environment(environment=self.environment)


def _read_csv(*, path: str) -> tuple[list[str], list[dict[str, str]]]:
    with open(path, encoding="utf-8", newline="") as file:
        reader = csv.DictReader(file)
        return list(reader.fieldnames or []), list(reader)
```

With `data/chase-sapphire-2026-03.txt` containing `03/05 COFFEE SHOP DENTON TX 4.75`.

Imports work as shown because `run.py` puts both `src/` and `e2e/` on `sys.path`. You don't need to use relative imports.

