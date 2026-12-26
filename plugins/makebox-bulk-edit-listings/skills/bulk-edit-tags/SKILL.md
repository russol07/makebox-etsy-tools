---
name: bulk-edit-tags
description: Add tags to many Etsy listings at once, clear all their tags, or set materials, with a preview and approval. Use when a seller wants the same tag or material on several listings, seasonal tags across the shop, or asks to remove tags in bulk.
---

# Bulk edit tags and materials

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Read the listings as in [safe bulk edits](../../references/safe-bulk-edit.md).

**Add tags** (`add_tags`): each tag 20 characters or fewer with spaces. Existing tags stay. A listing with 13 tags is full and nothing is added; a listing with 12 takes only the first new one. Show that for each listing. Skip a listing where the tag is not true for the item, and never add another company's brand.

**Remove tags:** there is no bulk action to remove one chosen tag. `clear_tags` removes all of them. If the seller wants one tag gone, say so and offer to change those listings one at a time: show each full new tag list, and after a yes send it with `etsy_update_listing` using the Etsy listing ID. Use `clear_tags` only when they really want every tag gone; warn that the listings will have no tags until new ones are added.

**Set materials** (`set_materials`): replaces the whole list on every chosen listing, up to 13. Use only materials the seller confirmed for each of them.

## Answer

A table: listing, tags now (count), what is added, count after, or why it is left out. Then show the result in [the window](../../references/window.md) if this app can. Then follow the approval steps in [safe bulk edits](../../references/safe-bulk-edit.md).
