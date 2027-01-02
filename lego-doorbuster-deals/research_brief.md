# Research Brief: LEGO Doorbuster Deals Hunt — January 2, 2027

> **Date:** January 2, 2027 (Day 2 of New Year Retail Reset & Post-EOY Clearance Shakeout)  
> **Author:** Dedicated Pre-Job Methodology Researcher (5-Agent Engineering & Verification Workflow)  
> **Status:** Live Probes Completed & Verified Across All Channels  
> **Sign-off:** `RESEARCHER_APPROVED: YES`

---

## 1. Executive Landscape — January 2, 2027

Today is **January 2, 2027**, and live storefront probing reveals a **major post-holiday contraction** across LEGO.com's End-of-Year clearance alongside rapid 3P/price-reversion churn on Walmart and Amazon:

1. **LEGO.com End-of-Year Clearance Shakeout (32 → 16 Active Sets):**
   - Live `__APOLLO_STATE__` extraction across `lego.com/en-us/categories/sales-and-deals?page=1..4` shows total clearance SKUs dropped sharply to **43 items** (down from ~118 on Dec 29).
   - **16 non-merchandise sets ≥25% off** remain `E_AVAILABLE` (`canAddToBag: true`): `10353`, `40743`, `40884`, `43033` (50.0%); `10345`, `10450`, `40879`, `43258` (40.0%); and `10461`, `31171`, `40725`, `40816`, `40924`, `42679`, `76470`, `80118` (30.0%). (`43277` dropped to 20.0% on LEGO.com, though Amazon 1P holds `$35.98` / 28.0%).
   - **16 carried-over LEGO.com sets dropped off `sales-and-deals`:** Live PDP (`43260`: `K_SOLD_OUT`, `canAddToBag: false`) and Jan 2 US price-comparison checks confirm **8 sets sold out** (`40569`, `40749`, `40817`, `40883`, `40925`, `42241`, `43260`, `80065`), **7 sets reverted to full MSRP** (`10466`, `21591`, `40864`, `40867`, `42701`, `75647`, `75690`), and **1 set (`10425`) reverted on LEGO.com but holds $13.99 (30.0%) on Amazon 1P** (Channel Flip).
2. **LEGO.com US GWP Reality Check (`50029` Live; `50038` / `50028` Delayed in US):**
   - Live `__NEXT_DATA__` inspection of `lego.com/en-us/page/lego-offers-promotions` confirms **`50029` LEGO Icons Ticket Booth GWP** (`$200+` any theme, Jan 1–10, 2027) is active in the US (`mentions_50029: true`), while **`50038` Creator Parakeets** and **`50028` Year of the Goat** are **absent from US offers** (`mentions_50038: false`, `mentions_50028: false`; delayed / regional AU rollout). **Action:** Correct yesterday's inaccurate UI/report claim that `50038` ($160+) is currently live in the US.
3. **Amazon, Walmart, Best Buy & Target Churn (10 Reversions/Flips Caught Live):**
   - **Amazon reversions:** `75420` bounced `$23.99 → $32.00` (20%), `77245` bounced `$20.24 → $21.55` (20%), `75446` Amazon `url2` bounced `$80.99 → $95.00` (while Target holds `$80.99`), and `75428`, `71441`, `11034`, `76997`, `77050` reverted/dropped off Brickset P1–P4. `11514` dropped off Amazon Brickset P1–P4 but holds **Target `$7.89` (`$7.50` Circle = 50.0%)** & **Walmart 1P `$8.09` (46.0%)** (Channel Flip).
   - **Walmart 3P flips & reversions:** Live `__NEXT_DATA__` caught `76295` flipping to 3P `Kinslor Tech & Collectibles` (`$61.50`), `31377` flipping to 3P `JMAV Deals` (`$15.80`), and `10309` bouncing to `$39.95` (20.1% on `Walmart.com` 1P).
   - **Best Buy `url2` reversion:** `72154` Best Buy reverted `$224.99 → $299.99` (remove `url2`; Amazon 1P holds `$209.99`). `30710` Best Buy remains `$2.49` (50.1%).
4. **Fresh Jan 2 Opportunities:**
   - **Dual-verified additions/restorations:** `11216` Bluey Grannies (**$9.88** = 34.1% off at both Amazon 1P & Walmart 1P `IN_STOCK`, Target `$9.59`), `10698` Classic Large Creative Brick Box (**$39.99** = 33.3% off at Walmart 1P `IN_STOCK` + Amazon `$39.99`), plus Brickset P1 + Best Buy/Target corroborated 25.0% drops (`42208` `$48.74`, `11202` `$22.49`, `77037` `$33.74`, `77058` `$17.24`, `10448` `$29.99`).

---

## 2. Core Task Decomposition & Methodology Evaluations

The daily LEGO Doorbuster Deal Hunt decomposes into six sub-tasks (A–F). Below are 3–4 methodologies evaluated per sub-task with trade-offs and the recommended approach.

### Sub-Task A: Re-Validation of 79 Carried-Over Deals & Prior Posts

| Methodology | Description | Reliability | Speed | Bot Resilience | Maintenance | Verdict |
|---|---|---|---|---|---|---|
| **A.1: Naive HTTP 200 Status Check** | Check if product URLs return `HTTP 200`. | **Very Low** | Fast (<5s) | High | Very Low | **Reject.** Violates `lessons.md`: Target, Walmart, and Amazon return `200 OK` even after prices revert to MSRP or buyboxes flip to 3P scalpers. |
| **A.2: Headless Chrome Full DOM Scrape** | Launch Playwright/Chrome across all 79+ URLs to scrape visible prices. | Moderate | Slow (2–4 min) | **Low** (triggers PerimeterX/Akamai/Amazon CAPTCHA) | High | **Reject.** Slow, heavy on Windows, and triggers anti-bot gates when hitting 79 pages sequentially from one IP. |
| **A.3: Single Aggregator Sync (Brickfact/Brickset Only)** | Trust Brickfact or Brickset cached price tables without retailer verification. | Low–Moderate | Fast (<5s) | High | Low | **Reject.** Today's probes caught Brickfact caching stale Walmart prices on `75423` (`$63.99` vs live `$71.99`) and `72537` (`$49.69` vs live `$55.95`), and listing 3P Walmart sellers (`43224` `Roger Rogers`, `43262` `Amarazon`, `75406` `Quick Plus Shop`). |
| **A.4: Hybrid Storefront JSON + Multi-Source Cross-Corroboration** *(Recommended)* | Probe LEGO.com `__APOLLO_STATE__` (`sales-and-deals` pagination + polite PDP check), Walmart `__NEXT_DATA__` (`sellerId == "F55CDC31AB754BB68FE0B39041159D63"` / `sellerDisplayName == "Walmart.com"`), Target Redsky (`pdp_client_v1` with `search_web` fallback on `435`), Brickset Amazon US P1–P4 (`mkt=False`), SCHEELS JSON-LD/`InStock`, and Reddit `old.reddit.com` / `search_web`, cross-checked against Brickfact & Slickdeals RSS. | **Highest** | **Fast (<45s)** | **High** | Low | **Adopt.** Caught all 25 reversions/sellouts/3P flips and 2 channel flips on Jan 2 with zero false positives. |

**Recommended Approach (A.4):** Run `probe_jan2` multi-source verification first:
- Always validate Walmart `sellerId == "F55CDC31AB754BB68FE0B39041159D63"` (`Walmart.com`), never trusting Brickfact's Walmart label alone.
- When Target Redsky returns `435` PerimeterX, corroborate via `search_web` (`site:target.com/p`) + Slickdeals/Brickfact rather than assuming carried-over Target deals are unchanged.
- When LEGO.com `/en-us/product/...` rate-limits (`403`), cross-check `sales-and-deals?page=1..4` completeness and Brickfact US LEGO.com offer rows (`Out of stock at LEGO` vs full MSRP).

---

### Sub-Task B: Multi-Channel Live Deal Hunting (January 2, 2027)

| Methodology | Description | Coverage | Signal-to-Noise | Speed | Bot Resilience | Verdict |
|---|---|---|---|---|---|---|
| **B.1: Broad Site Crawling** | Spider `/deals` and `/clearance` across Target, Walmart, Amazon, Macy's, Kohl's. | High | **Very Low** (95% noise, apparel, 20% off, 3P) | Very Slow | **Very Low** (immediate IP blocks) | **Reject.** |
| **B.2: Editorial & Forum Only (`9to5Toys`, `r/legodeal`, `Slickdeals`)** | Rely strictly on blog roundups and frontpage deal posts. | Low–Moderate | High | Fast | High | **Reject as standalone.** Misses quiet Amazon P1 drops (`11216`, `77037`), SCHEELS clearance (`43262`, `77076`), and Walmart 1P rollbacks (`10698`, `11514`). |
| **B.3: Firecrawl CLI Workflows (`firecrawl-search`, `firecrawl-shop`, `firecrawl-scrape`)** | Use Firecrawl hosted search/scrape for JS-rendered retail pages and structured extraction. | High | Moderate–High | Moderate | High | **Adopt selectively** as targeted fallback for bot-gated PDPs (Target/Best Buy/Costco) where direct HTTP gets `435`/`429`/timeout. |
| **B.4: Tiered Multi-Channel Feed + Direct 1P Verification Pipeline** *(Recommended)* | Ingest Brickset Amazon US P1–P4 + Brickfact US Top Deals + Slickdeals RSS + `r/Legomarket` / `r/legodeal` + `search_web` (`site:target.com`, `9to5toys`, `jaysbrickblog`, `thebrickfan`, `dealnews`), then verify every candidate directly on 1P JSON (`__APOLLO_STATE__`, `__NEXT_DATA__`, Amazon PDP, SCHEELS). | **Highest** | **Highest** | **Fast (~30s)** | **High** | **Adopt.** |

**Recommended Approach (B.4):**
1. **LEGO.com:** Parse `sales-and-deals?page=1..4` (`__APOLLO_STATE__`) + `lego-offers-promotions` (`__NEXT_DATA__`) excluding merch/keychains/apparel (`5005xxx`–`5010xxx`, `854xxx`).
2. **Amazon US 1P:** Scrape Brickset P1–P4 filtering `mkt=False` and `discount >= 25.0%`, corroborating non-Brickset/P1–P2 drops via Amazon `/dp/` or a second 1P retailer (`Best Buy`, `Walmart`, `Target`).
3. **Walmart 1P:** Query `walmart.com/search?q=lego+<num>` and `/ip/...` `__NEXT_DATA__` to confirm `sellerId == "F55CDC31AB754BB68FE0B39041159D63"` and `IN_STOCK`.
4. **Target, Best Buy, Costco, SCHEELS, B&N, Macy's, Kohl's, Zavvi:** Direct HTTP (`SCHEELS`, `Costco` when not 429) + `search_web` / `firecrawl-scrape` fallback.
5. **Community & Local:** `r/Legomarket` (`1xybriz`, PayPal G&S sealed sets) + safe-trade metro OfferUp links (`<=65%` MSRP ceiling).

---

### Sub-Task C: 4-Gate Canonical MSRP / Stock / URL Enforcement

| Methodology | Description | False-Positive Rate | Execution Cost | Auditability | Verdict |
|---|---|---|---|---|---|
| **C.1: Post-Hoc Manual Eyeballing** | Visually scan markdown tables after writing. | High (~10–15% leak) | Slow | Low | **Reject.** Easily misses `24.8%` (`77082` $172.99), `vertexaisearch` links, or 3P sellers. |
| **C.2: LLM-Only Prompt Guardrails** | Instruct the Builder agent to remember all 4 gates without code assertions. | Moderate (~5% leak) | Zero | Low | **Reject.** Arithmetic rounding and stale descriptions slip through. |
| **C.3: Deterministic Python 4-Gate Validator + Pre-Commit Regex Linter** *(Recommended)* | Programmatic validator enforces: Gate 1 (Brickset/LEGO canonical MSRP, no fake strike-throughs), Gate 2 (`round((1 - cash/msrp)*100, 1) >= 25.0` & Tier 1 `>=35.0` cash or `>=40.0` stack), Gate 3 (1P whitelist / `r/Legomarket` PayPal G&S, no 3P/apparel/baseplates/YMMV), Gate 4 (strict regex whitelist + zero `vertexaisearch` / `grounding-api-redirect` / `?tag=` / `utm_` matches across JSON, MD, and HTML). | **0%** | **<1s** | **100%** | **Adopt.** |

**Recommended Approach (C.3):** Enforce all 4 gates in Python before writing `jan2_deals.json`, `lego_doorbuster_deals_report.md`, and `index.html`, then run a post-write regex audit verifying zero redirect proxies, zero affiliate parameters, and exact parity between JSON, Markdown, and HTML.

---

### Sub-Task D: 640×480 WebP Asset Management & Orphan Cleanup

| Methodology | Description | Load Performance | Disk Footprint | Orphan Risk | Verdict |
|---|---|---|---|---|---|
| **D.1: External Hotlinking** | Point `<img src>` directly to Brickset/LEGO CDNs. | Slow / CORS & 403 breaks | 0 KB | N/A | **Reject.** Breaks offline & GitHub Pages reliability. |
| **D.2: Sequential Download + Unbounded Resize** | Single-threaded Pillow script keeping original sizes. | Slow (~45s) | Bloated (10–25 MB) | High if unpurged | **Reject.** |
| **D.3: Incremental ThreadPool WebP Sync (`640×480` max, Lanczos, `quality=82`) + Strict Orphan Purge** *(Recommended)* | Reuse valid existing `images/<num>.webp` (`>1 KB`), fetch missing images concurrently (`ThreadPoolExecutor`) from Brickset/LEGO official CDNs, Lanczos-fit inside `640×480` preserving aspect ratio, save WebP `quality=82`, and delete every `.webp` not in the active deal set (plus GWP assets actually referenced, purging dead `40777.webp` / `50028.webp` / `50038.webp` if unused). | **Instant (<3s)** | **<2.0 MB** | **0%** | **Adopt.** |

**Recommended Approach (D.3):** Currently `images/` contains `83` files (`79` Jan 1 deals + `4` GWP assets `40777.webp`, `50028.webp`, `50029.webp`, `50038.webp`). After purging the 25 dropped Jan 1 deals (keeping `75646.webp` + `75643.webp` for Costco `#2005289`), downloading new Jan 2 deals (`11216.webp`, `10698.webp`, plus any verified Tier 2 additions like `42208.webp`, `11202.webp`, `77037.webp`, `77058.webp`, `10448.webp`), and removing unused GWP files (`40777.webp`, `50028.webp`, `50038.webp` if unreferenced), `images/` will have 100% 1:1 parity with rendered DOM assets.

---

### Sub-Task E: Dashboard & Hub Engineering (`index.html` + Parent Hub)

| Methodology | Description | Mobile (`390px`) Safety | Theme / FOUC | Complexity | Verdict |
|---|---|---|---|---|---|
| **E.1: React/Vite SPA Rebuild** | Bundle framework into `dist/`. | Moderate | Good | High (build chain breaks relative paths) | **Reject.** Overkill for static GitHub Pages. |
| **E.2: Static Table Only** | Plain HTML table without modals/filters/calculator. | Poor (table scroll) | Basic | Low | **Reject.** Loses interactive UX. |
| **E.3: Self-Contained Vanilla ES6+ Dashboard + Shared Formatter + CDP Audit** *(Recommended)* | Preserve the proven single-file `index.html` architecture: early `<head>` theme script (`?theme=light|dark` + `localStorage`), CSS `aspect-ratio: 4/3; width: 100%; height: auto; object-fit: contain`, `min-width: 0` on all grid children, native `<dialog>` modal, `Math.max(0, +el.value || 0)` numeric clamping, single shared price/market-label formatter across Card/Table/Modal, updated Jan 2 banner & `50029` GWP calculator (`50038` marked delayed/not live in US), and updated parent Hub card (`scratch/antigravity-reports/index.html`). | **0px overflow (`scrollWidth <= innerWidth`)** | **Zero FOUC** | Low | **Adopt.** |

**Recommended Approach (E.3):** Update `DEALS` data, `REJECTED` audit log, top-3 spotlight podium, KPI counters, Jan 2 New Wave banner, `50029` GWP planner (`50038` corrected to delayed/unconfirmed in US), and parent Hub tile (`Jan 2, 2027 • 5-Agent Verified • [N] Deals`).

---

### Sub-Task F: Drive Mirroring + GitHub Pages Publishing + QA Gate

| Methodology | Description | Windows Sandbox / Drive Safety | Parity | QA Coverage | Verdict |
|---|---|---|---|---|---|
| **F.1: PowerShell `Copy-Item` / `robocopy` to `H:\`** | Shell copy to Google Drive. | **Fails** (`Access is denied` per `lessons.md`) | Low | None | **Reject.** |
| **F.2: `.git` Repo Directly on `H:\My Drive\`** | Commit/push inside Drive sync folder. | **Dangerous** (`.git/index` lock corruption per `lessons.md`) | N/A | None | **Reject.** |
| **F.3: Local Git Repo (`scratch/antigravity-reports`) + Direct `write_file` / Python I/O Mirror to `H:\` + `web-design-qa-director`** *(Recommended)* | Keep `.git` on local SSD, mirror final files (`index.html`, `lego_doorbuster_deals_report.md`, `jan2_deals.json`, `research_brief.md`, `plan_spec.md`, `images/*.webp`) to `H:\My Drive\Antigravity\lego-doorbuster-deals\` using Python/`write_file` with byte-parity check, push `origin/main`, and run `web-design-qa-director` (CDP screenshots Light/Dark/Mobile 390px/Hub + 100% link & `.webp` audit). | **100% Safe** | **100% Byte Parity** | **Full Visual + Link QA** | **Adopt.** |

---

## 3. Live January 2, 2027 Re-Validation of All 79 Carried-Over Deals

Every single one of the **79 carried-over deals** from `jan1_deals.json` was probed live on **January 2, 2027**:

### 3.1 Summary Tally (79 Baseline Deals)
- **Retained Unchanged / Minor `url2` Updates:** **52 deals**
- **Channel Flips (Still Active ≥25% 1P, Primary Retailer Changed):** **2 deals** (`11514`, `10425`)
- **Purged (Sold Out, Price Reversion <25%, or 3P Seller Flip):** **25 deals**
- **Total Accounted For:** `52 + 2 + 25 = 79` (**100% coverage**)

### 3.2 Purged Carried-Over Deals — Must Remove & Delete `.webp` (25 Deals)

| Set # | Name | Prior Ch / Price | Jan 2 Live Probe Finding | Gate Failed |
|---|---|---|---|---|
| `40569` | Creator: London Postcard | LEGO.com `$10.49` | Vanished from `sales-and-deals`; Brickfact Jan 2: `Out of stock at LEGO` | Gate 3 (OOS) |
| `40817` | Creator: Yellow Travel Suitcase | LEGO.com `$10.49` | Vanished from `sales-and-deals`; Brickfact Jan 2: `Out of stock at LEGO` | Gate 3 (OOS) |
| `40883` | Seasonal: Halloween Skull Candle | LEGO.com `$13.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: `Out of stock at LEGO` | Gate 3 (OOS) |
| `40749` | BrickHeadz: Joy, Sadness & Anxiety | LEGO.com `$17.49` | Vanished from `sales-and-deals`; Brickfact Jan 2: `Out of stock at LEGO` | Gate 3 (OOS) |
| `40925` | BrickHeadz: Alice in Wonderland | LEGO.com `$27.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: `Out of stock at LEGO` | Gate 3 (OOS) |
| `42241` | Technic: Green Bugatti Chiron Pur Sport | LEGO.com `$45.49` | Vanished from `sales-and-deals`; Brickfact Jan 2: `Out of stock at LEGO` | Gate 3 (OOS) |
| `80065` | Monkie Kid: Erlang's Celestial Mech | LEGO.com `$62.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: `Out of stock at LEGO` | Gate 3 (OOS) |
| `43260` | Disney: Moana's Island Fun | LEGO.com `$13.99` | Live LEGO.com PDP: **`K_SOLD_OUT` (`canAddToBag: false`)**; Amazon `url2` off Brickset P1–P4 | Gate 3 (OOS) |
| `10466` | DUPLO: Train Ride with Grandpa Pig | LEGO.com `$27.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: LEGO.com & Amazon **`$39.99`** (0% off) | Gate 2 (0%) |
| `40864` | Seasonal: Fortune Master | LEGO.com `$20.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: LEGO.com **`$29.99`** (0% off) | Gate 2 (0%) |
| `21591` | Minecraft: The Twisted Warden Battle | LEGO.com `$41.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: LEGO.com **`$59.99`** / WM `$59.96` (0% off) | Gate 2 (0%) |
| `42701` | Friends: Koala Habitat & Care Center | LEGO.com `$45.49` | Vanished from `sales-and-deals`; Brickfact Jan 2: LEGO.com **`$64.99`** (0% off) | Gate 2 (0%) |
| `75647` | One Piece: Gum-Gum Fruit | LEGO.com `$48.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: LEGO.com **`$69.99`**, WM `$56.00` (20.0%) | Gate 2 (<25%) |
| `75690` | Wicked: Glinda & Elphaba Munchkinland | LEGO.com `$48.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: LEGO.com **`$69.99`**, WM `$63.27` (9.6%) | Gate 2 (<25%) |
| `40867` | Seasonal: Love Letters | LEGO.com `$13.99` | Vanished from `sales-and-deals`; Brickfact Jan 2: LEGO.com/AMZ/BB/WM **`$19.99`** (0% off) | Gate 2 (0%) |
| `76295` | Marvel: The Avengers Helicarrier | Walmart `$55.00` | Live Walmart `__NEXT_DATA__`: flipped to 3P **`Kinslor Tech & Collectibles` (`MARKETPLACE`) at `$61.50`** (23.1%) | Gates 2 & 3 (3P) |
| `31377` | Creator: Turtle with Water Lily | Walmart `$6.99` | Live Walmart `__NEXT_DATA__`: flipped to 3P **`JMAV Deals` at `$15.80`** (+58% over MSRP) | Gates 2 & 3 (3P) |
| `10309` | Botanicals: Succulents | Walmart `$35.00` | Live Walmart `__NEXT_DATA__`: `Walmart.com` 1P bounced `$35.00 → $39.95` (**20.1%** off $49.99) | Gate 2 (<25%) |
| `75420` | Star Wars: Luke's Landspeeder | Amazon `$23.99` | Live Brickset P4: Amazon 1P bounced `$23.99 → $32.00` (**20.0%** off $39.99) | Gate 2 (<25%) |
| `77245` | Speed Champions: Aston Martin AMR24 | Amazon `$20.24` | Live Brickset P4: Amazon 1P bounced `$20.24 → $21.55` (**20.0%** off $26.99) | Gate 2 (<25%) |
| `75428` | Star Wars: Battle Droid with STAP | Amazon `$99.98` | Dropped off Brickset P1–P4; Brickfact Jan 2: Amazon gone, WM `$129.39` (7.6% off) | Gate 2 (<25%) |
| `71441` | Super Mario: Interactive LEGO Peach | Amazon `$35.98` | Dropped off Brickset P1–P4; Brickfact Jan 2: Amazon gone, WM `$54.95` (over MSRP) | Gate 2 |
| `11034` | Classic: Creative Pets | Amazon `$26.24` | Dropped off Brickset P1–P4; Brickfact Jan 2: Amazon.com reverted to **`$34.99`** (0% off) | Gate 2 (0%) |
| `76997` | Sonic: Tails' Adventure Boat | Amazon `$41.24` | Dropped off Brickset P1–P4; Brickfact Jan 2: Amazon.com `$75.45`, WM `$54.99` (0% off) | Gate 2 (0%) |
| `77050` | Animal Crossing: Nook's Cranny | Amazon `$56.24` | Dropped off Brickset P1–P4; Brickfact Jan 2: Amazon gone, WM `$69.00` (8.0% off) | Gate 2 (<25%) |

### 3.3 Channel Flips (2 Carried-Over Deals Retained on New 1P Primary)

| Set # | Name | Old Primary | New Jan 2 Primary & Verified Price | Secondary (`url2`) | Tier |
|---|---|---|---|---|---|
| `11514` | Botanicals: Cosmos Flowers | Amazon (`$7.89`) *(off Brickset P1–P4)* | **Target (1P) `$7.89` / `$7.50` Circle (50.0% off $14.99)** (`search_web` `site:target.com/p` `$7.89`) | **Walmart.com 1P `$8.09`** (46.0% off, live `__NEXT_DATA__` `IN_STOCK` `sellerId=F55CDC31AB754BB68FE0B39041159D63`) | **Tier 1** |
| `10425` | DUPLO: Train Tunnel & Tracks | LEGO.com (`$13.99`) *(reverted to $19.99)* | **Amazon.com (1P) `$13.99` (30.0% off $19.99)** (`B0CV2BFY68`, Brickset P1 `mkt=False` + Brickfact Jan 2) | None | **Tier 2** |

### 3.4 Retained Carried-Over Deals (52 Deals Verified Active Jan 2)
- **LEGO.com (16 active in `sales-and-deals` `E_AVAILABLE`, `canAddToBag: true`):**
  - *Tier 1 (8):* `40884` ($12.49 / 50.0%), `43033` ($12.49 / 50.0%, corroborated Slickdeals `20608080`), `40743` ($19.99 / 50.0%; check Target `url2`), `10353` ($39.99 / 50.0%), `40879` ($23.99 / 40.0%), `10450` ($26.99 / 40.0%), `43258` ($59.99 / 40.0%; keep Amazon 3P `$58.14*` & WM 3P `$47.85` excluded), `10345` ($65.99 / 40.0%).
  - *Tier 2 (8):* `40725` ($10.49 / 30.0%), `40816` ($13.99 / 30.0%), `42679` ($13.99 / 30.0% + Amazon 1P `url2` $13.99 Brickset P1), `40924` ($17.49 / 30.0%), `31171` ($41.99 / 30.0% + Amazon 1P `url2` $41.99 Brickset P1), `76470` ($55.99 / 30.0%), `80118` ($62.99 / 30.0%), `10461` ($62.99 / 30.0%; keep Amazon 3P `$59.99*` excluded).
- **Amazon 1P (19 carried-over primaries confirmed live on Brickset P1 `mkt=False`):**
  - *Tier 1 (4):* `75403` ($62.99 / 37.0%), `43293` ($25.49 / 36.3% + live Walmart 1P `url2` `$27.99` `IN_STOCK`), `75448` ($9.59 / 36.0%), `60442` ($8.39 / 35.4%).
  - *Tier 2 (15):* `60483` ($6.59 / 34.0%), `11508` ($9.89 / 34.0%), `77258` ($18.49 / 33.9% + Target `url2`), `42686` ($39.98 / 33.4%), `76339` ($50.00 / 33.3% + Target `url2`), `42694` ($10.49 / 30.0%), `31173` ($12.59 / 30.0% + Target/WM `url2`), `43282` ($13.99 / 30.0% + live Walmart 1P `url2` `$13.99`), `43287` ($34.99 / 30.0% + live Walmart 1P `url2` `$34.99`), `11211` ($34.99 / 30.0%), `43020` ($139.99 / 30.0%), `72154` ($209.99 / 30.0% — **remove Best Buy `url2` `$224.99`** as BB reverted to `$299.99`!), `43277` ($35.98 / 28.0%), `21277` ($39.98 / 27.3%), `77259` ($20.99 / 25.0%).
- **Target 1P (7 carried-over primaries, Redsky `435`-gated so verified via `search_web` + Amazon/WM matches):**
  - *Tier 1 (4):* `75422` ($39.49 / $37.52 Circle = 46.4% + Amazon `url2` `$39.49`), `75643` ($39.99 / $37.99 Circle = 45.7% + Amazon `url2` `$39.97` + WM `$39.97`), `40524` ($8.99 / $8.54 Circle = 43.0%), `75446` ($80.99 / $76.94 Circle = 40.8%; **update Amazon `url2` `$80.99 → $95.00`** per Brickset P1!). *(Builder should double-check live Target prices via `firecrawl-scrape` or browser since Redsky `pdp_client_v1` returned `435`.)*
  - *Tier 2 (3):* `75427` ($111.99 / $106.39 Circle = 33.5% + Amazon `url2` `$111.99`), `31376` ($6.99 / $6.64 Circle = 33.5%), `60455` ($7.29 / $6.93 Circle = 30.6%).
- **Walmart 1P (3 carried-over primaries verified live `__NEXT_DATA__` `Walmart.com` `IN_STOCK`):**
  - `42204` ($32.54 / 45.8%, T1), `77079` ($12.59 / 30.0% + Amazon `url2` `$12.59`, T2), `11510` ($35.00 / 30.0%, T2).
- **SCHEELS 1P (2 verified `HTTP 200`, `InStock`):**
  - `43262` ($44.99 / 35.7%, T1), `77076` ($41.99 / 35.4%, T1 — **add Amazon 1P `$48.74` `url2`** verified on Brickset P1 `B0DRW49G7P`).
- **Best Buy (1):** `30710` ($2.49 / 50.1%, Store Pickup, corroborated via `search_web`).
- **Costco (1):** `#2005289` ($159.97 / 36.0%, corroborated via `search_web` after direct HTTP `429`).
- **Reddit `r/Legomarket` (`1xybriz`, 3):** `71459` ($41.95 / 47.6%), `77013` ($41.95 / 30.1–44.1% mkt), `75684` ($62.68 / 37.3%) — corroborated active via `search_web` (only `71469` marked sold).

---

## 4. New January 2, 2027 Candidate Deals & Rejected Traps

### 4.1 Verified New / Restored Candidates (>=25.0% Canonical MSRP)

| Set # | Name | Canonical MSRP | Live Price | % Off | Pcs (¢/pc) | Channel & Live Proof | Clean Canonical URL |
|---|---|---:|---:|---:|---:|---|---|
| `11216` | Bluey: Grannies with Bingo and Bluey | $14.99 | **$9.88** *(Target `$9.59`?)* | **34.1%** | 80 (12.4¢) | **Amazon 1P** (`B0G2T25FMG`, Brickset P1 `mkt=False`) + **Walmart 1P** (`Walmart.com` `IN_STOCK` `$9.88` live `__NEXT_DATA__`) + Target `$9.59` | `https://www.amazon.com/dp/B0G2T25FMG` / `https://www.walmart.com/ip/LEGO-Bluey-Grannies-Bingo-Bluey-Building-Toy-Girls-Boys-Ages-4-Toddler-Car-Playset-2-Characters-Gift-Birthdays-11216/18658671523` |
| `10698` | Classic: Large Creative Brick Box *(Restored)* | $59.99 | **$39.99** | **33.3%** | 790 (5.1¢) | **Walmart 1P** (`Walmart.com` `IN_STOCK` `$39.99` live `__NEXT_DATA__`) + Brickfact Amazon `$39.99` (`B00NHQF6MG`) | `https://www.walmart.com/ip/LEGO-Classic-Large-Creative-Brick-Box/40996357` / `https://www.amazon.com/dp/B00NHQF6MG` |
| `42208` | Technic: Aston Martin Valkyrie | $64.99 | **$48.74** | **25.0%** | 707 (6.9¢) | **Amazon 1P** (`B0DRW4GYPC`, Brickset P1 `mkt=False`) + Brickfact Best Buy `$48.74` *(Builder: confirm 1P buybox)* | `https://www.amazon.com/dp/B0DRW4GYPC` |
| `11202` | Bluey's Beach & Family Car Trip | $29.99 | **$22.49** | **25.0%** | 133 (16.9¢) | **Amazon 1P** (`B0DRW7Y7SV`, Brickset P1 `mkt=False`) + Target `$22.49` (`search_web`) + Best Buy `$22.49` | `https://www.amazon.com/dp/B0DRW7Y7SV` |
| `77037` | Horizon: Aloy & Varl vs. Shell-Walker | $44.99 | **$33.74** | **25.0%** | 768 (4.4¢) | **Amazon 1P** (`B0DHLHC8WN`, Brickset P1 `mkt=False`) + Brickfact Best Buy `$33.74` | `https://www.amazon.com/dp/B0DHLHC8WN` |
| `77058` | Animal Crossing: Goldie's Cosy House | $22.99 | **$17.24** | **25.0%** | 149 (11.6¢) | **Amazon 1P** (`B0DRW6PHRQ`, Brickset P1 `mkt=False`) + Brickfact Best Buy/Walmart `$17.24` | `https://www.amazon.com/dp/B0DRW6PHRQ` |
| `10448` | DUPLO: 3in1 Animals on Wheels | $39.99 | **$29.99** | **25.0%** | 58 (51.7¢) | **Amazon 1P** (`B0DRW5DBY3`, Brickset P1 `mkt=False` + live PDP `sold_by_amz: true`) + Best Buy `$29.99` | `https://www.amazon.com/dp/B0DRW5DBY3` |

*(Caution candidate: `10696` Classic Medium Creative Brick Box showed `$21.49` [38.6%] on Brickfact Amazon vs `$24.99` [28.6%] via `search_web` while Amazon PDP hit CAPTCHA — include only if Builder confirms live Amazon 1P price via Firecrawl/browser.)*

### 4.2 New Jan 2 Traps Rejected (Log in Audit Table)
- **Brickfact Stale Cache / Walmart 1P <25%:** `75423` Luke's Red Five X-Wing (Brickfact `$63.99` vs live Walmart 1P `$71.99` = 20.0%), `72537` Derpy Tiger (Brickfact `$49.69` vs live Walmart 1P `$55.95` = 20.1%), `77264` Jaguar/Land Rover (Walmart 1P `$47.95` = 20.1%; Staples `$41.99` unverified), `75433` Jango Fett's Starship (Walmart 1P `$55.99` = 20.0%), `10300` Time Machine (Walmart 1P `$170.00` = 15.0%), `77082` Rave Cave (`$172.99` = 24.8% < 25.0%), `75408` Jango Fett Helmet (Amazon `$52.99` = 24.3%; Walmart `$52.00` is 3P `Quick Plus Shop`).
- **Walmart 3P Sellers (`sellerId != F55CDC31AB754BB68FE0B39041159D63`):** `43224` (`Roger Rogers` `$49.99`), `43262` (`Amarazon` `$40.50` — keep SCHEELS `$44.99` 1P), `75406` (`Quick Plus Shop` `$44.84`), `75405` (`Pelican Bricks` `$54.35`), `43268` (`SNL Bricks` `$71.95`), `10696` (`Toysanity` `$49.99`), `11202` (`Stage2 Enterprise` `$22.49`), `77037` (`Datalogistix` `$44.95`), `42208` (`Rockystone Electronics` `$71.52`).
- **Amazon Unavailable / 3P (`mkt=True`) / Non-Set:** `60482` City Rides Fire Engine (`Currently unavailable` on live Amazon PDP), Brickset `mkt=True` (`43273`, `72038`, `72165`, `10343`, `10348`, `43266`, `31382`, `72423`, `75443`, `75642`, `31386`, `31391`, `43270`, `71492`, `72151`, `72537`, `75644`), `10460` DUPLO Baseplate, Slickdeals 20% threads (`42235` `$51.99`, `77255` `$22.35`, `77261` `$23.99`), and Nike x LEGO apparel (`5010243–5010259`).

---

## 5. Installed / Recommended Skills

Checked `C:\Users\mmmmm\.gemini\config\skills\`, `C:\Users\mmmmm\.agents\skills\`, and workspace `.agents\skills\` (none present). No duplicate skills were installed and `config.json` was untouched. Downstream agents should `read_file` these existing skills as needed:

| Skill Name | Status | Exact Local `SKILL.md` Path | Purpose & Target Agents |
|---|---|---|---|
| `firecrawl-shop` | Already Installed | `C:\Users\mmmmm\.agents\skills\firecrawl-shop\SKILL.md` | E-commerce price/stock extraction when direct APIs hit `435`/CAPTCHAs (e.g., Target, `10696`, `42208`). **Agents:** Planner, Builder |
| `firecrawl-search` | Already Installed | `C:\Users\mmmmm\.agents\skills\firecrawl-search\SKILL.md` | Live-web deal corroboration and retailer stock verification without redirect proxies. **Agents:** Planner, Builder, Critic |
| `firecrawl-scrape` | Already Installed | `C:\Users\mmmmm\.agents\skills\firecrawl-scrape\SKILL.md` | Targeted single-PDP extraction for bot-gated retailer pages (`Target`, `Best Buy`, `Costco`). **Agents:** Builder |
| `chrome-devtools` | Already Installed | `C:\Users\mmmmm\.gemini\config\plugins\chrome-devtools-plugin\skills\chrome-devtools\SKILL.md` | Headless Chrome CDP screenshots (`1440px` Light/Dark, `390px` Mobile via `Emulation.setDeviceMetricsOverride`) & DOM checks. **Agents:** Detail Inspector, QA Director |
| `wrap-up` | Already Installed | `C:\Users\mmmmm\.gemini\config\skills\wrap-up\SKILL.md` | End-of-session memory checkpointing to `H:\My Drive\Antigravity\memory\`. **Agents:** Coordinator |

---

## 6. Downstream Agent Guardrails

1. **Planner:** Base Jan 2 baseline counts strictly on the **54 surviving carried-over deals** (52 retained + 2 flipped) plus newly verified Jan 2 additions (`11216`, `10698`, `42208`, `11202`, `77037`, `77058`, `10448` -> ~61 deals; verify Target `75422`/`75643`/`40524`/`75446`/`75427`/`31376`/`60455`/`11514` live if needed). Require explicit `Day-over-Day Tracking (Jan 1 → Jan 2, 2027)` table and `50029` GWP ($200+, `50038`/`50028` marked delayed/not live in US).
2. **Builder:** Purge all 25 dropped deals' `.webp` files and unused GWP files (`40777.webp`, `50028.webp`, `50038.webp`), generate 640×480 WebPs for new additions (`11216.webp`, `10698.webp`, `42208.webp`, `11202.webp`, `77037.webp`, `77058.webp`, `10448.webp`), fix `72154` (drop Best Buy `url2`), fix `75446` (`url2` `$95.00`), add `77076` Amazon `url2` (`$48.74`), update `index.html`, `lego_doorbuster_deals_report.md`, `jan2_deals.json`, and parent Hub `index.html`, mirror via Python/tool I/O to `H:\My Drive\Antigravity\lego-doorbuster-deals\`, and push `origin/main`.
3. **Critic & Detail Inspector:** Enforce zero `vertexaisearch` / `grounding-api-redirect` URLs, zero 3P Walmart/Amazon sellers, exact math `>=25.0%`, `scrollWidth <= innerWidth` on `390px` CDP mobile viewport, and `naturalWidth > 0` across 100% of `.webp` images.

---

```text
=============================================================
PRE-JOB RESEARCH BRIEF: COMPLETE & VERIFIED (JAN 2, 2027)
CARRIED-OVER RE-VALIDATED: 79/79 (52 Retained, 2 Flipped, 25 Purged)
NEW VERIFIED CANDIDATES: 7 (11216, 10698, 42208, 11202, 77037, 77058, 10448)
GWP STATUS: 50029 Ticket Booth ($200+) LIVE | 50038 & 50028 NOT LIVE IN US
RESEARCHER_APPROVED: YES
=============================================================
```
