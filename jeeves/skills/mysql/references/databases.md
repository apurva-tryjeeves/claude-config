# Selecting the service database

Read when the target database is not named: the per-service default per env, how to infer the active repo in a multi-root workspace, and the question to ask when it stays unclear.

Each env hosts one MySQL database **per service**, named `<service>_<envNum>`.
On dev envs, name the service and the wrapper adds the number:

```bash
jsql dev-20/stablecoin 'SELECT ...'
jsql dev-20/wallet 'SELECT ...'
```

**Default:** connect to the database matching the **active service repo**, per
this table (dev and preprod confirmed with `SHOW DATABASES`; prod from the
production DMS config; substitute the env number for `<n>`):

| Service repo | dev-NN | preprod | prod |
| --- | --- | --- | --- |
| wallet-service | `wallet_<n>` | `preprod_wallet` | `wallet` |
| stablecoin-service | `stablecoin_<n>` | `preprod_stablecoin` | confirm with `SHOW DATABASES` |
| accounting-service | `accounting_<n>` | `preprod_accounting` | `accounting` |
| backend / monolith ("jeeves") | `develop_<n>` | `preprod` | `jeeves` |
| billpay-service | `billpay_<n>` | `preprod_billpay` | `billpay` |
| cards-service | `cards_<n>` | `preprod_cards` | `cards` |
| cashback-service | `cashback_<n>` | `preprod_cashback` | `cashback` |
| lumen-engine | `lumen_<n>` | `preprod_lumen` | `lumen` |
| ocr-service | `ocr_<n>` | `preprod_ocr` | `ocr` |
| pricing-engine | `pricing_<n>` | `preprod_pricing` | `pricing` |
| product-account-service | `product_account_<n>` | `preprod_product_account` | `product_account` |
| public-api-service | `publicapi_<n>` | `preprod_publicapi` | confirm with `SHOW DATABASES` |
| risk-service | `risk_<n>` | `preprod_risk` | confirm with `SHOW DATABASES` |
| transactions-service | `transactions_<n>` | `preprod_transactions` | `transactions` |
| underwriting-service | `underwriting_<n>` | `preprod_underwriting` | `underwriting` |
| jeeves-ai | `aiservice_<n>` | `preprod_aiservice` | `aiservice` |
| jumanji | `flows_<n>` | `preprod_flows` | `flows` |
| rfi-agent-service | `rfi_agent_<n>` | `preprod_rfi_agent` | `rfi_agent` |

**Determining the active repo in multi-root workspaces:**

- The session often runs in a workspace with several repos mounted as working
  directories (e.g. `wallet-service` + `public-api-service` + `stablecoin-service`).
- Infer the active service from the files and task currently in play — which
  repo the recent edits and discussion target.
- Prefer that signal over the primary cwd, which is a weaker indicator in a
  multi-root workspace.
- Auto-default only when a single repo is unambiguously in play.

**When ambiguous** (several repos in play and the target unclear, the repo name
maps to no DB, or the user asks generically), ask via `AskUserQuestion`:

1. **Workspace databases first** — one option per repo mounted as a working
   directory, `<service>_<n>`. Put the active repo at the top, marked
   Recommended.
2. **Fill the remaining slots** — the dropdown holds 4 options, so use the
   first 3 for workspace repos and reserve the 4th as an "Other DB" catch-all.
3. **On "Other DB", switch to plain text** — print the remaining service
   databases as a numbered list in a normal chat message and ask for a name or
   number. A text turn has no option limit; a second dropdown would hit the
   same 4-option cap.

Example workspace (`wallet-service` + `public-api-service` + `stablecoin-service`),
active = stablecoin: options → `stablecoin_<n>` (Recommended), `wallet_<n>`,
`publicapi_<n>`, "Other DB".

Discover databases on any env with:

```bash
jsql <env> 'SHOW DATABASES'
```

On preprod this lists every env's databases on the shared host; pick the
`preprod`-prefixed one from the "Default" table.
