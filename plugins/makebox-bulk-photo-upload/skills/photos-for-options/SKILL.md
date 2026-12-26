---
name: photos-for-options
description: Link listing photos to options such as colours or styles on Etsy, so buyers see the right picture when they choose. Use when a seller wants variation photos, a photo for each colour, or says the picture does not change with the option.
---

# Photos for options

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so uploading files and reading your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

The photos and the options must already be on Etsy. Photos can be linked to **one** kind of option only, for example colour or size, not both. One option gets one photo.

## Read

Use the Etsy listing ID. The shop ID comes from `list_shops`.

1. `etsy_get_listing_inventory`: each product holds `property_values` with `property_id`, `property_name`, `value_ids` and `values`.
2. `etsy_get_listing_images`: the photos with `listing_image_id`, order and address.
3. `etsy_get_listing_variation_images`: the links that exist now.

No options: say so and stop. Two kinds of options: ask which one gets the photos.

## Match

Match by what you can see in the photos or by alt text. If you cannot open them, show the photo numbers and ask the seller which number belongs to which option. Never guess a colour. An option without a photo stays without a link.

## Change

`etsy_update_variation_images` replaces **all** links of the listing. So the list you send must hold the old links to keep and the new ones, all with the same `property_id`.

1. Show a table: option, photo now, photo after. Name links that would go.
2. Say that buyers see it at once on an active listing, and ask for a clear yes.
3. Call it once. Read the links back once and report what the read shows. Unclear result: read, do not send again.

Changing alt text or replacing a photo later can remove its link; suggest doing alt text first.

Not signed in: make the matching table from pasted options and photos, and tell the seller where to set it: the listing editor on Etsy, in the options section.
