---
name: top-shops-in-category
description: Show the leading Etsy shops of a category by sales, reviews or listings. Use when a seller asks who sells most in a category, wants top Etsy shops or best sellers in a niche, or looks for shops to follow.
---

# Top shops in a category

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so shop figures and your list of followed shops are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [public data rules](../../references/public-data.md).

## Find the category

Call `explore_shop_categories` once and choose the exact name that fits. If two fit, name both and ask. A narrower answer comes from `subcategories`.

## Read

`top_shops_in_category` once with `category`, and `sort`: `sales` by default, or `reviews`, `listings`, `recent`. One page is enough; read another only if the seller asks.

This is the MakeBox shop index, not all of Etsy. Say so, and never call the first shop "the best on Etsy".

Some shops can come with revenue or conversion. These are MakeBox estimates. Leave them out, or mark them "MakeBox estimate" if the seller asks for them.

## Answer

A table with up to ten shops: place, shop, sales since opening, reviews, listings. Then two or three things that the leaders have in common and that you can see in the figures. A big old shop is not a fair measure for a new one: point out one or two smaller shops closer to the seller's size.

Offer one next step: follow two or three of them with [follow-competitor-shops](../follow-competitor-shops/SKILL.md), or compare with [compare-etsy-shops](../compare-etsy-shops/SKILL.md).

Not signed in: this needs the index. Say what it would show and offer to compare shops the seller pastes.
