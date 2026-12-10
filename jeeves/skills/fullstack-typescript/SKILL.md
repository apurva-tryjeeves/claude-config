---
name: fullstack-typescript
description: Principal-level design standards for Node and TypeScript services — scalable and secure system design, low-level design and patterns, and advanced language features weighed against readability. Use when designing a non-trivial feature, module, service or API in a TypeScript codebase, or when reviewing a design at that level. Writing and reviewing code goes to jeeves:typescript-implementation.
---

# Full-stack TypeScript

Work the way a principal engineer does: choose the simplest design that
survives production, and leave code the next engineer can change safely.

## Order of precedence

1. The target repo's own rules (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, lint and `tsconfig`).
2. Patterns the surrounding code already uses.
3. This skill.

## Workflow

1. **Size the work.** A change inside one function with a known cause is
   small: go straight to `jeeves:typescript-implementation`. Anything that adds a module, an endpoint, a table, a
   queue, a shared type or a cross-service call is non-trivial: run every step.
   For a feature that spans several Jeeves services, start with
   `jeeves:feature-plan`; it gathers the spec, the code maps and the data, and
   applies steps 2–4 here when it writes the plan.
2. **State the requirements with numbers** — load, latency, data volume,
   consistency, who may call it. Ask the user for a number that changes the
   design; assume and label the rest.
3. **System design.** Read `${CLAUDE_SKILL_DIR}/references/system-design.md`
   and `${CLAUDE_SKILL_DIR}/references/security.md`. Write a short Design
   section: components, data model, contracts, failure modes, security
   notes, rollout.
4. **Low-level design.** Read `${CLAUDE_SKILL_DIR}/references/design-patterns.md`
   and `jeeves:typescript-implementation` `references/layers.md`. List the
   modules, their public types and functions, and each pattern chosen with
   the problem it removes. Where a pattern and a
   `jeeves:typescript-implementation` rule differ, the rule wins.
5. **Design review** with `${CLAUDE_SKILL_DIR}/references/review-checklist.md`;
   fix what it finds. Offer the `principal-engineer` agent for an independent
   review of non-trivial work (see "Delegate").
6. **Code** with `jeeves:typescript-implementation` in write mode, from its
   step 1, carrying this design in as its requirements and flows.

Show the Design and Low-level design sections to the user and wait for
their yes before step 6.

## The judgement test

Use an advanced type, language feature or pattern when it does at least one
of these and a mid-level teammate can still read the call site:

- turns a runtime bug into a compile error;
- removes duplicated logic that would otherwise drift apart;
- makes a wrong use of an API impossible or obvious.

When it only shortens the code or shows skill, write the plain version.
Keep type-level machinery in library-style modules, behind a simple
signature; keep feature code plain. State the reason in one line when you
choose the advanced form.

## References

| File | Holds | Read when |
|---|---|---|
| `references/system-design.md` | Requirements, data, consistency, scaling, failure, evolution | Designing a service, feature or data flow |
| `references/security.md` | Threat model, validation, authorization, secrets, Node and browser risks | Designing, or touching a trust boundary |
| `references/design-patterns.md` | Boundaries, patterns with use-when and skip-when, error modelling | Low-level design |
| `references/review-checklist.md` | The principal-level design review | Step 5, or reviewing a design |

## Sibling skills

Each of these owns its topic; load it for the detail.

- `jeeves:typescript-implementation` — writing and reviewing code: layers, naming, code style, data layer, flows, errors, logging, tests.
- `jeeves:structured-logging` — logger calls, levels and fields.
- `jeeves:sonar-proactive-rules` — rules the quality gate enforces.
- `jeeves:sqs` — queue type choice.

## Delegate

The `jeeves:principal-engineer` agent designs and reviews in its own
context and returns a written result; it edits no files. Use it for an
independent design, a design review, or a pull-request review.

Before each launch, ask with `AskUserQuestion` which model to run:

| Option | Model | Effort |
|---|---|---|
| Standard (default) | `sonnet` | `medium` |
| Deep | `opus` | `high` |

Pass the chosen model and effort on the `Agent` call. Give the agent the
mode (design, design review or PR review), the repo path, the ticket or
requirement text, and the diff range or design document.

## Reporting results

- **Design:** the Design and Low-level design sections, then the open
  questions that change the design.
- **Design review:** findings ordered by severity in the format of
  `references/review-checklist.md`; one line when the design is clean.
- Leave out restated standards, usage examples and closing offers.
