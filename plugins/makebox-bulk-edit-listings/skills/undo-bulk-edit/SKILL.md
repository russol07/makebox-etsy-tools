---
name: undo-bulk-edit
description: Undo a bulk edit of Etsy listings and put back the old prices, tags or materials. Use when a seller says undo, revert, go back, or that a bulk change was a mistake.
---

# Undo a bulk edit

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

1. Find the `undo` object that `bulk_edit_listings` returned in this conversation. Several edits: show them newest first and ask which one.
2. Say what comes back: how many listings, which values, and whether the edit was already sent to Etsy. If the seller changed one of those listings after the edit, that newer value would be lost too; say so.
3. After a yes call `undo_bulk_edit` once with that exact object.
4. This restores MakeBox only. If the edit had been sent to Etsy, buyers still see the changed value. Ask to send the old values back, then use `push_listing_to_etsy` for each listing and read them back once with `etsy_get_listings_by_listing_ids`.

Say "undone" only for what you confirmed: in MakeBox, or on Etsy.

**Materials:** if a listing had no materials before, undo cannot empty the field on Etsy. Tell the seller to clear it there.

**No undo object here,** for example from an earlier chat: MakeBox has no other record of a bulk edit, so do not search for one. Use the table from the earlier chat if the seller can paste it, their own file, or the percentage. Working back from a percentage can be a cent off because of rounding; say that. Then make it a new bulk edit with the same preview and yes.

Not signed in: work out the old values from the pasted list and say that nothing in the shop was changed.
