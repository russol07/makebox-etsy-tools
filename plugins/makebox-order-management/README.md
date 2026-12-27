# Order Management for Etsy

See what to make, pack and ship today, and close orders without copying numbers by hand.

## Start

1. Install the plugin, then run `codex mcp login makebox` in a terminal.
2. Create or open your MakeBox account and connect your Etsy shop.
3. See what each plan includes and choose one, or stay on the free allowance.
4. Come back to the chat and ask.

## What you can do

- **See what to ship.** Open orders, the most urgent first, with the ship-by date.
- **Make a packing list.** By order for packing, or by product for making, with options and personalization.
- **Check personalization.** Find orders where the text is missing or unclear, and get a message to the buyer.
- **Add tracking.** Paste your numbers, check the match, and send them one by one.
- **Answer "where is my order".** A short, true reply from the order itself.
- **Sum up a month.** Orders, items, top products and countries.

## Try it

- "Which Etsy orders do I need to ship first?"
- "Make a packing list for my open Etsy orders, grouped by product."
- "Check the personalization in my open orders before I start engraving."
- "Add these tracking numbers to my Etsy orders."
- "A buyer asks where order 3100000001 is. What should I answer?"

## The window in the chat

Your open orders as a packing list, by order or by product, with the personalization text and a field for each tracking number. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Reading and lists change nothing. After you approve an order and its number, the assistant can add the tracking number or mark the order as shipped on Etsy. Etsy then emails the buyer, and that cannot be taken back. This plugin does not send messages to buyers, buy shipping labels, cancel orders or give refunds.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as editing listings, changing shop settings and using your MakeBox AI allowance. The assistant can use them only if you ask for that work.

## What you need

A MakeBox account with your Etsy shop connected. Without it the assistant can still sort an order list that you paste or export from Etsy.

Sign in once. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Your account page shows your usage: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for orders. MakeBox for Etsy covers the whole shop.

## Data

The assistant sends MakeBox the request it needs: which orders to read, and the order number, carrier and tracking number you approved. Orders hold the name, address and note of your buyers, so they are shown in your chat when you ask for them. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

Orders are read from Etsy at the moment you ask. The ship-by date comes from Etsy and may be missing for some orders. Personal data of buyers is only for fulfilling the order.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
