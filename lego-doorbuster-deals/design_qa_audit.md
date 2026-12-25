# Post-Website Design & Link QA Audit — LEGO Doorbuster Deals

## Dec 25, 2026 Pass 1 — Full Visual, Interactive, Asset & Link Audit (`0233a38`)

**Audit Date:** December 25, 2026  
**Auditor Role:** Post-Website Design & Link QA Director (Principal Product Designer + Staff Web QA Engineer)  
**Commit Audited:** `0233a38` (`December 25, 2026`, `97 Active Deals`, `4` New Today, `98` `.webp` assets, `#tab-calc` pivoted to End-of-Year Sale + Pre-Launch `50028` Year of the Goat GWP)  
**Target Live URLs:**
- **Dashboard:** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`HTTP 200 OK`, `192,627` bytes, verified `December 25, 2026` + `97 Active Deals` + `50028` GWP shift live)
- **Hub:** `https://mmdang90-droid.github.io/antigravity-reports/` (`HTTP 200 OK`, `12,497` bytes, verified `Dec 25, 2026 • 5-Agent Verified • 97 Deals` live)

**Final Verdict:**
- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

### 1. Visual Design & UX Scorecard (Headless Chrome CDP Screenshots)

Captured against live GitHub Pages using `chrome.exe` (`--headless=new`) + Node `v26.14.0` WebSocket CDP (`Emulation.setDeviceMetricsOverride` for Mobile `390px`):

| View | Screenshot | Viewport / Config | Overflow | Console / Page / Net Errors | Score |
|---|---|---|---|---|---|
| **Desktop Light (Top + KPI + NT)** | `qa_dec25_desktop_light_top.png` | `1440×900`, `?theme=light` (`rgb(242, 245, 250)`) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.8 / 10** |
| **Desktop Light (NT Grid — 4 Cards)** | `qa_dec25_desktop_light_nt.png` | `1440×900`, `#newTodaySec` (4 cards + 11 pills) | `0px` (Pass) | `0` | **9.8 / 10** |
| **Desktop Dark (Top + KPI + NT)** | `qa_dec25_desktop_dark_top.png` | `1440×900`, `?theme=dark` (`rgb(9, 13, 22)`) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.7 / 10** |
| **Desktop Dark (NT Grid)** | `qa_dec25_desktop_dark_nt.png` | `1440×900`, `#newTodaySec` (`rgb(17, 24, 39)` / `.nt-card rgb(26, 34, 52)`) | `0px` (Pass) | `0` | **9.7 / 10** |
| **Mobile Light (Top + KPI + NT)** | `qa_dec25_mobile_390_light_top.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **9.5 / 10** |
| **Mobile Light (NT Grid — 4/4)** | `qa_dec25_mobile_390_light_nt.png` | `390×1500`, `DPR=2`, `mobile: true` (`108×108px` stage) | `scrollWidth 390 <= 390` (Pass) | `0` | **9.6 / 10** |
| **Mobile Dark (NT Grid — 4/4)** | `qa_dec25_mobile_390_dark_nt.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **9.6 / 10** |
| **Hub Index (Top + LEGO Card)** | `qa_dec25_hub_1440.png` / `qa_dec25_hub_lego.png` | `1440×900`, `?theme=light` (`4/4` `.webp` loaded) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.7 / 10** |
| **Modal Quick View (`#43262`)** | `qa_dec25_modal.png` | `1440×900`, `<dialog id="dealDlg">` open | Centered + blur | `0` | **9.8 / 10** |
| **NT Filter + Interactive Tabs** | `qa_dec25_nt_filter.png`, `qa_dec25_tab_calc.png`, `qa_dec25_tab_promos.png`, `qa_dec25_tab_p2p.png`, `qa_dec25_tab_rejected.png` | `1440×900`, all 5 tabs + filters | `0px` (Pass) | `0` | **9.7 / 10** |

#### Visual & Ergonomic Findings
- **Typography & Hierarchy:** `Plus Jakarta Sans` + `JetBrains Mono` render cleanly across the header, Top-3 podium (`40743` `$19.59` Target Circle 53.5%, `30710` `$2.49` Best Buy 50.1%, `10353` `$39.99` LEGO.com 50.0%), 4 KPI cards (`97 Active Deals`, `Up to 53.5% Off`, `43262 $44.99 • 42686 $39.98`, `40695 Ended • 50028 Dec 26`), and the 4-card `December 25, 2026 Additions & Restores (4)` showcase.
- **Photo & Card Framing:** `126 / 126` rendered `<img>` elements on the Dashboard (verified across Desktop Light/Dark & Mobile Light/Dark after full-page scroll) and `4 / 4` thumbnails on the Hub (`40743`, `30710`, `10353`, `31214`) loaded with `complete === true && naturalWidth > 0`. Neutral studio tiles preserve dark LEGO contours in both Light and Dark themes.
- **Dark Mode Contrast:** Base canvas `rgb(9, 13, 22)` and card surfaces `rgb(26, 34, 52)` maintain high contrast against `rgb(241, 245, 249)` text, emerald discount pricing, and crimson percentage badges.
- **Mobile `390px` `.nt-stage` Ergonomics (All 4/4 Cards Verified):** Every New Today card (`43262`, `42686`, `76997`, `10480`) renders at `108×108 px` (`aspect-ratio: 1/1`) with `gapPctFav = +28.4 px`, **`0` overlaps** (`pctOverlapsFav = false`, `pctOverlapsKind = false`, `favOverlapsKind = false` across `4/4` cards), `4/4` images loaded, and `0px` horizontal overflow (`scrollWidth 390 <= 390`).
- **Minor Non-Blocking Carry-Over Note:** Pre-existing mobile podium `#2` title truncates slightly (`Technic Skid-Steer Loader (3...`) at `390px`.

---

### 2. Interactive Controls & Runtime Verification

- **Health:** `0` console errors, `0` uncaught exceptions, `0` failed same-origin network requests across Desktop Light/Dark, Mobile Light/Dark, and Hub.
- **Exact Counts & Channel Pills:** `97` active deals (`37` Tier 1, `60` Tier 2), `4` New Today (`1` Tier 1, `3` Tier 2), `11` channel pills (`All (97)`, `New Today (4)`, `Amazon (39)`, `Target (20)`, `Walmart (10)`, `LEGO.com (33)`, `Best Buy (2)`, `B&N (8)`, `SCHEELS (2)`, `Costco (1)`, `Reddit (3)`).
- **Controls Verified Live:**
  - `<dialog id="dealDlg">`: Clicking `#43262` opens modal (`open: true`, `Disney: Maleficent's & Cruella De Vil's Dresses`, `$44.99` / `35.7% off • 8.6¢/pc`, `524 pcs`, `SCHEELS (1P)`), and closes cleanly via `#dlgCloseBtn`.
  - `#ntFilterBtn`: Filters main grid to `4` New Today cards and toggles label to `Showing New Only (Reset)`; clicking again restores `97`.
  - `#ntToggleBtn`: Collapses `#newTodayOut` (`display: none`, label `Show New Today`) and restores cleanly (`display: grid`, `Hide`).
  - `#q` / `#qClr` & `#viewTbl` / `#viewCard`: Search `"Munchlax"` filters to `1`; `#qClr` restores `97`; `#viewTbl` renders `97` rows and `#viewCard` restores `97` cards.
  - `#tab-calc` (`EOY Sale & 50028 GWP`): Default selection (`80118` `$62.99` + `42679` `$13.99`) computes `$76.98 / $70.00` → **`50028 Year of the Goat ($70+ met — Checkout Dec 26!) • Unlocked FREE Shipping ($35+ LIVE Dec 25)`**, `-$3.85` Insiders (`$73.13` net, `33.5% off`), `43.7% off ($129.97 val)` stacked; live checkbox clicks dynamically update to `$118.97` (adding `31171`) and `$0.00` (unchecking all). Multi-Channel Quick-Estimator calculates `$39.99` → `$37.99` (`45.7% effective off MSRP`).
  - `#tab-promos`, `#tab-p2p`, `#tab-rejected`: Render cleanly (`Active Retail Promo Matrix (December 25, 2026)` with `7` retailer rows & `11` links, OfferUp 7-metro links + brickset + 6-item checklist, and `Audit Log (76)` with `76` rows).

---

### 3. Live `.webp` Assets & Link Integrity Audit

- **Hosted `.webp` Assets:** **`98 / 98` (100%) `HTTP 200 OK`** (`98/98` Dashboard `images/*.webp` matching `98/98` local repo files with `0` missing and `0` unused + `4/4` Hub thumbnails: `40743`, `30710`, `10353`, `31214`).
- **Proxy & Affiliate Hygiene:** **`0`** occurrences of `vertexaisearch` or `grounding-api-redirect`; **`0`** affiliate query parameters (`tag=`, `aff`, `irclickid`, etc.).
- **Anchor Security (`target="_blank" rel="noopener noreferrer"`):** **`23 / 23`** source external `<a>` tags and **`146 / 146`** live rendered external `<a>` elements pass (`0` missing attributes).
- **Concrete External & Internal URL Audit (`141` unique clickable/resource URLs extracted across live Dashboard + Hub, excluding `2` `<link rel="preconnect">` origins):**
  - **`101` direct `HTTP 200 OK`:** Amazon (`39/39`), Target (`20/20`), Walmart (`10/10`), Barnes & Noble (`9/9`), OfferUp (`7/7`), GitHub Pages Hub/Dashboard internal links (`3/3`), Brickset (`2/2`), Google Fonts CSS2 (`2/2`), LEGO.com Offers & Sales (`2/2`), Reddit (`2/2`), 9to5Toys (`1/1`), DealNews (`1/1`), Jay's Brick Blog (`1/1`), Slickdeals (`1/1`), The Brick Fan (`1/1`).
  - **`33` LEGO.com product URLs (`HTTP 403` Akamai WAF/bot-gated):** Corroborated live via `search_web` (`site:lego.com/en-us/product`).
  - **`3` SCHEELS product URLs (`43262/67341940400`, `77076/67341940745`, `42204/42884-6526815`, `HTTP 403` Cloudflare bot-gated):** Corroborated live via `search_web` (`site:scheels.com`).
  - **`2` Best Buy product URLs (`72154/JXPLL2WX5W`, `30710/JXPLL2TJGC`, `ERR_HTTP2_STREAM_ERROR` Akamai bot block):** Corroborated live via `search_web` (`site:bestbuy.com`).
  - **`1` Costco.com bundle (`4201029986`, `HTTP 429` Akamai rate-limit):** Corroborated live via `search_web` (`site:costco.com`).
  - **`1` Brickfact deals feed (`brickfact.com/lego-deals`, `HTTP 403` Cloudflare bot-gated):** Corroborated live via `search_web` (`site:brickfact.com/lego-deals`).
  - **`0` dead/404 links.**

```text
DESIGN_QA_APPROVED: YES
LINK_CHECKER_APPROVED: YES
```

---

## Dec 24, 2026 Pass 1 — Full Visual, Interactive, Asset & Link Audit (`72474db`)

**Audit Date:** December 24, 2026  
**Auditor Role:** Post-Website Design & Link QA Director (Principal Product Designer + Staff Web QA Engineer)  
**Commit Audited:** `72474db` (`December 24, 2026`, `101 Active Deals`, `24` New Today, `106` `.webp` assets)  
**Target Live URLs:**
- **Dashboard:** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`HTTP 200 OK`, `188,277` bytes, verified `December 24, 2026` + `101 Active Deals` live on Poll #1)
- **Hub:** `https://mmdang90-droid.github.io/antigravity-reports/` (`HTTP 200 OK`, `12,501` bytes, verified `Dec 24, 2026 • 5-Agent Verified • 101 Deals` live)

**Final Verdict:**
- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

### 1. Visual Design & UX Scorecard (Headless Chrome CDP Screenshots)

Captured against live GitHub Pages using `chrome.exe` (`--headless=new`) + Node `v26.14.0` WebSocket CDP (`Emulation.setDeviceMetricsOverride` for Mobile `390px`):

| View | Screenshot | Viewport / Config | Overflow | Console / Page / Net Errors | Score |
|---|---|---|---|---|---|
| **Desktop Light (Top + KPI + NT)** | `qa_dec24_desktop_light_top.png` | `1440×900`, `?theme=light` (`rgb(242, 245, 250)`) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.8 / 10** |
| **Desktop Light (NT Grid — 24 Cards)** | `qa_dec24_desktop_light_nt.png` | `1440×900`, `#newTodaySec` (5-col grid) | `0px` (Pass) | `0` | **9.8 / 10** |
| **Desktop Dark (Top + KPI + NT)** | `qa_dec24_desktop_dark_top.png` | `1440×900`, `?theme=dark` (`rgb(9, 13, 22)`) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.7 / 10** |
| **Desktop Dark (NT Grid)** | `qa_dec24_desktop_dark_nt.png` | `1440×900`, `#newTodaySec` (`rgb(17, 24, 39)` / `.nt-card rgb(26, 34, 52)`) | `0px` (Pass) | `0` | **9.7 / 10** |
| **Mobile Light (Top + KPI + NT)** | `qa_dec24_mobile_390_light_top.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **9.5 / 10** |
| **Mobile Light (NT Grid — 24/24)** | `qa_dec24_mobile_390_light_nt.png` | `390×1500`, `DPR=2`, `mobile: true` (`108×108px` stage) | `scrollWidth 390 <= 390` (Pass) | `0` | **9.6 / 10** |
| **Mobile Dark (NT Grid — 24/24)** | `qa_dec24_mobile_390_dark_nt.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **9.6 / 10** |
| **Hub Index (Top + LEGO Card)** | `qa_dec24_hub_1440.png` / `qa_dec24_hub_lego.png` | `1440×900`, `?theme=light` (`4/4` `.webp` loaded) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.7 / 10** |
| **Modal Quick View (`#42204`)** | `qa_dec24_modal.png` | `1440×900`, `<dialog id="dealDlg">` open | Centered + blur | `0` | **9.8 / 10** |
| **NT Filter + Interactive Tabs** | `qa_dec24_nt_filter.png`, `qa_dec24_tab_calc.png`, `qa_dec24_tab_promos.png`, `qa_dec24_tab_p2p.png`, `qa_dec24_tab_rejected.png` | `1440×900`, all 5 tabs + filters | `0px` (Pass) | `0` | **9.7 / 10** |

#### Visual & Ergonomic Findings
- **Typography & Hierarchy:** `Plus Jakarta Sans` + `JetBrains Mono` render cleanly across the header, Top-3 podium (`77079` `$6.99`, `43258` `$44.09`, `40743` `$19.59`), 4 KPI cards (`101 Active Deals`, `Up to 61.1% Off`, `10353 $39.99 • 42204 $32.54`, `40695 Borgin & Burkes`), and the expanded 24-card `December 24, 2026 Additions & Restores (24)` showcase.
- **Photo & Card Framing:** `150 / 150` rendered `<img>` elements on the Dashboard (after full-page scroll) and `4 / 4` thumbnails on the Hub (`77079`, `43258`, `40743`, `10353`) loaded with `complete === true && naturalWidth > 0`. Neutral studio tiles keep dark LEGO elements legible in both Light and Dark themes.
- **Dark Mode Contrast:** Base canvas `rgb(9, 13, 22)` and card surfaces `rgb(26, 34, 52)` maintain crisp contrast against `rgb(241, 245, 249)` text, emerald discount pricing, and crimson percentage pills.
- **Mobile `390px` `.nt-stage` Ergonomics (All 24/24 Cards Verified):** Every New Today card renders at `108×108 px` (`aspect-ratio: 1/1`) with `minGapPctFav = +28.4 px`, **`0` overlaps** (`pctOverlapsFav = false`, `pctOverlapsKind = false`, `favOverlapsKind = false` across `24/24` cards), `24/24` images loaded, and `0px` horizontal overflow (`scrollWidth 390 <= 390`).
- **Minor Non-Blocking Carry-Over Note:** Pre-existing mobile podium `#2` title still truncates slightly (`Moana 2: Kakamora Barge (4...`) at `390px`.

---

### 2. Interactive Controls & Runtime Verification

- **Health:** `0` console errors, `0` uncaught exceptions, `0` failed network requests across Desktop Light/Dark, Mobile Light/Dark, and Hub.
- **Exact Counts & Channel Pills:** `101` active deals (`38` Tier 1, `63` Tier 2), `24` New Today (`3` Tier 1, `21` Tier 2), `10` channel pills (`All (101)`, `New Today (24)`, `Amazon (44)`, `Target (22)`, `Walmart (5)`, `LEGO.com (32)`, `Best Buy (3)`, `B&N (8)`, `Costco (1)`, `Reddit (3)`).
- **Controls Verified Live:**
  - `<dialog id="dealDlg">`: Clicking `#42204` opens modal (`open: true`, `Technic: Fast & Furious Toyota Supra MK4`, `$32.54` / `45.8% off • 4.0¢/pc` / `810 pcs`), closes cleanly.
  - `#ntFilterBtn`: Filters main grid to `24` New Today cards and toggles label to `Showing New Only (Reset)`; clicking again restores `101`.
  - `#ntToggleBtn`: Collapses `.nt-grid` (`display: none`, label `Show New Today`) and restores cleanly.
  - `#q` / `#qClr` & `#viewTbl` / `#viewCard`: Search `"Munchlax"` filters to `1`; `#qClr` restores `101`; `#viewTbl` renders `101` rows.
  - `#tab-calc` (`40695 HP GWP & Stacker`): Default 4-set selection (`76470` + `76474` + `76458` + `76475`) computes `$226.96 / $130.00` → **`40695 Borgin and Burkes GWP UNLOCKED FREE! • Unlocked FREE SHIPPING ($35+)`**, `-$11.35` Insiders (`$215.61` net, `29.3% off $304.95 val`). Dec 24 recommended 2-set pair (`76470` `$55.99` + `76474` `$79.99`) verified at **`$135.98`** unlocking `40695`.
  - `#tab-promos`, `#tab-p2p`, `#tab-rejected`: Render cleanly (`Active Retail Promo Matrix (December 24, 2026)` with `11` links, OfferUp 7-metro links + checklist, and `Audit Log (71)` with `71` rows).

---

### 3. Live `.webp` Assets & Link Integrity Audit

- **Hosted `.webp` Assets:** **`106 / 106` (100%) `HTTP 200 OK`** (`106/106` Dashboard `images/*.webp` matching `106/106` local repo files with `0` missing and `0` unused + `4/4` Hub thumbnails: `77079`, `43258`, `40743`, `10353`).
- **Proxy & Affiliate Hygiene:** **`0`** occurrences of `vertexaisearch` or `grounding-api-redirect`; **`0`** affiliate query parameters (`tag=`, `aff`, `irclickid`, etc.).
- **Anchor Security (`target="_blank" rel="noopener noreferrer"`):** **`29 / 29`** source external `<a>` tags/templates and **`164 / 164`** live rendered external `<a>` elements pass (`0` missing attributes).
- **Concrete External & Internal URL Audit (`139` unique URLs extracted across live Dashboard + Hub):**
  - **`104` direct `HTTP 200 OK`:** Amazon (`44/44`), Target (`22/22`), Barnes & Noble (`9/9`), OfferUp (`7/7`), Walmart (`5/5`), GitHub Pages Hub internal links (`3/3`), Brickset (`2/2`), Google Fonts (`2/2`), LEGO.com Offers & Sales (`2/2`), Reddit (`2/2`), 9to5Toys (`1/1`), Brickfact (`1/1`), DealNews (`1/1`), Jay's Brick Blog (`1/1`), Slickdeals (`1/1`), The Brick Fan (`1/1`).
  - **`32` LEGO.com product URLs (`HTTP 403` Akamai WAF/bot-gated):** All newly added and existing canonical `lego.com/en-us/product/...` URLs corroborated live via `search_web` (`site:lego.com/en-us/product`).
  - **`2` Best Buy product URLs (`72154/JXPLL2WX5W`, `30710/JXPLL2TJGC`, bot TLS block/`ERR`):** Corroborated live via `search_web` (`site:bestbuy.com`).
  - **`1` Costco.com bundle (`4201029986`, `HTTP 429` Akamai rate-limit):** Corroborated live via `search_web` (`site:costco.com`).
  - **`0` dead/404 links.**

```text
DESIGN_QA_APPROVED: YES
LINK_CHECKER_APPROVED: YES
```

---

## Dec 23, 2026 History

### Pass 3 — Mobile Overlap Fix & KPI Copy Re-Verification (`357c531`, Dec 23, 2026)

**Audit Date:** December 23, 2026  
**Auditor Role:** Post-Website Design & Link QA Director (Principal Product Designer + Staff Web QA Engineer)  
**Commit Audited:** `357c531` (`fix(lego): prevent mobile New Today badge overlap and clarify KPI cash/Circle`)  
**Target Live URL:** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`HTTP 200 OK`, `168,738` bytes, verified `flex:0 0 108px` and `$34.19 Circle` live on Poll #4)

**Final Verdict:**
- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

### 1. Visual Re-Verification Scorecard (Fresh Headless Chrome CDP Screenshots)

| View | Screenshot | Viewport / Config | Overflow | Console / Page Errors | Score |
|---|---|---|---|---|---|
| **Desktop Light (Top + KPI + NT)** | `qa_p3_desktop_light_top.png` | `1440×900`, `?theme=light` | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.8 / 10** |
| **Desktop Dark (Top + KPI + NT)** | `qa_p3_desktop_dark_top.png` | `1440×900`, `?theme=dark` (`rgb(9, 13, 22)`) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.7 / 10** |
| **Mobile Light (Top + KPI)** | `qa_p3_mobile_390_light_top.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **9.4 / 10** |
| **Mobile Light (NT Grid)** | `qa_p3_mobile_390_light_nt.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **9.6 / 10** |
| **Mobile Dark (NT Grid)** | `qa_p3_mobile_390_dark_nt.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **9.6 / 10** |

### 2. Mobile `390px` `.nt-stage` Before → After Metrics (All 5/5 Cards)

| Metric | Pass 2 (`67c59e5`) | Pass 3 (`357c531`) | Status |
|---|---|---|---|
| **`.nt-stage` Dimensions** | `96×72 px` (`4/3`) | **`108×108 px` (`1/1`)** | Fixed |
| **`.pct-badge` Size** | `58×23 px` | **`48×18 px`** | Fixed |
| **`.fav-btn` Size** | `28×28 px` | **`24×24 px`** | Fixed |
| **`.nt-kind` Size** | `69×19 px` (`RESTORED`) / `37×19 px` (`NEW`) | **`57×15 px` / `30×15 px`** | Fixed |
| **Gap `.pct-badge` ↔ `.fav-btn`** | **`-1.8 px` (Overlap)** | **`+28.4 px` clear gap** | **PASS (5/5)** |
| **`pctOverlapsFav` / `pctOverlapsKind` / `favOverlapsKind`** | `true` / `false` / `false` | **`false` / `false` / `false`** | **PASS (5/5)** |
| **Overlay Coverage % of Stage** | `41%` (`#21591`) – `49%` (`RESTORED`) | **`16%` (`#21591`) – `20%` (`RESTORED`)** | **PASS (5/5)** |
| **Images Loaded (`complete && naturalWidth > 0`)** | `5/5` | **`5/5`** | **PASS** |
| **Horizontal Overflow / Console / Page Errors** | `0px` / `0` / `0` | **`0px` / `0` / `0`** | **PASS** |

- **KPI Copy Clarification (`#kpiRefresh`):** Renders cleanly as `DEC 23 REFRESH` / **`21591 $35.99 cash • AMZ`** / **`$34.19 Circle • 5 Added • 7 Purged ↓`** on both Desktop Light/Dark and Mobile `390px` (zero clipping or overflow).
- **Links & `.webp` Delta Integrity:** Exact `diff` against Pass 2 HTML confirms `webpCount: 86` (`webpsMatch: true`), `urlCount: 118` (`urlsMatch: true`), and `proxies: 0` — zero URL or asset changes, so Pass 2's full HTTP & `search_web` verification (`90/90` `.webp` `200 OK`, `5/5` New Today URLs `200 OK`, `102` direct `200 OK` + `14` bot-gated corroborated live, `125/125` rendered external `<a>` tags secured, `0` 404s) remains 100% valid.
- **Minor Non-Blocking Carry-Over Notes:** Pre-existing mobile podium `#2` title truncates as `Moana 2: Kakamora Barge (4...` at `390px`; tablet `768px` wraps the 5th tab (`Audit Log (67)`) to a second row cleanly.

```text
DESIGN_QA_APPROVED: YES
LINK_CHECKER_APPROVED: YES
```

---

## Pass 2 History — "New Today" Showcase Verification (`67c59e5`, Dec 23, 2026)

**Audit Date:** December 23, 2026  
**Auditor Role:** Post-Website Design & Link QA Director (Principal Product Designer + Staff Web QA Engineer)  
**Commit Audited:** `67c59e5` (`feat(lego): add New Today showcase section and filter pill`)  
**Target Live URLs:**
- **Dashboard:** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`HTTP 200 OK`, `168,486` bytes, contains `id="newTodaySec"`)
- **Hub:** `https://mmdang90-droid.github.io/antigravity-reports/` (`HTTP 200 OK`, `12,619` bytes, contains `"New Today showcase"`)

**Pass 2 Verdict:**
- **`DESIGN_QA_APPROVED: NO`** *(1 High-severity mobile `390px` badge overlap defect inside `.nt-stage`)*
- **`LINK_CHECKER_APPROVED: YES`**

---

### 1. Visual Design & UX Scorecard (Headless Chrome CDP Screenshots)

Captured via `chrome.exe` (`--headless=new`) + Node.js `v26.14.0` native WebSocket CDP (`Emulation.setDeviceMetricsOverride` for mobile):

| View | Screenshot | Viewport / Config | Overflow | Console / Page Errors | Score |
|---|---|---|---|---|---|
| **Desktop Light (Top + NT)** | `qa_desktop_light_top.png` | `1440×900`, `?theme=light` | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.7 / 10** |
| **Desktop Light (NT + Filter)** | `qa_desktop_light_nt.png` | `1440×900`, scrolled to `#newTodaySec` | Pass | `0` | **9.7 / 10** |
| **Desktop Dark (Top + NT)** | `qa_desktop_dark_top.png` | `1440×900`, `?theme=dark` (`rgb(9, 13, 22)`) | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.6 / 10** |
| **Desktop Dark (NT + Filter)** | `qa_desktop_dark_nt.png` | `1440×900`, scrolled to `#newTodaySec` | Pass | `0` | **9.6 / 10** |
| **New Today Modal (`#21591`)** | `qa_nt_modal.png` | `1440×900`, `<dialog id="dealDlg">` | Centered + blur | `0` | **9.7 / 10** |
| **Tablet (3-Col NT Grid)** | `qa_tablet_768_nt.png` | `768×1024`, `.nt-grid` 3×`221.7px` | Pass | `0` | **9.4 / 10** |
| **Mobile Light (Top)** | `qa_mobile_390_light_top.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **8.8 / 10** |
| **Mobile Light (NT Grid)** | `qa_mobile_390_light_nt.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **6.9 / 10** *(Defect)* |
| **Mobile Dark (NT Grid)** | `qa_mobile_390_dark_nt.png` | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= 390` (Pass) | `0` | **6.9 / 10** *(Defect)* |
| **Hub Index (Top + LEGO)** | `qa_hub_1440.png` / `qa_hub_1440_lego.png` | `1440×900`, `?theme=light` | `scrollWidth 1425 <= 1440` (Pass) | `0` | **9.6 / 10** |

#### Visual Findings & Defects
- **Pass — Desktop 5-Column `.nt-grid` (`1440px`):** `5 × 242.4px` cards render cleanly, balanced, and uncramped in both Light and Dark modes (`#newTodaySec` height `432px`, `0` overflowing cards). Emerald top accent border, `NEW TODAY` pill, `RESTORED`/`NEW` chips, and CTA buttons (`Deal ↗` / `Info`) align cleanly.
- **Pass — Dark Mode Contrast:** `#newTodaySec` (`rgb(17, 24, 39)`), `.nt-card` (`rgb(26, 34, 52)`), and text (`rgb(241, 245, 249)`) remain crisp and high-contrast while studio packshot tiles stay light for dark-brick legibility.
- **Pass — Hub Update:** Full LEGO card (`qa_hub_1440_lego.png`) renders all 4 `.webp` thumbnails (`77079`, `43258`, `40743`, `21591`) and `"Photo-first interactive storefront with a New Today showcase covering 81 verified 1P retail..."` cleanly.
- **[HIGH DEFECT — FAIL] Mobile `390px` Overlay Collision & Photo Crowding in `.nt-stage`:**
  - At `@media(max-width:480px)`, `.nt-stage` shrinks to **`96×72px`** (`aspect-ratio: 4/3`) while retaining full-size desktop overlays:
    - `.pct-badge` (`58×23px`, `left: 6px`) right edge = `64px`
    - `.fav-btn` (`28×28px`, `right: 6px`) left edge = `62px`
    - **Measured overlap:** **`gapPctFav: -1.8px` (`pctOverlapsFav: true`) on all `5/5` New Today cards.**
    - `.nt-kind` (`69×19px` `RESTORED`, `37×19px` `NEW`) + top overlays cover **`49%` of the thumbnail area** on `#60455`, `#76337`, `#21277`, `#11212` and **`41%`** on `#21591`.
  - **Recommended CSS Fix:** Inside `@media(max-width:480px)`, enlarge `.nt-stage` to a `108×108px` (`aspect-ratio: 1/1`) tile and downsize the floating overlays (or move `.nt-kind` / `.fav-btn` out of the photo stage into the text column):
    ```css
    @media(max-width:480px){
      .nt-stage{width:108px;flex:0 0 108px;aspect-ratio:1/1;padding:4px}
      .nt-stage .pct-badge{top:4px;left:4px;font-size:.6rem;padding:2px 5px}
      .nt-stage .fav-btn{top:4px;right:4px;width:24px;height:24px;font-size:.78rem}
      .nt-kind{bottom:4px;left:4px;font-size:.55rem;padding:1px 4px}
    }
    ```
    *Note:* That yields a `~29px` clear gap between `.pct-badge` and `.fav-btn` and reduces overlay coverage from `49%` to `~20%` (even cleaner if `.nt-kind` moves into the `T1 AMAZON` metadata row on mobile).
- **Low-Severity Polish Notes (Non-Blocking):**
  1. `#kpiRefresh` displays `21591 $35.99 • AMZ Restores` (cash price) directly above the New Today card defaulting to `$34.19` (`Stacked Prices` checked). Accurate, but slightly clearer if labeled `$35.99 cash ($34.19 Circle)`.
  2. Pre-existing mobile podium `#2` title (`Moana 2: Kakamora Barge (4...`) truncates the set number at `390px`.
  3. At `768px` tablet width, the 5th tab (`Audit Log (67)`) wraps alone onto a second row (cosmetic only; `0px` overflow).

---

### 2. Runtime, Data Counts & Interactive Controls (Pass 2)

- **Health:** `0` console errors, `0` page errors, `0` network failures, `107/107` Dashboard `<img>` and `4/4` Hub `<img>` loaded (`complete === true && naturalWidth > 0`).
- **Exact Counts:** `81` active deals (`33` Tier 1, `48` Tier 2), `5` New Today deals (`#60455`, `#21591`, `#76337`, `#21277`, `#11212`), `10` channel pills including `New Today (5)`.
- **Interactive New Today Controls:**
  - `#ntFilterBtn`: Filters main grid to `Showing 5 of 81 verified deals` (`60455`, `21591`, `76337`, `21277`, `11212`), toggles button text to `Showing New Only (Reset)`, clicking again restores `81`.
  - `#ntToggleBtn`: Collapses `.nt-grid` (`display: none`, height `0`, label `Show New Today`) and expands back (`display: grid`, height `342px`, label `Hide`).
  - `New Today (5)` channel pill: Filters `#dealsOut` to `Showing 5 of 81 verified deals`.
  - `#stackChk`: Toggles `#21591` inside `#newTodaySec` live between **`$34.19` (`-43.0%`, `7.8¢/pc`)** and **`$35.99` (`-40.0%`, `8.2¢/pc`)**.
  - `<dialog id="dealDlg">`: Clicking `#21591` New Today card opens modal (`open: true`, title `Minecraft: The Twisted Warden Battle`, `$34.19` stacked / `$35.99` base cash, `438 pcs`), closes cleanly (`open: false`).
  - `#kpiRefresh`: Scrolls directly to `#newTodaySec` (`scrollY: 426`, `ntTop: 0`).
  - Watchlist heart on New Today card: Increments `#savedCnt` to `1`.
  - Existing controls: `#tierF` (`input` event → `33` T1, `48` T2, `81` All), `#q`/`#qClr` (`21591` → `1`, `Star Wars` → `8`, clear → `81`), `#sortF` (`price` → `#30710 $2.49`), `#viewTbl`/`#viewCard` (`81` rows / `81` cards).

---

### 3. Live `.webp` Assets & Link Integrity Audit (Pass 2)

- **Hosted `.webp` Assets:** **`90 / 90` `HTTP 200 OK`** (`86/86` Dashboard `images/*.webp` + `4/4` Hub previews: `77079`, `43258`, `40743`, `21591`).
- **Hub Internal Links:** **`3 / 3` `HTTP 200 OK`** (`stock-research-team/`, `railroad-preemption-visualizer/`, `lego-doorbuster-deals/`).
- **Proxy Check:** **`0`** occurrences of `vertexaisearch` or `grounding-api-redirect` on Dashboard or Hub.
- **Anchor Security (`target="_blank" rel="noopener noreferrer"`):** **`29 / 29`** source external `<a>` tags/templates and **`125 / 125`** live rendered external `<a>` elements pass (`0` missing attributes).
- **All 5 New Today Deal URLs:** **`5 / 5` `HTTP 200 OK`** (`#60455` `B0DRW5NFHG`, `#21591` `target.com/.../A-95046273`, `#76337` `B0FMS81CZK`, `#21277` `B0DRW31G62`, `#11212` `B0G2T3VBKF`).
- **Concrete External URL Audit (`116` unique URLs extracted across live Dashboard + Hub):**
  - **`102`** direct **`HTTP 200 OK`** (Amazon, Target, Walmart, B&N, OfferUp, Reddit, trackers, Google Fonts, LEGO offers/sales + `43033`, `10450`).
  - **`11`** LEGO.com product URLs (`HTTP 403` WAF/bot-gated) — corroborated live via `search_web`.
  - **`1`** Costco.com bundle (`4201029986`, `HTTP 429` Akamai rate-limit) — corroborated live via `search_web`.
  - **`2`** Best Buy product URLs (`30710/JXPLL2TJGC`, `72154/JXPLL2WX5W`, `curl ERR:28` timeout/rate-limit) — corroborated live via `search_web` (`site:bestbuy.com`).
  - **`0`** dead/404 links.

```text
DESIGN_QA_APPROVED: NO
LINK_CHECKER_APPROVED: YES
```

---

## Pass 1 History — Initial Dec 23, 2026 Publish (Baseline)

**Audit Date:** December 23, 2026  
**Auditor Role:** Post-Website Design & Link QA Director (Principal Product Designer + Staff Web QA Engineer)  
**Target Live URLs:**
- **Dashboard:** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`HTTP 200 OK`, `160,425` bytes)
- **Hub:** `https://mmdang90-droid.github.io/antigravity-reports/` (`HTTP 200 OK`)

**Verdict:**
- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

## 1. Visual Design & UX Scorecard (Headless Chrome CDP Inspection)

Screenshots captured against the live GitHub Pages deployment using `chrome.exe` (`--headless=new`) + Node `v26.14.0` CDP WebSocket:

| View | Viewport / Config | Overflow Check | Console / Page Errors | Score |
|---|---|---|---|---|
| **Desktop Light** (`qa_desktop_light.png`) | `1440×900`, `?theme=light` | `scrollWidth 1425 <= innerWidth 1440` (Pass) | `0` | **9.6 / 10** |
| **Desktop Dark** (`qa_desktop_dark.png`) | `1440×900`, `?theme=dark` (`rgb(9, 13, 22)` bg) | `scrollWidth 1425 <= innerWidth 1440` (Pass) | `0` | **9.5 / 10** |
| **Mobile 390** (`qa_mobile_390.png`) | `390×1500`, `DPR=2`, `mobile: true` | `scrollWidth 390 <= innerWidth 390` (Pass) | `0` | **9.5 / 10** |
| **Hub Index** (`qa_hub.png`) | `1440×900`, `?theme=light` | `scrollWidth 1425 <= innerWidth 1440` (Pass) | `0` | **9.6 / 10** |
| **Modal Quick View** (`qa_modal.png`) | `1440×900`, `<dialog id="dealDlg">` open | Centered modal + blurred backdrop | `0` | **9.7 / 10** |
| **40695 HP GWP Stacker** (`qa_calc_tab.png`) | `1440×900`, `#tabBtn-calc` active | 2-column checklist + sticky calculator | `0` | **9.5 / 10** |

### Visual & Ergonomic Findings
1. **Visual Hierarchy & Typography:** `Plus Jakarta Sans` + `JetBrains Mono` render cleanly across headers, KPI tiles, and deal cards. Top-3 podium cards (`77079`, `43258`, `40743`) anchor the above-the-fold layout with crimson top-border accents, clear green price highlights, and strikethrough MSRPs.
2. **Photo & Card Framing:** All `102` rendered `<img>` elements on the dashboard (including lazy-loaded cards verified after full-page scroll) and all `4` `<img>` elements on the Hub loaded with `complete === true && naturalWidth > 0` (`0` broken images). Product packshots sit on crisp neutral studio tiles so dark LEGO bricks remain legible in both Light and Dark modes.
3. **Dark Mode Contrast:** Background (`rgb(9, 13, 22)`) and foreground (`rgb(241, 245, 249)`) maintain strong contrast; discount pills, emerald prices, and muted metadata remain readable without glare, while product image tiles stay bright to prevent dark-object silhouetting.
4. **Mobile Ergonomics (`390px`):** `0px` horizontal overflow (`scrollWidth === innerWidth === 390`). Header utility pills stack neatly, KPI tiles form a balanced `2×2` grid, tab bar scrolls horizontally within its container, channel filter pills wrap cleanly, and cards switch to a clean 1-column stack.

---

## 2. Interactive Controls & Runtime Verification

Verified programmatically via CDP `Runtime.evaluate` against the live page:

- **Initial Deal Count & Podium:** `Showing 81 of 81 verified deals (Stacked / Effective values)` (`33 Tier 1`, `48 Tier 2`).
- **Channel Pills:** 9 pills verified (`All (81)`, `Amazon (42)`, `Target (22)`, `Walmart (6)`, `LEGO.com (13)`, `Best Buy (2)`, `B&N (8)`, `Costco (1)`, `Reddit (3)`). Clicking `Target (22)` updated the feed to `Showing 22 of 81 verified deals`.
- **Search (`#q`) & Clear (`#qClr`):** Entering `"Star Wars"` filtered to `8 of 81`; clicking `#qClr` restored `81 of 81`.
- **Tier Filter (`#tierF`) & Sort (`#sortF`):** Selecting Tier `1` filtered to `33 of 81`; Tier `2` filtered to `48 of 81`. Sorting by `price` placed `#30710 Technic: Skid-Steer Loader ($2.49)` first.
- **Stacked Toggle (`#stackChk`):** Toggling switched count bar label to `Showing 81 of 81 verified deals (Base cash prices)` and updated pricing metrics.
- **Cards / Table Toggle (`#viewCard` / `#viewTbl`):** Table mode rendered `81` `<tbody>` rows; Card mode rendered `81` cards.
- **Modal (`<dialog id="dealDlg">`) & Watchlist (`#savedNavBtn`):** Clicking a card opened `dealDlg` (`open === true`, title `Fortnite Tomatohead`), toggling `#dlgFavBtn` incremented `#savedCnt` to `1`, `#dlgCloseBtn` closed the dialog (`open === false`), and `#savedNavBtn` filtered to `Showing 1 of 81 verified deals (Saved Watchlist)`.
- **Tabs (`#tabBtn-calc`, `#tabBtn-promos`, `#tabBtn-p2p`, `#tabBtn-rejected`):**
  - `40695 HP GWP & Stacker` (`#tab-calc`): Live recalculation verified on `#cPrice` (`$305.98 / $130 HP` progress) and Multi-Channel Estimator (`#mcPrice` `$99.99` → `$94.99` with `5% Target Circle`).
  - `Promo Matrix & Trackers` (`#tab-promos`), `OfferUp & Anti-Scam` (`#tab-p2p`), and `Audit Log` (`#tab-rejected`, `67` rows) all switch and render cleanly.
- **Console / Runtime / Network Errors:** `0` console errors, `0` uncaught exceptions, `0` log errors, `0` failed same-origin network requests.

---

## 3. Live Hosted `.webp` Asset Audit

All **86 / 86 (100%)** unique `.webp` image assets referenced by `lego-doorbuster-deals/index.html` (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/<id>.webp`) were checked via HTTP requests against the live GitHub Pages CDN:

- **Result:** `86 / 86` returned **`HTTP 200 OK`** (`0` failures, `0` 404s).

---

## 4. Link Integrity & Security Audit

### Link Attributes & Proxy Hygiene
- **Redirect Proxy Check (`vertexaisearch` / `grounding-api-redirect`):** `0` occurrences on Dashboard and Hub.
- **External Link Security (`target="_blank" rel="noopener noreferrer"`):** `28 / 28` `<a>` tags/JS templates in `lego-doorbuster-deals/index.html` and `120 / 120` initial rendered external `<a>` elements (plus modal & promo tab links) include `target="_blank"` and `rel="noopener noreferrer"`.
- **Hub Internal Links:** `3 / 3` (`./stock-research-team/`, `./railroad-preemption-visualizer/`, `./lego-doorbuster-deals/`) returned **`HTTP 200 OK`**.

### External URL Verification Matrix
All concrete external URLs embedded in the Dashboard and Hub (excluding XML SVG namespace URI, Google Fonts preconnect origins, and raw JS template literals `${d.url}` / `${d.url2}`) were audited:

| Channel / Source | Count | Direct HTTP Status | Verification Method & Outcome |
|---|---:|---|---|
| **Amazon (`amazon.com/dp/...`)** | 42 | `HTTP 200 OK` | Direct HTTP check (`42/42` PASS) |
| **Target (`target.com/p/...`)** | 22 | `HTTP 200 OK` | Direct HTTP check (`22/22` PASS) |
| **Barnes & Noble (`barnesandnoble.com/...`)** | 9 | `HTTP 200 OK` | Direct HTTP check (`9/9` PASS) |
| **OfferUp (`offerup.com/search?...`)** | 7 | `HTTP 200 OK` | Direct HTTP check (`7/7` PASS) |
| **Walmart (`walmart.com/ip/...`)** | 6 | `HTTP 200 OK` | Direct HTTP check (`6/6` PASS) |
| **GitHub Pages Hub Links (`mmdang90-droid.github.io`)** | 3 | `HTTP 200 OK` | Direct HTTP check (`3/3` PASS) |
| **Best Buy (`bestbuy.com/product/...`)** | 2 | `HTTP 200 OK` | Direct HTTP check (`2/2` PASS) |
| **Reddit (`reddit.com/r/...`)** | 2 | `HTTP 200 OK` | Direct HTTP check (`2/2` PASS) |
| **LEGO.com Offers & Sales Pages** | 2 | `HTTP 200 OK` | Direct HTTP check (`2/2` PASS) |
| **Trackers & Blogs** (`brickset.com` ×2, `dealnews.com`, `9to5toys.com`, `jaysbrickblog.com`, `thebrickfan.com`, `slickdeals.net`, `brickfact.com`) | 8 | `HTTP 200 OK` | Direct HTTP check (`8/8` PASS) |
| **Google Fonts Stylesheets** | 2 | `HTTP 200 OK` | Direct HTTP check (`2/2` PASS) |
| **LEGO.com Product Pages** (`43258`, `40743`, `10353`, `10459`, `40884`, `43033`, `10345`, `40879`, `40816`, `40924`, `76470`, `80118`, `10450`) | 13 | `HTTP 403` (WAF/bot-gated) | Corroborated live via `search_web` (`site:lego.com/en-us/product` + exact `hopsys-castle-game-10450` check): `13/13` PASS |
| **Costco.com Bundle** (`4201029986` Garp/Chopper) | 1 | `HTTP 429` (Akamai rate-limit) | Corroborated live via `search_web` (`site:costco.com 4201029986 LEGO Garp Chopper`): `1/1` PASS |

**Total Concrete External & Internal URLs Audited:** `119` (`105` direct `HTTP 200 OK` + `14` bot-gated retailer product pages corroborated live via `search_web`), `0` dead/404 links, `0` redirect proxies.

---

## 5. Final Sign-Off

```text
DESIGN_QA_APPROVED: YES
LINK_CHECKER_APPROVED: YES
```
