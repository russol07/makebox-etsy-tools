---
name: reply-to-reviews
description: "Draft public replies to Etsy reviews in the seller's voice and the buyer's language. Use when a seller wants to answer, respond to or thank for reviews, or asks for a reply to a pasted review."
---

# Reply to reviews

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your reviews from Etsy is paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [reply rules](../../references/reply-rules.md).

## Get the reviews

- **Pasted:** use the text as it is.
- **From the shop:** you need the shop ID, from `list_shops`. Then `etsy_get_reviews_by_shop` once with `limit: 25`. Reviews of one product: `etsy_get_reviews_by_listing`.

The result does not show whether a review already has a reply. Say so, and ask the seller to skip those. A review without text needs no long answer; suggest leaving it or two or three words of thanks.

Reviews with one to three stars come first, and they follow [handle-bad-review](../handle-bad-review/SKILL.md).

## Voice

If the seller has replies they like, ask for one or two and keep the same length and tone. Otherwise write warm, plain and short: one to three sentences. Mention one real thing from the review. Do not use the same sentence twice in a set.

Reply in the language of the review. If it is not the language the seller writes in, add a translation under it so that they know what they post.

Write the replies yourself. `draft_review_reply` uses the seller's MakeBox AI allowance; call it only if they ask for a draft in the brand voice saved in MakeBox.

## Answer

For each review: stars, a few words of it, and the reply ready to copy. Up to ten at a time. Then show the result in [the window](../../references/window.md) if this app can.

End with where to post: Shop Manager, the shop name, Reviews, Post a public response. Say once that a posted reply cannot be edited.
