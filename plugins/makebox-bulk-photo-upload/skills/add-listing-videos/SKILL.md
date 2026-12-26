---
name: add-listing-videos
description: Add a video from the computer or a link to an Etsy listing, or swap the video that is there. Use when a seller wants to upload, replace or remove a listing video, or asks what video Etsy accepts.
---

# Add listing videos

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so uploading files and reading your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Check the file

| What | Rule | Whose |
|---|---|---|
| Videos per listing | up to 2 | Etsy |
| Length | 3 to 15 seconds | Etsy |
| File size | up to 100 MB | Etsy and MakeBox |
| Format for upload here | MP4, MOV or M4V | MakeBox |
| Resolution | at least 500 px, 1080 px or more is better | Etsy |
| Sound | removed after upload | Etsy |

Check the size and the format yourself when you can see the file. If you cannot measure the length, ask. A video over 15 seconds must be cut first; say so and do not upload it.

The video must be the seller's own. Do not take one from another shop or site.

## Check the listing

Read `list_listing_videos` once. It shows how many places are free. The listing must already be on Etsy; a draft there is enough.

- **A place is free:** add the new video.
- **Both places are used:** show the two videos and ask. `manage_listing_videos` with `replace: true` removes **all** current videos before it adds the new one. Say that in plain words before the yes.
- **Remove:** `replace: true` with no videos removes every video. Ask for a separate yes.

## Upload

Name the listing and the file, say that buyers see it at once on an active listing, and ask for a clear yes. Then, for a file on the computer, get an address as in [safe uploads](../../references/safe-uploads.md) and call `manage_listing_videos` once. Read `list_listing_videos` again. Etsy may still be processing a new video; say so instead of sending it again.

## Answer

What was added, what was removed, and how many places are left. For several listings show the [window](../../references/window.md) with the match before you ask.
