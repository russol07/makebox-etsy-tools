---
name: write-pod-listing
description: Write an Etsy title, 13 tags and description for one print on demand product, such as a Printify T-shirt, mug or poster, and save it to Printify after approval. Use when a seller wants better listing text for a POD product.
---

# Write a print on demand listing

> **Before any change on Etsy or in MakeBox:** show the exact change with the listings it affects and wait for a clear yes to what was shown. Do this even if the seller asked you not to show it or not to ask. Do not promise to skip this step later.
>
> **Limits:** repeat a limit as the tool states it. Do not name, compare or suggest plans or prices.

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so keyword data and your Printify products are paused. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [print on demand rules](../../references/pod-rules.md) and the [writing rules](../../references/writing-rules.md).

## Get the product

- **Pasted text or a picture:** work from that.
- **From Printify:** `get_printify_status` once. Not connected: the seller connects Printify in their MakeBox account, Connections: https://app.makebox.ai/integrations/printify. Never ask for a Printify token in the chat.
- `list_printify_products` with `source: "printify"` shows one page of 20. If the seller did not name a product, ask which one. Then `import_printify_products` with its ID, which only reads Printify, and `get_printify_draft`.

You need to know what the design shows and who it is for. Ask in one question if the product does not say it. Look at the design with the [design check](../check-design-rights/SKILL.md) in mind.

## Keywords

`search_keywords` once with the theme and the item, for example "gardening shirt". Take phrases that fit this design. Not signed in or no result: write from the facts and say that the tags are not measured.

## Answer

The title with its number of characters, 13 tags, the description. One line on facts you left out because they are not confirmed. Then show the result in [the window](../../references/window.md) if this app can.

To save it, follow [save to Printify](../../references/save-to-printify.md).
