---
name: write-many-pod-listings
description: Write Etsy listing text for a group of print on demand products at once, up to 20 Printify products, each with its own title and tags. Use when a seller has many POD products, a new collection or a bulk upload to describe.
---

# Write many print on demand listings

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and your Printify products are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [print on demand rules](../../references/pod-rules.md) and the [writing rules](../../references/writing-rules.md).

## Choose

Up to 20 products in one group. Show the list from `list_printify_products` and let the seller choose, or take the ones they named. `import_printify_products` once with all IDs, then `get_printify_draft` for each.

Ask once for the whole group: what each design shows if the product does not say it, and who the collection is for.

## Keywords

One `search_keywords` call for each theme, not for each product. Products with the same design on a shirt and a mug share the theme words and differ in the item words.

## Write

First write **one** product and show it. Ask whether the style is right. Then write the others in that style.

Each product gets its own title. Two products must not have the same 13 tags. Check that before you show them.

## Answer

A table: product, new title, number of characters. Then the tags and descriptions, up to five products at a time. Then show the result in [the window](../../references/window.md) if this app can.

## Save

Follow [save to Printify](../../references/save-to-printify.md). The seller may approve the texts of the group with one yes. The preview from step 3 is still shown for each product, and it may be answered with one yes for all previews that were shown.

Stop at the first unclear result, and say which products are done and which are not.
