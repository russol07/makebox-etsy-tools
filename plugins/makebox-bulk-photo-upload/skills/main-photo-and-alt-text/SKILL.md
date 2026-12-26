---
name: main-photo-and-alt-text
description: Choose the main photo of an Etsy listing and write alt text for its photos. Use when a seller asks which photo should be first, wants to change the main image, or needs alt text or image descriptions for Etsy photos.
---

# Main photo and alt text

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so uploading files and reading your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Read `list_photos` once for the listing. It returns each photo with its number, place and alt text.

## Main photo

Look at the pictures if this app can open them. Suggest one that shows the whole product clearly, large in the frame, landscape or square, at least 635 px on each side, which is Etsy's own advice. Give the reason in one sentence. Do not promise more clicks.

If the seller already chose the photo, do not argue; show which one it is. After a clear yes for that exact photo, call `set_main_photo` with `confirm: true`. MakeBox takes the photo off the listing and puts it back in first place, so read `list_photos` once after it and check that the number of photos is the same.

`reorder_photos` saves an order in MakeBox only. For the order of photos already on Etsy, send the seller to the listing editor on Etsy.

## Alt text

Write it yourself from what the photo shows. One or two plain sentences, up to 250 characters: the item, its colour and shape, what is happening in the photo. No keyword lists, no price, no "image of". Do not describe a photo you have not seen: ask for the file or let the seller tell you what is on it.

Show all texts in one table: photo, alt text now, new alt text, number of characters. Keep good existing texts. After a yes, call `set_photo_alt_text` for each photo with `listing_id`, `listing_image_id` and `alt_text`. It goes to Etsy at once. If a result has a warning, for example about a photo linked to an option, repeat it.

Do not call `generate_alt_text` by yourself. It uses the seller's MakeBox AI allowance, and you can write the text here.

## Answer

The suggested main photo with the reason, or the table of texts, then one question. Then show the result in [the window](../../references/window.md) if this app can. For alt text a table is enough.
