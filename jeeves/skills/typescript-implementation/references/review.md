# Review

The review pass both modes run. Write mode runs it at step 8 on its own code
and fixes every finding before the code gate. Review mode runs it on someone
else's PR, diff, branch or design doc and reports the findings.

## Scope

- **A diff or PR:** the changed lines, plus code the change breaks. Problems
  in untouched code go in a separate "Pre-existing" list.
- **A design doc:** the design checks below, then passes 0–8 on its flows,
  data model, layer map, signatures, pseudocode and test list.
- **Public contracts (N25):** a rename there is a recommendation for the user,
  listed apart from the findings.

## Design checks

| Check | Rules |
|---|---|
| Requirements carry numbers, and the design meets them | — |
| Every entry point has a flow with its failure paths | F1–F3 |
| Every query in the flows has an index; each table has one owner | D27, T29 |
| Every error has a decision: retry, give up, final state or status | E5 |
| The layer and file map covers every new function and class | T36, `layers.md` |
| The Names table covers every name that crosses a file | N1–N26 |
| Migrations deploy in add-then-remove steps; rollout, rollback and the alert for each new failure path are written down | D30, D31, F28, L7 |

## Passes

Run them in this order, so correctness and structure come before line-level
findings. Each rule id sits in exactly one pass.

| # | Pass | Rules |
|---|---|---|
| 0 | Correctness: the code does what the requirement and the flow say, for every input and state the flow reaches | `correctness` |
| 1 | Layers and flows: each function in its layer, call direction, thin entry points, each file built to its file-type section | `layers.md`, T11, T16, T22, T29, T36, F1–F5 |
| 2 | Concurrency, state and time: locks, transactions, conditional state changes, idempotency, retries, the clock, background work, rollout modes, the runtime | F6–F32, D17, D18, D28, D29, D36, T48, T49 |
| 3 | Data: types, queries, batching, empty lists, columns, schema and migrations | D1–D16, D19–D27, D30–D34, T20, T21, T28, T30 |
| 4 | Errors and logging | E1–E10, L1–L7, L9, L10, T50 |
| 5 | Security: input validated at the boundary, authorization per resource, the company filter, secrets and personal data out of logs | T37, D35, L8; `jeeves:fullstack-typescript` `references/security.md` |
| 6 | Types and names | T1–T10, T27, T38–T40, N1–N26 |
| 7 | Code style | T12–T15, T17, T18, T23–T26, T31–T35, T41–T47, T51–T54 |
| 8 | Tests: test-first, behaviour names, every failure path | V1–V11 |
| 9 | Checks: type-check, lint, prettier, suites, coverage | V12–V17 |

Pass 9 runs on code. In review mode, run it when the branch is checked out
locally; otherwise say the review was read-only.

## Severity

| Severity | Meaning |
|---|---|
| Blocking | Data loss, wrong money or state, a race, a security hole, an outage risk, a failing check |
| Should fix | Wrong behaviour in a reachable case, a missing failure path, a layer or contract that blocks the next change |
| Nit | Names, style and readability with no behaviour change |

## Finding format

```text
<severity> — <rule id or correctness> — <file>:<line> — <what fails and when> — <the fix>
```

A finding that rests on something unverified (another service's behaviour, a
production volume) ends with `Assumption: <what was assumed>`.

## Reporting results

- **Write mode:** nothing to report; every finding is fixed, and the code gate
  shows the check results.
- **Review mode:** findings ordered by severity, then the "Pre-existing" list,
  then the public-contract recommendations, then what was run and what was
  read only. Code changes only when the user asks.
- **A clean review:** one line saying so, with the check results.

## Fixing findings

When the user asks for fixes in review mode, or in write mode at step 8:

- A rename updates every reference, call sites outside the diff included, and
  every doc that names the identifier: README, `docs/`, `AGENTS.md`, JSDoc and
  OpenAPI descriptions.
- Pass 9 runs again after the fixes.
