# Worked examples

Real conversations and the tool calls behind them. Prices are examples from December 2026.

## 1. Your own logo as DTF transfers

> **You:** Make 50 DTF transfers of this, 3 inches wide. *(logo.png attached)*

```json
upload_design { "file": { "download_url": "https://…/logo.png", "file_id": "file-1", "file_name": "logo.png" },
                "product": "dtf", "width": 3, "quantity": 50 }
```

The logo is saved as `art_…`. If it sits on a solid background, the background comes off automatically and three cut-out options come back. Then:

```json
price_order { "items": [ { "design_id": "art_…", "product": "dtf", "width": 3, "quantity": 50 } ] }
```

50 transfers get the 30% quantity discount. When you confirm:

```json
create_checkout { "items": [ { "design_id": "art_…", "product": "dtf", "width": 3, "quantity": 50 } ] }
```

→ a secure `https://ninjatransfers.com/cart/c/…` link.

## 2. A ready-made design, as is

> **You:** Show me dog mom designs. I want 50 at about 4 inches.

```json
browse_design_library { "search": "dog mom" }
```

```text
"dog mom": 164 designs in the library; the card shows 12 (page 1).
- Dog Mom (handle: dog-mom-dtf-transfer)
- Best Dog Mom Ever (handle: best-dog-mom-ever-dtf-transfer)
…
```

```json
use_library_design { "handle": "dog-mom-dtf-transfer", "product": "dtf", "width": 4, "quantity": 50 }
price_order { "items": [ { "design_id": "art_…", "product": "dtf", "width": 4, "quantity": 50 } ] }
```

```text
1. DTF Transfers, Dog Mom.png, 4" x 2.82" x 50 at $0.77 each = $38.50
50 transfers: 30% quantity discount applied.
```

## 3. Personalize a library design

> **You:** Use that Dog Mom design, but make the green hot pink.

```json
edit_design { "design_id": "art_…", "instruction": "Change the green to hot pink" }
```

About 20 seconds later the design comes back pink, with its background removed. Not right? `undo_edit { "design_id": "art_…" }` goes back to the original.

## 4. UV DTF stickers for tumblers

> **You:** What would 250 UV stickers of my design cost at 2 inches?

```json
price_order { "items": [ { "design_id": "art_…", "product": "uv", "width": 2, "quantity": 250 } ] }
```

250+ transfers get the 50% quantity discount. The discount counts DTF and UV lines together.

## 5. A blurry file

> **You:** Print this at 10 inches. *(small JPG)*

`price_order` flags the line `lowResolution: true`. Fix it with:

```json
upscale_design { "design_id": "art_…", "width": 10 }
```

## 6. Gang sheets

> **You:** I have a 22 x 60 gang sheet ready.

```json
gang_sheet_links { "product": "dtf" }
```

Gang sheets are uploaded and ordered on ninjatransfers.com, where the full-size file is kept and measured.
