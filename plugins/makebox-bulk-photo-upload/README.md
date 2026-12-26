# Bulk Photo Upload for Etsy

Point the assistant to a folder of product photos and videos, check which file goes to which listing, and add them without opening every listing.

## What you can do

- **Match files to listings.** The assistant looks at file names, folders and the pictures, and leaves unclear files for you.
- **Add photos and videos.** Files go to the listings you approved, one listing after another.
- **Set the main photo and alt text.** Choose what buyers see first and describe what each photo shows.
- **Find photo gaps.** Which listings have few photos, no alt text or no video.
- **Photos for options.** Link a photo to each colour or style so buyers see the right one.

## Try it

- "Upload the photos from this folder to my Etsy listings. Show me the match first."
- "Add this video to my walnut tray listing on Etsy."
- "Write alt text for the photos of this Etsy listing."
- "Which of my Etsy listings need photos most?"

## The window in the chat

Your files on one side and your listings on the other. Move a file to another listing, choose the main photo, and see how many photo places are left. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Matching changes nothing. After you approve the list, the assistant adds the files to the listings you named, and buyers see them straight away on active listings. New photos go after the ones already there. The assistant replaces or removes existing photos and videos only if you ask for exactly that and approve it. Linking photos to options replaces the links that listing has now, so the assistant shows the full list first.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. The assistant can use them only if you ask for that work.

## What you need

A MakeBox account with your Etsy shop connected. To take files from your computer, use an app where the assistant can open a folder and reach the internet, such as Codex on your computer. Elsewhere, public https links to your own files work.

Sign in once. In ChatGPT or Codex: Settings → Plugins → MCPs → `makebox` → Authenticate. Your account page shows your usage: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for photos and videos. To change prices or tags on many listings, use Bulk Edit Listings for Etsy. MakeBox for Etsy covers the whole shop, including orders.

## Data

The assistant sends MakeBox the request it needs: the files you approved and the listing IDs they belong to. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts, hooks or keys. To send a photo or video from your computer, the assistant runs one upload command written in the plugin, only for files you approved. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

A listing holds up to 20 photos and 2 videos. MakeBox takes photos up to 20 MB and videos up to 100 MB. The full order of photos already on Etsy is changed in the Etsy editor; from here you can change which one comes first. Views and sales are not guaranteed.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
