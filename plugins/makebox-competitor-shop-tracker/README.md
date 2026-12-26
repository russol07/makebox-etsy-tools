# Competitor Tracker for Etsy

Keep a list of the shops you watch, check their public figures whenever you like, and learn from what they do without copying it.

## What you can do

- **Follow shops.** Save a shop once. MakeBox refreshes its public figures daily.
- **Compare shops.** Sales, reviews, favourites, number of listings and the listings people view most.
- **Find tag gaps.** See tags that top listings share and yours does not have.
- **See top shops.** The leading shops of an Etsy category in the MakeBox index.
- **Compare prices.** Where your price stands among similar top listings.
- **Study one listing.** What a public listing does well, without copying it.

## Try it

- "Follow this Etsy shop for me and show how it compares with mine."
- "What are the most viewed listings in this Etsy shop?"
- "Which tags do top listings for ceramic mug use that mine is missing?"
- "Is my price for a ceramic mug high compared with top Etsy listings?"

## The window in the chat

Your shop next to the shops you follow. Switch between sales, reviews, favourites and listings, and pick tags you want to look at. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Following a shop saves it to your list in MakeBox. The other shop is not told. This plugin does not change your Etsy listings.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. The assistant can use them only if you ask for that work.

## What you need

A MakeBox account. Following and comparing public shops works without connecting your own Etsy shop. Comparing tags with your listing needs your shop connected or your tags pasted in the chat.

Sign in once. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Your account page shows your usage: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one to watch other shops. For keyword figures use Keyword Research for Etsy. MakeBox for Etsy covers the whole shop, including orders.

## Data

The assistant sends MakeBox the request it needs: the shop names you ask about, the search phrase, and your listing ID for a comparison. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

Only public Etsy data is used. Etsy shows a total number of sales, not income, and does not show which listing made them. The assistant does not send alerts: ask when you want an update. Your account sets how many shops you can follow.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
