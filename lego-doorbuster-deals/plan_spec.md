# Implementation Specification & Acceptance Checklist: LEGO Doorbuster Deals Hunt

> **Edition:** January 2, 2027 (Day 2 of New Year Retail Reset & Post-EOY Clearance Shakeout)  
> **Author:** Dedicated Planner (Architect & Spec Owner — 5-Agent Engineering & Verification Workflow)  
> **Deliverable File:** `plan_spec.md`  
> **Status:** `SPEC_READY` *(Final `PLANNER_APPROVED: YES` issued only after Step 5 Final Audit)*

---

## 1. System Mission & Deliverables Scope

On **January 2, 2027**, the LEGO retail landscape undergoes a sharp post-holiday contraction: LEGO.com End-of-Year clearance drops from 32 active sets (`>=25%` off) to **16 active sets**, while Amazon, Walmart, and Best Buy experience rapid price reversions and 3P buybox takeovers. Simultaneously, fresh Jan 2 drops (`11216`, `10698`, `42208`, `11202`, `77037`, `77058`, `10448`) and channel flips (`11514` → Target/Walmart, `10425` → Amazon) emerge, and live LEGO.com US promo inspection confirms **`50029` Ticket Booth GWP ($200+)** is active while **`50038` Parakeets** and **`50028` Year of the Goat** are **not live in the US**.

The Builder must produce and verify the following deliverables in `C:\Users\mmmmm\.gemini\antigravity\scratch\antigravity-reports\`:
1. `lego-doorbuster-deals/jan2_deals.json` — Canonical, 4-Gate validated JSON dataset for January 2, 2027.
2. `lego-doorbuster-deals/lego_doorbuster_deals_report.md` — Canonical Markdown report with `## Day-over-Day Tracking (Jan 1 → Jan 2, 2027)` delta tables and full Audit Log.
3. `lego-doorbuster-deals/index.html` — Single-file, zero-dependency, photo-first interactive dashboard.
4. `lego-doorbuster-deals/images/*.webp` — `640×480` max bounding-box WebP image collection with 1:1 DOM parity and strict orphan deletion.
5. `index.html` (Parent Hub at `scratch/antigravity-reports/index.html`) — Updated LEGO Doorbuster Deals card metadata and summary.
6. **Google Drive Mirror:** `H:\My Drive\Antigravity\lego-doorbuster-deals\` synchronized with 100% byte parity and orphan cleanup via Python/`write_file` I/O.
7. **GitHub Pages Publish:** Committed and pushed to `origin/main` in `scratch/antigravity-reports`, followed by `web-design-qa-director` visual & link verification.

---

## 2. Exact `DealRecord` JSON Schema & Tier Rules

Every record in `jan2_deals.json` and the embedded `const DEALS = [...]` array in `lego-doorbuster-deals/index.html` **must** conform to the exact field names and types already expected by the dashboard's `render()`, `formatDealMetrics()`, `openDetail()`, and `renderNewToday()` functions:

```typescript
interface DealRecord {
  id: number;                   // Unique integer identifier (preserve existing IDs for carried-over deals)
  tier: 1 | 2;                  // 1: Doorbuster (pct >= 35.0 OR sPct >= 40.0); 2: Must-Buy (25.0–34.9% cash & <40.0% stack)
  ch: "LEGO.com" | "Amazon" | "Target" | "Walmart" | "Best Buy" | "SCHEELS" | "Costco" | "Reddit";
  cat: string;                  // Wave/category badge context (e.g. "New Jan 2 Amazon/WM 1P Drop", "LEGO.com EOY 50% (Retiring)")
  name: string;                 // Official set title with theme prefix (e.g. "Bluey: Grannies with Bingo and Bluey")
  num: string;                  // Official LEGO set # or bundle SKU (e.g. "11216", "2005289")
  imgs: string[];               // Relative paths: ["./images/<num>.webp"] or ["./images/75646.webp", "./images/75643.webp"]
  msrp: number;                 // Canonical LEGO.com / Brickset MSRP in USD (or 75.0 for 77013 with isMkt: true)
  price: number;                // Verified 1P upfront cash price (USD)
  sPrice: number;               // Verified net stacked price (e.g. price * 0.95 for Target Circle 5%; else equals price)
  pct: number;                  // round((1 - price / msrp) * 100, 1) — must be >= 25.0 (except 77013 isMkt)
  sPct: number;                 // round((1 - sPrice / msrp) * 100, 1)
  pcs: number;                  // Official piece count (> 0)
  cpp: number;                  // round((price * 100) / pcs, 1) — cash cents per piece
  sCpp: number;                 // round((sPrice * 100) / pcs, 1) — stacked cents per piece
  seller: string;               // Merchant of record (e.g. "Amazon.com (1P)", "Target (1P) / Walmart ($8.09)")
  stock: string;                // Live stock state (e.g. "Online In-Stock (Prime)", "Online & Pickup In-Stock", "Backorder (Bag OK)")
  ret: boolean;                 // true if retiring/retired; false otherwise
  url: string;                  // Clean canonical primary URL (Gate 4 compliant)
  url2?: string;                // Optional clean canonical secondary URL (only if live & >=25% or verified 1P match)
  lbl2?: string;                // Optional secondary button label (e.g. "Walmart $8.09", "Amazon $95.00")
  why: string;                  // Concise verification proof, Jan 2 probe context, and value rationale
  risk: string;                 // Shipping threshold, pickup caveat, or dynamic pricing warning
  newToday: boolean;            // true ONLY for newly added or restored Jan 2, 2027 deals; false for all carried-over deals
  newKind?: "New" | "Restored"; // Required when newToday === true ("New" for first-time Jan 2 adds; "Restored" for returning sets)
  gwp?: boolean;                // Optional: true for LEGO.com deals eligible toward 50029 Ticket Booth GWP ($200+)
  gwpLbl?: string;              // Optional: e.g. "50029 Eligible" when gwp === true
  isMkt?: boolean;              // Optional: true ONLY for retired secondary-market benchmarks (77013)
}
```

### 2.1 Tier Classification & Rounding Rules
- **Tier 1 (Doorbusters):** `pct >= 35.0` OR `sPct >= 40.0`.
- **Tier 2 (Must-Buys / Retiring / Retired P2P):** `25.0 <= pct < 35.0` AND `sPct < 40.0`.
- **Target Circle 5% Stack:** For Target 1P primaries, `sPrice = round(price * 0.95, 2)` and `sPct = round((1 - sPrice / msrp) * 100, 1)`.
- **Retired Market Benchmark Exception (`77013`):** Keep `msrp: 75.0`, `isMkt: true`, `pct: 30.1` (vs `$60` low BrickLink market), `sPct: 44.1` (vs `$75` high market) so `formatDealMetrics()` renders `$60–$75 mkt` and `-30–44% MKT`.

---

## 3. The 4-Gate Audit Rules (Anti-Trap Enforcement)

Every deal in `jan2_deals.json`, `lego_doorbuster_deals_report.md`, and `index.html` must pass all 4 gates via deterministic Python validation before writing outputs:

1. **Gate 1 — Canonical MSRP Enforcement:**
   - `msrp` must equal official LEGO.com / Brickset US MSRP. Reject inflated retailer strike-through anchors (e.g., Staples fake anchors).
   - Exception: `77013` (retired P2P) uses verified `$60–$75 mkt` benchmark.
2. **Gate 2 — Mathematical Discount Floor (`>= 25.0%`):**
   - `round((1 - price / msrp) * 100, 1) >= 25.0` (or `isMkt === true`).
   - Strictly reject 20% manufacturer sales, sub-25% traps (`77082` at 24.8%, `75408` at 24.3%, `75423` WM 1P `$71.99` = 20.0%, `72537` WM 1P `$55.95` = 20.1%, `77264` WM 1P `$47.95` = 20.1%, `75433` WM 1P `$55.99` = 20.0%, `10300` WM 1P `$170.00` = 15.0%), and unverified `rewards=null` Walmart Cash claims.
3. **Gate 3 — Live 1P Direct Inventory or Protected P2P:**
   - **LEGO.com:** `E_AVAILABLE` or `G_BACKORDER` with `canAddToBag: true`. Exclude `K_SOLD_OUT` and all merch/gear/keychains/books/apparel (`5005xxx`–`5010xxx`, `854xxx`, Nike apparel `5010243–5010259`).
   - **Amazon.com:** `mkt=False` (`Sold by Amazon.com` 1P). Reject `NO_BUYBOX` and 3P FBA sellers.
   - **Walmart.com:** Live `__NEXT_DATA__` `sellerId == "F55CDC31AB754BB68FE0B39041159D63"` (`Walmart.com`) and `IN_STOCK`. Reject all `EXTERNAL` 3P sellers (`Kinslor Tech & Collectibles`, `JMAV Deals`, `Roger Rogers`, `Amarazon`, `Quick Plus Shop`, `Pelican Bricks`, `SNL Bricks`, `Toysanity`, `Stage2 Enterprise`, `Datalogistix`, `Rockystone Electronics`).
   - **Target / Best Buy / SCHEELS / Costco:** Verified 1P stock (`InStock` / cartable online or verified pickup). Reject warehouse-only YMMV (`72423`) and single baseplates (`10460`).
   - **r/Legomarket:** Sealed condition + PayPal Goods & Services only (`1xybriz`: `71459`, `77013`, `75684` confirmed unsold).
4. **Gate 4 — Clean Canonical URLs (Zero Redirect Leakage):**
   - Allowed domain patterns only:
     - `https://www.lego.com/en-us/product/<slug>-<set_id>`
     - `https://www.amazon.com/dp/<ASIN>`
     - `https://www.target.com/p/<slug>/-/A-<tcin>` or `https://www.target.com/p/-/<tcin>`
     - `https://www.walmart.com/ip/<slug>/<id>`
     - `https://www.bestbuy.com/product/<slug>/<sku>`
     - `https://www.scheels.com/p/<sku>/`
     - `https://www.costco.com/p/-/<slug>/<id>`
     - `https://www.reddit.com/r/Legomarket/comments/<id>/...`
   - **Zero Tolerance Regex Scan:** ZERO occurrences across `jan2_deals.json`, `lego_doorbuster_deals_report.md`, `index.html`, and hub `index.html` of: `vertexaisearch`, `grounding-api-redirect`, `clickserve`, `affil`, `?tag=`, `&tag=`, `utm_`.

---

## 4. Exact January 2, 2027 Day-over-Day Disposition Checklist

Baseline from `jan1_deals.json`: **79 deals** (`52` retained + `2` channel flips + `25` purged = **79 accounted for**).

### 4.1 Purged Carried-Over Deals (25 Deals — Remove from Dataset & Delete `.webp`)
Every one of these 25 deals must be removed from `jan2_deals.json` / `DEALS`, removed from `#tab-calc` if present, and documented in `## Day-over-Day Tracking (Jan 1 → Jan 2, 2027)` + Audit Log:

1. **LEGO.com Sold Out (8):** `40569` ($10.49), `40817` ($10.49), `40883` ($13.99), `40749` ($17.49), `40925` ($27.99), `42241` ($45.49), `80065` ($62.99), `43260` ($13.99 — `K_SOLD_OUT` `canAddToBag: false`).
2. **LEGO.com Reverted to MSRP / <25% (7):** `10466` ($39.99, 0%), `40864` ($29.99, 0%), `21591` ($59.99, 0%), `42701` ($64.99, 0%), `75647` (LEGO $69.99 / WM $56.00 = 20.0%), `75690` (LEGO $69.99 / WM $63.27 = 9.6%), `40867` ($19.99, 0%).
3. **Walmart 3P Seller Flips & 1P Reversion (3):** `76295` (3P `Kinslor Tech & Collectibles` $61.50), `31377` (3P `JMAV Deals` $15.80), `10309` (WM 1P bounced $35.00 → $39.95 = 20.1%).
4. **Amazon Reversions & Off-Brickset P1–P4 Drops (7):** `75420` ($32.00 = 20.0%), `77245` ($21.55 = 20.0%), `75428` (WM $129.39 = 7.6%), `71441` (WM $54.95), `11034` ($34.99 = 0%), `76997` (AMZ $75.45 / WM $54.99), `77050` (WM $69.00 = 8.0%).

### 4.2 Channel Flips (2 Carried-Over Deals Retained on New 1P Primary)
- **`11514` (Botanicals: Cosmos Flowers, MSRP $14.99, 171 pcs):**
  - Dropped off Amazon Brickset P1–P4. Flip primary to **Target (1P) `$7.89` / `$7.50` Circle (50.0% stacked)** + add **Walmart.com 1P `url2` `$8.09`** (46.0% off, verified live `__NEXT_DATA__` `IN_STOCK`). Keep `tier: 1`, `newToday: false`.
  - *Builder Live Check:* Verify Target `$7.89` (`A-95046229`) via `firecrawl-scrape` / `firecrawl-shop` before finalizing; if Target reverted, promote Walmart 1P `$8.09` (`46.0%`) to primary!
- **`10425` (DUPLO: Train Tunnel & Tracks, MSRP $19.99, 20 pcs):**
  - Reverted to `$19.99` on LEGO.com. Flip primary to **Amazon.com (1P) `$13.99` (`30.0%`, `B0CV2BFY68`)** per Brickset P1 `mkt=False` + Brickfact Jan 2. Keep `tier: 2`, `newToday: false`, remove LEGO.com `url`.

### 4.3 Retained Carried-Over Deals (52 Deals) & Required `url2` / Live Checks
- **All 52 surviving deals** must have `newToday: false` (clearing any stale flags) and updated Jan 2 verification notes.
- **LEGO.com (16 active `E_AVAILABLE` `canAddToBag: true`):**
  - Tier 1 (8): `40884` ($12.49 / 50.0%), `43033` ($12.49 / 50.0%), `40743` ($19.99 / 50.0%; check Target `url2` `$27.99`), `10353` ($39.99 / 50.0%), `40879` ($23.99 / 40.0%), `10450` ($26.99 / 40.0%), `43258` ($59.99 / 40.0%), `10345` ($65.99 / 40.0%).
  - Tier 2 (8): `40725` ($10.49 / 30.0%), `40816` ($13.99 / 30.0%), `42679` ($13.99 / 30.0% + Amazon 1P `url2` `$13.99`), `40924` ($17.49 / 30.0%), `31171` ($41.99 / 30.0% + Amazon 1P `url2` `$41.99`), `76470` ($55.99 / 30.0%), `80118` ($62.99 / 30.0%), `10461` ($62.99 / 30.0%).
  - *Cleanup:* Remove all stale `40777 Train GWP` references in `why`/`risk`/`stock` and replace with `50029 Ticket Booth GWP ($200+)` (`gwp: true, gwpLbl: "50029 Eligible"`).
- **Amazon 1P (19 carried-over primaries):**
  - Tier 1 (4): `75403` ($62.99 / 37.0%), `43293` ($25.49 / 36.3% + Walmart 1P `url2` `$27.99`), `75448` ($9.59 / 36.0%), `60442` ($8.39 / 35.4%).
  - Tier 2 (15): `60483` ($6.59), `11508` ($9.89), `77258` ($18.49 + Target `url2` check), `42686` ($39.98), `76339` ($50.00 + Target `url2` check), `42694` ($10.49), `31173` ($12.59 + Target `url2` check), `43282` ($13.99 + WM 1P `url2` `$13.99`), `43287` ($34.99 + WM 1P `url2` `$34.99`), `11211` ($34.99), `43020` ($139.99), **`72154` ($209.99 — MUST REMOVE Best Buy `url2` `$224.99` which reverted to `$299.99`!)**, `43277` ($35.98), `21277` ($39.98), `77259` ($20.99).
- **Target 1P (7 carried-over primaries — MUST live-check via `firecrawl-scrape` / `firecrawl-shop` due to Redsky `435`):**
  - Tier 1 (4): `75422` ($39.49 / $37.52 Circle + Amazon `url2` `$39.49`), `75643` ($39.99 / $37.99 Circle + Amazon `url2` `$39.97`), `40524` ($8.99 / $8.54 Circle), **`75446` ($80.99 / $76.94 Circle — UPDATE Amazon `url2` `$80.99 → $95.00` [26.9% off] per Brickset P1!)**.
  - Tier 2 (3): `75427` ($111.99 / $106.39 Circle + Amazon `url2` `$111.99`), `31376` ($6.99 / $6.64 Circle), `60455` ($7.29 / $6.93 Circle).
  - *Action:* Run `firecrawl-scrape` / `firecrawl-shop` on Target PDPs (`75422`, `75643`, `40524`, `75446`, `75427`, `31376`, `60455`, `11514`) to confirm live prices/stock; if any Target primary reverted `<25%` or OOS while its `url2` holds `>=25%`, flip primary or purge accordingly.
- **Walmart 1P (3 carried-over primaries):** `42204` ($32.54 / 45.8%), `77079` ($12.59 / 30.0% + Amazon `url2` `$12.59`), `11510` ($35.00 / 30.0%).
- **SCHEELS 1P (2):** `43262` ($44.99 / 35.7%), **`77076` ($41.99 / 35.4% — ADD Amazon 1P `url2` `https://www.amazon.com/dp/B0DRW49G7P` at `$48.74` [`Amazon $48.74`])**.
- **Best Buy (1):** `30710` ($2.49 / 50.1%).
- **Costco (1):** `#2005289` ($159.97 / 36.0%).
- **Reddit `r/Legomarket` (3):** `71459` ($41.95), `77013` ($41.95), `75684` ($62.68).

### 4.4 New / Restored Jan 2 Candidates & Live Verification Checklist
All confirmed additions get `newToday: true` and `newKind: "New"` or `"Restored"`:

| Set # | Name | Canonical MSRP | Expected Cash / Stack | % Off | Pcs | Primary / `url2` Verification Required |
|---|---|---:|---:|---:|---:|---|
| `11216` | Bluey: Grannies with Bingo and Bluey | $14.99 | **$9.88** *(check Target `$9.59`)* | 34.1% | 80 | **Amazon 1P** (`B0G2T25FMG`) + **Walmart 1P** (`18658671523`) verified; check Target `$9.59` (`$9.11` Circle = 39.2%) via `firecrawl-scrape`. `newKind: "New"` |
| `10698` | Classic: Large Creative Brick Box | $59.99 | **$39.99** | 33.3% | 790 | **Walmart 1P** (`40996357`) verified `IN_STOCK` + Amazon 1P `B00NHQF6MG` `$39.99`. `newKind: "Restored"` |
| `42208` | Technic: Aston Martin Valkyrie | $64.99 | **$48.74** | 25.0% | 707 | **Amazon 1P** (`B0DRW4GYPC`, Brickset P1 `mkt=False`) + verify Best Buy `$48.74` `url2` via `firecrawl-scrape`. `newKind: "Restored"` |
| `11202` | Bluey's Beach & Family Car Trip | $29.99 | **$22.49** | 25.0% | 133 | **Amazon 1P** (`B0DRW7Y7SV`, Brickset P1 `mkt=False`) + Target/Best Buy `$22.49` corroboration. `newKind: "New"` |
| `77037` | Horizon: Aloy & Varl vs. Shell-Walker | $44.99 | **$33.74** | 25.0% | 768 | **Amazon 1P** (`B0DHLHC8WN`, Brickset P1 `mkt=False`) + Best Buy `$33.74` corroboration. `newKind: "Restored"` |
| `77058` | Animal Crossing: Goldie's Cosy House | $22.99 | **$17.24** | 25.0% | 149 | **Amazon 1P** (`B0DRW6PHRQ`, Brickset P1 `mkt=False`) + Best Buy/Walmart `$17.24` corroboration. `newKind: "New"` |
| `10448` | DUPLO: 3in1 Animals on Wheels | $39.99 | **$29.99** | 25.0% | 58 | **Amazon 1P** (`B0DRW5DBY3`, `sold_by_amz: true`) + Best Buy `$29.99`. `newKind: "Restored"` |
| `10696` | *(Caution)* Classic Medium Creative Brick Box | $34.99 | *$21.49 / $24.99?* | *28.6–38.6%?* | 484 | **Verify live via `firecrawl-scrape` / `firecrawl-shop`** on Amazon (`B00NHQFA1I`) & Walmart (`40996356`). Include ONLY if `Amazon.com` or `Walmart.com` 1P buybox is live `>=25.0%`; otherwise log as rejected/unverified. |

- **Additional Jan 2 Channel Sweep:** Run targeted `firecrawl-search` / `search_web` checks across **Barnes & Noble, Macy's, Kohl's, Zavvi, `r/Legomarket`, and OfferUp** to capture any newly launched Jan 2 `>=25%` 1P deals or confirm zero active promo codes (logging rejected sub-25% / OOS / 3P traps in the Audit Log).

---

## 5. GWP & Promo Calculator Accuracy Spec (Critical Correction)

Live Jan 2 `__NEXT_DATA__` inspection of `lego.com/en-us/page/lego-offers-promotions` proved that yesterday's dashboard and report contained an inaccurate US GWP claim for `50038`. The Builder **must** enforce the following corrections across `lego_doorbuster_deals_report.md`, `index.html`, and parent hub `index.html`:

1. **`50029` LEGO Icons Ticket Booth GWP (237 pcs, $24.99 ARV) — LIVE in US:**
   - Threshold: **$200+ across any themes**, active **Jan 1–10, 2027**.
2. **`50038` Creator Parakeets on Floral Branch & `50028` Year of the Goat — NOT LIVE in US:**
   - Remove `gwp160`, `$160 50038 GWP` progress marker, and `"50038 Parakeets Unlocked!"` text from `calcStack()`, the KPI strip (`50029 ($200+) & 50038 ($160+) Live Jan 1` → `50029 ($200+ Any Theme) • Jan 1–10`), the `#tab-calc` alert box, the `#tab-promos` Promo Matrix, and the `renderNewToday()` empty-state text.
   - Clearly document in the Promo Matrix / Report that `50038` and `50028` are **delayed / not active in the US** as of January 2, 2027.
3. **Sync `#tab-calc` `.cset` Checklist to ONLY the 16 Live LEGO.com Sets:**
   - **Remove purged/flipped sets from `#tab-calc`:** `42701`, `42241`, `40569`, `40817`, `21591`, `10425`, `43260`.
   - **Include ONLY the 16 live `E_AVAILABLE` `>=25%` LEGO.com sets:** `10353` ($39.99), `40743` ($19.99), `40884` ($12.49), `43033` ($12.49), `10345` ($65.99), `43258` ($59.99), `40879` ($23.99), `10450` ($26.99), `80118` ($62.99), `42679` ($13.99), `31171` ($41.99), `76470` ($55.99), `40816` ($13.99), `40924` ($17.49), `40725` ($10.49), and `10461` ($62.99).

---

## 6. WebP `640×480` Asset Sync & Orphan Deletion Spec

- **Format & Bounds:** WebP (`quality=82`, `method=6`), resized with `PIL.Image.Resampling.LANCZOS` preserving aspect ratio inside a maximum `640×480 px` bounding box. Minimum valid file size `> 1024` bytes.
- **Purge 25 Dropped Deals' `.webp`s:**
  - Delete: `40569.webp`, `40817.webp`, `40883.webp`, `40749.webp`, `40925.webp`, `42241.webp`, `80065.webp`, `43260.webp`, `10466.webp`, `40864.webp`, `21591.webp`, `42701.webp`, `75647.webp`, `75690.webp`, `40867.webp`, `76295.webp`, `31377.webp`, `10309.webp`, `75420.webp`, `77245.webp`, `75428.webp`, `71441.webp`, `11034.webp`, `76997.webp`, `77050.webp`.
  - **CRITICAL RETENTION RULE:** **KEEP `75646.webp` and `75643.webp`** (Costco `#2005289` bundle uses both in its 2-image mosaic, and `75643` is an active Target deal!).
- **Purge Unused GWP `.webp`s:**
  - Delete: `40777.webp`, `50028.webp`, `50038.webp`.
  - **KEEP:** `50029.webp` (referenced in `#tab-calc`).
- **Download & Verify New Jan 2 `.webp`s:**
  - Fetch official Brickset/LEGO CDN box art via `ThreadPoolExecutor` for `11216.webp`, `10698.webp`, `42208.webp`, `11202.webp`, `77037.webp`, `77058.webp`, `10448.webp` (plus `10696.webp` or any other newly verified Jan 2 set if included).
- **1:1 Parity Assertion:**
  - `set(os.listdir("images")) == {basename(img) for d in jan2_deals for img in d["imgs"]} | {"50029.webp"}`. Zero orphans, zero broken links.

---

## 7. Dashboard (`index.html`) & Parent Hub UI/UX Requirements

### 7.1 `lego-doorbuster-deals/index.html`
- **Theme & Zero FOUC:** Preserve early inline `<script>` in `<head>` supporting `?theme=light|dark` query param + `localStorage.getItem("color-scheme")`, plus `meta[name="color-scheme"]` and toggle button.
- **Responsive Layout & Image Framing:**
  - `min-width: 0` on all CSS Grid and Flex children (`.card`, `.controls > *`, `.row > *`, `.calc-grid > *`, `.nt-grid`, `.brand > div`, `.btn-go`).
  - `width: 100%; height: auto; aspect-ratio: 4 / 3; object-fit: contain;` on `.stage-btn img`, `.nt-stage img`, `.spot-img`.
  - Mobile (`390px` viewport): `document.documentElement.scrollWidth <= window.innerWidth` (0px horizontal overflow); tap targets `>= 44×44 px` where interactive controls wrap cleanly.
- **Interactive Controls & Shared Formatter:**
  - Search (`#q` + `#qClr`), Tier select (`#tierF`), Sort select (`#sortF`: `% Off`, `Price`, `¢/Piece`, `MSRP`), Stacked Prices checkbox (`#stackChk`), Channel Pills (`#chPills`, dynamically showing `"New Today (N)"` when `hasNT` is true), Cards/Table toggle, Saved Watchlist (`#savedNavBtn` + `localStorage` `"legoSavedDeals"`).
  - Native `<dialog id="dealDlg">` Quick-View modal with `closedby="any"` + fallback backdrop click close.
  - `formatDealMetrics(d, st)` single shared formatter across Card, Table, New Today, and Modal.
  - Numeric input clamping via `clampInput(id)` (`Math.max(0, Number.isFinite(raw) ? raw : 0)`) on `#tab-calc` and `#mcOut` inputs.
- **Jan 2 Content Updates:**
  - Update `<title>`, header subtitle (`January 2, 2027 • 5-Agent & Link-Checker Verified • Post-EOY Shakeout`), Top-3 Spotlight (`30710`, `40743`, `10353` — or highest verified Jan 2 discounts), KPI cards (exact deal count, Tier 1/Tier 2 breakdown, Jan 2 Transition, `50029` Ticket Booth `$200+`), Tab labels (`Deals Explorer (N)`, `Jan 2 Promos & 50029 GWP`, `Audit Log (M)`), `.new-today` header (`✨ Jan 2 New Year Wave`), Promo Matrix (`Active Jan 2, 2027`), Audit Log table (`#tab-rejected` with Jan 2 entries prepended at the top), and Footer (`Verified January 2, 2027`).

### 7.2 Parent Hub (`scratch/antigravity-reports/index.html`)
- Update the LEGO Doorbuster Deals card:
  - **Tag:** `Jan 2, 2027 • 5-Agent Verified • [N] Deals • Post-EOY Shakeout`
  - **Mosaic:** Keep `./lego-doorbuster-deals/images/30710.webp`, `40743.webp`, `10353.webp`, `11514.webp` (verify all 4 remain active deals!).
  - **Description:** Summarize exact Jan 2 verified count, peak 50.1% / 50.0% discounts, LEGO.com EOY shakeout (`32 → 16` active sets), `50029` Ticket Booth GWP ($200+, Jan 1–10), channel flips (`11514` Target/WM, `10425` Amazon), and new Jan 2 drops (`11216`, `10698`, etc.).

---

## 8. Drive Mirroring, Git Publish & QA Verification Criteria

1. **Drive Mirroring (`H:\My Drive\Antigravity\lego-doorbuster-deals\`):**
   - **Prohibited:** NEVER use PowerShell `Copy-Item`/`robocopy` to `H:\My Drive`, and NEVER initialize `.git` inside `H:\My Drive`.
   - **Required:** Use Python binary file I/O (or `write_file`) to mirror `index.html`, `lego_doorbuster_deals_report.md`, `jan2_deals.json`, `research_brief.md`, `plan_spec.md`, and `images/*.webp` to `H:\My Drive\Antigravity\lego-doorbuster-deals\`.
   - **Orphan Cleanup on Drive:** Remove any stale `.webp` files in `H:\My Drive\Antigravity\lego-doorbuster-deals\images\` not present in local `images/`.
   - **Byte Parity Check:** Assert `os.path.getsize(src) == os.path.getsize(dst)` across 100% of mirrored files.
2. **GitHub Pages Publish:**
   - Stage, commit, and push `scratch/antigravity-reports` to `origin/main` cleanly (`git status` clean after push).
3. **Post-Website Design & Link QA Director Gate (`web-design-qa-director`):**
   - Inspect real headless Chrome CDP screenshots across **Desktop Light (`1440px`)**, **Desktop Dark (`1440px`)**, **Mobile (`390px`)**, and **Hub (`1440px`)**.
   - Assert `scrollWidth <= innerWidth` on `390px`, `naturalWidth > 0` across 100% of rendered `.webp` images, zero console/runtime errors, and working interactive `<dialog>`, filters, and calculators.
   - Audit 100% of external/internal links (`target="_blank" rel="noopener noreferrer"`, zero redirect proxies, zero 404s) until `DESIGN_QA_APPROVED: YES` and `LINK_CHECKER_APPROVED: YES`.

---

## 9. Role-by-Role Acceptance Checklist

### Builder (`BUILDER_APPROVED: YES`)
- [ ] Verify all Target `435`-blocked primaries (`75422`, `75643`, `40524`, `75446`, `75427`, `31376`, `60455`, `11514`, `11216`) + `10696` + `42208` live via `firecrawl-scrape` / `firecrawl-shop` / `search_web`, plus B&N, Macy's, Kohl's, Zavvi, `r/Legomarket`.
- [ ] Build `jan2_deals.json` conforming strictly to Section 2 (`DealRecord`) and Section 3 (4-Gate rules), accounting for all 79 Jan 1 deals (52 retained, 2 flipped, 25 purged) + verified Jan 2 additions (`newToday: true`).
- [ ] Remove `72154` Best Buy `url2`, update `75446` Amazon `url2` (`$95.00`), add `77076` Amazon `url2` (`$48.74`), update `11514` & `10425` primaries, and clean stale `40777` text on LEGO.com deals.
- [ ] Fix `50038` / `50028` GWP accuracy (remove `$160` `50038` unlock logic from `#tab-calc` and banners; keep `$200+` `50029` live) and sync `#tab-calc` `.cset` checkboxes to ONLY the 16 live LEGO.com sets.
- [ ] Sync `images/*.webp` (`640×480`, `quality=82`): purge all 25 dropped sets (keeping `75646.webp` & `75643.webp`), purge `40777.webp`/`50028.webp`/`50038.webp`, keep `50029.webp`, download & verify new Jan 2 `.webp`s with 1:1 parity.
- [ ] Write `lego_doorbuster_deals_report.md` (with `## Day-over-Day Tracking (Jan 1 → Jan 2, 2027)`), `lego-doorbuster-deals/index.html`, and update hub `scratch/antigravity-reports/index.html`.
- [ ] Mirror deliverables + `images/*.webp` to `H:\My Drive\Antigravity\lego-doorbuster-deals\` with 100% byte parity and push `origin/main`.

### Critic & Detail Inspector (`CRITIC_APPROVED: YES` & `DETAIL_INSPECTOR_APPROVED: YES`)
- [ ] Verify 100% mathematical accuracy (`>= 25.0%` floor, Tier 1/2 split), 1P seller authenticity, and zero 3P/YMMV/merch leaks.
- [ ] Verify zero occurrences of `vertexaisearch`, `grounding-api-redirect`, `clickserve`, `?tag=`, `utm_` across JSON, Markdown, and HTML.
- [ ] Verify `50029` ($200+) live vs `50038`/`50028` delayed US status and exact 16-set calculator alignment.
- [ ] Verify `?theme=light` & `?theme=dark`, `390px` mobile `scrollWidth <= innerWidth`, `naturalWidth > 0` on all `.webp`s, Drive byte parity, and `git push` state.

### Final Planner Audit (`PLANNER_APPROVED: YES`)
- [ ] Independently verify all built deliverables against every item in this `plan_spec.md` after Critic & Detail Inspector sign off.

---

```text
=============================================================
IMPLEMENTATION SPECIFICATION READY (JANUARY 2, 2027)
BASELINE RECONCILIATION: 79 Jan 1 Deals (52 Retained, 2 Flipped, 25 Purged)
NEW CANDIDATES TO VERIFY/INCLUDE: 11216, 10698, 42208, 11202, 77037, 77058, 10448 (+ 10696 check)
GWP SPEC: 50029 ($200+) LIVE | 50038 & 50028 NOT LIVE IN US
STATUS: SPEC_READY
=============================================================
```
