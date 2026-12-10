---
name: typescript-implementation
description: Rules and steps for writing and reviewing TypeScript in Jeeves backend services — layers, file types, naming, code style, data layer, flows, errors, logging, tests. Use before writing, changing or reviewing TypeScript code, design-doc pseudocode or new names; runs in write mode or review mode.
---

# TypeScript implementation

Settle the flows, layers and contracts before any function body, then write
the code layer by layer and check every rule before showing it.

## Order of precedence

1. The user's direct instruction in the conversation.
2. The target repo's own rules: `AGENTS.md`, `CLAUDE.md`, `docs/*.md`, lint
   and prettier config, `tsconfig`.
3. This skill's references, for new and changed code. Existing code the change
   leaves untouched stays as it is.
4. Patterns the surrounding code already uses, for what the rules leave open.

## Modes

Pick the mode from the request.

| | Write mode | Review mode |
|---|---|---|
| Request | Build or change code, a ticket or a fix; write a design doc or its pseudocode | Review a PR, diff, branch or design doc |
| Runs | Steps 0–8 below, with the design gate and the code gate | Step 1, then the review pass in `review.md` |
| Scope | Everything it writes | The changed lines and code they break; older problems listed as pre-existing |
| Output | Code and tests, with every `review.md` finding fixed before the code gate | Findings by severity, each with its rule id, file and line, the failure and the fix; code changes only on request |

## Steps

Rule ids name their reference: T code style, N naming, D data layer, F
services and flows, E errors, L logging, V testing.

Step 0 decides the path. A small change (one function, known cause, no new
file, table or contract) runs steps 1, 5, 7 and 8. Every other change runs all
steps.

| # | Step | Produces | Read |
|---|---|---|---|
| 0 | Size the change. | "small" or "full" | — |
| 1 | Read the repo: its rule files (`AGENTS.md`, `CLAUDE.md`, `docs/*.md`), lint config, prettier config in whichever form the repo has, the folder and file suffix it uses for each layer, the code being changed and its callers. | The repo rules that apply to the change, and its folder for each layer | `layers.md` |
| 2 | Requirements: what triggers the change, volumes, consistency, who may call it, what the external system needs. Check the requirement against the code and any design that already covers the area; each mismatch is an open question. Volumes are measured (a query, a log count) or written as labelled assumptions. Tables another design defines and the code lacks are read from that design as a contract. | Requirements and open questions | — |
| 3 | Flows: one sequence per entry point (HTTP route, queue message, cron, event). Each step names its layer, every database call and loop, and where each lock and transaction opens and closes. Cover the failure paths: retry, lock lost, partial failure, outcome unknown. | Flows as text or ASCII | `layers.md`, `services-and-flows.md` |
| 4 | Data model: tables, columns, indexes, status transitions, migration. Every query in the flows has an index. | Tables and status transitions | `data-layer.md` |
| 5 | Layer and file map: every new function and class with its layer, its file, whether it is pure, and who reads the clock. | One table | `layers.md` |
| 6 | Contracts and names: types, enums, every signature, message shapes, log events. No bodies yet. List each new name that crosses a file in a Names table (kind, name, file, purpose) and each rename as old → new. A repo-wide naming choice the repo rules lack (a layer suffix, `remove` or `delete`) goes in the table as a proposed addition to the repo's `AGENTS.md`, or to `CLAUDE.md` when it has no `AGENTS.md`. | Signatures and the Names table | `naming.md`, `code-style.md` |
| — | **Design gate:** show steps 2–6 together and wait for the user's yes. Offer the `jeeves:principal-engineer` agent for an independent review first. | — | — |
| 7 | Code, in sub-steps 7.1–7.7 below. In a design doc, write the bodies as pseudocode that follows the same rules. | Code and tests | `layers.md` file types, `code-style.md`, `errors-and-logging.md`, `testing.md` |
| 8 | Self-review: passes 0–9 in `review.md` on code, passes 0–8 on design-doc pseudocode. Fix each finding and run again. | A clean pass | `review.md` |
| — | **Code gate:** show the change, with one line per departure from the approved design, and wait for the user's yes. | — | — |

After a gate, show every further change before editing, and edit after the
user confirms.

### Step 7 sub-steps

Each sub-step builds the files of one layer from the step 5 layer map, bottom
up. Its file-type sections in `layers.md` give what each file holds, its
layout, its signatures, its test and its checklist.

| # | Builds | Test first |
|---|---|---|
| 7.1 | Types, enums, constants, test fixtures | The type-check, run once the files are written |
| 7.2 | Migration, model, repository | Repository tests against the real database (V7) |
| 7.3 | Mappers, helpers, utils | Tables of input and expected output (V4) |
| 7.4 | Port, adapter, client, metrics module | Adapter tests with the HTTP layer stubbed; metrics tests with the registry stubbed |
| 7.5 | Service: each flow from step 3 first as a method skeleton of named private steps with no bodies, then the tests, then the bodies | Service tests with fakes for repositories, ports and producers (V6) |
| 7.6 | Entry points: handler, consumer, listener, controller, scheduled job, producer | One test per entry point, asserting its single service call |
| 7.7 | Wiring: dependency injection, config, routes, queue registration | The full suite, type-check and lint |

For each row of the layer map in the sub-step:

1. Write its test and run it; see it fail.
2. Write the file; run the test and see it pass.
3. Walk the file type's checklist in `layers.md` and fix each miss.
4. Take the next row.

In a design doc, step 1 lists each test's name and expected result before the
file's pseudocode, and step 2 writes the pseudocode.

A file or function the layer map lacks goes into the map first. After the
design gate, show the map change to the user and write it after their yes.

## Rules each step applies

| Step | Rules |
|---|---|
| 1 Read the repo | T2 reuse existing enums, T35 braces (from lint), N4 the repo's words, N8 keep existing names |
| 3 Flows | F1–F28, T16 fixed order stated in the flow, T20 read in batches before a loop, T21 independent reads together |
| 4 Data model | T12 derive instead of storing both, T28 driver types as returned, T30 ORM methods for the service's own tables, D4 nullability, D27 an index per query, D29 locks and versions, D30–D31 migrations |
| 5 Layer and file map | T22 pure decisions with the clock passed in, T29 one repository per table, T36 layers, D7 repository scope, D28 where transactions open |
| 6 Contracts and names | T1–T11, T17, T23, T24, T27, T37–T40, T43, T44; N1–N26; D1–D5, D11–D13; E2 error classes, E5 each error's decision, L7 log events |
| 7 Code | T13–T15, T18, T25, T26, T31–T35, T41, T42, T45–T54; D6, D8–D10, D14–D26, D32–D36; F5–F32; E1–E10; L1–L10; V1–V11 |
| 8 Self-review | V12–V17, then every rule in every reference |

## References

| File | Holds | Read at |
|---|---|---|
| `references/layers.md` | Layer responsibilities, call direction, and one section per file type: holds, file, layout, signatures, test, checklist | Steps 1, 3, 5, 7, 8 |
| `references/naming.md` | Casing and N1–N26: entity names, verbs, booleans, maps, units, provider-agnostic names, insert shapes, public contracts | Step 6 |
| `references/code-style.md` | T1–T54 | Steps 6, 7 |
| `references/data-layer.md` | D1–D36: types, repositories, logic, errors, schema, transactions, migrations | Steps 4, 7 |
| `references/services-and-flows.md` | F1–F32: flow shape, transactions and locks, time, concurrency, retries and idempotency, background work, runtime | Steps 3, 7 |
| `references/errors-and-logging.md` | E1–E10 errors and their mapping; L1–L10 log levels, fields, redaction | Step 7 |
| `references/testing.md` | V1–V17: writing tests, then the checks before the code gate | Step 7 |
| `references/review.md` | Design checks, ten review passes (0–9) covering every rule id once, severity, finding format | Step 8; review mode |

Load `jeeves:structured-logging`, `jeeves:sonar-proactive-rules` and
`jeeves:sqs` when the change touches their topic.

## Reporting results

- **Design gate:** the requirements, flows, data model, layer and file map,
  signatures and Names table, then the open questions that change the design.
- **Code gate:** the change, one line per departure from the design, and the
  check results (type-check, lint, tests).
- **Review mode:** as `review.md` "Reporting results" says.
- Leave out restated rules, usage examples and closing offers.
