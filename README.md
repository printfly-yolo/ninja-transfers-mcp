# Ninja Transfers MCP Server

Order custom **DTF transfers** and **UV DTF stickers** from [Ninja Transfers](https://ninjatransfers.com) right inside your AI assistant. Upload your own artwork or pick one of **3,000+ ready-to-press designs**, personalize it with AI, see the price with quantity discounts, and check out securely on ninjatransfers.com.

It also sells what you need to press them: blank apparel, pressing supplies, DTF ink, powder and film, and heat presses.

- **Server URL:** `https://mcp.ninjatransfers.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none. No account or API key needed; you pay on ninjatransfers.com at checkout.
- **In ChatGPT:** published in the ChatGPT app directory as **Ninja Transfers**: [open it in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b1728d183e8819182dd64788c77ef4d).

![Browsing the design library and personalizing a design in ChatGPT](docs/demo-library.gif)

[▶ Watch the full walkthrough on YouTube (83 s)](https://youtu.be/aFIpAuqe9Lk)

---

## Contents

- [What you can do](#what-you-can-do)
- [Connect it](#connect-it)
- [Try these prompts](#try-these-prompts)
- [How an order works](#how-an-order-works)
- [Tools at a glance](#tools-at-a-glance)
- [Products, sizes and pricing](#products-sizes-and-pricing)
- [Full tool reference](docs/tools.md) · [Worked examples](docs/examples.md) · [FAQ](docs/faq.md)

---

## What you can do

| | |
| --- | --- |
| 🎨 **Order your own artwork** | Upload PNG, JPG, WebP, HEIC, AVIF, PSD, GIF, TIFF, AI, EPS, PDF or SVG, one file or up to 10 at once. |
| 📚 **Browse the design library** | Search 3,000+ ready-to-press designs (holidays, sports, pets, teachers, moms, faith, funny…) or pick a category. |
| ✨ **Personalize with AI** | "Add the name Bella", "make the green hot pink", "remove the date". The edited design is what prints. |
| ✂️ **Clean up the art** | Remove the background (three cut-out options), crop, rotate, flip, upscale low-resolution files, undo and redo. |
| 💲 **See the real price** | Any size, any quantity, quantity discounts up to 50% off, pre-cut option, low-resolution warnings. |
| 👕 **Add blanks and supplies** | Blank apparel by brand or style number, pressing supplies, DTF consumables and heat presses. |
| 🛒 **Check out once** | One cart for everything, with a secure ninjatransfers.com checkout link. Shipping and tax are added at checkout. |

## Connect it

<details open>
<summary><b>ChatGPT</b></summary>

[Open Ninja Transfers in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b1728d183e8819182dd64788c77ef4d) and click **Connect** (or in ChatGPT go to **Apps** → search **Ninja Transfers**). Then ask, for example, "Order DTF transfers of my logo" and attach your file. ChatGPT shows an interactive card for uploads, sizes, prices and checkout.
</details>

<details>
<summary><b>Claude (claude.ai and Claude Desktop)</b></summary>

Settings → **Connectors** → **Add custom connector** → paste `https://mcp.ninjatransfers.com/mcp`.
</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http ninja-transfers https://mcp.ninjatransfers.com/mcp
```
</details>

<details>
<summary><b>Cursor</b></summary>

`.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "ninja-transfers": { "url": "https://mcp.ninjatransfers.com/mcp" }
  }
}
```
</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

`.vscode/mcp.json`:

```json
{
  "servers": {
    "ninja-transfers": { "type": "http", "url": "https://mcp.ninjatransfers.com/mcp" }
  }
}
```
</details>

<details>
<summary><b>Any other MCP client</b></summary>

Point a Streamable HTTP client at `https://mcp.ninjatransfers.com/mcp`. No headers or keys are required.
</details>

## Try these prompts

- "Make 50 DTF transfers of this logo, 3 inches wide." *(attach a file)*
- "Show me ready-made Christmas teacher designs."
- "Find a dog mom design and add the name Bella under it."
- "Remove the background and show me the options."
- "What would 250 UV DTF stickers at 2 inches cost?"
- "I need 100 white Gildan heavy cotton t-shirts, mostly M and L."
- "What's in my bag? Check out."

## How an order works

```mermaid
flowchart LR
  A[Upload artwork<br/>upload_design] --> C[design_id]
  B[Pick a library design<br/>browse_design_library → use_library_design] --> C
  C --> D{Change it?}
  D -- optional --> E[edit_design · remove_background<br/>crop_design · upscale_design]
  E --> F
  D -- no --> F[price_order]
  F --> G[create_checkout]
  G --> H[Secure checkout on<br/>ninjatransfers.com]
```

1. **Get a design.** Upload a file (`upload_design`) or pick a library design (`browse_design_library`, then `use_library_design`). Either way you get a short `design_id` such as `art_k3m9x2p7q4ra`.
2. **Change it if you want.** AI edits, background removal, crop, rotate, upscale, undo. The `design_id` stays the same.
3. **Price it.** `price_order` with product, width or height in inches, and quantity. The height follows the design's shape when you give only the width.
4. **Check out.** `create_checkout` returns a ninjatransfers.com checkout link. Nothing is charged until the customer pays there.

## Tools at a glance

| Tool | What it does | Changes data? |
| --- | --- | --- |
| [`get_ninja_products`](docs/tools.md#get_ninja_products) | Products, size limits, quantity discounts, accepted files | No |
| [`upload_design`](docs/tools.md#upload_design) | Save one or up to 10 artwork files as designs | Yes |
| [`show_upload_card`](docs/tools.md#show_upload_card) | Show a full-resolution upload box (ChatGPT card) | No |
| [`browse_design_library`](docs/tools.md#browse_design_library) | Search or browse 3,000+ ready-to-press designs | No |
| [`use_library_design`](docs/tools.md#use_library_design) | Turn a library design into an orderable design | Yes |
| [`edit_design`](docs/tools.md#edit_design) | Change the design with AI from plain words | Yes |
| [`remove_background`](docs/tools.md#remove_background) | Remove (or restore) the background | Yes |
| [`choose_background`](docs/tools.md#choose_background) | Pick cut-out option 1, 2 or 3 | Yes |
| [`crop_design`](docs/tools.md#crop_design) | Crop, rotate 90/180/270, flip | Yes |
| [`upscale_design`](docs/tools.md#upscale_design) | Sharpen and enlarge a low-resolution design | Yes |
| [`undo_edit`](docs/tools.md#undo_edit) / [`redo_edit`](docs/tools.md#redo_edit) | Step back or forward through edits | Yes |
| [`price_order`](docs/tools.md#price_order) | Price lines with discounts and print warnings | No |
| [`find_shop_products`](docs/tools.md#find_shop_products) | Search blanks, supplies, consumables, heat presses | No |
| [`show_shop_product`](docs/tools.md#show_shop_product) | Open one product with its colors, sizes and options | No |
| [`show_bag`](docs/tools.md#show_bag) | Show everything picked in this conversation | No |
| [`gang_sheet_links`](docs/tools.md#gang_sheet_links) | Links to order gang sheets on ninjatransfers.com | No |
| [`create_checkout`](docs/tools.md#create_checkout) | Build the cart and return the checkout link | Yes (creates a cart) |

No tool deletes anything or takes payment.

## Products, sizes and pricing

| Product | Key | Size | Notes |
| --- | --- | --- | --- |
| DTF Transfers | `dtf` | 0.25" to 22" on the shorter side, up to 7,920 sq in (e.g. 22" × 360") | Heat-press onto fabric. Optional pre-cut. |
| UV DTF Stickers & Decals | `uv` | 0.3" to 22" on the shorter side, up to 7,920 sq in | Hard surfaces: cups, tumblers, glass, signs. |

**Quantity discounts** count every DTF and UV transfer in the order together:

| Quantity | 15+ | 50+ | 100+ | 250+ |
| --- | --- | --- | --- | --- |
| Discount | 20% off | 30% off | 40% off | 50% off |

Gang sheets are ordered on ninjatransfers.com (`gang_sheet_links` gives the links); this server doesn't price them. Prices shown are estimates before shipping and tax; checkout has the final price.

## Privacy and security

- No sign-in and no API key. The server never sees payment details: customers pay on ninjatransfers.com.
- Uploaded artwork is stored so it can be printed, the same as an upload on ninjatransfers.com.
- [Privacy policy](https://ninjatransfers.com/policies/privacy-policy) · [Terms of service](https://ninjatransfers.com/policies/terms-of-service)

## Support

Questions about an order: [ninjatransfers.com/pages/contact](https://ninjatransfers.com/pages/contact).
Found a problem with the server or these docs? [Open an issue](../../issues).
