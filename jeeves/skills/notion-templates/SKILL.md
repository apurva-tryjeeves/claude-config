---
name: notion-templates
description: Create Jeeves Notion pages from the template library: the weekly or hotfix release page under Engineering > Releases, and design docs. Trigger when asked to create or scaffold a release page, a design doc or another catalogued Notion page, and load before writing any Notion page from markdown for its default formatting.
---

# Jeeves Notion Templates

A catalogue of Jeeves Notion page templates plus the steps to stamp out a new
page from one. More templates land here over time — see
[Add a new template](#add-a-new-template).

## Template catalogue

| Template | Reference file | Creates |
|---|---|---|
| Release page | `references/release-page.md` | A weekly or hotfix release page under Engineering > Releases |
| Design doc | `references/design-doc.md` | A design doc under the owning team's technical-docs page |

## Pick the template

When the request names a template outright ("create next week's release
page"), use it. When several could fit, narrow by the words in the request; ask
with `AskUserQuestion` while four or fewer remain, and print the catalogue as a
numbered list in chat for the user to pick by name or number once it grows past
that.

Read the chosen template's reference file before creating anything — it holds
the page naming convention, the parent location, the section-by-section fill
guide, the fallback body, and the steps to create the page.

## Create the page

Follow the chosen reference file's "Create the page" section: show the user
the values it lists, wait for the user's yes, then create and fill the page as
it describes. Each reference file's lookup tables grow with use; record a
newly confirmed value in it the same turn, following
`${CLAUDE_PLUGIN_ROOT}/references/write-back.md`.

## Format pages built from markdown

Every page body written as Notion-flavored markdown — the fallback body, a new
template's body, a write-up page — gets heading icons, a purpose callout, a
table of contents and toggles for long code, and follows the Notion MCP's
escaping and size limits. Read `references/page-formatting.md` before writing
or restyling any such body.

## Add a new template

To add the next template to this skill:

1. Fetch the page that is to become the template with `notion-fetch`.
2. Write `references/<template-name>.md` following the shape of
   `references/release-page.md`: canonical source page, parent location, page
   naming, a section-by-section fill guide, the defaults worth carrying over,
   a "Create the page" section, and a fallback markdown body.
3. Add a row to the catalogue table above.
4. Extend this skill's `description` frontmatter so the new template's
   trigger words reach the matcher.

## Reporting results

Report the created page's title, any field left for the user to fill in by
hand, and anything that needs their attention — a duplicate page already
existing for that date, or fixtures lost on the markdown fallback path. Leave
out a recap of the template's sections, usage examples, and closing offers.

End every run with the new page's Notion URL alone on the final line, after
any caveats, as a bare URL the terminal makes clickable:

```text
https://app.notion.com/p/<page-id>
```
