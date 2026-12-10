# Services and flows

Rules for the service layer and the flows it runs: transactions and locks,
the clock, concurrency, retries, idempotency, deadlines, background work and
the Node runtime.
Step 3 writes the flows with these rules; step 7 codes them. Related rules
elsewhere: T20 batched reads, T21 parallel reads, T22 the clock passed in,
T48 every promise handled, T49 bounded fan-out, D17 conditional state
changes, D18 idempotent inserts, D28 short transactions.

## Flow shape

| # | Rule |
|---|---|
| F1 | One flow per entry point (HTTP route, queue message, cron, event), written before the code, each step naming its layer |
| F2 | Each step that touches the database or an external system named in the flow, with its batch size |
| F3 | The failure path of every step: retry, give up, lock lost, partial failure, outcome unknown |
| F4 | A fixed order stated in the flow and in a code comment (T16) |
| F5 | A service method that reads as the flow: named steps, each a private method or a call |

## Transactions and locks

| # | Rule |
|---|---|
| F6 | A transaction or lock opened and closed in one service function, held for the shortest span |
| F7 | Work split in three: build outside the lock, claim (re-check and write) under it, send outside it |
| F8 | Every check that decides a write is re-read under the lock |
| F9 | Every query under a held lock runs on the lock's transaction, including queries in helpers the flow calls |
| F10 | A lock taken with a timeout; on timeout the run skips and lets the next run pick the work up |

## Time

| # | Rule |
|---|---|
| F11 | The service reads the clock once per decision and passes `now` or `dueBy` down (T22) |
| F12 | A run has a time budget: the service computes a deadline and every loop checks it |
| F13 | A shared budget split fairly: each unit (company, tenant) gets an equal share of the time left |
| F14 | Every outbound call has a timeout shorter than the caller's own, and the caller's `AbortSignal` passed through where the client takes one |

## Concurrency

| # | Rule |
|---|---|
| F15 | Independent reads run together (T21); dependent ones run in order |
| F16 | Fan-out sized to the downstream's capacity (T49), with a per-pod rate limit when the external system sets one |
| F17 | The combinator chosen by intent: `Promise.all` when all must succeed, `Promise.allSettled` to collect partial failure |
| F18 | Ordering only where the domain needs it, by a key (FIFO group per tenant) |

## Retries and idempotency

| # | Rule |
|---|---|
| F19 | Every network call treated as "may run twice": each write carries an idempotency key stored behind a unique constraint |
| F20 | Retries only for idempotent calls, with exponential backoff, jitter and a cap, and a final state when attempts run out |
| F21 | An "outcome unknown" (timeout after send) kept as its own state, resolved by a later status check |
| F22 | A queue consumer that is idempotent: the message's effect is a conditional write, so a redelivery changes nothing |
| F23 | A deduplication id on each queue message built from the business key and a time bucket |
| F24 | An event published after the commit of the state it reports, or through an outbox row in the same transaction |

## Background work

| # | Rule |
|---|---|
| F25 | Work kicked off after a request (fire and forget) gets `.catch` with a log line, and a scheduled run that picks up what it missed (T48) |
| F26 | A cron run that resumes from stored progress (cursor, status) and is safe to run twice at once |
| F27 | Stranded records (their parent gone, unlinked or failed) moved to a final state by a sweeper |
| F28 | A rollout switch (mode, company allow-list) is checked at every entry point that starts work, scheduled runs included; the design states what each entry point does in each mode |

## Runtime

| # | Rule |
|---|---|
| F29 | CPU-heavy work (large JSON, crypto, PDF, big loops) moved to a queue consumer or a worker thread; large arrays processed in chunks |
| F30 | Payloads that can exceed a few megabytes streamed with `pipeline` from `node:stream/promises` |
| F31 | Every cache bounded in size with an expiry; listeners and timers removed when their work ends |
| F32 | The process stops cleanly on `SIGTERM` (stop taking work, finish in-flight work, close pools and consumers), fails fast on invalid config, and treats `unhandledRejection` as fatal |

When reporting a finding, name its rule number (`F8`).
