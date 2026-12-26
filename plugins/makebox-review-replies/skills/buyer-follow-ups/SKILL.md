---
name: buyer-follow-ups
description: Show which Etsy buyers are due a message, such as a thank-you, shipping note or review request, with the text ready to send. Use when a seller wants to follow up on orders, thank buyers, ask for reviews politely, or mark messages as sent.
---

# Buyer follow-ups

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your reviews from Etsy is paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

`list_followups` once, with the seller's `shop_name`. It returns the messages that are due, with the text from the seller's templates in MakeBox, the order link, and any gap in the text.

- No orders yet: the seller syncs orders in MakeBox first. Say so.
- "Delivered" is an estimate, because Etsy gives no delivery date. Say that before the seller asks a buyer about a parcel.

Not signed in: write one message from what the seller tells you about the order.

## Check each text

- `missing_variables` is not empty: ask for that detail. Never fill it in by a guess and never leave a {placeholder}.
- Keep it short, friendly and about this order. No advertising, no links to other shops.
- A review request asks for an honest review. Never offer a refund, gift or discount for a review, and never ask only happy buyers or for five stars. That can break Etsy's rules.
- If the seller knows of a problem with the order, solve that first and leave out the review request.
- Write in the buyer's language if the seller asks, with a translation for the seller.

## Send

MakeBox and the assistant cannot send a message to a buyer. The seller opens the order link, copies the text and sends it on Etsy.

Call `mark_followup` only after the seller says which ones they sent or skipped. It only updates the list in MakeBox. `undo` puts one back.

## Answer

For each buyer: first name, item, what the message is for, the text to copy, the order link. Up to ten at a time, oldest first. Do not repeat addresses or other order details.
