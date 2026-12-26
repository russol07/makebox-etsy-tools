---
name: find-photo-gaps
description: Find Etsy listings with few photos, no video, no alt text or a weak main photo, and list what to add first. Use when a seller asks which listings need better photos, wants a photo audit, or has new photos and does not know where to start.
---

# Find photo gaps

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so uploading files and reading your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read little

1. `list_listings` with `live: false`, `sort: "weakest_photo"` and `limit: 20`. It is the copy saved in MakeBox. Listings whose main photo was never scored are left out, so say that this is not the whole shop. The score is MakeBox's own check, not an Etsy figure.
2. No scores there: ask which section or product to look at, or take the listings with the most views if the seller names them.
3. Read `list_photos` for up to ten listings, one call each. More only if the seller asks. Read `list_listing_videos` only for the listings that stay in the final list.

## Judge

| Gap | How you know |
|---|---|
| Few photos | the count from `list_photos`; the limit is 20 |
| No alt text | `missing_alt_text` |
| No video | `list_listing_videos` shows none |
| Weak main photo | the MakeBox score, and what you see if the seller sends the picture |

Do not say what a photo shows unless you have seen it. Useful shots to suggest: the whole item, a detail, the size next to a common object, the item in use, every colour, the packing. Suggest only those that fit the product.

## Answer

A table: listing, photos now, alt text missing, video, what to add first. Most useful first. Then one question: start with adding files, the main photo or alt text? Go on with [bulk-upload-photos](../bulk-upload-photos/SKILL.md) or [main-photo-and-alt-text](../main-photo-and-alt-text/SKILL.md).

This check changes nothing. Do not promise more views from better photos.

Not signed in: ask for a list with photo counts or for the pictures of one listing, and judge those.
