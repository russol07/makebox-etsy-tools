---
name: season-tag-plan
description: "Plan and apply seasonal tags for Etsy listings for one holiday, with tags before and after. Use when a seller asks which listings fit Christmas, Valentine's Day, Mother's Day, Father's Day, Easter, graduation, Halloween or Thanksgiving, or wants holiday tags added."
---

# Tags for a season

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so finding which of your listings fit and changing tags are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Find the listings

Signed in: `seasonal_plan` with `season` and `year`, once. The year is the year of the holiday. `fits` holds the listings with the proposed tags, `plan.before` and `plan.after`. In each listing `etsyId` is the Etsy number and `id` the MakeBox number.

One call is enough here; the live tags are checked before a change. The proposal comes from words. Check each one as a person would: is this item really a gift or decoration for that day? Drop the ones that are not and say why. Never call a normal item "Christmas" only to be found.

Not signed in, or the account does not include Seasons: take pasted titles and tags and work out the same table yourself.

Black Friday has no tags. Explain that it is about a sale, which the seller sets up in Etsy Shop Manager.

## Tags

- Up to 13 tags, each up to 20 characters with spaces. Count them.
- Change one to three tags, not all. If the listing has fewer than 13 tags, add without taking any out. If it is full, take out the weakest general tag, not the one that names the product.
- No other company's brand.
- `volume` in the result is the number of searches MakeBox recorded over its whole period, not per month. Use it to compare, do not show it as monthly searches.

## Answer

For each listing: tags that go, tags that come, and the full list after. Up to ten listings at a time. Then show the result in [the window](../../references/window.md) if this app can.

## Apply

Follow [changing tags](../../references/change-tags.md). Tell the seller to keep the list of old tags for the clean-up; it stays in this chat.
