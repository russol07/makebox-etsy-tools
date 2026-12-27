---
name: month-summary
description: "Sum up Etsy orders for a month: number of orders, items, order value, top products, options and countries. Use when a seller wants an order report, asks what sold best, or compares two months."
---

# Month summary

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading orders and adding tracking are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [order rules](../../references/order-rules.md).

## Read

`list_orders` with `month` and `limit: 100`. For a comparison read both months.

Exactly 100 orders in the answer means that the month can have more. Then the sum covers only the newest 100. Say so, and offer to read the rest in pages of 25 with `etsy_get_shop_receipts`, `min_created`, `max_created` and `offset`.

## Count

- Leave out cancelled orders and name their number.
- Order value is `grandtotal`, what buyers paid with shipping and tax. Items are `subtotal`. Say which one you show. Two currencies stay separate.
- Neither figure is profit. Etsy fees, shipping labels and costs are not taken off.
- Top products by pieces sold. Options such as size and colour only when they are there.
- Countries come from the address. Give only the number for each country.

Calculate from the data, then check that the parts add up to the total.

## Answer

The main figures first, then the top products, options and countries in short tables. For two months show both figures and the difference.

A running month: say up to which day. Do not explain why sales went up or down without data that shows it. Do not promise what will come next.
