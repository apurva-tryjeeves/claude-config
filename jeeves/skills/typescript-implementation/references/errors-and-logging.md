# Errors and logging

How code fails and how it reports. Load `jeeves:structured-logging` for the
logger setup, field conventions and timing of external calls; this file holds
the rules every change applies. Related rules elsewhere: T50 named errors with
`cause`, D24–D26 database errors, F21 outcome unknown.

## Errors

| # | Rule |
|---|---|
| E1 | An expected outcome the caller acts on (not found, not linked, lock busy) is returned as a typed result or an enum; a broken invariant or programmer error is thrown |
| E2 | One named error class per failure the caller tells apart, carrying its HTTP status or retry meaning |
| E3 | The adapter wraps an external system's errors into named errors, with the original as `cause` |
| E4 | Each layer maps errors once: adapter and repository translate, the service decides, the entry point turns the decision into a status or a queue retry |
| E5 | Each error mapped to a decision in the design: retry, give up, final state, HTTP status |
| E6 | A 4xx from an external system that will never succeed ends the attempt; a 5xx, timeout or rate limit is retried with backoff (F20) |
| E7 | A queue handler lets a retryable error reach the consumer so the message is redelivered, and records a final failure without rethrowing |
| E8 | `catch` with `unknown`, narrowed with `instanceof` before use |
| E9 | Every `catch` logs, rethrows or handles (T50) |
| E10 | One top-level handler per entry point logs an unexpected error once and responds |

## Logging

| # | Rule |
|---|---|
| L1 | Levels `info`, `warn` and `error` only. An expected, handled answer gets no log line, or the caller logs the outcome at `info` |
| L2 | `info` for one business action per line; `warn` for a recoverable unexpected state; `error` for a failure, with the error object as a field |
| L3 | Fields object first, message last; the message is an enum value or the repo's message constant (`…_LOG`) |
| L4 | Every line carries the ids someone will search by: `appFlow`, the entity id, the external reference, the batch or submission id, and `companyId` when the line is about one company; a summary that spans companies carries the run id |
| L5 | One field name per concept across the service |
| L6 | One summary line per run or batch, with counts, in place of a line per record; a record that needs someone to act gets its own `warn` or `error` line |
| L7 | Each log event listed in the design with its level, message (as L3 says) and fields |
| L8 | Ids and counts only; secrets, tokens, card numbers, emails and payloads stay out of every line |
| L9 | External calls and slow queries timed, with the duration as a field (`durationMs`) |
| L10 | A background promise's failure logged at `warn` with the ids of the work it was doing (T48) |

When reporting a finding, name its rule number (`E5`, `L8`).
