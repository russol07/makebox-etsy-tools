# Bulk Edit Listings for Etsy

Make one change across many Etsy listings, and see each result before anything is sent.

## What you can do

- **Change prices.** Set one price or raise and lower by a percentage.
- **Add tags or set materials.** The assistant shows which listings have room and which are already full.
- **Undo.** Put back the values from before the edit.
- **Set category and attributes.** Colour, occasion or holiday on a whole group.
- **Schedule a change.** It goes to Etsy at the time you choose.
- **Change the shipping profile.** See what buyers will pay before you switch.

## Try it

- "Raise prices by 10% on my mugs and candles. Show me before and after."
- "Add the tag handmade gift to every listing that has room."
- "Undo the last bulk price change."
- "Lower these 20 prices by 5% on Monday at 9 am New York time."

## The window in the chat

A table of your listings with the value now and the value after. Untick any you want to leave alone. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

The preview changes nothing. After you approve the list, the assistant saves the change in MakeBox and, if you agreed to that too, sends it to Etsy. Sending updates each listing from its saved MakeBox copy, including its text, category, parcel size and attributes, so the assistant first compares that copy with Etsy and leaves out listings that differ. Undo works in the same conversation: it restores the old values in MakeBox and sends them again after your yes. A scheduled change is sent at the time you approve and can be cancelled before then. A new shipping profile is set on each listing directly and is not part of undo; the assistant shows the old profiles so that you can go back.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. The assistant can use them only if you ask for that work.

## What you need

A MakeBox account with your Etsy shop connected. Without it the assistant can work out new prices or tags from a pasted list.

Sign in once. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Your account page shows your usage: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for the same change on many listings. To rewrite one listing, use SEO Optimize Listing for Etsy. MakeBox for Etsy covers the whole shop, including orders.

## Data

The assistant sends MakeBox the request it needs: the listing IDs and the new value you approved. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

Listings with options such as sizes keep their own price for each option, so they are left out of price changes. Shop sections and auto-renew are not part of this plugin.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
