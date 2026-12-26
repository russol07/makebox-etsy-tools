---
name: schedule-bulk-edit
description: Schedule price, tag or attribute changes for many Etsy listings to go live at a chosen day and time, or show and cancel what is planned. Use when a seller wants a bulk change later, over night, or on a date.
---

# Schedule a bulk edit

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

MakeBox can send the saved copies of up to 50 listings to Etsy at a set time, from 2 minutes to 60 days ahead.

## Say this first

- The **whole saved copy** goes to Etsy at that time, also text, materials, parcel size and personalization. Changes made on Etsy in the meantime can be overwritten.
- Listings with sizes or other options are not scheduled here: an old stock number could come back. Leave them out and say so.
- A listing holds **one** planned time. A change and its way back cannot be planned together. For a price that is only lower for some days, a sale in Etsy Shop Manager is the better tool.

## Steps

1. Prepare the change with [prices](../bulk-edit-prices/SKILL.md), [tags](../bulk-edit-tags/SKILL.md) or [attributes](../bulk-edit-attributes/SKILL.md): read, compare, show the table. Check options as in step 4 of the reading steps, also when the change is not a price.
2. Ask for day, hour and time zone if one is missing. Do not guess the time zone.
3. After a yes to the table call `bulk_edit_listings` with `confirm: true` and **without** `push`. Now the change is only in MakeBox. Keep the `undo` object.
4. `schedule_push` without `confirm` returns a preview. Show the number of listings and the time with its time zone.
5. After a second clear yes call it with `confirm: true`.

More than 50 listings: groups of 50, each with its own preview.

Until then the seller should edit these listings only in MakeBox, or cancel first.

## See or cancel

`list_scheduled_actions` shows what is planned and, after the time, whether it was sent and why not. `cancel_scheduled_action` cancels one listing with its `action_id`; for a group call it for each one after one yes that names them. Cancelling does not take the change out of MakeBox: offer [undo](../undo-bulk-edit/SKILL.md) as well, otherwise the next send carries it to Etsy.

## Answer

Number of listings, the change, day and time with time zone, and how to cancel. Say "scheduled", not "changed on Etsy".

Not signed in: prepare the table and say that scheduling needs the connected shop.
