# Post-Website Design & Link QA Audit — LEGO Doorbuster Deals (Dec 23, 2026)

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
