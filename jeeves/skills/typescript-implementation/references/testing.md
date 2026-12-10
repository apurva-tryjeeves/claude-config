# Testing

How each unit is tested and verified in step 7, and what step 8 runs before
the code gate. The commands for each repo (unit and e2e runners, type-check,
lint, the e2e database) live in
`${CLAUDE_PLUGIN_ROOT}/references/repo-dev-setup.md`. Rule ids start with V
(verify).

## Writing tests

| # | Rule |
|---|---|
| V1 | The test written before the unit, run and seen failing, then the unit written to pass it |
| V2 | Each test in the design, mapped to the requirement or ticket test it covers |
| V3 | A test name that states the behaviour (N26) |
| V4 | Pure units (mappers, helpers, utils, decisions) tested as tables of input and expected output |
| V5 | Time, ids and randomness passed in, so a test sets them (T22, F11) |
| V6 | Services tested with the real mappers and helpers and fakes for repositories, ports and producers |
| V7 | Repositories tested against a real database (the e2e tier), covering unique keys, conditional updates and empty lists |
| V8 | Every failure path from the flow covered: retry, give up, lock busy, partial failure, outcome unknown, duplicate delivery |
| V9 | Under a held lock, an e2e test reads `SELECT CONNECTION_ID()` inside the flow and asserts every query ran on the lock's connection (F9) |
| V10 | One behaviour per test, with its own data, passing in any order |
| V11 | Fixtures built by a factory function with defaults, overriding only the fields the test cares about |

## Verifying before the code gate

| # | Rule |
|---|---|
| V12 | Type-check of the whole project passes |
| V13 | Lint and prettier pass on every changed file |
| V14 | The unit and e2e suites for every area touched pass, and suites that passed before still pass |
| V15 | 100% line and branch coverage on new files |
| V16 | A file the test runner ignores for coverage (entry points, barrels) is also in `sonar.coverage.exclusions`, after the user's yes |
| V17 | Known local failures (listed in `repo-dev-setup.md`) reported as known, everything else fixed |

When reporting a finding, name its rule number (`V8`).
