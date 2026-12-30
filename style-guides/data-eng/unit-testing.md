# Unit Testing

Implementation guide for writing unit tests, tests of individual functions in the app, usnig small inline inputs.

Note, these tests are separate from e2e tests: `e2e/` runs the whole pipeline with its own runner script. unit tests live next to the source files they test, and are run by pytest.

## Running

Run from the project root:

```bash
uv run pytest                                  # run every test
uv run pytest src/operations/transform       # run one folder
uv run pytest -k parses_amount                 # run tests with a matching name
```

- pytest is a dev dependency (`uv add --dev pytest`)
- `pyproject.toml` sets `pythonpath = ["src"]` and `testpaths = ["src"]` under `[tool.pytest.ini_options]`, so tests import from `src` as the root and are found next to the source. pytest's default patterns pick up `*_test.py`. You don't need to use relative imports.

## Layout

Each test file sits in the same folder as the source file it tests, named `<module>_test.py`.

```
src/operations/transform/parse_transactions.py
src/operations/transform/parse_transactions_test.py
```

There are no `__init__.py` files, so every test file name must be unique across the whole project.

Every function in `operations/` should have tests. Test through the one exposed function in each file. Private `_helpers` get covered indirectly.

## What to test
Not everything is worth unit testing, many projects implement trivial unit tests that add no value, but greatly expand the codebase. 
- Test any functions that implemetn non-trivial business logic. Ideally the function would be implemented as a pure function in the first place to make it easy to test.
- Don't unit test functions connecting to external systems, unless the external system is easy to mock in code, and there is non-trivial logic in the extraction. Those integrations are better tested using e2e tests, which use a harness to create a real instance of the external system.
- Don't unit test trivial functions, like getters and setters. 
- Don't test internal helper functions, only test the exposed functions through existing interfaces. If the helper functions implement significant logic, they should be broken up into a separate module. 

## How a unit test is built

A test is a plain function, `test_<behavior>()`, which has a Given, When, and Then. Each of these is marked with a comment, which describes the scenario in plain words.

- Given: Build the inputs, written inline in the test. For sources, this means writing a file into pytest's `tmp_path`. For transforms, a few records or lines. For sinks, a few records and an output path in `tmp_path`.
- When: Call the function under test.
- Then: Assert on the output. For sources and transforms, that's the returned records. For sinks, read the written file back and compare its contents.

Keep each comment to one line, and say what is true about the data or the result, not how the code works. If there's nothing to set up, keep the empty Given comment and say so (ex. `# Given: an empty folder`). If the call and the assertion fit on one line, combine them as `# When / Then:`.

### Inline fixtures

Write the inputs directly in the test: a few representative values, not a big shared data file. A reader should see the input and the expected output on one screen.

- Write the expected values as literals. Never compute them with the same logic the function uses.
- Use realistic values, including the awkward ones that real data contains (commas in numbers, missing zeros, odd characters).
- If a few tests share a constant, define it once at the top of the test file. If they build the same object with small changes, use a small private builder function that only takes the fields the tests change.
- Keep helpers in the test file. Only reach for `conftest.py` once several test files need the same one.

## Adding a new test
1. Create `<module>_test.py` in the same folder as the source file.
2. Write the happy path first, with a realistic input.
3. Add one test per behavior, so a failing test points at a single cause. Name each one for the behavior, verb first (ex. `test_parses_amount_with_comma`).
   - For functions that filter, test both what is kept and what is dropped.
   - Cover the edges that bite in data work: empty input, ordering, year or month boundaries, special characters, whitespace, and missing or malformed values.
4. Work out each expected value by hand from the rules, not by copying the function's output.
5. Run `uv run pytest <path to the new file>`, then the whole suite.

The tests are found automatically by pytest. No registration is needed.

### Template

```python
import datetime
from decimal import Decimal

import pytest

from operations.transform.parse_transactions import parse_transactions

CLOSING_DATE = datetime.date(2026, 1, 25)


def test_parses_amount_with_comma():
    # Given: a line with an amount that has a comma in it
    lines = ["01/04 GEICO *AUTO 800-841-3000 DC 2,669.66"]

    # When: we call parse_transactions
    result = parse_transactions(lines=lines, statement_closing_date=CLOSING_DATE)

    # Then: the amount is parsed without the comma
    assert result[0].amount == Decimal("2669.66")


def test_fails_on_malformed_line():
    # Given: a line with no amount
    lines = ["01/04 GEICO *AUTO"]

    # When / Then: we get a ValueError naming the line
    with pytest.raises(ValueError, match="GEICO"):
        parse_transactions(lines=lines, statement_closing_date=CLOSING_DATE)
```
