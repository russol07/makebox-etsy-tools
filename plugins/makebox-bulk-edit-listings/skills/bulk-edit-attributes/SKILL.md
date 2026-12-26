---
name: bulk-edit-attributes
description: Set the category, colour, occasion or holiday on many Etsy listings at once, with a preview and approval. Use when a seller wants to fill in attributes in bulk, move listings to another category, or clean up item details.
---

# Bulk edit category and attributes

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing your listings are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Read the listings as in [safe bulk edits](../../references/safe-bulk-edit.md).

## What can be set

| Action | Value |
|---|---|
| `set_category` | the category ID from `search_categories` |
| `set_color`, `set_secondary_color` | one colour as Etsy spells it |
| `set_occasion` | one occasion as Etsy spells it |
| `set_holiday` | one holiday as Etsy spells it |

One call sets **one** field to **one** value for all its listings. Red mugs and blue mugs need two calls. Tell the seller how many calls it takes.

Get the exact spelling from `etsy_get_properties_by_taxonomy_id` with the category of the listings and `supports_attributes: true`. Etsy may refuse a value that is not in that list, and the result can still count the listing as sent.

## Check the fit

- The value must be true for **each** listing. Judge by title and photos the seller sends; ask when unsure. Leave out the others.
- Occasion and holiday only for items made for them.
- **Category:** take the most exact path. Listings with sizes or other options, and listings that would lose attributes, stay out of a category change; those are safer in the Etsy editor. Find options as in step 4 of the reading steps.
- **Colour, occasion or holiday on a listing with options:** set it with `etsy_update_listing_property` for that listing after the yes, not with the bulk action. It sends only this one attribute.

## Answer

A table: listing, field, value now if you know it, value after, or why it is left out. "Not read" when you do not know the value now. Then show the result in [the window](../../references/window.md) if this app can. Then follow the approval steps in [safe bulk edits](../../references/safe-bulk-edit.md).

## Read back

The normal read shows the category as `taxonomy_id`. For colour, occasion and holiday read `etsy_get_listing_properties` for up to three of the changed listings and say that you checked those. Etsy can accept the listing and still refuse an attribute.

Undo works with [undo-bulk-edit](../undo-bulk-edit/SKILL.md). If a field was empty before, undo clears it in MakeBox but not on Etsy; the seller clears it there.
