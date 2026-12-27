---
name: add-tracking
description: Add tracking numbers to Etsy orders or mark them as shipped, after the seller checks each match. Use when a seller pastes tracking numbers, has a carrier export, or asks to complete or close orders.
---

# Add tracking

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading orders and adding tracking are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [order rules](../../references/order-rules.md).

Adding a number makes Etsy email the buyer. It cannot be taken back. So the match comes first.

## Match

1. Get the numbers from what the seller pasted or from their file. Keep every letter and digit.
2. Match by order number. If the file has no order number, match by full name together with postcode or city. Two possible orders: ask, do not choose.
3. Carrier: take it from the file or the seller. Do not guess it from the form of the number. Not known: ask.
4. Read each order with `get_order` right before sending. Take out an order that is cancelled, has only digital items, is already shipped, or already has a tracking number. Name it and say why.

## Ask

Show a table: order number, first name and country, items, carrier, tracking number. Say that Etsy emails each of these buyers now. Ask for a clear yes to this table. A yes to an earlier table does not count for a changed one.

## Send

After the yes call `fulfil_order` once for each order with `receipt_id`, `tracking_code`, `carrier_name` and `confirm: true`. One order for each call.

- To mark an order as shipped without a number: `mark_shipped: true` and no `tracking_code`, only if the seller asks for it. Tell them that the buyer then has no number to follow.
- An error or an answer that does not say it worked: stop. Read that order once with `get_order`. Do not send the same number again before you know, because the buyer could get a second email.
- If the message speaks about a missing permission, the seller connects the shop again in their MakeBox account: https://app.makebox.ai/account#etsy-connect

## Answer

Which orders have the number now, which were left out and why, which are not clear. Say "added" only for orders where the tool confirmed it.

Not signed in: give the checked table so that the seller can add the numbers on Etsy.
