---
name: use-reviews-in-listing
description: "Use what buyers say in Etsy reviews to improve a listing: answer common questions, fix unclear facts and use buyers' own words. Use when a seller wants to turn reviews into better descriptions, FAQs or photos."
---

# Use reviews in a listing

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your reviews from Etsy is paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

One product: `etsy_get_reviews_by_listing` once with `limit: 100`, and the listing once with `etsy_get_listing`. Pasted reviews and text work too.

## Find

1. **Surprises:** "smaller than I thought", "colour is darker". The listing leaves something unclear.
2. **Questions:** things buyers had to ask.
3. **Praise with a fact:** "keeps coffee warm", "fits a 12 oz can". The words show how buyers see the item.

Count how many reviews say each thing. One review is one opinion; say so.

## Turn it into text

- A surprise becomes a clear fact in the description or a photo to add. Take the fact from the seller, not from the review. Ask for the size or colour if it is missing.
- Use a buyer's word for the item if it is true. Do not turn "never tarnishes" from one review into a claim about the product.
- Do not put a review, a quote or a buyer's name in the listing, and do not write a review.
- Keep every fact that is there now.

## Answer

A table: what buyers say, how many, what is in the listing now, new sentence. Then the full new description only if the seller wants it.

## Save

Show the full text now and after. After a clear yes for this listing call `etsy_update_listing` once, with only `description` in the body. Read it back once and say it is saved only when the text matches. Unclear result: read, do not send again.

Do not promise better reviews or more sales.

Not signed in: work from pasted reviews and text, and give the text to copy.
