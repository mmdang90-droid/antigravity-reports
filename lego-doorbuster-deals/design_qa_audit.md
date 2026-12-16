# Post-Website Design & Link QA Audit Report — December 16, 2026 (`commit c5b1e74`)

**Scope:** LIVE published GitHub Pages December 16, 2026 build (`commit c5b1e74` — **82 active deals**: `37` Tier 1 + `45` Tier 2; **82 hosted `.webp` images**; `37` Audit Log entries; purged `10352`, `5009325`, `77037`, `71837`, `76354`, `60508`, `71860`) audited via headless Chrome (`1440×900` Light/Dark & `390×1500` DPR 2 `mobile: true`) + Node v26.14.0 native WebSocket CDP inspection, live HTTP `200 OK` + Pillow `(640, 480)` `WEBP` verification of all `82` hosted `.webp` assets (`404` confirmed on all `7` purged `.webp` files), 100% external/internal link audit (`130` unique `https://` URLs + `1` inline SVG XMLNS = `131` unique URIs), and `search_web` corroboration of all bot-gated / timed-out retail URLs.  
**Live URLs & Files Audited:**
- Hub: `https://mmdang90-droid.github.io/antigravity-reports/` (`index.html`, `?theme=light` & `?theme=dark` Desktop `1440×900`, Mobile `390×1500` DPR 2)
- Dashboard: `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`lego-doorbuster-deals/index.html`, `?theme=light`, `?theme=dark`, Mobile `390×1500` DPR 2, Quick-View `<dialog>`, `SAVEMORE26 Stacker` tab, `Table` view, `Promo Matrix & Trackers` tab, `OfferUp & Anti-Scam` tab, `Audit Log (37)` tab)
- Companion Report: `lego-doorbuster-deals/lego_doorbuster_deals_report.md`

---

## Final Gate Decisions

- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

## Part A — Visual & Interactive Craft Scores (Headless Chrome + CDP on Live GitHub Pages)

| Category | Score | Observed Evidence (Rendered PNGs & CDP Telemetry) |
|---|---:|---|
| **Typography & Hierarchy** | **9.8 / 10** | Crisp `Plus Jakarta Sans` + `JetBrains Mono` display scale and `tabular-nums` alignment across 3 Spotlight cards (`40958` `$17.49`, `40743` `$20.99`, `72160` `$65.99`), 4 KPI cards (`82 Active Deals`, `Up to 69.5% Off`, `Macy's 40% • AMZ & B&N`, `SAVEMORE26 + 40904`), 82-card Deals grid, `SAVEMORE26` Stacker, and 82-row Table; clean Tier 1/2 badges, MSRP strikethroughs, and `Retiring` tags. |
| **Photo & Card Framing** | **9.8 / 10** | All `89/89` visible Spotlight + Deals Explorer `<img>` elements on initial load, all `15/15` `SAVEMORE26 Stacker` `<img>` elements upon activating `#tab-calc`, all `82/82` Table thumbnails (`brokenThumbs: 0`), `104/104` DOM `<img>` elements in mobile full-load (`brokenCount: 0`), `4/4` Hub mosaic images (`40958`, `40743`, `72160`, `43020`), and `82/82` live `.webp` URLs returned `HTTP 200 OK` (`640×480` `WEBP`, `0` broken images). Radial-gradient studio pedestals frame every set cleanly. |
| **Dark Mode Contrast** | **9.7 / 10** | Deep `#090d16` (`rgb(9, 13, 22)`) canvas, `#111827` (`rgb(17, 24, 39)`) cards, `#f1f5f9` (`rgb(241, 245, 249)`) primary text, vivid emerald prices, and high-contrast rose badges across both Dashboard and Hub (`?theme=dark`, `?theme=light`, and `themeBtn` cycle `light` → `dark` → `light dark`). |
| **Mobile Ergonomics (`390×1500`, DPR 2)** | **9.8 / 10** | `document.documentElement.scrollWidth === 390` (`window.innerWidth === 390`, **zero horizontal overflow**) on BOTH the Dashboard and Hub (`cardW: 350`). Across all 3 Spotlight cards (`40958`, `40743`, `72160`), `.spot-qv` (`Quick View ›`) remains on a single unbroken line (`getClientRects().length === 1`, `70.25px × 17.03125px`), titles truncate cleanly with ellipsis, the 2×2 KPI grid renders at `179px` per card, and single-column deal cards render cleanly at `366px`. |
| **Interactive Controls & State** | **9.8 / 10** | Native `<dialog id="dealDlg">` opens cleanly (`open: true`, `40958` `Seasonal: Christmas Stocking Hanging Decoration`, `640×480` image loaded), increments `Saved (1)` watchlist counter, and closes cleanly (`open === false`); Search `Star Wars` filters `11 of 82` and clear button `qClr` restores `82 of 82`; `tierF` filters `37 of 82` (Tier 1) & `45 of 82` (Tier 2); `Macy's (6)` filters `6 of 82`; `B&N (5)` filters `5 of 82`; `stackChk` toggles `Stacked / Effective values` ↔ `Base cash prices`; `Sort: Price (Low → High)` starts at `Fortnite Tomatohead \| $5.49`; `Table` view renders `82` rows (`82/82` thumbs loaded); `SAVEMORE26 Stacker` models default 4-set `$226.96 / $300` (`-$30.00`, `$196.96` checkout cash / `43.7%` off set MSRP, `40904` unlocked, `49.1% off ($367.95 val) • 5.5¢/pc`), 8-set `$300+` (`$302.42 / $300`, `-$50.00`, `$252.42` cash / `45.7%`, `50.3% off ($482.91 val) • 5.1¢/pc`), and clamps negative `#cPrice = -50` to `0`; `Promo Matrix & Trackers` (`7` rows, `13` links), `OfferUp & Anti-Scam` (`8` links, `6` checkboxes), and `Audit Log (37)` (`37` rows, `1` link) all pass with `0` console errors, `0` exceptions, and `0` failed network requests. |
| **Hub Page (`index.html`)** | **9.8 / 10** | Balanced centered card, `Dec 16, 2026 • 5-Agent Verified • 82 Deals` green pill tag, 2×2 studio mosaic (`40958`, `40743`, `72160`, `43020` all `640×480` `complete: true`), `Explore Dashboard →` CTA, zero horizontal overflow on Desktop (`1440 === 1440`) and Mobile (`390 === 390`), `0` console errors. |
| **Composite Design Score** | **9.8 / 10** | **Approved.** |

### Runtime CDP Telemetry Summary (Live GitHub Pages `commit c5b1e74`)
- **GitHub Pages Propagation:** Confirmed `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` serves `"LEGO Doorbuster Deals — Dec 16, 2026"` / `"82 Active Deals"` (`37 Tier 1 • 45 Tier 2 • 4-Gate`) and `https://mmdang90-droid.github.io/antigravity-reports/` serves `"Dec 16, 2026 • 5-Agent Verified • 82 Deals"`.
- **Desktop Light (`1440×900`, `?theme=light`):** `3` Spotlight cards + `82` deal cards rendered, `89/89` visible Spotlight/Deals `<img>` loaded immediately (`15` lazy `<img>` inside hidden `#tab-calc` load `0` broken when `#tabBtn-calc` is clicked), `scrollWidth: 1425 <= innerWidth: 1440` (`overflow: false`), `body` `rgb(242, 245, 250)` / `rgb(15, 23, 42)`, `.card` `rgb(255, 255, 255)`, `0` console errors, `0` exceptions, `0` HTTP `>=400` responses, `0` failed page requests.
- **Desktop Dark (`1440×900`, `?theme=dark`):** `meta[name="color-scheme"] === "dark"`, `body` `rgb(9, 13, 22)` / `rgb(241, 245, 249)`, `.card` `rgb(17, 24, 39)`, `scrollWidth: 1425 <= innerWidth: 1440`, `0` console errors, `0` failed requests.
- **Mobile (`390×1500`, DPR `2`, `mobile: true`):** Dashboard `scrollWidth: 390 === innerWidth: 390` (`overflow: false`), `104/104` `<img>` `complete: true` (`brokenCount: 0`), Spotlight `.spot-qv` `getClientRects().length === 1` (`70.25px × 17.03125px`) across all 3 cards, KPIs `179px` × 4, cards `366px`, `0` console errors, `0` failed requests; Hub Mobile `scrollWidth: 390 === innerWidth: 390` (`cardW: 350`), `0` console errors, `0` failed requests.
- **Hub (`1440×900`, `?theme=light` & `?theme=dark`):** Tag `Dec 16, 2026 • 5-Agent Verified • 82 Deals`, `4/4` mosaic images (`40958`, `40743`, `72160`, `43020`) `640×480` `complete: true`, `scrollWidth: 1440 === innerWidth: 1440`, `0` console errors, `0` failed requests.
- **Inspected Screenshots (via `read_file`):** `live_desktop_light.png`, `live_desktop_dark.png`, `live_mobile_390.png`, `live_hub.png`, `live_hub_dark.png`, `live_hub_mobile.png`, `live_dialog.png`, `live_stacker.png`, `live_table.png`, `live_promos.png`, `live_p2p.png`, `live_audit.png` (all 12 visually verified).

---

## Part B — 100% Live Asset & Link Audit

### 1. Hosted `.webp` Image Assets (`82 / 82` Verified Live)
- **Live URL Check (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/<num>.webp`):** `82 / 82` returned `HTTP 200 OK` (`0 FAIL`) and decoded via Pillow as `WEBP` at `(640, 480)`:
  `10280`, `10309`, `10313`, `10345`, `10353`, `10425`, `10450`, `10459`, `11212`, `21355`, `31147`, `31149`, `31172`, `31173`, `31214`, `31376`, `31377`, `40524`, `40725`, `40743`, `40816`, `40820`, `40879`, `40884`, `40904`, `40924`, `40958`, `42204`, `42229`, `42653`, `42654`, `42694`, `43020`, `43033`, `43258`, `43276`, `43277`, `43282`, `43287`, `43293`, `60442`, `60455`, `60481`, `60482`, `60483`, `71441`, `71459`, `71871`, `72038`, `72151`, `72154`, `72160`, `72161`, `72164`, `75403`, `75420`, `75421`, `75422`, `75424`, `75425`, `75427`, `75436`, `75438`, `75446`, `75448`, `75636`, `75643`, `75646`, `75684`, `75689`, `75691`, `76339`, `76470`, `77013`, `77050`, `77076`, `77079`, `77082`, `77240`, `77258`, `80118`, `80120`.
- **Purged Set Verification (`10352`, `5009325`, `77037`, `71837`, `76354`, `60508`, `71860`):** All `7 / 7` deleted `.webp` URLs returned `HTTP 404` as expected; `0` active `DEALS` entries or `<img>` elements reference any purged set.
- **Integrity Coverage:** `0` missing images, `0` orphan `.webp` files on disk. `index.html` references `4` `.webp` assets (`40958`, `40743`, `72160`, `43020`); `lego-doorbuster-deals/index.html` references all `82 / 82` `.webp` assets (`81` distinct `.webp` across `82` `DEALS` entries — `STACK` 4-mosaic and Costco `2005289` 2-mosaic — plus `40904.webp` GWP in `SAVEMORE26 Stacker`).

### 2. External & Internal Link Audit (`130` Unique `https://` URLs + `1` Inline SVG XMLNS = `131` Unique URIs)
- **Redirect Proxy Scan:** `0` `vertexaisearch` or `grounding-api-redirect` URLs across live `index.html`, live `lego-doorbuster-deals/index.html`, and `lego-doorbuster-deals/lego_doorbuster_deals_report.md`.
- **Link Security Attributes:** `100%` of external `<a>` elements across static HTML and JS template-rendered views (`DEALS` cards/modal/table, Promo Matrix, OfferUp/P2P, Audit Log) include `target="_blank" rel="noopener noreferrer"` (`0` missing).

| Channel / Domain | URLs Audited | Live HTTP Status | Verification Status | Notes |
|---|---:|---|---|---|
| **Amazon (`amazon.com/dp/...`)** | 45 | `200` (45/45) | **PASS** | All `45 / 45` active Amazon DP URLs returned `HTTP 200 OK` (including Dec 16 additions `43277` `B0FMS3Q7N9`, `71441`, `72038`, `11212`, `75643` `B0G2T1W5S9`; purged `77037` `B0DHLHC8WN` removed). |
| **Target (`target.com/...`)** | 24 | `200` (24/24) | **PASS** | All `23 / 23` Target PDP URLs + Circle Star Wars DOTD `/pl/639065461` returned `HTTP 200 OK`. |
| **LEGO.com (`lego.com/en-us/...`)** | 15 | `200` (1), `403` Akamai WAF (14) | **PASS** | `/page/lego-offers-promotions` (`200 OK`) + all `14` canonical product URLs (`10345`, `10353`, `10450`, `10459`, `31172`, `40743`, `40816`, `40879`, `40884`, `40924`, `43033`, `43258`, `76470`, `80118`) corroborated via `search_web` (`10352` removed). |
| **Walmart (`walmart.com/ip/...`)** | 9 | `200` (9/9) | **PASS** | All `9 / 9` Walmart 1P PDP URLs (including Dec 16 additions `72161`, `10313`, `77240`, `75425`) returned `HTTP 200 OK`. |
| **Macy's (`macys.com/...`)** | 7 | `403` Akamai WAF (7/7) | **PASS** | `6` Dec 16 product PDPs (`72160` `ID=26415626`, `42204` `ID=23294706`, `40725` `ID=26180902`, `31147` `ID=17294577`, `10450` `ID=23268991`, `60442` `ID=21000946`) + Today-Only LEGO Flash Sale (`id=341208`) all corroborated via `search_web`. |
| **Barnes & Noble (`barnesandnoble.com/...`)** | 6 | `200` (6/6) | **PASS** | `5` live `InStock` Dec 16 PDPs (`77082`, `71871`, `75689`, `80120`, `42653`) + `/shop/25-off-select-lego-10912` returned `HTTP 200 OK` (purged OOS `71837`, `76354`, `60508`, `71860` removed). |
| **Scheels (`scheels.com/p/...`)** | 1 | `200` (1/1) | **PASS** | `10309` Botanicals Succulents (`https://www.scheels.com/p/46900003008`) returned `HTTP 200 OK`. |
| **Costco (`costco.com/p/-/...`)** | 1 | `429` bot-gate (1/1) | **PASS** | `4201029986` corroborated via `search_web` as LEGO Garp's Marine Battle Ship (`75646`) + Tony Tony Chopper (`75643`) bundle. |
| **Best Buy (`bestbuy.com/product/...`)** | 1 | Read timeout (1/1) | **PASS** | Secondary reference link (`Check BB $47.99*` on `75425`) `https://www.bestbuy.com/product/lego-star-wars-smart-play-mos-eisley-cantina-set-75425/JXPLL2HV5T` corroborated via `search_web`. |
| **Reddit (`reddit.com/r/...`)** | 2 | `200` (2/2) | **PASS** | `r/Legomarket/comments/1xybriz/...` and `r/legodeal/comments/1ygucy9/...`. |
| **Editorial / Trackers** | 8 | `200` (8/8) | **PASS** | `brickset.com/`, `brickset.com/buy/country-us/vendor-amazon`, `dealnews.com/f1053/LEGO/`, `jaysbrickblog.com/...`, `thebrickfan.com/...`, `9to5toys.com/2026/12/16/lego-fifa-world-cup-trophy/`, `slickdeals.net/f/20503581-...`, `brickfact.com/lego-deals`. |
| **OfferUp Pickup Searches** | 7 | `200` (7/7) | **PASS** | Canonical `offerup.com/search?q=LEGO&condition=new&delivery_param=p...` local-pickup-only URLs across 6 metros + general sealed search. |
| **Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`) & SVG XMLNS** | 4 (+1) | `200` (2 CSS), `404` (2 preconnect origins), `XMLNS` (1) | **PASS** | Both font stylesheets returned `HTTP 200 OK` and loaded cleanly in Chrome with `0` console errors (`fonts.googleapis.com` and `fonts.gstatic.com` bare origins are `<link rel="preconnect">` hints); `http://www.w3.org/2000/svg` is an inline SVG favicon XML namespace URI. |
