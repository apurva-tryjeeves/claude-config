# Layers

Each function and class belongs to one layer. This file gives what each layer
is responsible for; the target repo's existing code gives each layer's folder
and file suffix, read in step 1.

## Responsibilities

| Layer | Responsible for | Calls |
|---|---|---|
| **Controller** | One user-facing HTTP route: auth role, request DTO validation, one service call, response shape and status code | One service method |
| **Scheduled job** | One recurring run (a cron route or a scheduler entry): the rollout mode check and one service call | One service method |
| **Listener** | Subscribes to one in-process event and calls one service method | One service method |
| **Consumer** | Queue wiring: queue URL from config, the queue client, the handler and the dead-letter consumer | The handler |
| **Handler** | One queue message: parses it, a `switch` on its `type`, one service call per branch, consumer error mapping | One service method per branch |
| **Producer** | Builds one queue message (body, group id, deduplication id) and sends it | The queue client |
| **Service** | The business flow: decisions, loops, grouping, the clock, database transactions and locks, logging, and the `switch` that picks a repository when a value picks the table | Repositories, ports, producers, mappers, helpers, utils |
| **Port** | An interface for one external system, in the service's own terms | — |
| **Adapter** | Implements a port for one provider: each call to the external service, mapping its request, response and errors. An adapter may use a client class that holds the raw HTTP or SDK calls. | The provider's client |
| **Repository** | Database calls on one table: query, `where`, `include`, `order`, `limit`, the database transaction passed through. Takes ids and ready-made columns, returns rows. Returns early for an empty id list, because MySQL rejects `IN ()`. | The ORM or the database driver |
| **Mapper** | Pure shape conversion: query results to domain values, domain values to table columns or new rows, values to DTOs | Helpers, utils |
| **Helper** | Pure functions that know a domain type: keys, predicates, decisions, small calculations | Helpers, utils |
| **Util** | Pure, domain-free building blocks for any feature: currency, dates, async, errors, rate limiting | Utils |
| **Types** | Interfaces and enums only | — |
| **Constants** | Data only: sizes, patterns, fixed strings and plain `Record<Enum, Value>` maps | — |

## Rules

- **Call direction:** controller, handler or listener → service → repository,
  port or producer. Repositories, mappers, helpers and utils call only layers
  below them.
- **Thin entry points:** a controller, handler or listener makes one service
  call; that service holds the business logic and emits the events.
- **Helper or util:** a function that imports a feature's type is a helper;
  one that fits any feature is a util.
- **Mapper or helper:** a function that changes an object's shape is a mapper;
  one that answers a question (a key, a yes or no, a decision, a number) is a
  helper.
- **Pure:** mappers, helpers and utils take `now`, `dueBy` and ids as
  arguments and return values only. The service reads the clock and creates
  ids (`randomUUID()`), then passes them in.
- **State:** a stateful building block (a rate limiter, a cache) is a util
  class; the service that uses it holds the instance.
- **Transactions and locks:** the service opens and closes each one in a
  single function and passes the transaction down.
- **Errors:** the adapter maps the external system's errors and the repository
  maps database errors to named errors; the service decides what each means.
- **Files:** one main export per file, named after it. Dependencies stay
  acyclic; shared code moves down a layer. A shared util is created on its
  third use. Another feature is imported through its public entry file. A
  test sits beside the unit it covers; cross-module tests sit in the repo's
  e2e folder.
- **Service to service:** a service calls another service's public method to
  reuse a whole flow; a step two services share moves down into a helper or
  repository.
- **Configuration:** read once at startup, validated, and passed inward as
  typed values.

## File types

Step 7 builds each file to its section below. Read the folder and file suffix
from the repo in step 1; the names here are the common Jeeves ones.

Every file, whatever its type, passes this checklist too: T18 line length,
T31 named call results, T34 destructuring, T35 braces, T46 nesting, T53 named
exports, T54 comments, N1–N3 and N13–N21 names.

### Types

- **Holds:** interfaces and enums for one feature or one record type.
- **File:** `<feature>.types.ts` in the repo's types folder.
- **Layout:** enums first, then interfaces from the smallest to the ones that
  nest them.
- **Signatures:** every field typed; an optional field carries a comment
  naming the enum value it belongs to.
- **Test:** the type-check.
- **Checklist:** T1–T4, T8–T10, T27, N5, N22; D1–D5 for row shapes.

### Constants

- **Holds:** data only: sizes, limits, durations, patterns, fixed strings and
  plain `Record<Enum, Value>` maps.
- **File:** `<feature>.constants.ts` in the repo's constants folder.
- **Layout:** one `UPPER_SNAKE` export per value, grouped by the flow that
  reads it.
- **Signatures:** a duration or size carries its unit in the name
  (`…_MS`, `…_MINUTES`, `…_LIMIT`).
- **Test:** the type-check.
- **Checklist:** T3, T5, T6, T16, T45, T52, N20.

### Model and migration

- **Holds:** a model: one table's columns, indexes, associations and named
  scopes. A migration: one schema change.
- **File:** the repo's model and migration folders, named as the existing ones
  are.
- **Layout:** model columns in table order, then associations, then scopes. A
  migration has `up` and `down`.
- **Signatures:** nullability matching the column; enum columns typed with the
  enum.
- **Test:** the migration runs up and down on the e2e database.
- **Checklist:** D4, D20, D27, D29–D31, T12, N25 for column names.

### Repository

- **Holds:** database calls on one table: `where`, `include`, `attributes`,
  `order`, `limit`, with the transaction passed through.
- **File:** `<entity>.repository.ts`; class `<Entity>Repository` with the
  repo's dependency-injection decorator.
- **Layout:** `find…` methods, then writes (`create…`, `update…`, intent
  verbs), then private query builders.
- **Signatures:** ids and ready-made column objects in; model instances or
  affected counts out; `{ transaction }` last.
- **Test:** e2e against the database: an empty id list, a unique-key conflict,
  a conditional update and its affected count.
- **Checklist:** D6–D20, D24, T20, T28–T30, N17, N19.

### Mapper

- **Holds:** pure shape changes: query results to domain values, domain values
  to columns or new rows, values to DTOs.
- **File:** `<feature>.mapper.ts` in the repo's mappers folder; exported
  functions named `to…`.
- **Layout:** one exported function per target shape, in the order the flow
  uses them.
- **Signatures:** the source value and the decided values (status, reason,
  `now`, ids) in; one typed object out, every column written out.
- **Test:** tables of input and expected output.
- **Checklist:** T15, T22, T33, T34, T39, T47, T51, N10, N22.

### Helper

- **Holds:** pure functions that know a feature's types: keys, predicates,
  decisions, small calculations.
- **File:** `<feature>.helpers.ts` in the repo's helpers folder; builders and
  state transitions in `<feature>-build.helpers.ts` and
  `<feature>-transition.helpers.ts`.
- **Layout:** exported functions first, private ones after.
- **Signatures:** the values the decision needs, `now` included; a boolean, a
  key, an enum or an outcome literal out.
- **Test:** tables of input and expected output, one row per branch.
- **Checklist:** T7, T13, T14, T22, T32, T40, T47, N10, N16, N18.

### Util

- **Holds:** pure, domain-free building blocks: currency, dates, email, async,
  errors, rate limiting.
- **File:** `<topic>.utils.ts` in the repo's utils folder.
- **Layout:** one topic per file.
- **Signatures:** plain types only; a stateful util is a class the service
  holds as a field.
- **Test:** tables of input and expected output; a stateful util with time
  passed in.
- **Checklist:** T10, T41, T42, T51, T52; it imports plain and shared types only.

### Port

- **Holds:** an interface for one external system, in the service's own terms.
- **File:** `<system>.port.ts` in the repo's ports folder.
- **Layout:** one interface, its request and result types beside it.
- **Signatures:** domain types in and out; result types that name each outcome
  the service acts on.
- **Test:** the type-check; each adapter is tested against it.
- **Checklist:** E1, T27, N6, N15, N24.

### Adapter and client

- **Holds:** an adapter implements a port for one provider: each call's
  request, response and error mapping. A client holds the raw HTTP or SDK
  calls the adapter uses.
- **File:** `<provider>-<topic>.adapter.ts` and `<provider>-<topic>.client.ts`
  in the provider's folder.
- **Layout:** public port methods, then private request builders and response
  mappers.
- **Signatures:** the port's types out; the provider's raw types stay inside
  the file.
- **Test:** HTTP stubbed: each status code, a timeout, a malformed body.
- **Checklist:** E3, E6, F14, T17, T37, T38, L9, N24.

### Service

- **Holds:** one business flow: decisions, loops, grouping, the clock, ids,
  transactions and locks, logging, and the `switch` that picks a repository.
- **File:** `<feature>.service.ts`; class `<Feature>Service`, or a role name
  such as `<Feature>Dispatcher` when the repo uses one.
- **Layout:** public methods in flow order, each reading as its flow from step
  3 through named private steps; private steps follow in the order called.
- **Signatures:** one public method per entry point; at most three parameters
  or one named interface.
- **Test:** fakes for repositories, ports and producers; real mappers and
  helpers; every failure path in the flow.
- **Checklist:** F1–F32, E4, E5, E7, L1–L10, T7, T11, T20–T22, T25, T26,
  T29, T43, T44, T48, T49, D28.

### Producer

- **Holds:** building one queue message (body, group id, deduplication id)
  and sending it.
- **File:** `<queue>.producer.ts` in the repo's producers folder.
- **Layout:** one public method per message type.
- **Signatures:** domain values in; the message is built inside.
- **Test:** the sent body, group id and deduplication id.
- **Checklist:** F18, F23, N25 for message fields.

### Consumer and handler

- **Holds:** a consumer wires one queue: its URL from config, the queue
  client, the handler and the dead-letter consumer. A handler takes one
  message: it parses it, switches on its `type` and makes one service call
  per branch.
- **File:** `<queue>.consumer.ts` and `<queue>.handler.ts`.
- **Layout:** the handler's `switch` with one `case` per message type.
- **Signatures:** the raw message in; the parsed message validated before the
  `switch`.
- **Test:** one test per message type, asserting its single service call; one
  for a retryable error and one for a final failure.
- **Checklist:** E7, E10, F22, T7, T37, T40.

### Listener

- **Holds:** a subscription to one in-process event and one service call.
- **File:** `<feature>.listener.ts`.
- **Layout:** the subscription, then the call.
- **Signatures:** the event payload in; nothing out.
- **Test:** emitting the event makes the service call.
- **Checklist:** F25, T48.

### Controller

- **Holds:** one user-facing HTTP route per method: auth role, request DTO
  validation, one service call, response DTO and status code.
- **File:** `<feature>.controller.ts`.
- **Layout:** one method per route, in route order.
- **Signatures:** a request DTO class in; a response DTO class out.
- **Test:** e2e per route: success, validation failure, auth failure, each
  domain error's status code.
- **Checklist:** D5, D26, E10, T37, N25.

### Scheduled job

- **Holds:** the trigger for one recurring run: a cron route or a scheduler
  entry, the rollout mode check (F28) and one service call.
- **File:** the repo's cron route or job file, named for the run.
- **Layout:** the mode check, then the call.
- **Signatures:** no request body; the run's summary out.
- **Test:** the service call in each rollout mode; two overlapping runs leave
  the same end state (F26).
- **Checklist:** F12, F25–F28, L6, T48.

### Metrics module

- **Holds:** the counters and gauges of one feature, registered once at
  startup, and record functions that take the values to record.
- **File:** `<feature>.metrics.ts` in the repo's metrics folder.
- **Layout:** registrations, then one record function per metric.
- **Signatures:** values in; nothing out. Each metric registers on its own, so
  one failed registration leaves the others working.
- **Test:** each record function with the registry stubbed, including a
  failed registration.
- **Checklist:** E9, N20, T45.

### Test fixtures

- **Holds:** factory functions that return a valid default object of one type,
  with overrides for the fields a test cares about (V11).
- **File:** the repo's test-utils folder, `<entity>.fixtures.ts`.
- **Layout:** one factory per type.
- **Signatures:** a partial override in; a full typed object out.
- **Test:** used by the tests; the type-check covers it.
- **Checklist:** T8, N16, V11.
