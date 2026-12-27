---
name: check-pod-products
description: Check print on demand products in Printify for standard titles, missing tags, thin descriptions and copied text, and list what to fix first. Use when a seller asks which POD products need better text, or has a shop full of default titles.
---

# Check print on demand products

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and your Printify products are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [print on demand rules](../../references/pod-rules.md). This check changes nothing.

## Read

`get_printify_status`, then `list_printify_products` with `source: "printify"`: one page of 20 products. More pages only if the seller asks. To see the tags and description of a product, it must be imported: `import_printify_products` for up to 20, which only reads Printify, then `get_printify_draft`. Tell the seller before you import.

## Judge

| Gap | How you know |
|---|---|
| Standard title | only the name of the blank, such as "Unisex Heavy Cotton Tee" |
| Fewer than 13 tags, or one-word tags | the tags |
| Standard description | only fabric and sizes, nothing about the design |
| Copied text | the same title or tags on several products |
| Title too long | over 140 characters |
| Possible rights problem | a brand, character, team or song line in the text |

Say what you see. Do not give a score that you made up.

## Answer

One line with the numbers: checked, fine, need text. Then a table with the product, the gap and what to do first. Rights problems go on top.

Ask whether to start with the first ones, and go on with [write-many-pod-listings](../write-many-pod-listings/SKILL.md).

Not signed in: ask for a list of titles and tags, and check that.
