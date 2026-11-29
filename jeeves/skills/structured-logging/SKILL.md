---
name: structured-logging
description: Structured logging conventions for Jeeves microservices — logger naming, levels, fields, timing and redaction. Trigger when adding or reviewing `logger.*` calls, naming a logger or log prefix, replacing `console.*`, timing an external call or query, or reviewing how a service logs.
---

# Structured Logging — Jeeves Microservices

Structured-logging conventions for services on `@jeevesinc/jeeves-telemetry`
(pino + OTel under the hood). Write new code with its `getLogger`.

| Logger in the repo | Call order | Repos |
|---|---|---|
| `@jeevesinc/jeeves-telemetry` `getLogger` (pino) | fields object first, message last — rule 4 below | most services |
| winston `createLogger` (`src/config/winston.js`) | message first, metadata object second | authentication-service, open-banking-service |

In a winston repo, keep winston's order on existing loggers and use
`getLogger` for new modules.

## 1. One logger per module, created once

```typescript
import { getLogger } from '@jeevesinc/jeeves-telemetry';

const logger = getLogger('moduleResponsibility'); // e.g. 'paymentReconciliation'
```

Create the logger once per module/file, store it in a single module-level
`const`, and reuse that same instance and name throughout the file.

## 2. Name the logger by responsibility

Name the `source` string (and any bracket-text prefix in the message) after
the job the code does, so the name stays true whichever route invokes it.

- When a name candidate contains a trigger word (`Cron`, `Queue`, `Webhook`,
  `Endpoint`, `Job`), replace it with the responsibility it fulfills: a
  module that reconciles balances against a provider is `balanceReconciler`,
  whether a cron route, a queue consumer or an admin endpoint calls it.
- When two files sit at different responsibility layers — a raw API-client
  wrapper and the orchestrator that calls it and persists to a DB — give
  each its own name for its own job.
- Format: camelCase (`paymentWebhookHandler`).

## 3. Log levels

| Level   | Use for |
|---|---|
| `debug` | Verbose diagnostics for local dev or targeted investigation. Must stay safe to enable in production without flooding logs. |
| `info`  | Normal operational events — one significant business action per line (a payment initiated, a card authorized, a webhook received). |
| `warn`  | Recoverable unexpected states — a retry succeeded, a fallback path was taken — worth investigating while the operation still completes. |
| `error` | Unrecoverable failures or caught exceptions. Log the error object as the first field so the stack trace is captured. |

## 4. Fields object first, message last

The `jeeves-telemetry` (pino) logger takes the fields object first and the human-readable
message last — the message lands in `msg`, the fields land as queryable
top-level keys.

```typescript
// correct
logger.info({ cardId, companyId, amount }, 'Card authorization approved');
logger.error({ err, transactionId }, 'Settlement failed');

// incorrect
logger.info(`Card ${cardId} authorized for company ${companyId}`); // string concat — not queryable
logger.info('Card authorized', { cardId, companyId });             // args reversed
logger.info(cardId);                                               // primitive, not an object
```

## 5. Capture what makes a log line findable later

Every log line carries the IDs someone will search by when debugging this
flow — the entity id, company/user id, external provider reference, batch/job
id — as fields, with the message string kept short. Check what the service's
telemetry setup injects automatically (`source`, trace/span ids, user/company
context from CLS) and add the fields it leaves out.

Use one field name per concept across the whole service (`transactionId`
everywhere) — consistent keys are what make cross-log search work.

## 6. One line per meaningful event

- Log once per significant state transition. For a loop or retries, log one
  summary at the end (`{ processed, failed }`).
- A cron/sync job logs its start (with a run id), its end (with counts and
  duration) and one line per failed item; the end summary covers the
  successes.

## 7. Redact sensitive data before it reaches the logger

Redact `req.body`, card/PAN/CVV data, tokens, API keys, and full user objects
before passing them to a logger:

- Log a request body by its shape: walk it recursively and replace every
  string value with `'[REDACTED]'`, keeping keys ending in `Id` (and `id`)
  as they are.
- Reduce a user/auth object down to just `{ userId, companyId }` before
  logging it.
- When redaction mutates its argument in place (deleting keys, masking values), pass a clone
  (e.g. `structuredClone(req.body)`) so downstream handlers still see the
  original, unredacted data.

## 8. Replace `console.*` entirely

Replace every `console.log/error/warn/info` call with the equivalent
`logger` method on a `getLogger`-created logger, so the line is structured,
carries trace correlation and filters by level in the aggregator.

## 9. Time external calls and slow queries

Measure and log duration for any external API call or database query whose
latency could meaningfully vary — a third-party HTTP call, a multi-row
insert/update, a query over an unbounded or large result set.

- Capture the start with `performance.now()`, a monotonic clock that stays
  steady when the system clock is corrected (`Date.now()` reads wall-clock
  time).
- Round the computed duration to a whole millisecond and log it under a
  `durationMs` key — the same key name every time is what makes cross-log
  search work.
- Attach the duration to the same log line as the call's success/failure
  outcome:
  ```typescript
  const start = performance.now();
  try {
    const result = await thirdPartyApi.fetch(params);
    logger.info(
      { durationMs: Math.round(performance.now() - start) },
      'Fetched from provider'
    );
    return result;
  } catch (err) {
    logger.error(
      { err, durationMs: Math.round(performance.now() - start) },
      'Provider fetch failed'
    );
    throw err;
  }
  ```
- For a batch of many individual calls (a loop, a chunked upsert), accumulate
  the per-call durations into one running total and log it once as a summary
  at the end of the batch, per rule 6.

## Reporting results

When reviewing how a service logs, report a table with columns
`File:line | Rule | Finding | Fix`, one row per violation, ordered by rule
number. Lead with a verdict line: the service and the count of violations. When
the service follows every rule, say so in one line. Leave out restated rules,
code samples for obvious fixes, and closing offers.
