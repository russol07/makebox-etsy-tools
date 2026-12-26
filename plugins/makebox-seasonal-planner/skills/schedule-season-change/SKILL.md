---
name: schedule-season-change
description: Schedule seasonal tag changes so they go to Etsy listings on a chosen day, or show and cancel what is scheduled. Use when a seller wants holiday tags to go live later, on a date, or asks what is planned.
---

# Schedule a season change

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so finding which of your listings fit and changing tags are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

MakeBox can send the saved copy of a listing to Etsy at a set time, from 2 minutes to 60 days ahead.

## Say this first

- At that time the **whole saved copy** goes to Etsy: title, description, tags, price, category, attributes, materials, parcel size and personalization. Changes made on Etsy in the meantime can be overwritten.
- A listing with sizes or other options is not scheduled here: an old stock number could come back. Change its tags on the day itself.
- A listing holds **one** planned time. You cannot plan "add on Friday and remove in January" together. The clean-up is planned later.

## Prepare

1. Plan the tags as in [season-tag-plan](../season-tag-plan/SKILL.md) and show the full list of tags after the change.
2. Read the chosen listings once live with `etsy_get_listings_by_listing_ids`, then the saved copy of each with `get_listing` and `live: false`. Title, description, tags and price must match, and `has_variations` must be false. A listing that differs or has options stays out; say why.
3. Ask for the day, the hour and the time zone if one is missing. Do not guess the time zone.
4. After a yes to the tags, save them with `edit_listing_tags`. It changes only MakeBox.
5. Call `schedule_push` without `confirm`. It returns a preview. Show the listings and the time with its time zone.
6. After a second clear yes call it again with `confirm: true`. Up to 50 listings.

Tell the seller to edit these listings only through MakeBox until then, or to cancel the plan first.

## See or cancel

`list_scheduled_actions` shows what is planned and, after the time, whether it was sent. `cancel_scheduled_action` cancels one plan with its `action_id`; name the listing and the time before you do it. Cancelling leaves the new tags in the MakeBox copy. Offer to put the old ones back.

## Answer

Listing, new tags, day and time with time zone. Say "scheduled", not "changed". If it cannot be scheduled on this account, repeat the reason and offer the date from the [season dates](../../references/season-dates.md) as a reminder for them to write down.

Not signed in: give the tag plan and the date.
