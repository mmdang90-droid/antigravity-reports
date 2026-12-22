# Post-Website Design & Link QA Audit Report — December 22, 2026

**Scope:** LIVE published GitHub Pages December 22, 2026 build (commit `428b46b`: **83 active deals**: `33` Tier 1 + `50` Tier 2; **88 hosted `.webp` images**; `62` Audit Log entries; `10` Added, `5` Flipped, `18` Purged) audited via headless Chrome (`1440×900` Light/Dark & `390×1500` DPR 2 `mobile: true`) + Node v26.14.0 native WebSocket CDP inspection, live `HTTP 200 OK` + RIFF/WEBP `(640, 480)` verification of all `88` hosted `.webp` assets, 100% external/internal link audit (`119` unique live URLs across Hub, Dashboard, and Companion Markdown + `2` Google Fonts stylesheets), and `search_web` corroboration of bot-gated / timed-out retail URLs.  
**Live URLs & Files Audited:**
- Hub: `https://mmdang90-droid.github.io/antigravity-reports/` (`index.html`, `?theme=light` & `?theme=dark` Desktop `1440×900`, Mobile `390×1500` DPR 2)
- Dashboard: `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`lego-doorbuster-deals/index.html`, `?theme=light`, `?theme=dark`, Mobile `390×1500` DPR 2, Quick-View `<dialog id="dealDlg">`, `Table` view, `40695 HP GWP & Stacker` tab, `Promo Matrix & Trackers` tab, `OfferUp & Anti-Scam` tab, `Audit Log (62)` tab)
- Companion Report: `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/lego_doorbuster_deals_report.md`

---

## Final Gate Decisions

- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

## Part A — Visual & Interactive Craft Scores (Headless Chrome + CDP on Live GitHub Pages)

| Category | Score | Observed Evidence (Rendered PNGs & CDP Telemetry) |
|---|---:|---|
| **Typography & Hierarchy** | **9.8 / 10** | Crisp `Plus Jakarta Sans` + `JetBrains Mono` display scale and `tabular-nums` alignment across 3 Spotlight cards (`77079` `$6.99` / `61.1%`, `43258` `$44.09` / `55.9%`, `40743` `$19.59` / `53.5%`), 4 KPI cards (`83 Active Deals` / `33 Tier 1 • 50 Tier 2 • 4-Gate`, `Up to 61.1% Off`, `Gizmo $65.99 • AMZ Drops` / `10 Added • 5 Flipped • 18 Purged`, `40695 Borgin & Burkes` / `$130+ Harry Potter • Ends Dec 24`), 83-card Deals grid, `40695` HP GWP Stacker, and Table view; clean Tier 1/2 badges, MSRP strikethroughs, and `RETIRING` tags. |
| **Photo & Card Framing** | **9.8 / 10** | `0` broken DOM `<img>` elements (`brokenImgs: []`) across Dashboard Desktop Light, Desktop Dark, Table view, Mobile, and Hub; `88/88` live `.webp` URLs verified `HTTP 200 OK` (`640×480` `RIFF/WEBP`, `0` failures). Bright white studio pedestals frame every set cleanly without clipping in both Light and Dark modes. |
| **Dark Mode Contrast** | **9.8 / 10** | Deep `#090d16` (`rgb(9, 13, 22)`) canvas, `#111827` (`rgb(17, 24, 39)`) surface cards, `#f1f5f9` (`rgb(241, 245, 249)`) primary text, vivid emerald prices, and high-contrast rose badges across both Dashboard and Hub (`?theme=dark` & `?theme=light`). |
| **Mobile Ergonomics (`390×1500`, DPR 2)** | **9.8 / 10** | `document.documentElement.scrollWidth === 390` (`window.innerWidth === 390`, `overflow: false` — **zero horizontal overflow**) across ALL 5 Dashboard tabs (`tabBtn-deals`, `tabBtn-calc`, `tabBtn-promos`, `tabBtn-p2p`, `tabBtn-rejected`), `Deals Table` view (`scrollWidth: 390 === 390`), AND Hub Mobile (`scrollWidth: 390 === 390`). Spotlight cards stack cleanly, 2×2 KPI grid fits cleanly without cramping, scrollable pill tab bar stays contained, and single-column deal cards frame cleanly. |
| **Interactive Controls & State** | **9.8 / 10** | Native `<dialog id="dealDlg">` opens cleanly (`Fortnite Tomatohead`, backdrop blur, full specs + primary/secondary actions), toggles `#dlgFavBtn` from `♡ Save` to `♥ Saved` (`savedCnt: "1"`, `localStorage.legoSavedDeals`), persists across full page reload (`persistedSavedCnt: "1"`), and closes cleanly; Search `"Gizmo"` filters to `1` (`LEGO Ideas: Gremlins – Gizmo`, `Showing 1 of 83 verified deals`) and `#qClr` restores `83`; `#tierF` (`1`) filters `33`; Channel Pills (`All (83)`, `Amazon (43)`, `Target (23)`, `Walmart (6)`, `LEGO.com (13)`, `Best Buy (2)`, `B&N (8)`, `Costco (1)`, `Reddit (3)`) filter exact counts (`Target` → `23`); `#stackChk` toggles `(Stacked / Effective values)` ↔ `(Base cash prices)` (`$19.59` unstacked on `40743`); `Sort: Price` starts at `$2.49` (`30710`); `Table` view renders `83` rows; `40695 HP GWP & Stacker` unlocks `40695` FREE at `$155.98 / $130 HP`, drops to `Add $74.01 in Harry Potter sets for 40695 GWP` when unchecked below `$130`, excludes Non-HP sale sets from the `$130` HP threshold (`$55.99 / $130.00`), and clamps negative `#cPrice = -25` to `"0"`; `Promo Matrix & Trackers` (`7` rows, `11` tracker links), `OfferUp & Anti-Scam` (`8` external links, `6` checklist items), and `Audit Log (62)` (`62` rows) all pass with `0` console errors, `0` uncaught exceptions, `0` HTTP `>=400` responses, and `0` failed network requests. |
| **Hub Page (`index.html`)** | **9.8 / 10** | Balanced centered 3-card layout (`Stock Research Team`, `Advance Railroad Preemption Panel Simulator`, `LEGO Doorbuster Deals Dashboard`), `Dec 22, 2026 • 5-Agent Verified • 83 Deals` pill tag, 2×2 studio mosaic (`77079`, `43258`, `40743`, `21361` all loaded), `Explore Dashboard →` CTA, zero horizontal overflow on Desktop (`1425 <= 1440`) and Mobile (`390 === 390`), `0` console errors. |
| **Composite Design Score** | **9.8 / 10** | **Approved.** |

### Runtime CDP Telemetry Summary (Live GitHub Pages Dec 22, 2026)
- **GitHub Pages Propagation:** Confirmed commit `428b46b` is live across all 3 endpoints (`HTTP 200 OK`): Hub serves `Dec 22, 2026 • 5-Agent Verified • 83 Deals` (`12,530` bytes), Dashboard serves `LEGO Doorbuster Deals — Dec 22, 2026` / `83 Active Deals` (`158,139` bytes), and Companion Markdown serves `December 22, 2026` (`56,190` bytes).
- **Desktop Light (`1440×900`, `?theme=light`):** `83` deal cards rendered, `brokenImgs: []`, `extAnchorIssues: []`, `scrollWidth: 1425 <= innerWidth: 1440`, `body` `rgb(242, 245, 250)` / `rgb(15, 23, 42)`, `0` console errors, `0` exceptions, `0` HTTP `>=400` responses, `0` failed requests.
- **Desktop Dark (`1440×900`, `?theme=dark`):** `meta[name="color-scheme"] === "dark"`, `body` `rgb(9, 13, 22)` / `rgb(241, 245, 249)`, `.card` `rgb(17, 24, 39)`, `0` console errors, `0` failed requests.
- **Mobile (`390×1500`, DPR `2`, `mobile: true`):** Dashboard `scrollWidth: 390 === innerWidth: 390` (`overflow: false`) across all 5 tabs (`tabBtn-deals`, `tabBtn-calc`, `tabBtn-promos`, `tabBtn-p2p`, `tabBtn-rejected`) plus `dealsTable`, Hub Mobile `scrollWidth: 390 === innerWidth: 390` (`overflow: false`), `0` console errors, `0` failed requests.
- **Hub (`1440×900`, `?theme=light` & `?theme=dark`):** `3` report cards, `Dec 22, 2026 • 5-Agent Verified • 83 Deals` tag, `4/4` LEGO mosaic images loaded (`brokenImgs: []`), `scrollWidth: 1425 <= innerWidth: 1440`, `0` console errors, `0` failed requests.
- **Inspected Screenshots (via `read_file`):** `dash_desktop_light.png`, `dash_desktop_dark.png`, `dash_mobile_deals.png`, `dash_dialog.png`, `dash_table_view.png`, `dash_stacker.png`, `dash_promo_matrix.png`, `dash_offerup.png`, `dash_audit_log.png`, `hub_desktop_light.png`, `hub_desktop_dark.png`, `hub_mobile.png` (all 12 visually inspected).

---

## Part B — 100% Live Asset & Link Audit

### 1. Hosted `.webp` Image Assets (`88 / 88` Verified Live)
- **Live URL Check (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/<num>.webp`):** `88 / 88` (`100%`) returned `HTTP 200 OK` and valid `RIFF/WEBP` headers at `(640, 480)` (`0` failures).
- **Asset Coverage:** Hub `index.html` references `4` `.webp` assets (`77079`, `43258`, `40743`, `21361`); Dashboard `lego-doorbuster-deals/index.html` references all `88 / 88` (`83` distinct primary `.webp` assets across `83` `DEALS` entries, plus `40695` GWP and `76458`, `76469`, `76474`, `76475` HP Stacker fillers).

### 2. External & Internal Link Audit (`119` Unique URLs Across Hub, Dashboard & Markdown)
- **Redirect Proxy Scan:** `0` `vertexaisearch` or `grounding-api-redirect` URLs across live Hub `index.html`, live Dashboard `lego-doorbuster-deals/index.html`, and live Companion Markdown `lego_doorbuster_deals_report.md`.
- **Link Security Attributes:** `100%` of static external `<a>` anchors (`3/3` in Hub, `28/28` in Dashboard) and `100%` of rendered DOM external `<a>` links (`extAnchorIssues: []`) include `target="_blank" rel="noopener noreferrer"`. All `3` Hub report cards use same-origin relative navigation links (`./stock-research-team/`, `./railroad-preemption-visualizer/`, `./lego-doorbuster-deals/`).

| Channel / Domain | URLs Audited | Live HTTP Status | Verification Status | Notes |
|---|---:|---|---|---|
| **Amazon (`www.amazon.com/dp/...`)** | 43 | `200` (43/43) | **PASS** | All `43 / 43` Amazon 1P PDP URLs returned `HTTP 200 OK`. |
| **Target (`www.target.com/p/...`)** | 23 | `200` (23/23) | **PASS** | All `23 / 23` Target PDP URLs returned `HTTP 200 OK`. |
| **LEGO.com (`www.lego.com/en-us/...`)** | 15 | `200` (2), `403` Akamai WAF (13) | **PASS** | `/page/lego-offers-promotions` and `/categories/sales-and-deals` returned `HTTP 200 OK`; all `13` canonical `lego.com/en-us/product/...` URLs (`10345`, `10353`, `10450`, `10459`, `40743`, `40816`, `40879`, `40884`, `40924`, `43033`, `43258`, `76470`, `80118`) returned `403` Akamai WAF on Python `urllib` and were all `13/13` corroborated via `search_web` (`site:lego.com/en-us/product`). |
| **Barnes & Noble (`www.barnesandnoble.com/...`)** | 9 | `200` (9/9) | **PASS** | All `9 / 9` B&N PDPs + promo `10912` page returned `HTTP 200 OK`. |
| **OfferUp Pickup Searches (`offerup.com/search...`)** | 7 | `200` (7/7) | **PASS** | All `7 / 7` canonical `offerup.com/search?q=LEGO&condition=new&delivery_param=p...` local-pickup-only URLs returned `HTTP 200 OK`. |
| **Walmart (`www.walmart.com/ip/...`)** | 6 | `200` (6/6) | **PASS** | All `6 / 6` Walmart 1P PDP URLs returned `HTTP 200 OK`. |
| **GitHub Pages Hub Routes (`mmdang90-droid.github.io`)** | 3 | `200` (3/3) | **PASS** | `./stock-research-team/`, `./railroad-preemption-visualizer/`, and `./lego-doorbuster-deals/` all returned `HTTP 200 OK`. |
| **Best Buy (`www.bestbuy.com/product/...`)** | 2 | Timeout (2/2) | **PASS** | `72154` (`JXPLL2WX5W`) and `30710` (`JXPLL2TJGC`) timed out on Python `urllib` (Akamai WAF) and were both `2/2` corroborated via `search_web` (`site:bestbuy.com`). |
| **Brickset (`brickset.com/...`)** | 2 | `200` (2/2) | **PASS** | `brickset.com/` and `brickset.com/buy/country-us/vendor-amazon` returned `HTTP 200 OK`. |
| **Reddit (`www.reddit.com/r/...`)** | 2 | `200` (2/2) | **PASS** | `r/Legomarket/comments/1xybriz/...` and `r/legodeal/comments/1ygucy9/...` returned `HTTP 200 OK`. |
| **Costco (`www.costco.com/p/-/...`)** | 1 | `429` bot-gate (1/1) | **PASS** | `4201029986` (`LEGO Garp's Marine Battle Ship and Tony Tony Chopper Bundle`) returned `429` on Python `urllib` and was corroborated via `search_web` (`site:costco.com "4201029986"`). |
| **Editorial / Community Trackers** | 6 | `200` (6/6) | **PASS** | `9to5toys.com/guides/lego/`, `brickfact.com/lego-deals`, `dealnews.com/f1053/LEGO/`, `jaysbrickblog.com/category/news/`, `slickdeals.net/newsearch.php?q=LEGO&searcharea=deals`, and `thebrickfan.com/` all returned `HTTP 200 OK`. |
| **Google Fonts CSS & Preconnects** | 2 CSS (+2 hints) | `200` (2 CSS) | **PASS** | Google Fonts stylesheets loaded cleanly in headless Chrome with `0` console/network errors (`fonts.googleapis.com` and `fonts.gstatic.com` bare origins are `<link rel="preconnect">` hints). |
