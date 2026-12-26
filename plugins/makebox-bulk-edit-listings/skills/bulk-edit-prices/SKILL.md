---
name: bulk-edit-prices
description: Change prices on many Etsy listings at once, by percentage or to one fixed price, with a before and after table and approval. Use when a seller wants to raise, lower or set prices for several listings, a section or the whole shop.
---

# Bulk edit prices

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Choose the listings

Follow [safe bulk edits](../../references/safe-bulk-edit.md) to read them. If the seller named a group such as "mugs", show which listings you matched. Do not widen the group.

## Work out the price

`adjust_price_pct` changes the current price by a percentage: 10 raises, -10 lowers. New price = price × (1 + percent ÷ 100), rounded to cents. `set_price` gives every listing the same price; say so clearly.

A target such as "round to .99" or "+2 dollars" has no single bulk action. Listings that end at the same price can share one `set_price` call. Tell the seller how many calls it takes and keep each undo.

Stop and ask when the change is over 50 percent up or down, when a price would be under 1, or when "10" could mean percent or money.

**Options.** A listing with sizes or other options has a price for each option, and this action does not change those. Leave such listings out and say why; the seller can change them in Etsy.

**Shop not connected, or it cannot be read:** never call the price change pending, blocked or ready to apply. End the answer with this sentence, in the seller's language: "Once your shop is connected, I will first show you every listing with its old and new price, and I will change nothing until you approve that list." Do this also when the seller asked you not to ask.

## Answer

A table: listing, price now, price after, and why a listing is left out. Then how many will change. Then show the result in [the window](../../references/window.md) if this app can.

This is a price change, not an Etsy sale, and it shows no crossed-out price to buyers. Then follow the approval steps in [safe bulk edits](../../references/safe-bulk-edit.md).
