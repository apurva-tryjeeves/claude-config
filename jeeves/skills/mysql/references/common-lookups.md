# Common lookups

Requests that go straight to a known table and its ready-made query. Check
this table first for any lookup request; when a request maps to a row, read
the schema note it names and build the query from there.

Read and write this file following `${CLAUDE_PLUGIN_ROOT}/references/write-back.md`.

| Request | Database | Table | Reference |
| --- | --- | --- | --- |
| Login OTP / MFA / verification code for a user (prod rule in the schema note's section) | `develop_<n>` | `multifactor_action_code` | `${CLAUDE_SKILL_DIR}/references/schema/develop.md` → `multifactor_action_code` |
| Company by name | `develop_<n>` | `companies` | `${CLAUDE_SKILL_DIR}/references/schema/develop.md` → `companies` |
| User by email | `develop_<n>` | `users` | `${CLAUDE_SKILL_DIR}/references/schema/develop.md` → `users` |
| Invites to a company — invited users, pending or accepted (sending, cancelling or checking an invite: `jeeves:invite-dev-company-user`) | `develop_<n>` | `invite_users` | `${CLAUDE_SKILL_DIR}/references/schema/develop.md` → `invite_users` |
| Exchange rate | `develop_<n>` | `exchange_rates` | `${CLAUDE_SKILL_DIR}/references/schema/develop.md` → `exchange_rates` |
| Feature flags enabled for a company | `develop_<n>` | `company_settings` | `${CLAUDE_SKILL_DIR}/references/schema/develop.md` → `company_settings` |
| Accounting integrations / connections (QBO, Xero, NetSuite via Codat) — which companies have one, their status | `accounting_<n>` | `integration` | `${CLAUDE_SKILL_DIR}/references/schema/accounting.md` → `integration` |
| Bank-feed (Codat → Xero) status for a company — accounts, latest batches, the Codat error (full flow: `jeeves:prod-debug`, `${CLAUDE_PLUGIN_ROOT}/skills/prod-debug/references/bank-feeds.md`) | `accounting_<n>` | `bank_feeds_account`, `batch` | `${CLAUDE_SKILL_DIR}/references/schema/accounting.md` → `bank_feeds_account`, `batch` |

## Adding a row

Add a row in the same turn, after the user approves it, when a request that
named no table had to be searched for (`${CLAUDE_SKILL_DIR}/SKILL.md`, "Any other table" step 3).
Write it into this file following `${CLAUDE_PLUGIN_ROOT}/references/write-back.md`.
