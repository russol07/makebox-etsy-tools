---
name: change-shipping-profile
description: Move several Etsy listings to another delivery profile, with the rates buyers will pay shown first. Use when a seller wants to change shipping, switch the shipping profile or fix postage on many listings.
---

# Change the shipping profile

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

This assigns a delivery profile that already exists in the shop. It does not change the rates inside a profile, because a profile can be shared by other listings.

## Read

1. `list_shipping_profiles` once. Ask which profile to use if it is not clear.
2. `get_shipping_profile` for that profile: destinations, price for the first item, price for each further item.
3. The listings with `list_listings`, as the seller names them. Physical, active or draft on Etsy, up to 20 in one go.
4. `etsy_get_listings_shipping_by_listing_ids` once with their Etsy IDs, for the profile they have now. If it does not answer, write "not read".

## Answer

First what buyers will pay with the new profile: country, first item, further item. Name countries that the new profile does not cover; buyers there could no longer order. Then a table: listing, state, profile now, profile after.

A profile with calculated postage needs the weight and size of the parcel in each listing. Say so and ask before you use it.

## Change

On an active listing buyers see the new price for shipping at once. Ask one clear question that names the profile and the number of listings.

After the yes call `set_listing_shipping_profile` once for each listing, with the profile ID, its exact title and `confirm: true`. Do the first one, check the answer, then the rest. The tool reads each listing back itself. Stop at an error, say which listings are done, and do not repeat an unclear call.

The way back is the same step with the old profile. Keep the table with the old profiles in this chat. Bulk undo does not cover this change.

Not signed in: explain where to change it: Shop Manager, Listings, choose several, Editing options. Menu names can differ.
