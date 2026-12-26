---
name: bulk-upload-photos
description: Upload product photos from a folder or links to one or many Etsy listings, matching each file to its listing first. Use when a seller wants to add, bulk upload or import photos to Etsy listings, or has a folder of pictures for several products.
---

# Bulk upload photos

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so uploading files and reading your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Work through three stages: match, ask, upload. Follow [safe uploads](../../references/safe-uploads.md).

## Match

1. List the files in the folder the seller named. Do not look in other folders. No folder access in this app: ask for public https links to their own photos, or say that Codex on their computer can open a folder.
2. Read the listings once with `list_listings`. If the seller named a group, use only that group.
3. Match each file by the strongest sign there is: a listing ID or SKU in the name, then the folder name, then words shared with the title. Open pictures only when names do not decide, and only as many as you need.
4. A file that fits two listings, or none, stays unmatched. Say why. Never place it by a guess.
5. Group shots of one product together. Suggest a main photo only when the seller asks or a listing has no photos yet.

## Check the room

For each matched listing read `list_photos` once. Photos now plus new ones must be 20 or fewer. If they do not fit, show how many places are left and let the seller choose.

## Answer

A table: file, listing, why it matches, photos now and after. Then the unmatched files. Then show the result in [the window](../../references/window.md) if this app can. Ask for a clear yes that names the number of photos and listings, and say that buyers see the photos at once on active listings.

After the yes, upload as described in [safe uploads](../../references/safe-uploads.md).

Not signed in: the matching table still works from file names and pasted listing titles.
