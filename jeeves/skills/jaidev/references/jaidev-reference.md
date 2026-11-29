# Jaidev reference

Observed behaviour of Jaidev ("Jeeves AI Developer", `@jaidev` on Linear),
from real tickets. Check here first; when Jaidev shows something new, write it
back to this file in the same turn (`${CLAUDE_PLUGIN_ROOT}/references/write-back.md`).

Sections 1–5 hold stable behaviour, §6 points to the local timings file, and
§7 holds the run patterns that change what the coordinator does.

## At a glance

| Fact | Value |
|---|---|
| Linear handle | `@jaidev` |
| Start trigger | New top-level comment, first line exactly `@jaidev start` |
| Status comment title | **Jaidev — <TICKET-ID>** |
| PR author | `jaidev-jeeves` |
| Review any PR | PR comment `@jaidev-jeeves review it` on a human-authored PR; Jaidev replies "On it — I've been added as a reviewer" within ~5 s and posts a review. Each comment starts a review, so post it once per PR (ACC-1719 #606, 25 Nov 2026) |
| Branch | `jai-dev/<ticket-id-lowercase>` (e.g. `jai-dev/wal-6298`) |
| Implementation attempts | Up to 5 per run, before it posts Blocked |
| PR revision rounds | Observed: each review comment, rebase request, CI failure or SonarCloud finding starts a numbered revision; ACC-1701 reached Revision #4 (21 Nov 2026), and Jaidev's code caps CI-failure revisions at 2 per PR. Our rule: we start at most 3 review rounds per PR — review comments, rebase requests and SonarCloud findings each count as one — and CI-failure revisions count separately, under Jaidev's cap. When the third review round, or a third CI failure, still falls short, stop and hand the ticket to the user |
| GitHub token scope | Pushes code; `.github/workflows/*` goes through a human |

Develop environments per team, from Jaidev's deploy comment. For a team with
no row, read its deploy comment, then add a row.

| Team | Shared develop environments |
|---|---|
| Wallet | develop-11, develop-12, develop-13, develop-20 |
| Accounting & ERP | develop-07 |

## Contents

1. Lifecycle
2. Commands
3. Triggering a run
4. What its comments look like
5. Limits
6. Timings and costs
7. Run patterns

## 1. Lifecycle

1. **Start**: a user posts `@jaidev start` as a new top-level comment, after
   a names comment when the start is briefed (§5).
2. **Analysis**: Jaidev reads the ticket, its comments and its knowledge base
   (`PRODUCT.md`, `PLATFORM.md`, `SERVICE.md`, one file per repository) and
   explores the repositories.
3. **Questions** (optional): it posts questions and waits; it can also plan
   without asking. Status shows
   "Gathering Info (Waiting for Answers)".
4. **Plan**: it posts an "Implementation plan" comment and waits for
   approval. Feedback in the plan thread gets an in-thread ack within ~10 s;
   Jaidev then resolves that thread and posts "Implementation plan (v2)" as a
   new top-level comment.
5. **Implementation**: after approval it posts a live progress comment per
   repository and keeps it updated. When the base branch moves, it merges the
   base into its branch. It then opens one PR per repository, cc'ing the user
   who started it.
6. **Blocked** (optional): when it can't meet a definition-of-done item, it
   uses up its attempts (up to 5), then posts "## 🚫 Blocked — Needs Human
   Help" and waits for `@jaidev resume`.
7. **Review**: GitHub PR review comments trigger a revision ("Revision #1 —
   addressing N new comment(s) — Attempt 2/3"). SonarCloud bot findings
   trigger one too, with no human comment. It explains each fix in a PR
   comment.
8. **Deploy** (optional): on request it deploys to a shared develop
   environment or a short-lived one.
9. **Complete**: after the merge, the status comment shows "Complete ✅".

Throughout, the status comment shows the status, who started it, cost per
phase, repositories, PR links and a timeline.

## 2. Commands

| Command | Where | Effect |
|---|---|---|
| `@jaidev start` | New top-level comment | Starts analysis |
| Reply text | In the question's thread | Answers a question |
| `@jaidev skip` | Ticket comment | Skips open questions |
| `@jaidev abort` | Ticket comment | Pauses the run within ~3 s, replying "Jaidev paused. Reply `@jaidev start` (or `@jaidev resume`) to continue from where it left off." Its open PR stays open (ACC-1719, 24 Nov 2026) |
| `@jaidev plan:approved` | Reply in the latest plan's thread | Approves the plan, starts implementation |
| `@jaidev plan:approved, auto-deploy` | Reply in the latest plan's thread | Approves and provisions a dev environment |
| Feedback text | Reply in the latest plan's thread | Requests plan changes; Jaidev acks in ~10 s, resolves the thread, posts the revised plan as a new top-level comment |
| `@jaidev plan:drop <repo-name>` | Reply in the latest plan's thread | Removes a repository from the plan |
| `@jaidev resume` | Reply in the Blocked thread | Resumes a blocked run; it reads the context text after the command |
| `@jaidev deploy on develop-NN` | Ticket comment | Deploys the ticket's modules to a shared develop environment (`to` and `on` both work) |
| `@jaidev deploy` | Ticket comment | Provisions a short-lived environment `dev-jaidev-<linear-id>`; re-run after pushing changes |

## 3. Triggering a run

- Start every run with a **new top-level comment** whose first line is
  exactly `@jaidev start`. The full briefing follows in the same comment. A
  fresh comment starts the run within seconds (3 s on WAL-6298).
- Jaidev responds to that exact wording. These variants left it idle:
  `start @jaidev`, `@jaidev get started`, `@jaidev please pick up this
  ticket…`.
- To retrigger, post a fresh comment. Jaidev reads new comments only; a
  comment edited to begin `@jaidev start .` stayed idle for 85 min.
- Start runs by comment: on assignment alone Jaidev stays idle and replies
  "I don't pick up tickets via assignment anymore. Reply `@jaidev start`".
- "Started by" in the status comment names the Linear account that posted
  the start comment.

## 4. What its comments look like

**Status comment** values seen: "Analyzing... (Queued — waiting for
available worker)" (first value when every worker is busy), "Awaiting Plan Approval", "Implementing...
(<repo> · verifying)", "Blocked 🚫 (Needs Human Help)", "PRs Created
(Awaiting Merge)", "Addressing PR Feedback..." (repo phase `revising`), "Complete ✅". The cost line is split by phase ("Analysis
· Planning · Impl · PR Rev") and refreshes after implementation ends. Earlier
phase figures can rise later (WAL-6300: analysis $0.15 → $0.27 by the time
implementation started), so read final costs from the last status.

**Implementation plan** sections:

- Header: Complexity, Estimate (points), Repos, Confidence, Delegating User
- Summary
- Key Assumptions, each with the evidence it checked (omitted from v1 on
  WAL-6300, a briefing that listed every file and line)
- Affected Services table: service, base branch, changes
- Implementation Sequence per repository, with "Done when" criteria
- Feature Flags
- Risk Assessment: risk and mitigation pairs
- Cross-Cutting Invariants it verifies before opening a PR
- Context Sources: knowledge-base files and repositories explored
- Footer with the approval commands

When reviewing, focus on Key Assumptions (they carry the most risk), whether
Affected Services lists the right repository and base branch, and whether the
"Done when" items match the ticket's acceptance criteria.

**Revised plan**: titled "Implementation plan (v2)". It lists the changes
either as a "Changes in this revision" list or as numbered items inside the
Summary (WAL-6300). It may omit Key Assumptions and shorten Context Sources.

**Live progress comment** (during implementation): it opens as
"**<repo>** • `jai-dev/<id>` ↗ / ⏳ Cloning `<base>`…", then shows "**<repo>** •
`jai-dev/<id>` ↗", a phase bar "Setup → Implementing → **Verify** → PR",
three rolling notes, and "🔄 N files • N edits • N min • attempt x/5". The
rolling notes surface blockers before the Blocked comment does.

**Blocked comment**: "## 🚫 Blocked — Needs Human Help" with What Failed,
What I Tried (per attempt), Root Cause Assessment, What I Need From You, and
To Resume. Read the cause from What Failed and What I Tried; the root-cause
line can read "Unknown (low confidence)" when the cause is stated above it.

**PR result comment**: "**<repo>** • ✅ Complete, PR #N • N files • $ • N
min", with revision entries appended. The file count covers the last
session only; read the PR for the full list.

**Deploy comment** after the PR: lists the module to deploy and the team's
allocated develop environments (see At a glance).

## 5. Limits

- It needs an existing base branch with at least one commit; the first commit
  of a new repository is a manual step.
- Deploys need the service to exist in the develop environments (Helm chart,
  HelmRelease).
- `@jaidev deploy on develop-NN` sends a `MODULES` string with 43 service
  triples, while `deploy-DEVELOP-environment` reads 45 (jenkins-library added
  webdemo and apex, 30 Oct and 2 Nov 2026). The build fails in `prepare` with
  `java.lang.ArrayIndexOutOfBoundsException` within a minute, and Jaidev posts
  "Deploy to develop-NN ❌ failure" (ACC-1718, build #47134, 24 Nov 2026).
  Until Jaidev's list catches up, deploy through the `jenkins` skill with a
  `MODULES` string built from its scripts directory:

  ```bash
  cd "${CLAUDE_PLUGIN_ROOT}/skills/jenkins" && python3 scripts/modules.py --set <service>=jai-dev/<ticket-id-lowercase>
  ```

- A plan that starts from another ticket's unmerged branch still shows
  "⏳ Cloning `development`…" in Jaidev's progress comment; the pushed branch
  is cut from the planned base (ACC-1719 on `jai-dev/acc-1718`, 24 Nov 2026).
  Confirm it (exit code 0 means the base is an ancestor):

  ```bash
  git merge-base --is-ancestor <base-head> origin/jai-dev/<ticket-id-lowercase>
  ```

- Knowledge-base files cover existing repositories. For a new repository
  Jaidev explores the code directly, so give the briefing extra context.
- Jaidev strips backticks, fenced code and `>` lines from the start comment
  before reading it (`stripBlockquotesAndCode` in jai-dev-agent-service;
  WAL-6301, ACC-1588, ACC-1638). Thread replies and plan feedback arrive
  intact. Jaidev plans v1 as soon as the start comment lands, without
  waiting for a thread reply. Split a briefed start across three posts, in
  this order, and ask Jaidev to quote key lines back:

  | Post | Holds | Where and when |
  |---|---|---|
  | Names comment | The Names table and code blocks up to ~20 lines | Top-level comment, posted first |
  | Start comment | The briefing, as prose and short lists | Second top-level comment, straight after the names comment |
  | Plan feedback | Every code block over ~20 lines, the base branch restated, and the names again when plan v1 still misses them | Reply in plan v1's thread |

- Put code in plain fenced blocks and keep every section expanded: a
  briefing in a `+++` collapsible reached Jaidev with its identifiers blanked.
- Implementation works from the plan's text (WAL-6301): code that must land verbatim
  goes in the plan in full, so ask Jaidev to include it.
- With `collectCoverage: true` and a global threshold in `jest.config.js`, a
  single-file `npx jest <file>` run fails the threshold even when its tests
  pass. Brief single-file runs with this command; a bare path under
  `--selectProjects unit` runs the whole suite (2,241 tests on accounting-service):

  ```bash
  npx jest --ci --coverage=false --runTestsByPath <file>
  ```

- Its GitHub token pushes code only; `.github/workflows/*` changes reach the
  branch through a human. A briefing that puts a workflow change in its
  definition of done ends Blocked.
- It runs one bounded single-file test process at a time and leaves the full
  suite and coverage thresholds to CI. It reports a briefed "run the full
  `npm test` and paste its summary" item as not done, even in an approved
  plan. Brief the full-suite result as "CI `test / Unit Test` passes" instead.
- A blocked run retries up to 5 times before reporting, and each attempt
  costs money whether or not anything changed.
- Each phase costs money (shown in the status comment). Clear briefings avoid
  question rounds, plan revisions and blocks.
- Its sandbox has no Docker. A unit-test project whose `globalSetup` starts a
  database container needs Docker; brief tests that mock the DB layer
  and leave the full run to CI.
- On a parent feature, Jaidev merges a moved base into its branch by default
  (ACC-1637, ACC-1638). A PR comment asking it to rebase onto the parent works:
  on ACC-1591 it replied in about 2 minutes, rebased with no conflicts,
  force-pushed and ran ts-lint and build. The request starts a revision, which
  counts as one of our review rounds (At a glance → PR revision rounds).
- A second PR into the parent can be refused with "Base branch was modified"
  right after a sibling PR merges (ACC-1630 and ACC-1633). One retry works when the
  files differ.
- It marks DB-backed tests it cannot run as environment-blocked (no Docker or
  database in its sandbox); CI `test / Unit Test` settles them.
- Its plan can raise the estimate (ACC-1633: 1 to 2 points) and the new value
  overwrites the Linear estimate.
- After the PR it posts a "Deploy this ticket" comment. The user deploys; agents
  leave the comment unanswered and leave `@jaidev deploy` to the user.
- ACC-1670: a plan feedback reply without `@jaidev` (20:56 UTC) drew no ack for 5.5 h; a one-line reply in the same thread starting `@jaidev please revise the plan per the feedback reply above` (02:31:17 UTC) drew "Plan feedback received" 23 s later, and plan v2 used the earlier reply in full. When a feedback reply gets no ack within 1 min, post that `@jaidev` line in the same thread.
- A correction posted while Jaidev is already writing the next plan version can be missed: on ACC-1636 plan v2 was posted before it read the correction in the v1 thread. Repeat the correction in the v2 thread (the next plan then carries it).
- Plan code blocks can carry literal `\n` text (ACC-1645 plan v2). Check the opened PR's source for stray `\n` sequences.
- A failed CI check starts a revision with no human comment, like SonarCloud findings do: on ACC-1697 a Unit Test coverage failure (99.99% of a 100% gate) drew a fix 38 min later as "Revision #3"; ACC-1701 did the same for coverage and SonarCloud. The cap on CI-failure revisions and our stop rule are in At a glance → PR revision rounds.
- During a revision it can push a "WIP checkpoint" commit before the final push (ACC-1697); the PR is squash-merged, so review the final head only.
- After a GitHub review, the status comment changes to "Addressing PR Feedback..." within ~10 s, while the watcher's `pr-review-sent` stage can still fire `NO ACK` (ACC-1697). Read the status comment before acting on that event.
- **No reply to a start comment (webhook failure):**
  - Symptom: `@jaidev start` gets no status comment and the watcher prints
    `NO START` (ACC-1718, 23 Nov 2026, two start comments).
  - Logs: dev OpenSearch, `namespace_name: jai-dev-preprod`,
    `msg: Error processing webhook`, shows `POST /webhooks/linear` followed by
    `SequelizeDatabaseError: Can't create more than max_prepared_stmt_count
    statements (current value: 131056)` on jai-dev-agent-service.
  - Cause: the shared dev MySQL host was at its global limit
    (`Prepared_stmt_count` 131056 = `max_prepared_stmt_count`), because 8
    stablecoin-service connections each held 16000 prepared statements.
  - Check: read the global count, then group
    `performance_schema.prepared_statements_instances` by owner thread.

    ```bash
    jsql development 'SHOW GLOBAL STATUS LIKE "Prepared_stmt_count"'
    ```

  - Action: search the logs after the first `NO START`, and tell the user
    which service holds the statements. Post one start comment only, since
    each repeat adds a failed webhook; redeploying jai-dev-agent-service
    frees nothing.

## 6. Timings and costs

Kept outside the plugin, in `${JEEVES_MEMORY_DIR:-$HOME/.claude/memory}/jaidev-run-timings.md`. When it
exists, read it to estimate a run; otherwise skip the estimate. Add the new run's row to its cost
table when the run closes out, creating the file with that first row when it doesn't exist yet. Create and index
it per `${CLAUDE_PLUGIN_ROOT}/references/memory-dir.md`.

## 7. Run patterns

Patterns from past runs that change what the coordinator does. Add or edit a
pattern when a run shows something new; per-run numbers go in
`jaidev-run-timings.md` (§6).

- **Plan revisions:** expect one plan revision per run; v2 lands about
  1.5 min after the feedback.
- **PR revisions:** PRs whose names reply gave the code in full came through
  byte for byte and needed no revision; SonarCloud findings, CI fixes and our
  rebase requests caused most of the rest.
