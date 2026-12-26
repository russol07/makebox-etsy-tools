---
name: find-tag-gaps
description: "Find tags that top Etsy listings share and the seller's own listing does not use. Use when a seller asks what tags competitors use, which tags are missing, or wants to compare tags with top listings for a phrase."
---

# Find tag gaps

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so shop figures and your list of followed shops are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

- **The seller has a listing:** `competitor_tags` once with `listing_id`, and `keyword` with the phrase buyers would type. It returns the tags that top listings share, which are missing here, and which only this listing uses.
- **Only a phrase:** `competitor_tags` with `keyword`.
- **Pasted tags:** call it with `keyword` and compare with the pasted tags yourself.

One call is enough. `sample` 20 is the default; raise it only if the seller asks.

## Choose

A tag many listings share is common, not automatically good. Suggest a missing tag only if it is true for this item. Leave out:

- other companies' brands, characters and shop names, and say so once;
- tags for another material, size, style or occasion than the item has;
- tags that repeat one the listing already has.

A tag has up to 20 characters with spaces, and a listing has up to 13. If the listing is full, name the tag that each suggestion would replace, and why. A tag only this listing uses can be its advantage: do not call it wrong.

## Answer

A table: tag, how many of the listings read use it, fits your item, add instead of. Then the full new list of tags on one line. Then show the result in [the window](../../references/window.md) if this app can.

This plugin does not change the listing. The seller can copy the tags, or ask you to update that listing; then show all tags now and after, and wait for a clear yes before `etsy_update_listing` with the Etsy listing ID and the full list. Read it once after that.

No figures about searches come from here. Do not add any.
