# Repo → team → project map

Grows over time as tickets get created or looked up. Check this first when
resolving team/project for a repo — it skips a live `list_teams`/
`list_projects` round-trip for a repo already seen, and skips re-asking the
user something they already answered once.

One row per repo, edited per `${CLAUDE_PLUGIN_ROOT}/references/write-back.md`.
Add a row the first time the user confirms a repo's team/project. When a repo
starts appearing under another active project, add that project to its row.
Keep every project a repo has used, list the current one first, and mark it
`(current)`; when the user confirms a different current project, move the
mark.

To offer a row's projects to the user, follow `resolve-fields.md` → Project:
up to 4 choices with the current one first, and a numbered list in chat when
more than 4 remain.

| Repo | Team | Known project(s) |
|---|---|---|
| wallet-service | Product - Wallet (`WAL`) | Jeeves Embedded Wallet Solution (Privy) |
| sequelize-db-models | Product - Wallet (`WAL`) | _(none confirmed yet)_ |
| jeeves-simulation-server | Product - Wallet (`WAL`) | Jeeves Embedded Wallet Solution (Privy) |
| accounting-service | EPD - Accounting ERP (`ACC`) | Accounting SAP Concur Integration (current), Accounting Backlog, Accounting Usability & Engagement, Accounting Multi-ERP Provider Support, Accounting Tech Debts (bugs and tech debt) |
| jeeves-ai | EPD - Accounting ERP (`ACC`) | Accounting Usability & Engagement |
| jeeves-web | EPD - Accounting ERP (`ACC`) (confirmed for accounting-v2 work; other areas of jeeves-web may map to different teams) | Accounting Usability & Engagement, Accounting SAP Concur Integration |
| billpay-service | EPD - Accounting ERP (`ACC`) (confirmed for Bill Pay inbox / ERP bills work) | Accounting SAP Concur Integration |
| ap-data-source-connector | EPD - Accounting ERP (`ACC`) | Accounting SAP Concur Integration |
| backend | Product - Wallet (`WAL`) | Jeeves Embedded Wallet Solution (Privy) |
| stablecoin-service | Product - Wallet (`WAL`) | Jeeves Embedded Wallet Solution (Privy) |

No row yet for a repo — resolve team/project live per the skill's
"Team, project, estimate, cycle" section, then add a row here from the
confirmed result.
