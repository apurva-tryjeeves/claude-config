# Code style

Rules T1–T54 for every line of TypeScript, including design-doc pseudocode;
T19 is retired (see T36).

## Types and enums

| # | Rule |
|---|---|
| T1 | Enums over string literals: string enums, members in the repo's case |
| T2 | Reuse existing enums before adding one |
| T3 | A map keyed by an enum is typed `Record<Enum, Value>`, with no `Readonly<>` wrapper |
| T4 | Arrays are typed `T[]` and sets `Set<T>`; `readonly` appears only on a class field set in the constructor |
| T8 | Every type is a named interface; nested objects get their own interface |
| T9 | Optional fields carry a comment naming the enum value they belong to |
| T10 | Signatures name interfaces and enums directly; utility types such as `Extract` and `Omit` stay in shared library modules |
| T27 | An outcome type holds one state, so its fields are required; a nullable value is narrowed (`?? null`) before it is passed on |
| T37 | Data from outside (HTTP body, queue message, external system response) is `unknown` until it is validated against a DTO or schema |
| T38 | Narrow with a type guard (`x is T`); an `as` cast appears only on a driver result, with a comment saying why it is safe |
| T39 | Exported functions and public methods declare their return type |

## Constants

| # | Rule |
|---|---|
| T5 | Constant files hold literal values, plain maps and `new Set([…])` of literals; functions and computed values live in helpers and utils |
| T6 | One `UPPER_SNAKE` constant per value |

## Branching and control flow

| # | Rule |
|---|---|
| T7 | Branch with a `switch` on the enum inside a method |
| T13 | A nested ternary, or a lookup with fallbacks, becomes a small named method with early returns |
| T14 | Read the last element as `list[list.length - 1]`, after checking `list.length` |
| T16 | A fixed processing order is written as consecutive calls under a comment that names the order |
| T32 | A ternary stands alone as `const x = cond ? a : b`; inside an object, argument or return, use the named `const` or an early return |
| T35 | Every `if` body sits in braces, early returns included |
| T40 | A `switch` on an enum sits in a function with a declared return type, with a `case` for every member and no `default`, so a missing member fails to compile |
| T46 | Guard clauses at the top; at most two levels of nesting; cognitive complexity of 15 or less per function (Sonar S3776) |

## Values and records

| # | Rule |
|---|---|
| T11 | When a value picks the record type, each record type gets its own method, and the methods share one generic request type |
| T12 | Derive a value from another field instead of storing both |
| T15 | Build a new row in a mapper, with every column written out; the service decides status and reasons and passes them in |
| T17 | A field whose value is fixed is set by the provider adapter; the service sends only values that vary |
| T23 | Each record type has its own typed build or read function |
| T24 | A summary is a named interface, built as one object literal when the counts are known |
| T47 | `const` by default; a function doesn't change its inputs and returns a new value instead |
| T51 | Money is a decimal string or an integer in minor units |
| T52 | Date arithmetic with date-fns, in UTC; durations as constants with a unit suffix |

## Calls and expressions

| # | Rule |
|---|---|
| T25 | Count with lodash `countBy`; sum affected counts across batches with lodash `sum` |
| T26 | Await each call into its own `const`, in order, then return an object built from those names |
| T31 | Name each call's result in its own `const`, then use the name in objects, arguments, conditions and returns; for `Promise.all`, name each promise, then pass the names (nothing awaited in between) |
| T33 | Callbacks that read fields destructure their parameter |
| T34 | A function that reads two or more fields of an object destructures them once: in the parameter when the whole object is unused, else on the first line of the body; rename a field when a derived value would clash |
| T18 | Code lines within the repo's prettier `printWidth` |
| T41 | `??` for defaults, not `\|\|`, because `\|\|` treats `0` and `''` as missing |
| T42 | The array method that says the intent: `.some()` for existence, `.find()` for the first match, `.flatMap()` instead of `.map().flat()` |
| T43 | More than 3 parameters → one named interface parameter, destructured |
| T44 | A choice between behaviours is two methods, or an enum parameter |
| T45 | Each number or string in logic is a named constant with its unit |

## Data access and layers

| # | Rule |
|---|---|
| T20 | Read in batches before a loop: one database call per batch |
| T21 | Run independent reads together |
| T22 | Decisions live in pure functions; pass `now` in |
| T28 | Guard raw SQL: return `[]` for an empty id list; type driver values as returned and convert in the mapper |
| T29 | One repository per table, each with its own methods; the caller picks the repository with a `switch` on the record type |
| T30 | The service's own tables use ORM methods only (Sequelize `findAll`, `update`, `increment`, `bulkCreate`, associations with `include`); raw SQL stays in read-replica `.sql` files |
| T36 | Each function sits in its layer as `layers.md` describes: a repository runs database calls only; mappers convert shapes (query results to domain values, values to columns); grouping, loops, decisions and the clock stay in the service |

## Async and errors

| # | Rule |
|---|---|
| T48 | Every promise is awaited or returned. A promise run in the background gets `.catch` with a log line. `async` only where there is an `await` |
| T49 | Fan-out to an external system has bounded concurrency |
| T50 | Throw named `Error` subclasses and pass the original error as `cause`; every `catch` logs, rethrows or handles (Sonar S2486, S3696) |

## Files and comments

| # | Rule |
|---|---|
| T53 | Named exports only, and builtins imported with the `node:` prefix |
| T54 | A comment says why, not what; each exported function gets one line of JSDoc |
