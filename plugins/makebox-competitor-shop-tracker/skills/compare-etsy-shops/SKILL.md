---
name: compare-etsy-shops
description: Compare an Etsy shop with one or more competitors by public figures, most viewed listings, prices and categories. Use when a seller asks to analyze a shop, compare shops, find competitors in their niche, or see what another shop sells best.
---

# Compare Etsy shops

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so shop figures and your list of followed shops are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [public data rules](../../references/public-data.md).

## Which shops

Use the shops the seller names, up to three in one go. If they do not know any: `find_shops_in_my_niche` with their own `shop_id`, or `competitor_tags` for a phrase. Show up to ten names and ask which to compare. Do not analyze all of them.

## Read

1. `list_monitored_shops` first. A shop that is on the list already has fresh figures.
2. `analyze_shop` once for each other shop. It can count toward a daily number of shop lookups.
3. `list_competitor_listings` only if the seller wants to see listings: `sort: "views"` for the most viewed, `newest` for new ones, `section` for one category.

## Compare

- Put the same figure of each shop side by side. Shops of different age are not equal: total sales of a ten-year-old shop say little about today.
- Prices: compare similar items only, in the same currency. Different currencies stay as they are, marked.
- Most viewed is not best selling. Etsy does not publish sales per listing.
- Look for three things the seller could use: a kind of product, a price range, a way to present the item. Say what each one is based on.

## Answer

One sentence with the main difference. A table with the figures. Then up to three ideas, each with its evidence. Then show the result in [the window](../../references/window.md) if this app can.

Not signed in: compare only what the seller pasted and say what is missing.
