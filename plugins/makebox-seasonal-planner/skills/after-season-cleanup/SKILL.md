---
name: after-season-cleanup
description: Find Etsy listings that still have holiday tags after the holiday and swap the tags back. Use when a holiday is over and a seller asks to remove Christmas, Valentine or other seasonal tags, or wants to clean up after a season.
---

# Clean up after a season

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so finding which of your listings fit and changing tags are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Is it time

Check that the holiday has passed. If not, say how many days are left and ask whether to wait. An item made only for that holiday, such as an advent calendar, may keep its tags; ask.

## Find

Signed in: `seasonal_plan` with `season` and `year`, once. `cleanup` holds the listings with `plan.before` and `plan.after`. `restore: true` means MakeBox remembers the tags from before the season; `false` means it only takes out the holiday tags.

If the result has nothing, or the season is no longer in the plan, read the saved listings with `list_listings` and `live: false`, look for the holiday words in the tags, and say that this is the saved copy.

Not signed in: work from pasted tags.

## Fill the free places

A tag that goes leaves a free place. Use the old tag from this chat or from the seller first. Otherwise suggest one that is true for the item all year. Do not leave places empty without saying so.

## Answer

For each listing: tags that go, tags that come, the full list after. Then show the result in [the window](../../references/window.md) if this app can.

Then follow [changing tags](../../references/change-tags.md). Titles and descriptions can hold holiday words too: name them, and leave them as they are unless the seller asks.
