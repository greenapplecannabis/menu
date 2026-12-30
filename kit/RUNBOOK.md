# Green Apple Menu Wall — automatic update runbook

The menu wall is this GitHub repository, published with GitHub Pages at
https://greenapplecannabis.github.io/menu/ — three Fire TV sticks show it with #left = Vapes,
#center = Prerolls, #right = Flower. A fourth TV in the lounge shows lounge.html (full menu by category,
deal slides, ticker) from the same data. The page re-reads `data.json` every 3 minutes, so a push is all
it takes for the TVs to change. This run keeps it in step with Flowhub.

Flowhub is READ ONLY in this job: never create or change deals, products, prices or inventory.

## 1. Get the repo
Call `add_repo` (owner `greenapplecannabis`, repo `menu`, access `push`) and clone it as that tool says
(`git clone --depth 1 https://github.com/greenapplecannabis/menu <dir>`). Work inside the clone.
Files: `index.html` + `lounge.html` + `data.json` (published, generated), `img/` (product photos), `kit/` (this runbook,
`template.html` (wall), `lounge.html` (lounge TV template), `data.json` = the source data, `render.py`, `agg.py`).

## 2. Read Flowhub (Flowhub tools only)
- `get_own_active_user` first (store: Green Apple Cannabis).
- `manage_inventory` list per category; save each raw result to a file:
  Flower 1009137d-354a-40c4-be74-a7e0473513a7 · Preroll b4e924aa-2e41-445e-9ad3-0470bdf3a1e9 ·
  Vapes fa65853e-c899-45d8-998e-3c06d3a24e70 · Concentrates 9e1725d4-0433-4736-8827-49b9aade175c ·
  Edibles 3c7af524-ddff-4991-8cfb-56cc7ad58a45 (MN cannabis-derived edibles only; not the hemp "THC Edibles")
- `kit/agg.py`: `from agg import agg; agg(path)` gives in-stock variants (room "For Sale", q>0) with
  name, variant, brand, price (cents, pre-tax), THC.
- THC fallback: the batch's "Total % THC" is often left blank at check-in while the product page has
  "% THC". `from agg import missing_thc; missing_thc(path)` lists the products with no batch THC; for each,
  call `manage_products` get (return_fields `id`, `fields { name value }`, `variants { fields { name value } }`)
  and save the raw result to a file, then call `agg(path, [those files])` to fill THC from the product page.
- Strain type: `manage_products` list per category (same category IDs; `limit` 500; return_fields `id`,
  `name`, `brand`, `variants { fields { name value } }`) and save each raw result to a file. If a result
  comes back inline instead of as a saved file, write a small JSON `{productId: "<Strain Species value>"}`
  for the in-stock products instead. Pass these as `agg(path, product_files, species_files)`: each item
  then has `type` = the menu type from the variant field "Strain Species" (Indica → Indica, Sativa →
  Sativa, 50/50 → Hybrid, Indica-dom → Indica Dom. Hybrid, Sativa-dom → Sativa Dom. Hybrid), or None.
- `manage_deals` list: the deals that are active today.

## 3. Update kit/data.json
Items: `{n: strain name, b: brand, t: "Indica|Sativa|Hybrid|Indica Dom. Hybrid|Sativa Dom. Hybrid", thc: number,
fl: "Taste • Taste • Taste", ef: "Feel • Feel • Feel", img: "img/<file>", chip: short label or null
(e.g. "2-PACK", "1G CART", "1G DISPOSABLE", "HASH ROSIN DISPOSABLE"), badge: e.g. "40% OFF" or null,
sizes: [{l: label e.g. "3.5g" / "2-Pack 1.5g", p: price cents, s: sale price cents or null}]}`.
Sections: flower (flower jars/bags), prerolls, vapes (vapes + concentrates), edibles (lounge TV only).
Edibles items use the same shape, but `t` may be "" when the description gives no type, `thc` is null, and
`dose` = e.g. "200mg · 10mg each" from the description; size label e.g. "20 ct"; `fl`/`ef` may be "". Keep the existing order;
put new items where they fit alphabetically.

Rules, in order:
1. **Sold out** (no For Sale stock) → remove that size; remove the item when no sizes are left.
2. **Price** → `p` = Flowhub price. If an active deal covers the product, `s` = discounted price
   (round to whole cents) and `badge` = "NN% OFF"; otherwise `s` = null and `badge` = null.
   **Batch-only deals** (criteria limited to specific Reg IDs / batches, e.g. "35% OFF Purple Octane 3.5g –
   Best buy date: 12/8/2026"): such a deal counts only while one of its batches still has For Sale stock
   (q>0). While it counts, it sets that size's price and the badge names the size (e.g. "35% OFF 3.5G").
   Once its batches are sold out, ignore it and fall back to any product-wide deal for that size (e.g.
   back to 20% OFF Purple Octane), as if the batch-only deal had ended.
   **Quantity deals** (minimum quantity 2 or more, e.g. "1g Vapes: 15% OFF 2 or More", "NoCoast 100mg Gummies -
   2 for $55", "25% Off 4-pack"): never put them in `s`; the single-item price stays. Show them in the ticker, and for
   NoCoast 100mg gummies use badge "2 FOR $55" (with `s` null) while that deal is active, else null.
   When "10% OFF 1g Vapes" and "15% OFF 2 or More" are both active, 1g carts/disposables get the 10% price and badge
   "10% OFF", with one ticker line for both. These two deals do not add together.
   **Fixed-price deals** (e.g. "Turtle Taffy 3.5g - $33"): `s` = that price, badge "NOW $33". "Runtz & Fight Club 3.5g - $40" (through Dec 31, 2026):
   `s` = 4000 on the 3.5g size only, badge "$40 EIGHTHS". "Minny Grown Preroll 2-Packs - 2 for $38" (Dec 27-31, 2026) is a
   quantity deal: on those days only, badge "2 FOR $38" with `s` null, plus one ticker line.
   "New Year's: 15% OFF Variety Packs & Mixers" (THC drinks, Dec 30-31, 2026 only): ticker line only, removed after Dec 31.
   "Guava Ounce - 4 x 7g for $280" is a quantity deal: while it is active and at least 4 Guava 7g are in stock, badge "$280 OUNCE" on Guava with
   `s` null, plus one ticker line; otherwise remove both.
3. **New in-stock product** not on the menu → add it. Type (`t`) from Flowhub Strain Species (the `type`
   that `agg` gives); only when that is blank, from the description, else a web search. Taste/feel from
   the Flowhub description, else a quick web search of the strain, best effort, 3 words each. Image: reuse an existing
   `img/` file of the same product line (same brand + package style) if one fits; otherwise
   `img/placeholder.jpg`. Never invent prices or THC.
4. **THC** → `thc` = the THC that `agg` gives (batch first, then product page). Also fill in `thc` on an
   existing item whose `thc` is null once a value is available. Leave it null if Flowhub has none.
5. **Type** → when Flowhub Strain Species is set, `t` = that mapped value, on existing items too: correct
   any item whose `t` differs (Flowhub is the source of truth; the owner fixes types there). When Strain
   Species is blank, leave the existing `t` alone.
6. Skip samples, display units, $0 items, accessories, and non-cannabis products.
7. **Ticker** (`ticker` array, HTML allowed: `<b>NN% OFF</b> what`) → one line per active
   customer-facing deal, short and plain, like the existing lines. Remove lines for ended deals, including
   batch-only deals whose batches are sold out (rule 2). Keep the "OPEN New Year's Eve & New Year's Day"
   line through Jan 1, 2027 and remove it on the first run after that.
Change nothing else (layout, titles, wording of untouched items).
Report any type corrections in the summary (item: old → new). Keep the `theme` value exactly as it is
(e.g. "newyear", "holiday", "gta6", "green-wednesday" or ""); only the owner switches themes. Likewise keep `bezel` (the gap between TVs) as is,
keep `promo` as is (e.g. "newyear-2026" = the New Year Deals takeover on the wall and slide in the lounge; it hides itself after Dec 31, 2026 7pm),
and keep `splash` as is (e.g. "nocoast" = the NoCoast Rosin Gummies full-wall splash every ~5½ min; "" = off).

## 4. Render and publish (only if something changed)
- `python3 kit/render.py kit index.html` (validates the data, writes index.html and data.json).
- `git add -A && git commit -m "Menu update <date time>"` then
  `git -c push.negotiate=true push origin main`.
- If nothing changed, commit nothing.

## 5. Report
End with a 1–3 line summary: what was added / removed / repriced, or "no changes".
If anything failed, leave the live menu as it was and say what failed.
