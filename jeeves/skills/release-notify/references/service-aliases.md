# Service aliases

Hand-typed "Changed Repository" values mapped to the canonical repo name the
Slack service list uses. Check this table before guessing a shorthand. Add a
row in the same turn the user confirms a new alias, following
`${CLAUDE_PLUGIN_ROOT}/references/write-back.md`. An alias with no row: guess
from the row's context, confirm it with the user, then add it.

Case, backticks and a missing `-service` suffix already match without a row
(`Wallet` → `wallet-service`); list only aliases that need a lookup.

| Alias | Canonical repo |
|---|---|
| `web` | `jeeves-web` |
| `flows` | `flow (jumanji)` |
