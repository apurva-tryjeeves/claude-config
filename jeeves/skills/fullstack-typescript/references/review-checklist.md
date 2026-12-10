# Review checklist

Read the design for what breaks in production and what it costs to change later. Order findings by severity. Code reviews run `jeeves:typescript-implementation` in review mode.

| Severity | Meaning |
|---|---|
| Blocking | Data loss, security hole, wrong money or state, outage risk |
| Should fix | Incorrect behaviour in a reachable case, missing failure handling, a design that blocks the next change |
| Nit | Readability, naming, structure with low risk |

## Design review

- Requirements carry numbers, and the design meets them.
- Each table has one owner; migrations deploy in reversible steps.
- Every write is safe to retry; every consumer handles a duplicate.
- Each outbound call has a timeout, a retry policy and a degraded behaviour.
- Authorization and tenant isolation are stated per endpoint.
- Rollout and rollback are written down.
- A simpler design that meets the same numbers has been considered and the choice explained.
- A design with flows, a data model or signatures also passes the design checks in `jeeves:typescript-implementation` `references/review.md`.

## Finding format

`<severity> — <file>:<line> — <what fails and when> — <the fix>`

Give the reason with each finding. State what you verified by running it and what you read only.
