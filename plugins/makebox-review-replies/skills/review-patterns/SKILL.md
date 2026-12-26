---
name: review-patterns
description: "Summarize Etsy reviews: what buyers praise, what they complain about, and what to fix in the listing or packing. Use when a seller asks what customers say, wants review insights, common complaints, or wording from buyers for a listing."
---

# What buyers say

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your reviews from Etsy is paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

Shop ID from `list_shops`, then `etsy_get_reviews_by_shop` with `limit: 100`, once. For one product `etsy_get_reviews_by_listing`. More than 100: read the next part only if the seller wants a longer period. Pasted reviews or an export work too.

For another shop: public reviews can be read in the same way. Speak about the topics, not about the people.

## Count

- Give the number of reviews, the period, and how many have text.
- Group the topics you really find: quality, size, colour, packing, delivery, message from the seller. One review can count in two groups.
- For each topic: how many reviews, praise or complaint, one short phrase from a buyer without a name.
- Count, do not estimate. Fewer than ten reviews with text: say that this is a few opinions, not a pattern.

## Use

For each complaint that comes up more than once, name one thing the seller can check: a size missing in the description, a photo with other colours, packing. Do not claim the cause; the reviews show what buyers felt.

Praise can show words for a listing. Do not copy a review into a listing or invent one.

## Answer

One sentence with the main finding. A table: topic, praise, complaints, example. Then up to three things to check. For single reviews that need an answer, offer [reply-to-reviews](../reply-to-reviews/SKILL.md) and show them in [the window](../../references/window.md).

Not signed in: ask for pasted reviews.
