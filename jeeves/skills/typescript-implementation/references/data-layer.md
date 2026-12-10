# Data layer

Rules for models, repositories, their types, queries and migrations. Read with
`layers.md` (what a repository is responsible for) and the code-style rules
that touch data access: T20 batched reads, T21 parallel reads, T22 the clock
passed in, T28 driver types, T29 one repository per table, T30 ORM methods for
the service's own tables, T36 layers.

## Types

| # | Rule |
|---|---|
| D1 | Written-out interfaces and DTO classes |
| D2 | A join modelled as nested objects, one per table |
| D3 | One type per shape |
| D4 | TypeScript nullability that matches the column |
| D5 | API responses as explicit DTO classes |
| D32 | After a type change, every `uniqBy`, `groupBy` or `Map` key still names the same entity |

## Repositories

| # | Rule |
|---|---|
| D6 | Model instances, or rows mapped through one mapper in the mapper layer |
| D7 | Each repository queries its own table, and joins others only through associations; the repository folder holds repositories only |
| D8 | One method per query |
| D9 | Reads from the column that owns the value |
| D10 | `required` on each `include` chosen for the caller, with skipped rows handled |
| D11 | Method verbs as N17 sets them |
| D12 | Filters passed as arguments |
| D13 | `{ transaction }` as the last argument of every repository method; a service working under a lock passes a positional `transaction` to its own private methods |
| D14 | One meaning per word |
| D15 | Every method that takes an id list returns early for an empty list (MySQL rejects `IN ()`) |
| D16 | Only the columns the caller uses (`attributes`) |
| D17 | A state change is a conditional update on the current state, and the caller checks the affected count |
| D18 | Idempotent inserts on a unique key (`bulkCreate` with `ignoreDuplicates`) |
| D19 | Large tables paged by a key, one page in memory |
| D36 | A bulk state change runs as a conditional update with a `LIMIT`, repeated until it changes 0 rows; the service sums the counts |
| D20 | Named includes in model scopes (`Model.addScope`), next to the associations they use |

## Logic

| # | Rule |
|---|---|
| D21 | One source per rule, with derived values computed in code |
| D22 | Computed values computed where they are read; branches only for reachable states |
| D23 | Each rule in one place |
| D33 | A write copies each value from the table that owns it |

## Errors

| # | Rule |
|---|---|
| D24 | Repositories translate database errors into named domain errors |
| D25 | Constants and error classes in the file of their scope |
| D26 | Named domain errors that carry their HTTP status |
| D34 | A change to an HTTP status or retry behaviour comes with a decision in the design |

## Schema and transactions

| # | Rule |
|---|---|
| D27 | An index for every query the flows run, named in the design's data model |
| D28 | A transaction opened and closed in one service function, short, with network calls before or after it |
| D29 | Row locks for counters and balances; a version column for rows users edit |
| D30 | Migrations that add before they remove: new nullable column or table, back-fill, then constraints and drops in a later release |
| D31 | Migrations in prod run on the support pods only; long table locks are planned for, not assumed safe |
| D35 | On a request path, every query on company data filters by the company id from the caller's auth or the owning row; a job that spans companies filters by the ids it selected |

When reporting a finding, name its rule number (`D17`).
