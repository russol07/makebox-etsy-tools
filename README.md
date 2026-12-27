# MakeBox tools for Etsy sellers in Codex

Small plugins for Codex, each for one job. They use the same MakeBox account.

## Install

You need Codex CLI. Run these in a terminal:

```bash
codex plugin marketplace add russol07/makebox-etsy-tools
```

```bash
codex plugin add makebox-seo-optimize-listing@makebox-etsy-tools
```

```bash
codex mcp login makebox
```

The first command adds this list and the third signs you in to MakeBox. Both are needed only once. Then start a new Codex session. In the ChatGPT desktop app, restart the app and look for MakeBox tools for Etsy sellers in Plugins.

## Plugins

| Plugin | What it does | Command |
|---|---|---|
| SEO Optimize Listing for Etsy | Better titles and 13 tags | `codex plugin add makebox-seo-optimize-listing@makebox-etsy-tools` |
| Create Listing for Etsy | From product facts to a draft | `codex plugin add makebox-create-listing@makebox-etsy-tools` |
| Keyword Research for Etsy | Find and compare Etsy keywords | `codex plugin add makebox-keyword-research@makebox-etsy-tools` |
| Bulk Edit Listings for Etsy | Change many listings at once | `codex plugin add makebox-bulk-edit-listings@makebox-etsy-tools` |
| Translate Listings for Etsy | Listings in your buyers' words | `codex plugin add makebox-translate-listings@makebox-etsy-tools` |
| Bulk Photo Upload for Etsy | Match photos to many listings | `codex plugin add makebox-bulk-photo-upload@makebox-etsy-tools` |
| Competitor Tracker for Etsy | Follow shops in your niche | `codex plugin add makebox-competitor-shop-tracker@makebox-etsy-tools` |
| Seasonal Planner for Etsy | Know when to prepare a season | `codex plugin add makebox-seasonal-planner@makebox-etsy-tools` |
| Review Replies for Etsy | Polite answers to your reviews | `codex plugin add makebox-review-replies@makebox-etsy-tools` |
| Sale & Profit Check for Etsy | See your profit before a sale | `codex plugin add makebox-sale-profit-check@makebox-etsy-tools` |
| Product Pricing for Etsy | Set a price after Etsy fees | `codex plugin add makebox-product-pricing@makebox-etsy-tools` |
| Order Management for Etsy | Ship orders on time | `codex plugin add makebox-order-management@makebox-etsy-tools` |
| Variations & Personalization for Etsy | Options, prices and stock | `codex plugin add makebox-variations-personalization@makebox-etsy-tools` |
| Print on Demand Listings for Etsy | Texts for Printify products | `codex plugin add makebox-print-on-demand-listings@makebox-etsy-tools` |

## Update or remove

```bash
codex plugin marketplace upgrade makebox-etsy-tools
```

```bash
codex plugin remove makebox-seo-optimize-listing@makebox-etsy-tools
```

## Good to know

- The plugins connect to the MakeBox server at `https://mcp.makebox.ai/mcp`. Each plugin's README says what it changes and what it needs.
- MakeBox for Etsy, in the ChatGPT and Codex plugin directory, covers the whole shop. If you have it, you don't need these.
- Your account: https://app.makebox.ai/account
- Help: https://makebox.ai/contact · [Privacy](https://makebox.ai/privacy) · [Terms](https://makebox.ai/terms)

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
