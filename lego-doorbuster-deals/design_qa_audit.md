# Post-Website Design & Link QA Audit Report — December 11, 2026 (`commit 6e075fb`)

**Scope:** LIVE published GitHub Pages December 11, 2026 build (`commit 6e075fb` — post live prior-post re-validation purge of 4 reverted Target deals `75430`, `77259`, `11211`, `75424` and shift of `10459` to LEGO.com; **53 active deals**: `30` Tier 1 + `23` Tier 2; **56 hosted `.webp` images**) audited via headless Chrome (`1440×900` Light/Dark & `390×1500` DPR 2 mobile) + CDP WebSocket inspection, live HTTP `200 OK` + Pillow pixel verification of all `56` hosted `.webp` assets, 100% external link audit, and `search_web` corroboration of bot-gated retail URLs.  
**Live URLs & Files Audited:**
- Hub: `https://mmdang90-droid.github.io/antigravity-reports/` (`index.html`, `?theme=light`)
- Dashboard: `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`lego-doorbuster-deals/index.html`, `?theme=light`, `?theme=dark`, Mobile `390×1500` DPR 2, Quick-View `<dialog>`, `SAVEMORE26 Stacker` tab, `Table` view)
- Companion Report: `lego-doorbuster-deals/lego_doorbuster_deals_report.md`

---

## Final Gate Decisions

- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

## Part A — Visual & Interactive Craft Scores (Headless Chrome + CDP on Live GitHub Pages)

| Category | Score | Observed Evidence (Rendered PNGs & CDP Telemetry) |
|---|---:|---|
| **Typography & Hierarchy** | **9.7 / 10** | Crisp `Plus Jakarta Sans` + `JetBrains Mono` display scale (`clamp`), `tabular-nums` alignment across 3 spotlight cards, 4 KPI cards (`53 Active Deals`, `Up to 69.5% Off`, `Best Buy 51% + 19 New`, `SAVEMORE26 + 2 GWPs`), 53-card grid, `SAVEMORE26` stack calculator, and 53-row table; clear Tier 1/2 badges, MSRP strikethroughs, and `$60–$75 mkt` secondary-market callout on `77013`. |
| **Photo & Card Framing** | **9.8 / 10** | All `61/61` Spotlight + Deals Explorer `<img>` elements (verified across full-page scroll), `12/12` Stacker `<img>` elements (`73/73` total `<img>` tags on dashboard), `4/4` Hub mosaic images, and `56/56` live `.webp` URLs loaded `complete === true` at `640×480` (`0` broken images). Radial-gradient pedestals (`#fff → #eef2f7`) keep cutouts crisp without edge halos. |
| **Dark Mode Contrast** | **9.7 / 10** | Deep `#090d16` (`rgb(9, 13, 22)`) canvas with `#111827` (`rgb(17, 24, 39)`) cards, `#f1f5f9` (`rgb(241, 245, 249)`) body text, `#34d399` emerald prices, and vivid rose badges; white product pedestals stay cleanly framed via subtle inset borders. |
| **Mobile Ergonomics (`390×1500`, DPR 2)** | **9.7 / 10** | `document.documentElement.scrollWidth === 390` (`window.innerWidth === 390`, **zero horizontal overflow**). On all 3 Spotlight cards (`75425`, `42204`, `SAVEMORE26`), `.spot-qv` (`Quick View ›`) stays cleanly on a single unbroken line (`getClientRects().length === 1`, height `17.03px`), while the 2×2 KPI grid (`179px 179px`), scrollable tab bar (`Deals Explorer (53)`), stacked filter controls, and single-column cards (`366px`) align crisply. |
| **Interactive Controls & State** | **9.8 / 10** | Quick-View `<dialog>` opens natively (`dealDlg.open === true`) over a blurred backdrop (`75425` Star Wars SMART Play: Mos Eisley Cantina); `SAVEMORE26 Stacker` renders default 4-set `$212.46 / $300` (`-$30.00`, `40904` GWP unlocked `$17.99 ARV, 126 pcs`, `47.9% off ($332.95 val)`, `5.1¢/pc`), 6-set `$300+` (`43258` + `40879` → `$300.44 / $300`, `-$50.00`, `45.0%` cash / `49.7%` total value discount, `5.2¢/pc`), and clamps negative custom price `#cPrice = -50` cleanly to `0` (`$212.46 / $300`, `47.9%`, `5.1¢/pc`); `Table` view renders all `53` rows with `77013` showing `$60–$75 mkt`, `10459` shifted to `LEGO.com (Official)` `$41.99` (`40.0%`), and `75421` at `$40.95` net (`41.5%`); `0` console errors, `0` exceptions, and `0` failed network requests. |
| **Hub Page (`index.html`)** | **9.7 / 10** | Balanced centered card layout, `Dec 11, 2026 • 5-Agent Verified • 53 Deals` green pill tag, 2×2 studio mosaic (`75425`, `42204`, `31214`, `43258` all `640×480` `complete: true`), `Explore Dashboard →` CTA, zero overflow (`1440 <= 1440`), zero console errors. |
| **Composite Design Score** | **9.7 / 10** | **Approved.** |

### Runtime CDP Telemetry Summary (Live GitHub Pages `commit 6e075fb`)
- **GitHub Pages Propagation:** Confirmed `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` serves `"53 Active Deals"` and `https://mmdang90-droid.github.io/antigravity-reports/` serves `"53 Deals"`.
- **Desktop Light (`1440×900`, `?theme=light`):** `53` deal cards rendered, `61/61` visible Spotlight/Deals `<img>` + `12/12` Stacker `<img>` (`73/73` total) verified `complete: true` at `640×480`, `scrollWidth: 1425 <= innerWidth: 1440` (`overflow: false`), `0` console errors, `0` exceptions, `0` HTTP `>=400` responses, `0` failed requests.
- **Desktop Dark (`1440×900`, `?theme=dark`):** `meta[name="color-scheme"] === "dark"`, `body` `rgb(9, 13, 22)` / `rgb(241, 245, 249)`, `.card` `rgb(17, 24, 39)`, `scrollWidth: 1425 <= innerWidth: 1440`, `0` console errors, `0` failed requests.
- **Mobile (`390×1500`, DPR `2`, `mobile: true`):** `scrollWidth: 390 === innerWidth: 390` (`overflow: false`), Spotlight `.spot-qv` `getClientRects().length === 1` (`17.03px` height) across all 3 cards, KPIs `179px 179px`, cards `366px`, `0` console errors, `0` failed requests.
- **Hub (`1440×900`, `?theme=light`):** Tag `Dec 11, 2026 • 5-Agent Verified • 53 Deals`, `4/4` mosaic images (`75425`, `42204`, `31214`, `43258`) `640×480` `complete: true`, `scrollWidth: 1440 <= innerWidth: 1440`, `0` console errors, `0` failed requests.
- **Interactive States:** `dealDlg.open === true` (`75425`); `SAVEMORE26 Stacker` default 4-set `$212.46 / $300`, `-$30.00`, `40904` unlocked, `47.9%` (`5.1¢/pc`); 6-set (`+ 43258 + 40879`) `$300.44 / $300`, `-$50.00`, `49.7%` (`5.2¢/pc`); negative input clamp `#cPrice = -50` → `$212.46 / $300`, `-$30.00`, `47.9%` (`5.1¢/pc`); `Table` view `53` rows with `77013` MSRP `$60–$75 mkt`, `10459` `LEGO.com (Official)` `$41.99` (`40.0%`), `75421` `$40.95` (`41.5%`); `0` console errors, `0` failed requests.
- **Inspected Screenshots:** `qa2_desktop_light.png`, `qa2_desktop_dark.png`, `qa2_mobile_390.png`, `qa2_hub.png`, `qa2_modal.png`, `qa2_stacker.png` (all visually verified via `read_file`).

---

## Part B — 100% Live Asset & Link Audit

### 1. Hosted `.webp` Image Assets (`56 / 56` Verified Live)
- **Live URL Check (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/<num>.webp`):** `56 / 56` returned `HTTP 200 OK` (`0 FAIL`) and decoded via Pillow as `WEBP` at `(640, 480)`:
  `10345`, `10352`, `10353`, `10425`, `10459`, `10461`, `21274`, `21584`, `31214`, `31376`, `31377`, `40516`, `40573`, `40879`, `40884`, `40904`, `42204`, `42694`, `43033`, `43258`, `43262`, `43287`, `43291`, `43293`, `43303`, `5009325`, `60442`, `60483`, `60493`, `71459`, `72151`, `72154`, `72164`, `75403`, `75420`, `75421`, `75422`, `75425`, `75427`, `75436`, `75438`, `75446`, `75636`, `75643`, `75646`, `75684`, `76339`, `76470`, `77013`, `77037`, `77076`, `77079`, `77243`, `77258`, `80117`, `80118`.
- **Purged WebP Files:** `11211.webp`, `75424.webp`, `75430.webp`, `77259.webp` cleanly removed from disk and references (`0` missing, `0` orphans).
- **Reference Coverage:** `index.html` references `4` `.webp` assets (`31214`, `42204`, `43258`, `75425`); `lego-doorbuster-deals/index.html` references all `56 / 56` `.webp` assets.

### 2. External & Internal Link Audit (`81` External `https://` URLs + `1` Inline SVG Namespace URI)
- **Redirect Proxy Scan:** `0` `vertexaisearch` or `grounding-api-redirect` URLs across `index.html`, `lego-doorbuster-deals/index.html`, and `lego-doorbuster-deals/lego_doorbuster_deals_report.md`.
- **Link Security Attributes:** `100%` of external `<a>` elements (static and JS template-rendered) include `target="_blank" rel="noopener noreferrer"`.

| Channel / Domain | URLs Audited | Live HTTP Status | Verification Status | Notes |
|---|---:|---|---|---|
| **Amazon (`amazon.com/dp/...`)** | 34 | `200` (34/34) | **PASS** | `60483`, `43293`, `77243` returned full 831KB–1.07MB `200`; remaining ASINs returned `200` challenge and were corroborated via `search_web`. |
| **LEGO.com (`lego.com/en-us/...`)** | 13 | `200` (1), `403` Akamai WAF (12) | **PASS** | `lego-offers-promotions` (`200 OK`, 1.32MB) + 12 canonical product URLs corroborated (including shifted primary `10459` `bluey-s-family-house-with-memory-game-10459`, `43033`, `40884`, `77076`, `40879`, `76470`, `40516`, `10345`, `80118`, `43258`, `10352`, `10353`). |
| **Target (`target.com/p/...`)** | 3 | `200` (3/3 full HTML) | **PASS** | Active TCINs `A-1006979544` (`75643`), `A-91213329` (`40573`), `A-94152734` (`21274`) returned `HTTP 200 OK`; purged `75430`, `77259`, `11211`, `75424` cleanly removed. |
| **Walmart (`walmart.com/ip/...`)** | 4 | `200` (4/4 full HTML) | **PASS** | Active Item IDs `18711664871` (`77079`), `17709163432` (`72151`), `18677920901` (`72164`), `17048173586` (`75421` `$55.95` / `$40.95` net) returned `HTTP 200 OK`. |
| **Best Buy (`bestbuy.com/site/...`)** | 5 | Read timeout (bot-gate) | **PASS** | SKUs `6648281` (`43291`), `6603133` (`42204`), `6647125` (`75425`), `6610966` (`75636`), `6603198` (`77243`) corroborated via `search_web`. |
| **Costco (`costco.com/p/-/...`)** | 1 | `429` bot-gate | **PASS** | Bundle `4201029986` (`75646` + `75643`). |
| **Reddit (`reddit.com/r/...`)** | 2 | `200` (2/2) | **PASS** | `r/Legomarket/comments/1xybriz/...` and `r/legodeal/comments/1ygucy9/...`. |
| **Editorial / Trackers** | 8 | `200` (8/8) | **PASS** | `brickset.com/`, `brickset.com/buy/country-us/vendor-amazon`, `dealnews.com/c186/Gaming-Toys/`, `jaysbrickblog.com/...`, `thebrickfan.com/...`, `9to5toys.com/2026/12/09/...`, `slickdeals.net/f/20503581-...`, `brickfact.com/lego-deals`. |
| **OfferUp Pickup Searches** | 7 | `200` (7/7) | **PASS** | Canonical `offerup.com/search?q=LEGO&condition=new&delivery_param=p...` local-pickup-only URLs across 6 metros + general sealed search. |
| **Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`)** | 4 | `200` (2 CSS), `404` (2 preconnect roots) | **PASS** | Both font stylesheet URLs returned `HTTP 200 OK` and loaded cleanly in Chrome with `0` console errors (`fonts.googleapis.com` and `fonts.gstatic.com` bare origins are `<link rel="preconnect">` hints); `http://www.w3.org/2000/svg` is an inline SVG favicon XML namespace URI. |
