# Tool reference

Every tool the server exposes, with its inputs and what it returns. Inputs marked **required** must be sent; everything else is optional.

Each tool returns:

- `content`: plain text written for the AI assistant (prices, sizes, next steps).
- `structuredContent`: the same result as JSON, used by ChatGPT's interactive card and available to any client.

Sizes are in **inches**. A `design_id` (like `art_k3m9x2p7q4ra`) identifies a design for the rest of the conversation; edits keep the same id.

**Designs:** [get_ninja_products](#get_ninja_products) · [upload_design](#upload_design) · [show_upload_card](#show_upload_card) · [browse_design_library](#browse_design_library) · [use_library_design](#use_library_design)
**Editing:** [edit_design](#edit_design) · [remove_background](#remove_background) · [choose_background](#choose_background) · [crop_design](#crop_design) · [upscale_design](#upscale_design) · [undo_edit](#undo_edit) · [redo_edit](#redo_edit)
**Ordering:** [price_order](#price_order) · [create_checkout](#create_checkout) · [show_bag](#show_bag) · [gang_sheet_links](#gang_sheet_links)
**Shop:** [find_shop_products](#find_shop_products) · [show_shop_product](#show_shop_product)

---

## get_ninja_products

What can be printed, size limits, quantity discounts and accepted file types. Read-only.

**Inputs:** none.

**Returns (text):**

```text
DTF Transfers (dtf): 0.25" to 22" on the shorter side, no fixed limit (largest size is 7,920 sq in, e.g. 22" x 360"). Pre-cut available.
UV DTF Stickers & Decals (uv): 0.3" to 22" on the shorter side, no fixed limit (largest size is 7,920 sq in, e.g. 22" x 360").
Quantity discounts across all DTF + UV transfers: 15+ = 20% off, 50+ = 30% off, 100+ = 40% off, 250+ = 50% off.
Accepted files: png, jpg, jpeg, webp, heic, heif, avif, psd, gif, tif, tiff, ai, eps, pdf, svg.
```

---

## upload_design

Saves one artwork file, or up to 10 at once, as designs. Measures each file, reports whether the background can be removed and gives default print sizes. If the background reaches all four corners it is removed automatically, with three cut-out options to choose from.

| Input | Type | Description |
| --- | --- | --- |
| `file` | object | One file: `download_url` **required**, `file_id` **required**, `file_name`, `mime_type`. |
| `files` | array (max 10) | Several files, same shape as `file`. Send all of them in one call. |
| `product` | `dtf` \| `uv` \| `gang-dtf` \| `gang-uv` | The product, if the customer already said. Gang sheets get links to ninjatransfers.com. |
| `width` | number (0–400) | Print width in inches, if known. |
| `height` | number (0–400) | Print height instead of width. |
| `quantity` | integer (1–10,000) | How many, if known. |

`download_url` must be a public `https` link to the file. In ChatGPT the attachment is passed automatically.

**Returns:** `design_id`, the file name, default size and price for each product, and a `preview` (picture link, background state, available edits).

```text
Uploaded dog-mom.png (2051 x 1447 px, transparent background).
DTF Transfers: default 6.84" x 4.82" at $2.28 each.
UV DTF Stickers & Decals: default 6.84" x 4.82" at $3.99 each.
design_id: art_5gmij698f6yq
```

---

## show_upload_card

Shows ChatGPT's upload box, where files keep their full resolution (chat attachments are shrunk to 2048 px). For a gang sheet it shows the gang sheet links instead. Read-only.

| Input | Type | Description |
| --- | --- | --- |
| `product` | `dtf` \| `uv` \| `gang-dtf` \| `gang-uv` | What the customer is ordering, if they said. |

---

## browse_design_library

Searches Ninja Transfers' library of 3,000+ ready-to-press designs. 12 results a page, best sellers first. Read-only.

| Input | Type | Description |
| --- | --- | --- |
| `search` | string (max 80) | A few words, e.g. `"dog mom"`, `"Christmas teacher"`. Leave out to list best sellers. |
| `category` | enum | `christmas`, `halloween`, `thanksgiving`, `fall`, `back-to-school`, `mama`, `funny`, `animals`, `vintage`, `motivational`, `floral`, `sports`, `family`, `teacher`, `faith`, `winter`, `valentines-day`, `mothers-day`, `fathers-day`, `patriotic`, `dogs`, `cats`, `hunting`, `camping`, `football`, `basketball`, `awareness`, `military-veterans`, `nurses` |
| `page` | integer (1–400) | Results page. |

**Returns:** `library.items[]` (each with `handle`, `title`, `thumb` picture link), `total`, `page`, `hasMore`, the category list and a link to the library on ninjatransfers.com.

```text
"dog mom": 164 designs in the library; the card shows 12 (page 1).
- Dog Mom (handle: dog-mom-dtf-transfer)
- Best Dog Mom Ever (handle: best-dog-mom-ever-dtf-transfer)
- Dog Mom Art (handle: dog-mom-art-dtf-transfer)
...
```

---

## use_library_design

Turns a library design into an orderable design. Ordered as is, it prints the library's own print-ready file. To personalize it, call [`edit_design`](#edit_design) on the returned `design_id`.

| Input | Type | Description |
| --- | --- | --- |
| `handle` | string | **Required.** A `handle` from `browse_design_library`. |
| `product` | `dtf` \| `uv` | If the customer said. |
| `width` | number (0–400) | Width in inches, if the customer said. |
| `quantity` | integer (1–10,000) | Quantity, if the customer said. |
| `personalize` | boolean | `true` opens ChatGPT's card on its Personalize box. |

**Returns:** `design_id`, `library` (`handle`, `title`), default sizes and prices, `preview`.

```text
Opened the library design "Dog Mom". design_id: art_a8z6qfpsbskr
DTF Transfers: default 6.84" x 4.82" at $2.28 each.
UV DTF Stickers & Decals: default 6.84" x 4.82" at $3.99 each.
```

---

## edit_design

Changes a design with AI from plain words: recolor, change or fix text, add a name, remove an object, clean up edges. The result is what prints. On a library design the background is removed after the edit. Takes about 15–20 seconds.

| Input | Type | Description |
| --- | --- | --- |
| `design_id` | string | **Required.** |
| `instruction` | string (max 1,000) | **Required.** What to change, e.g. `"make the text navy blue"`. |

**Returns:** the updated `preview`. AI edits can change more than asked: check the picture, and use [`undo_edit`](#undo_edit) to go back. Vector files (AI, EPS, SVG, PDF) can't be edited.

---

## remove_background

Removes the background so only the artwork prints, with the same removal ninjatransfers.com uses. When there are several cut-outs, the result offers options 1–3.

| Input | Type | Description |
| --- | --- | --- |
| `design_id` | string | **Required.** |
| `undo` | boolean | `true` puts the original background back. |

---

## choose_background

Picks which cut-out prints, after `remove_background` offered several.

| Input | Type | Description |
| --- | --- | --- |
| `design_id` | string | **Required.** |
| `option` | integer (1–3) | **Required.** |

---

## crop_design

Crops to a box, rotates clockwise and/or flips. Not for vector files.

| Input | Type | Description |
| --- | --- | --- |
| `design_id` | string | **Required.** |
| `box` | object | Percent of the picture: `left`, `top` (0–100), `width`, `height` (1–100), all required in the box. |
| `rotate` | 90 \| 180 \| 270 | Degrees clockwise. |
| `flip` | `h` \| `v` | `h` = mirror left-right, `v` = upside down. |

---

## upscale_design

Makes a small or blurry picture sharper and bigger with AI (up to 4096 px on the long side). Use it when a quote warns about low resolution. Takes about 10–30 seconds.

| Input | Type | Description |
| --- | --- | --- |
| `design_id` | string | **Required.** |
| `width` | number | Planned print width in inches; a picture already sharp at that size is left alone. |
| `height` | number | Planned print height instead of width. |

---

## undo_edit

Undoes the last edit (AI edit, upscale, crop, rotate or flip), up to 6 steps back.

| Input | Type | Description |
| --- | --- | --- |
| `design_id` | string | **Required.** |

## redo_edit

Re-applies an edit that was just undone. A new edit clears the redo steps.

| Input | Type | Description |
| --- | --- | --- |
| `design_id` | string | **Required.** |

---

## price_order

Prices one or more lines before checkout, with quantity discounts, the pre-cut fee and print warnings (low resolution, oversized). Read-only.

| Input | Type | Description |
| --- | --- | --- |
| `items` | array (max 50) | **Required.** One entry per line, below. |
| `items[].design_id` | string | **Required.** |
| `items[].product` | `dtf` \| `uv` | **Required.** (`gang-dtf` / `gang-uv` are refused with links to ninjatransfers.com.) |
| `items[].width` | number (0–400) | Inches. Give width OR height; the other follows the design's shape. Leave both out for the default size. |
| `items[].height` | number (0–400) | Inches. |
| `items[].quantity` | integer (1–10,000) | **Required.** |
| `items[].precut` | boolean | DTF only: each transfer cut out individually, for a small fee per transfer. |
| `items[].notes` | string (max 1,000) | Notes for the print team. |

**Returns:** `rows[]` (product, file, width, height, quantity, `priceEach`, `listPriceEach`, `lineTotal`, `lowResolution`, `oversized`…), `units`, `quantityDiscountPct`, `precutFee`, `ladder[]` (price at each quantity break) and `estimatedSubtotal`.

```text
1. DTF Transfers, Dog Mom.png, 4" x 2.82" x 50 at $0.77 each = $38.50
50 transfers: 30% quantity discount applied.
Buy more, save at this size: 1+ $1.09 each, 15+ $0.88 each, 50+ $0.77 each, 100+ $0.66 each, 250+ $0.55 each.
Estimated subtotal: $38.50. Estimate before shipping and tax.
```

*Prices are examples from December 2026; the live tool always returns current prices.*

---

## create_checkout

Puts the confirmed lines in a Ninja Transfers cart and returns the secure checkout link. Call it only after the customer confirmed sizes, quantities and price. Nothing is charged: the customer pays on ninjatransfers.com.

| Input | Type | Description |
| --- | --- | --- |
| `items` | array (max 50) | Custom transfer lines, same shape as `price_order` items. |
| `products` | array (max 60) | Ready-made products: `variant_id` **required**, `quantity` **required** (1–5,000). |

**Returns:** `checkoutUrl`, `cartUrl`, `subtotal`, `total`, `currency`, `totalQuantity`, `warnings[]`.

```text
Your cart is ready: 50 items, subtotal $38.50 USD before shipping and tax.
Secure checkout: https://ninjatransfers.com/cart/c/…
```

---

## show_bag

Shows everything picked on the cards in this conversation (transfers, blanks, supplies, presses), with the total and one checkout. Read-only. **Inputs:** none.

**Returns:** `bag` (`groups`, `subtotal`, `pieces`).

---

## gang_sheet_links

Gang sheets are ordered on ninjatransfers.com: this returns links to the DTF and UV DTF gang sheet upload pages and the Gang Sheet Builders. Read-only.

| Input | Type | Description |
| --- | --- | --- |
| `product` | `dtf` \| `uv` | Leave out to show both. |

---

## find_shop_products

Searches ready-made products. Sold-out products are left out. Read-only.

| Input | Type | Description |
| --- | --- | --- |
| `kind` | `blanks` \| `supplies` \| `consumables` \| `heat_presses` | **Required.** Blank apparel; pressing tools and accessories; DTF ink, powder and film; heat presses and cap presses. |
| `query` | string (max 80) | Brand, style or product words, e.g. `"bella canvas 3001"`, `"heat tape"`, `"16 x 20"`. |

**Returns:** `shop.results[]` with each product's `handle`, title, starting price and colors.

---

## show_shop_product

Opens one product with its colors, sizes and options, and its price. Read-only.

| Input | Type | Description |
| --- | --- | --- |
| `handle` | string | **Required.** From `find_shop_products`. |
| `color` | string | Color the customer asked for. |
| `sizes` | object | Blanks: quantity per size, e.g. `{"S": 10, "M": 25}`. |
| `quantity` | integer (1–5,000) | Everything except blanks. |

**Returns:** `shopProduct` (title, image, description, options, starting price, variant count).
