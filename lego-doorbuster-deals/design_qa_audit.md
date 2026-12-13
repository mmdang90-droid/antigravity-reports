# Post-Website Design & Link QA Audit Report — December 13, 2026 (`commit 01ca7d7`)

**Scope:** LIVE published GitHub Pages December 13, 2026 build (`commit 01ca7d7` — **64 active deals**: `24` Tier 1 + `40` Tier 2; **65 hosted `.webp` images**; `23` Audit Log entries; purged `40958` & `43303`) audited via headless Chrome (`1440×900` Light/Dark & `390×844` DPR 2 `mobile: true`) + Node v26.14.0 native WebSocket CDP inspection, live HTTP `200 OK` + Pillow `(640, 480)` `WEBP` verification of all `65` hosted `.webp` assets (`404` confirmed on deleted `40958.webp` & `43303.webp`), 100% external/internal link audit (`92` external `https://` URLs + `1` SVG XMLNS), Target Redsky & Walmart `__NEXT_DATA__` live price/stock checks, and `search_web` corroboration of bot-gated retail URLs.  
**Live URLs & Files Audited:**
- Hub: `https://mmdang90-droid.github.io/antigravity-reports/` (`index.html`, `?theme=light` Desktop `1440×900` & Mobile `390×844` DPR 2)
- Dashboard: `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`lego-doorbuster-deals/index.html`, `?theme=light`, `?theme=dark`, Mobile `390×844` DPR 2, Quick-View `<dialog>`, `SAVEMORE26 Stacker` tab, `Table` view, `Promo Matrix & Trackers` tab, `OfferUp & Anti-Scam` tab, `Audit Log (23)` tab)
- Companion Report: `lego-doorbuster-deals/lego_doorbuster_deals_report.md`

---

## Final Gate Decisions

- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

## Part A — Visual & Interactive Craft Scores (Headless Chrome + CDP on Live GitHub Pages)

| Category | Score | Observed Evidence (Rendered PNGs & CDP Telemetry) |
|---|---:|---|
| **Typography & Hierarchy** | **9.8 / 10** | Crisp `Plus Jakarta Sans` + `JetBrains Mono` display scale, `tabular-nums` alignment across 3 spotlight cards (`10353` `$40.00`, `40743` `$22.39`, `43020` `$112.99`), 4 KPI cards (`64 Active Deals`, `Up to 69.5% Off`, `40743 $22.39 • 75636 • 77243`, `SAVEMORE26 + 2 GWPs`), 64-card grid, `SAVEMORE26` stack calculator, and 64-row table; clear Tier 1/2 badges, MSRP strikethroughs, and `RETIRING` tags. |
| **Photo & Card Framing** | **9.8 / 10** | All `72/72` visible Spotlight + Deals Explorer `<img>` elements (after full-page scroll), `16/16` Stacker `<img>` elements (`88/88` total `<img>` tags on dashboard), `4/4` Hub mosaic images (`40743`, `10353`, `43020`, `10345`), and `65/65` live `.webp` URLs loaded `complete === true` (`naturalWidth > 0`, `640×480` `WEBP`, `0` broken images). Radial-gradient studio pedestals keep product cutouts crisp with balanced padding. |
| **Dark Mode Contrast** | **9.7 / 10** | Deep `#090d16` (`rgb(9, 13, 22)`) canvas with `#111827` (`rgb(17, 24, 39)`) cards, `#f1f5f9` (`rgb(241, 245, 249)`) body text, `#34d399` emerald prices, and vivid rose badges; `<meta name="color-scheme" content="light dark">` adapts native UI and respects system preference (`prefers-color-scheme: dark` verified on default mobile render) plus `?theme=light` / `?theme=dark` overrides. |
| **Mobile Ergonomics (`390×844`, DPR 2)** | **9.8 / 10** | `document.documentElement.scrollWidth === 390` (`window.innerWidth === 390`, **zero horizontal overflow**) on BOTH the Dashboard and Hub (`cardW: 350`). Across all 3 Spotlight cards (`10353`, `40743`, `43020`), `.spot-qv` (`Quick View ›`) stays cleanly on a single unbroken line (`getClientRects().length === 1`, height `17.03125px`), while titles truncate gracefully with ellipsis, the 2×2 KPI grid (`179px` per card) and single-column cards (`366px`) align cleanly. |
| **Interactive Controls & State** | **9.8 / 10** | Native `<dialog id="dealDlg" closedby="any" aria-labelledby="dlgTitle">` with `overscroll-behavior: contain` opens over blurred backdrop (`10353` `Icons Williams Racing FW14B`, image loaded), updates `Saved (1)` watchlist counter, and closes cleanly (`open === false`); `tierF` filters `24 of 64` (Tier 1) & `40 of 64` (Tier 2), Search `Star Wars` filters `3 of 64`, `stackChk` filters `24 of 64`, `Target` channel pill filters `1 of 64`, `Sort: Price (Low → High)` starts at `$5.49`; `Table` view (`role="region" aria-label="Verified LEGO deals table"`) renders `64` rows (`64/64` thumbnails loaded); `SAVEMORE26 Stacker` models default 4-set `$212.46 / $300` (`-$30.00`, `40904` unlocked, `47.9% off ($332.95 val) • 5.1¢/pc`), 6-set `$300+` (`+ 43258 + 40879` → `$300.44 / $300`, `-$50.00`, `45.0%` cash / `49.7%` total value `$472.93 val • 5.2¢/pc`), `+ 10352` unlocking `5009325` Simpsons Living Room GWP (`$19.99 ARV`), and clamps negative `#cPrice = -50` to `0`; `Promo Matrix & Trackers` (`7` rows, `10` links), `OfferUp & Anti-Scam` (`8` links), and `Audit Log (23)` (`23` rows) all pass with `0` console errors, `0` exceptions, and `0` failed network requests. |
| **Hub Page (`index.html`)** | **9.8 / 10** | Balanced centered card layout, `Dec 13, 2026 • 5-Agent Verified • 64 Deals` green pill tag, 2×2 studio mosaic (`40743`, `10353`, `43020`, `10345` all `640×480` `complete: true`), `Explore Dashboard →` CTA, zero horizontal overflow on Desktop (`1440 === 1440`) and Mobile (`390 === 390`), zero console errors. |
| **Composite Design Score** | **9.8 / 10** | **Approved.** |

### Runtime CDP Telemetry Summary (Live GitHub Pages `commit 01ca7d7`)
- **GitHub Pages Propagation:** Confirmed `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` serves `"LEGO Doorbuster Deals — Dec 13, 2026"` / `"64 Active Deals"` (`24 Tier 1 • 40 Tier 2 • 4-Gate`) and `https://mmdang90-droid.github.io/antigravity-reports/` serves `"Dec 13, 2026 • 5-Agent Verified • 64 Deals"`.
- **Desktop Light (`1440×900`, `?theme=light`):** `3` Spotlight cards + `64` deal cards rendered, `72/72` visible Spotlight/Deals `<img>` + `16/16` Stacker `<img>` (`88/88` total `<img>` tags) `complete: true`, `scrollWidth: 1425 <= innerWidth: 1440` (`overflow: false`), `body` `rgb(242, 245, 250)` / `rgb(15, 23, 42)`, `.card` `rgb(255, 255, 255)`, `0` console errors, `0` exceptions, `0` HTTP `>=400` responses, `0` failed requests.
- **Desktop Dark (`1440×900`, `?theme=dark`):** `meta[name="color-scheme"] === "dark"`, `body` `rgb(9, 13, 22)` / `rgb(241, 245, 249)`, `.card` `rgb(17, 24, 39)`, `scrollWidth: 1425 <= innerWidth: 1440`, `0` console errors, `0` failed requests.
- **Mobile (`390×844`, DPR `2`, `mobile: true`):** Dashboard `scrollWidth: 390 === innerWidth: 390` (`overflow: false`), Spotlight `.spot-qv` `getClientRects().length === 1` (`17.03125px` height) across all 3 cards, KPIs `179px` × 4, cards `366px`, `0` console errors, `0` failed requests; Hub Mobile `scrollWidth: 390 === innerWidth: 390` (`cardW: 350`), `0` console errors, `0` failed requests.
- **Hub (`1440×900`, `?theme=light`):** Tag `Dec 13, 2026 • 5-Agent Verified • 64 Deals`, `4/4` mosaic images (`40743`, `10353`, `43020`, `10345`) `640×480` `complete: true`, `scrollWidth: 1440 === innerWidth: 1440`, `0` console errors, `0` failed requests.
- **Inspected Screenshots (via `read_file`):** `live_desktop_light.png`, `live_desktop_dark.png`, `live_mobile_390.png`, `live_hub.png`, `live_hub_mobile.png`, `live_dialog.png`, `live_stacker.png`, `live_table.png`, `live_promos.png` (all 9 visually verified).

---

## Part B — 100% Live Asset & Link Audit

### 1. Hosted `.webp` Image Assets (`65 / 65` Verified Live)
- **Live URL Check (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/<num>.webp`):** `65 / 65` returned `HTTP 200 OK` (`0 FAIL`) and decoded via Pillow as `WEBP` at `(640, 480)`:
  `10345`, `10352`, `10353`, `10425`, `10448`, `10459`, `21067`, `31149`, `31172`, `31173`, `31214`, `31376`, `31377`, `40516`, `40743`, `40816`, `40879`, `40884`, `40904`, `40924`, `42229`, `42654`, `42694`, `43020`, `43033`, `43258`, `43276`, `43282`, `43287`, `43293`, `5009325`, `60442`, `60455`, `60481`, `60482`, `60483`, `60493`, `71459`, `72151`, `72154`, `72164`, `72537`, `75403`, `75420`, `75421`, `75422`, `75427`, `75436`, `75438`, `75446`, `75636`, `75643`, `75646`, `75684`, `76339`, `76470`, `77013`, `77037`, `77050`, `77076`, `77079`, `77243`, `77258`, `80118`, `80120`.
- **Purged Set Verification (`40958` & `43303`):** Both `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/40958.webp` and `43303.webp` returned `HTTP 404` as expected; `0` active `DEALS` entries or `<img>` elements reference `40958` or `43303` (mentions appear strictly in Audit Log / changelog notes).
- **Integrity Coverage:** `0` missing images, `0` orphan `.webp` files on disk. `index.html` references `4` `.webp` assets (`10345`, `10353`, `40743`, `43020`); `lego-doorbuster-deals/index.html` references all `65 / 65` `.webp` assets (`64` in `DEALS` + `40904` GWP in `SAVEMORE26 Stacker`).

### 2. External & Internal Link Audit (`92` External `https://` URLs + `1` Inline SVG XMLNS = `93` Unique URIs)
- **Redirect Proxy Scan:** `0` `vertexaisearch` or `grounding-api-redirect` URLs across `index.html`, `lego-doorbuster-deals/index.html`, and `lego-doorbuster-deals/lego_doorbuster_deals_report.md`.
- **Link Security Attributes:** `100%` of external `<a>` elements across static HTML (`22` in `lego-doorbuster-deals/index.html`) and JS template-rendered views (`97` in default view, `64` in table view, `10` in promos tab, `8` in P2P tab) include `target="_blank" rel="noopener noreferrer"` (`0` missing).

| Channel / Domain | URLs Audited | Live HTTP Status | Verification Status | Notes |
|---|---:|---|---|---|
| **Amazon (`amazon.com/dp/...`)** | 43 | `200` (43/43) | **PASS** | `3` ASINs (`B0DRW5B52V` `42654`, `B0DRW88QG9` `40743`, `B0G2T3J4M3` `76339`) returned full `250KB` PDP HTML; `40` returned `200` Amazon challenge (`3,781` bytes), with new/restored Dec 13 ASINs (`B0FMS891HB` `31376`, `B0DRW4WND2` `75636`, `B0DHLFGNMM` `77243`, `B0FMS68JY9` `60481`, `B0FMS7HXQ6` `60483`, `B0FMS7PPHV` `31377`, `B0FMYWMB4X` `75420`, `B0FMYWXY7S` `75421`, `B0FMYVKFVT` `75446`, `B0GHYFH499` `72164`) corroborated via `search_web`. |
| **LEGO.com (`lego.com/en-us/...`)** | 18 | `200` (1), `403` Akamai WAF (17) | **PASS** | `lego-offers-promotions` (`200 OK`, `250KB`) + `17` canonical product URLs (`43033`, `10459`, `40743`, `40816`, `40884`, `77076`, `40879`, `76470`, `40516`, `10345`, `80118`, `43258`, `40924`, `31172`, `10352`, `21067`, `10353`) corroborated via `search_web`. |
| **Walmart (`walmart.com/ip/...`)** | 6 | `200` (6/6 full HTML) | **PASS** | Active Item IDs `17095907731` (`60493` `$31.49`), `18711664871` (`77079` `$9.99`), `17709163432` (`72151` `$47.96`), `18677920901` (`72164` `$56.00`), `17048173586` (`75421` `$55.95`), `18677920896` (`42229` `$51.99`) all verified `IN_STOCK` via `__NEXT_DATA__`. |
| **Target (`target.com/p/...`)** | 1 | `200` (1/1 full HTML) | **PASS** | Active TCIN `A-1006979544` (`75643` Tony Tony Chopper) returned `HTTP 200 OK` and verified `$39.99` (reg `$69.99`) via Target Redsky API (`TCIN 95046299` `40958` confirmed reverted to `$27.99` and purged). |
| **Kohl's (`kohls.com/product/...`)** | 1 | `403` WAF | **PASS** | `prd-79079513/lego-kpop-demon-hunters-derpy-tiger-sussie-bird-72537.jsp` corroborated via `search_web`. |
| **Macy's (`macys.com/shop/product/...`)** | 1 | `403` WAF | **PASS** | `ID=26415623` corroborated via `search_web` as LEGO Seasonal Prosperity Carp Leaping (`80120`). |
| **Costco (`costco.com/p/-/...`)** | 1 | `429` bot-gate | **PASS** | `4201029986` corroborated via `search_web` as LEGO ONE PIECE Garp's Marine Battleship (`75646`) + Tony Tony Chopper (`75643`) bundle. |
| **Reddit (`reddit.com/r/...`)** | 2 | `200` (2/2) | **PASS** | `r/Legomarket/comments/1xybriz/...` and `r/legodeal/comments/1ygucy9/...`. |
| **Editorial / Trackers** | 8 | `200` (8/8) | **PASS** | `brickset.com/`, `brickset.com/buy/country-us/vendor-amazon`, `dealnews.com/c186/Gaming-Toys/`, `jaysbrickblog.com/...`, `thebrickfan.com/...`, `9to5toys.com/2026/12/09/...`, `slickdeals.net/f/20503581-...`, `brickfact.com/lego-deals`. |
| **OfferUp Pickup Searches** | 7 | `200` (7/7) | **PASS** | Canonical `offerup.com/search?q=LEGO&condition=new&delivery_param=p...` local-pickup-only URLs across 6 metros + general sealed search. |
| **Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`) & SVG XMLNS** | 5 | `200` (2 CSS), `404` (2 preconnect origins), `XMLNS` (1) | **PASS** | Both font stylesheets returned `HTTP 200 OK` and loaded cleanly in Chrome with `0` console errors (`fonts.googleapis.com` and `fonts.gstatic.com` bare origins are `<link rel="preconnect">` hints); `http://www.w3.org/2000/svg` is an inline SVG favicon XML namespace URI. |
