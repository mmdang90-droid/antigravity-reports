# Implementation Specification & Architecture Plan: LEGO Doorbuster Deals Hunt
**Edition:** January 1, 2027 (New Year's Day / Post-Holiday Transition & Jan 1 Release Wave)  
**Author:** Dedicated Planner (Architect & Spec Owner — 5-Agent Engineering & Verification Workflow)  
**Deliverable File:** `plan_spec.md`  
**Sign-off:** `PLANNER_APPROVED: YES`  

---

## 1. System Mission & Scope

On **January 1, 2027**, the LEGO retail landscape transitions abruptly from end-of-year clearance into the Q1 2027 product release cycle. This plan specifies the end-to-end data contracts, verification protocols, asset workflows, UI/UX requirements, and deployment pipelines necessary to produce:
1. `lego_doorbuster_deals_report.md` (canonical markdown report with Day-over-Day delta changelog).
2. `index.html` (interactive, photo-first storefront dashboard with zero external runtime dependencies).
3. `images/*.webp` (640x480 max bounding-box WebP asset collection with orphan purging).
4. `scratch/antigravity-reports/index.html` (parent Hub tile update).
5. Exact byte parity mirroring to `H:\My Drive\Antigravity\lego-doorbuster-deals\`.
6. Zero-prompt push to GitHub Pages `origin/main`.

---

## 2. Data Schema & Core Type Definitions

Every tracked deal must strictly adhere to the `DealRecord` data contract across Python ingestion scripts, markdown report generators, and client-side JavaScript renderers.

### 2.1 DealRecord JSON Schema
```typescript
interface DealRecord {
  id: number;                     // Unique integer identifier (e.g. 121, 48)
  set_num: string;                // Official LEGO set number / SKU (e.g. "30710", "40743", "2005289")
  name: string;                   // Official set title including theme prefix (e.g. "Technic: Skid-Steer Loader")
  theme: string;                  // Standardized theme (e.g. "Technic", "Botanicals", "Icons", "Star Wars")
  piece_count: number;            // Total piece count (e.g. 52, 433)
  canonical_msrp: number;         // Official LEGO.com / Brickset MSRP in USD (e.g. 39.99)
  cash_price: number;             // Direct cash purchase price before payment stacks (e.g. 19.99)
  stacked_price: number;          // Net price after verified stacked discounts (e.g. Target Circle 5% RedCard)
  cash_discount_pct: number;      // Cash discount percentage: round((1 - cash_price / canonical_msrp) * 100, 1)
  stacked_discount_pct: number;   // Stacked discount percentage: round((1 - stacked_price / canonical_msrp) * 100, 1)
  price_per_piece: number;        // Cents per piece: round((stacked_price / piece_count) * 100, 1)
  channel: string;                // Primary retail channel label (e.g. "LEGO.com (Official)", "Amazon.com (1P)", "Target (1P)")
  primary_url: string;            // Direct canonical URL to the primary deal
  secondary_url?: string;         // Optional direct canonical URL to price-matched alternative (e.g. Target url2)
  secondary_price?: number;       // Optional alternative retailer price (e.g. 27.99)
  secondary_channel?: string;     // Optional alternative retailer label (e.g. "Target")
  image_url: string;              // Local relative path: "images/<set_num>.webp"
  status: "active" | "backorder" | "oos_purged" | "price_bounced";
  tier: 1 | 2;                    // 1: Doorbuster (>=35% cash or >=40% stack); 2: Must-Buy (25.0%-34.9%)
  tags: string[];                 // Array of badges: ["Retiring", "Retired", "Exclusive", "Dual-Verified", "New Jan 1"]
  deal_type: "retail_1p" | "p2p_verified" | "bundle";
  retiring: boolean;              // True if set was scheduled for Dec 31, 2026 retirement cliff
  retired: boolean;               // True if set is already past official retirement
  notes: string;                  // Operational notes (e.g. "Backordered ships Jan 15", "PayPal G&S verified")
}
```

---

## 3. The 4-Gate Audit Rules (Anti-Trap Architecture)

To eliminate false discounts, ghost inventory, 3P marketplace scalpers, and tracking URL leaks, every deal must pass all four gates without exception:

### Gate 1: Canonical MSRP Enforcement
- **Rule:** MSRP must match the official LEGO.com / Brickset database MSRP.
- **Trap Defense:** Reject inflated retailer strike-through prices (e.g. Target listing a $34.99 set as "reg $55.99", Staples third-party inflated anchors, or marked-up secondary listings).
- **Secondary Market Exception:** For verified out-of-production retired sets on `r/Legomarket`, compare against verified BrickLink 6-month average market value (clearly labeled as `$XX–$YY mkt`).

### Gate 2: Mathematical Discount Floor (≥25.0%)
- **Rule:** 
  $$\text{Cash Discount \%} = \left(1 - \frac{\text{Cash Price}}{\text{Canonical MSRP}}\right) \times 100 \ge 25.0\%$$
- **Tier 1:** Cash discount $\ge 35.0\%$ OR verified payment stack discount $\ge 40.0\%$.
- **Tier 2:** Cash discount $25.0\% \le \text{Discount} < 35.0\%$, OR retired/retiring sets meeting $\ge 25.0\%$.
- **Trap Defense:** Reject standard 20.0% manufacturer sales, mail-in rebates, non-cash store coupons, or "spend $50 get $10 gift card" conditional deals unless converted to verified net cash floor.

### Gate 3: Live 1P Direct Inventory or Protected Community Trade
- **Rule:** The merchant of record must be verified first-party direct:
  - `Sold by Amazon.com` (1P)
  - `Target.com` (1P)
  - `Walmart.com` (`sellerId == "WALMART"`, 1P)
  - `LEGO.com` (`canAddToBag: true` or official backorder)
  - `Best Buy` (1P)
  - `SCHEELS` (1P `InStock`)
  - `Costco` (1P member/online pricing)
  - `r/Legomarket` (Condition: Factory Sealed, Payment: PayPal Goods & Services only)
- **Trap Defense:** Strictly purge any deal flipped to 3P marketplace sellers (`Toysanity`, `Amarazon`, `Kings Leather`, `Exclusive Toy Store`) or in-store-only unverified YMMV clearance.

### Gate 4: Clean Canonical URLs (Zero Redirect Leakage)
- **Rule:** Clean URLs only:
  - LEGO: `https://www.lego.com/en-us/product/<slug>-<set_id>`
  - Amazon: `https://www.amazon.com/dp/<ASIN>`
  - Target: `https://www.target.com/p/-/<tcin>`
  - Walmart: `https://www.walmart.com/ip/<slug>/<id>`
  - Best Buy: `https://www.bestbuy.com/product/<slug>/<sku>`
  - SCHEELS: `https://www.scheels.com/p/<sku>/`
  - Costco: `https://www.costco.com/p/-/<slug>/<id>`
- **Trap Defense:** Pre-commit regex scan: ZERO occurrences of `vertexaisearch`, `grounding-api-redirect`, `clickserve`, `affil`, or tracking redirect wrappers.

---

## 4. Jan 1, 2027 Re-Validation & Deal Hunt Execution Plan

### 4.1 Carried-Over Deal Re-Validation (79 Dec 31 Deals)
The Builder must execute a concurrent Python verification script (`revalidate_baseline.py`) targeting the 79 deals carried over from December 31, 2026:
1. **LEGO.com Sets (32 baseline sets):**
   - Probe SSR `__APOLLO_STATE__` / GraphQL endpoint.
   - Detect expiration of End-of-Year clearance: if price reverted from 30%–50% back to MSRP, or status changed to `OUT_OF_STOCK` / `RETIRED_PRODUCT` with `canAddToBag: false`, mark as `PURGED_PRICE_BOUNCE` or `PURGED_OOS`.
   - Update GWP association: Dec 31 `40777` GWP ended at midnight; verify whether cart qualifies for Jan 1 `50029` Ticket Booth GWP ($200+).
2. **Amazon 1P Sets (27 primary + 8 secondary):**
   - Check buybox seller (`merchant_id` / `Sold by Amazon.com`). If flipped to 3P scalper, purge immediately.
   - Check live price: if price matched Target/Walmart and bounced post-midnight, record delta.
3. **Target 1P Sets (7 primary + 5 secondary):**
   - Probe Target Redsky API (`pdp_client_v1`). Verify `is_sold_by_target: true` and active TCIN inventory.
   - Maintain 5% Circle Card calculation: $\text{Stacked Price} = \text{Cash Price} \times 0.95$.
4. **Walmart 1P Sets (6 primary + 3 secondary):**
   - Verify `sellerId == "WALMART"`. Purge any SKU captured by 3P sellers.
5. **Specialty & P2P (SCHEELS, Best Buy, Costco, r/Legomarket):**
   - Verify Best Buy `30710` ($2.49) clearance status.
   - Check SCHEELS `43262` ($44.99) and `77076` ($41.99).
   - Confirm Costco `#2005289` ($159.97).
   - Verify Reddit `r/Legomarket` post `1xybriz` status (mark any sold sets as inactive).

### 4.2 Jan 1, 2027 Multi-Channel Hunt Pipeline
The Builder must search for and integrate new New Year doorbusters:
1. **New Jan 1 Wave Price Matches:** Amazon and Walmart traditionally price-cut select new Jan 1 release sets on day one (e.g. City, Friends, Speed Champions, Star Wars).
2. **LEGO.com Official New Promotions:**
   - **`50029` LEGO Icons Ticket Booth GWP:** Document qualification threshold ($200+ purchase across all themes).
   - Note delayed status of `50038` and `50028` to prevent false promotion claims.
3. **Target Post-Holiday Reset:** Scan for in-stock clearance markdowns transitioning to 30%–50% off holiday seasonal sets.
4. **OfferUp / Local Safe-Trade Guidelines:** Provide pre-filtered OfferUp metro links (<=$65% MSRP ceiling, police station / bank lobby safe-trade zone instructions).

### 4.3 Day-over-Day Tracking Structure
The generated report must feature a prominent, structured section:
`## Day-over-Day Tracking (Dec 31, 2026 → Jan 1, 2027)`
- **Total Tracked Deals:** Previous (79) vs. Current (TBD).
- **Newly Added Deals:** Itemized table with Set #, Name, Channel, Price, % Off.
- **Price-Adjusted / Flipped Deals:** Itemized table with Set #, Old Price, New Price, Reason.
- **Purged Deals:** Itemized table with Set #, Name, Channel, Reason (e.g., "Price bounced to MSRP", "3P Seller Flip", "Sold Out").

---

## 5. WebP Asset Management & Image Pipeline Specification

All product images must be hosted locally to ensure zero layout shift, ultra-fast load times, and resilience against external CDN changes.

### 5.1 Asset Specifications
- **Directory:** `images/` within `lego-doorbuster-deals/`.
- **Naming Convention:** `<set_num>.webp` (e.g. `images/30710.webp`, `images/40743.webp`).
- **Resolution:** Maximum bounding box of $640 \times 480\text{ px}$.
- **Aspect Ratio:** Preserved native set box aspect ratio using Lanczos resampling.
- **Format:** WebP, `quality=82`, lossless=false, method=6.
- **File Size Target:** 10 KB to 35 KB per image (directory total $< 2.5\text{ MB}$).

### 5.2 Python Pipeline (`sync_assets.py`)
```python
# Pipeline Logic Flow:
# 1. Collect all active set_num from verified DealRecord list.
# 2. For each set_num:
#    a. If images/<set_num>.webp exists and os.path.getsize > 1024 bytes -> SKIP (Cache Hit).
#    b. Else download from official CDN (https://images.brickset.com/sets/images/<set_num>-1.jpg or LEGO CDN).
#    c. Open with PIL.Image, resize using Image.Resampling.LANCZOS preserving aspect ratio within 640x480.
#    d. Save to images/<set_num>.webp with quality=82.
# 3. Orphan Purge:
#    a. List all files in images/*.webp.
#    b. Any file not in the active set_num list -> os.remove(file).
```
- **Concurrency:** Implement via `concurrent.futures.ThreadPoolExecutor(max_workers=10)` to finish sync within $< 5$ seconds.

---

## 6. Interactive Dashboard & Hub Engineering Specification

The dashboard must deliver an enterprise-grade, photo-first storefront experience across desktop and mobile devices.

### 6.1 Core Architectural Principles
- **Single-File Zero-Dependency Architecture:** Self-contained `index.html` with vanilla modern ES6+ JavaScript and embedded CSS. Zero external script libraries, zero npm dependencies.
- **Theme Persistence & FOUC Elimination:**
  Early inline `<script>` in `<head>` before any stylesheet or DOM elements:
  ```html
  <script>
    try {
      var u = new URLSearchParams(location.search).get("theme");
      document.querySelector('meta[name="color-scheme"]').content = 
        (u === "light" || u === "dark") ? u : (localStorage.getItem("color-scheme") ?? "light dark");
    } catch(e) {}
  </script>
  ```
  Theme toggle button toggles `meta[name="color-scheme"]` between `light` and `dark`, persisting to `localStorage`.

### 6.2 Responsive CSS Grid & Layout Defense
- **CSS Grid Children:** Every card container and grid child must declare `min-width: 0;` to prevent flex/grid blowout on small viewports.
- **Image Aspect Ratio Defense:**
  ```css
  img.card-img {
    width: 100%;
    height: auto;
    aspect-ratio: 4 / 3;
    object-fit: contain;
    border-radius: 10px;
    display: block;
  }
  ```
- **Mobile Ergonomics (390px Viewport):**
  - Page must pass: `document.documentElement.scrollWidth <= window.innerWidth`.
  - All interactive tap targets (buttons, filter pills, modal close) $\ge 44 \times 44\text{ px}$.
  - Search and filter controls must wrap gracefully without horizontal scrollbars.

### 6.3 Interactive Components & Features
1. **Spotlight Strip:** Top visual carousel of top 4 highest-discount doorbusters (e.g. 50% clearance gems).
2. **Filter Pills:** Instant client-side filtering by:
   - All Deals, Tier 1 Doorbusters (≥35% / ≥40% stack), Tier 2 Must-Buys (25%–34%), Retiring/Retired, LEGO.com, Amazon 1P, Target 1P, Walmart 1P, Under $20, Under $50.
3. **Search Bar:** Real-time debounced filtering across Set #, Title, Theme, and Channel.
4. **Sorting:** Dropdown to sort by: Discount % (High to Low), Price (Low to High), Price (High to Low), Piece Count, Price-per-Piece.
5. **Interactive Quick-View Modal (`<dialog>`):**
   - Large WebP rendering, canonical MSRP vs Cash Price vs Stacked Price, discount badges, piece count, price-per-piece, official retail links (Primary and Secondary), and copy-deal button.
6. **Stack Calculator:** Numeric input allowing users to test additional custom discounts (e.g. Target RedCard 5%, Cash Back 2%, VIP Points). Numeric inputs must be guarded via `Math.max(0, +el.value || 0)`.
7. **Audit Log Table:** Complete collapsed `<details>` table listing all verified deals with exact verification timestamps and gate compliance status.

### 6.4 Hub Update Specification (`scratch/antigravity-reports/index.html`)
The LEGO card in the parent hub must be updated:
- **Date Tag:** Update from `Dec 31, 2026 • 5-Agent Verified • 79 Deals • EOY Finale` to `Jan 1, 2027 • 5-Agent Verified • [N] Deals • New Year Wave`.
- **Mosaic Preview:** Update `<img>` tags if top doorbuster IDs changed.
- **Description:** Update description text summarizing the Jan 1 transition, newly active GWPs (`50029`), and top doorbuster discounts.

---

## 7. Dual Mirroring & Deployment Specification

To respect environment sandboxing and prevent cloud storage corruption, follow this exact deployment sequence:

```mermaid
sequenceDiagram
    autonumber
    participant Builder as Builder Subagent
    participant Scratch as Scratch Workspace (C:\...\scratch\antigravity-reports)
    participant Drive as Google Drive (H:\My Drive\Antigravity)
    participant Git as GitHub Remote (origin/main)
    participant QA as web-design-qa-director

    Note over Builder,Scratch: Step 1: Implementation
    Builder->>Scratch: Generate lego_doorbuster_deals_report.md
    Builder->>Scratch: Generate index.html & sync images/*.webp
    Builder->>Scratch: Update Hub index.html

    Note over Builder,Drive: Step 2: Drive Mirroring (Direct Python I/O)
    Builder->>Drive: Write H:\...\lego-doorbuster-deals\ deliverables
    Builder->>Drive: Verify exact byte-for-byte parity

    Note over Builder,Git: Step 3: Git Commit & Push
    Builder->>Scratch: git add .
    Builder->>Scratch: git commit -m "feat(lego): update doorbuster deals for Jan 1 2027 New Year"
    Builder->>Git: git push origin main

    Note over QA,Git: Step 4: Visual & Technical QA Gate
    QA->>Scratch: Capture Headless Chrome Screenshots (Light, Dark, Mobile 390px, Hub)
    QA->>Scratch: Audit 100% of URLs for HTTP 200 & zero redirects
    QA-->>Builder: DESIGN_QA_APPROVED & LINK_CHECKER_APPROVED
```

### 7.1 Drive Mirroring Protocol
- **Prohibition:** NEVER run shell commands (`Copy-Item`, `robocopy`) to `H:\My Drive` (triggers sandbox permission errors).
- **Prohibition:** NEVER place a `.git` repository inside `H:\My Drive` (triggers file-lock corruption).
- **Required Method:** Use Python script or standard file writing to read from local scratch and write directly to `H:\My Drive\Antigravity\lego-doorbuster-deals\`.
- **Parity Check:** Script must iterate all destination files and assert `os.path.getsize(src) == os.path.getsize(dst)`.

---

## 8. Role-by-Role Acceptance Criteria & Verification Checklist

### 8.1 For the Builder (Engineer & Implementer)
- [ ] Run `revalidate_baseline.py` against all 79 Dec 31 deals. Record all price reversions, OOS drop-offs, and 3P flips.
- [ ] Hunt new Jan 1 wave deals across LEGO.com, Amazon 1P, Target 1P, Walmart 1P, Best Buy, SCHEELS, Costco, r/Legomarket.
- [ ] Strictly enforce 4-Gate Audit (MSRP, ≥25% floor, 1P direct / PayPal G&S, clean URLs).
- [ ] Execute `sync_assets.py` to ensure 100% of active deals have 640x480 WebP images in `images/`, and purge all orphaned images.
- [ ] Generate comprehensive `lego_doorbuster_deals_report.md` including Day-over-Day delta changelog.
- [ ] Generate modern, responsive `index.html` with theme script in `<head>`, CSS Grid `min-width: 0`, and `<dialog>` modals.
- [ ] Update parent Hub `scratch/antigravity-reports/index.html` with Jan 1 metadata.
- [ ] Mirror all files to `H:\My Drive\Antigravity\lego-doorbuster-deals\` via Python and verify byte parity.
- [ ] Stage, commit, and push to `origin/main` on local git repository.
- [ ] Sign off with `BUILDER_APPROVED: YES`.

### 8.2 For the Critic (Holistic Quality & Architecture Critic)
- [ ] Verify that every deal in the report and dashboard satisfies Gate 1 (Canonical MSRP) and Gate 2 (≥25.0% discount floor).
- [ ] Verify that zero 3P marketplace scalpers (`Toysanity`, `Amarazon`, `Kings Leather`) exist in the dataset.
- [ ] Verify that promotional GWPs (`50029` Ticket Booth at $200+) are accurately stated and delayed GWPs (`50028`, `50038`) are noted as inactive.
- [ ] Verify that Day-over-Day changes between Dec 31 and Jan 1 are thoroughly documented.
- [ ] Return `CRITIC_APPROVED: YES` or `CRITIC_APPROVED: NO` with exact required corrections.

### 8.3 For the Detail Inspector (Micro-Detail & Technical Verification)
- [ ] Perform regex scan across all generated markdown and HTML files to confirm ZERO occurrences of `vertexaisearch` or `grounding-api-redirect`.
- [ ] Verify using headless Chrome / CDP emulation that on a `390px` mobile viewport, `document.documentElement.scrollWidth <= window.innerWidth` (no horizontal overflow).
- [ ] Verify that all image paths `images/<set_num>.webp` exist, are non-empty, and load cleanly.
- [ ] Verify both `?theme=light` and `?theme=dark` query params render properly with high visual contrast.
- [ ] Return `DETAIL_INSPECTOR_APPROVED: YES` or `DETAIL_INSPECTOR_APPROVED: NO`.

### 8.4 For the Post-Website Design & Link QA Director
- [ ] Capture and visually inspect real headless Chrome screenshots across Desktop Light (`1440px`), Desktop Dark (`1440px`), Mobile (`390px`), and Hub view.
- [ ] Verify 100% of live page links and asset URLs return HTTP 200 with zero redirect chains.
- [ ] Return `DESIGN_QA_APPROVED: YES` and `LINK_CHECKER_APPROVED: YES`.

---

## 9. Final Sign-Off & Handoff

This specification represents a complete, mathematically rigorous, and trap-resistant implementation blueprint for the January 1, 2027 LEGO Doorbuster Deals Hunt.

```
=============================================================
PLAN SPECIFICATION COMPLETE & APPROVED
TARGET DATE: JANUARY 1, 2027 (NEW YEAR'S DAY)
DATA SCHEMA: DealRecord Strict Specification
AUDIT GATES: 4-Gate Trap-Resistant Standard Defined
PIPELINES SPECIFIED: Re-validation, Deal Hunt, WebP Asset Sync,
                     Responsive ES6 Dashboard, Hub Sync, Drive Mirroring
ACCEPTANCE CHECKLIST: Builder, Critic, Detail Inspector, QA Director
PLANNER_APPROVED: YES
=============================================================
```
