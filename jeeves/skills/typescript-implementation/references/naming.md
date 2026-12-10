# Naming

Names for every identifier and file, settled in step 6 before any body is
written. The repo's existing names and words win over these rules (N4, N8).

## Casing

| Construct | Case |
|---|---|
| Class | PascalCase noun |
| Interface | PascalCase, starting with the domain word |
| Type alias | PascalCase |
| Enum | PascalCase singular; members in the repo's case |
| Generic parameter | `T`, or `T` + PascalCase |
| Function, method | camelCase verb phrase |
| Variable, parameter, property | camelCase noun |
| Module-level constant | UPPER_SNAKE_CASE with its unit |
| Local `const` | camelCase |
| File | kebab-case after the main export, with the layer suffix |

## Rules

| # | Rule |
|---|---|
| N1 | Name a value after the domain entity it holds, in the method's context, in place of generic words such as row, page or entry |
| N2 | A method name is a verb plus the object it acts on |
| N3 | A method name states the change it makes |
| N4 | Use the words the repo already uses for categories, statuses and times |
| N5 | An enum name states the concept its members share |
| N6 | Provider-agnostic names outside the provider adapter, naming the business concept in place of `sync`, `item` or `tool` |
| N7 | One term per entity, defined in the design's Terms or Names table and kept in code, logs and docs; a provider's own word for it is mapped once there |
| N8 | Keep names that already exist in code; a name whose meaning changed is renamed and listed as old → new (N25 for public contracts) |
| N9 | One plain verb per action, the same in every file |
| N10 | `to…` converts a value into another shape; `build…` or `create…` makes a new value; `find…` returns a value or `undefined` |
| N11 | An external system's outcome word names that outcome only; build and validation outcomes take their own words |
| N12 | An injected instance is named after its class, in camelCase |
| N13 | Names use standard English words and read positively; a negative check is written `!isX(…)` |
| N14 | A class is named for its one role, with the repo's layer suffix: `Service`, `Repository`, `Controller`, `Adapter`, `Client`, `Mapper`, `Producer`, `Handler`, `Error`, `Dto` |
| N15 | An interface is named for the contract; each implementation for how it fulfils it |
| N16 | A function starts with a verb that says its intent and cost: `get` cheap and local; `fetch` or `load` I/O; `find` may return `undefined` or `null`; `create`, `build` new value; `to`, `from`, `parse`, `format` conversion; `validate` returns a result; `assert`, `ensure` throw; `handle`, `on` events; `is`, `has`, `can` booleans |
| N17 | Repository methods: `find…` returns `null` or `[]`; `get…` throws when missing; writes are `create…`, `update…`, `delete…`, or an intent verb that names the state change |
| N18 | Booleans start with `is`, `has`, `can` or `should` and read positively |
| N19 | Collections are plural; a map is `valueByKey`; a list of ids ends in `Ids` |
| N20 | A bare number carries its unit |
| N21 | Words are spelled out; acronyms are written as words; `id`, `url`, `api`, `db` are the only abbreviations |
| N22 | A shape for a row to insert is `…InsertInput`; an id generator keeps `new…` |
| N23 | Infrastructure that several features share takes a feature-neutral name and keys by subject |
| N24 | An ERP or expense-management tool is the "external system"; a provider's own words stay inside its adapter, and its raw values go in generic columns |
| N25 | Public contracts keep their names: exported package APIs, HTTP routes and payload fields, database columns, event names, env vars, queue names. A rename there is a recommendation for the user to decide |
| N26 | A test name states the behaviour |
