---
name: follow-competitor-shops
description: Save Etsy shops to follow, show the followed shops with their latest public figures, or stop following one. Use when a seller wants to track, monitor or watch a competitor shop, or asks what changed at the shops they follow.
---

# Follow competitor shops

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so shop figures and your list of followed shops are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Add

Take a shop name, ID or link. Asking to follow a named shop is the yes. Call `monitor_shop` once per shop. A name that finds a shop you are not sure about: show its name and figures and ask if it is the right one. Following saves the shop in MakeBox only, and the other shop is not told.

If the list is full, the tool gives the number. Show the current list and ask which one to remove. Do not remove one by yourself.

## Show

`list_monitored_shops` once. It returns the latest saved figures and the time of the last refresh, `synced_at`, in UTC. It reads MakeBox, not Etsy, and it is the whole answer: do not call `analyze_shop` for shops on this list.

**What changed:** the list holds only the latest figures, not a history. You can state a change only when an earlier figure is in this conversation or the seller pastes one, for example yesterday's table. Then show old, new, difference and the two dates. Otherwise say that this is the starting point, and offer a small table they can keep and paste next time.

Sales is the shop's total since it opened. It is not sales this month and not income. If the seller asks about money, say that Etsy does not publish what a shop earns. A lower total can mean cancelled orders; do not guess the reason.

## Stop

Name the shop, then call `stop_monitoring_shop` with its `shop_id` from the list. Asking to stop a named shop is the yes. For "remove all" ask first.

## Answer

A table: shop, sales, reviews and rating, favourites, listings, refreshed. Then one or two facts worth noticing. Then show the result in [the window](../../references/window.md) if this app can.

You cannot send alerts from here. If the seller wants to be told, say that they can ask again at any time.
