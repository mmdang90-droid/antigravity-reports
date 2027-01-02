# Link & Asset Audit Report — LEGO Doorbuster Deals (January 2, 2027)

- **Audited Live Deployment:** Commit `9bda918` (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` & `https://mmdang90-droid.github.io/antigravity-reports/`)
- **Audited Files:**
  - Live Dashboard `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` (`index.html`, 60 deals)
  - Live Hub `https://mmdang90-droid.github.io/antigravity-reports/` (`index.html`)
  - Local Report `lego-doorbuster-deals/lego_doorbuster_deals_report.md`
  - Hosted WebP Assets `lego-doorbuster-deals/images/*.webp` (`61` files)
- **Auditor:** `web-design-qa-director`
- **Date:** January 2, 2027

## 1. Hosted `.webp` Asset Audit (`61 / 61` HTTP 200 OK)
- **Total Hosted `.webp` Files Checked on Live GitHub Pages:** `61` (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/<file>.webp`)
- **HTTP `200 OK`:** **`61 / 61`**
- **Failed / Non-200:** **`0`**
- **In-Browser Hydration Check (Headless Chrome CDP):** **`88 / 88`** rendered `<img>` elements on the Dashboard and **`4 / 4`** on the Hub loaded with `complete === true` and `naturalWidth > 0`.

## 2. Proxy Redirect, Tracking & Anchor Security Audit
- **`vertexaisearch` / `grounding-api-redirect` URLs:** **`0`** across live Dashboard `index.html`, live Hub `index.html`, and `lego_doorbuster_deals_report.md`.
- **Injected Affiliate / Tracking Params (`utm_`, `tag=`, `ref=`):** **`0`** across Dashboard `index.html` and Hub `index.html`.
- **External `<a>` `target="_blank" rel="noopener noreferrer"` Check:**
  - Dashboard static external `<a>` tags (`22 / 22`): **`0` missing attributes**
  - Dashboard JS-rendered `<a>` templates (`6 / 6` dynamic templates): **`0` missing attributes**
  - Hub static links (`3 / 3` relative internal cards): **`0` issues**

## 3. External & Internal URL Audit (`99` Unique Non-Asset URLs / `160` Total Live URLs)
*(Excludes 2 bare `<link rel="preconnect">` origin hints `https://fonts.googleapis.com` & `https://fonts.gstatic.com`, and 1 inline `data:image/svg+xml` favicon.)*

| Domain | Total | Direct HTTP `200` | Bot-Gated (`403`/`429`/Timeout) | Verified Live via Cross-Check (`search_web` / Live API) | Broken / 404 |
|---|---:|---:|---:|---:|---:|
| `mmdang90-droid.github.io` (`.webp` assets) | 61 | 61 | 0 | 61 / 61 | 0 |
| `mmdang90-droid.github.io` (Hub report links) | 3 | 3 | 0 | 3 / 3 | 0 |
| `www.amazon.com` | 35 | 35 | 0 | 35 / 35 | 0 |
| `www.lego.com` | 18 | 17 | 1 (`403` on `40743`) | 18 / 18 (`search_web` corroborated `christmas-table-decoration-40743`) | 0 |
| `www.target.com` | 11 | 11 | 0 | 11 / 11 | 0 |
| `www.walmart.com` | 9 | 9 | 0 | 9 / 9 | 0 |
| `offerup.com` | 7 | 7 | 0 | 7 / 7 | 0 |
| `www.scheels.com` | 2 | 2 | 0 | 2 / 2 | 0 |
| `www.reddit.com` | 2 | 2 | 0 | 2 / 2 | 0 |
| `brickset.com` | 2 | 2 | 0 | 2 / 2 | 0 |
| `fonts.googleapis.com` (CSS2) | 2 | 2 | 0 | 2 / 2 | 0 |
| `9to5toys.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `brickfact.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `www.dealnews.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `jaysbrickblog.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `slickdeals.net` | 1 | 1 | 0 | 1 / 1 | 0 |
| `www.thebrickfan.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `www.bestbuy.com` (`30710`) | 1 | 0 | 1 (Akamai timeout) | 1 / 1 (`search_web` corroborated `30710` / `JXPLL2TJGC`) | 0 |
| `www.costco.com` (`#2005289`) | 1 | 0 | 1 (`429`) | 1 / 1 (`search_web` corroborated `4201029986` Costco bundle) | 0 |
| **Total** | **160** | **157** | **3** | **160 / 160 Verified Live** | **0** |

## 4. Bot-Gated URL Cross-Check Summary (`search_web`)
1. **Best Buy `30710` (`https://www.bestbuy.com/product/lego-technic-skid-steer-loader-building-kit-30710/JXPLL2TJGC`):** Timed out under bare Python `urllib` (Akamai edge protection); corroborated via `search_web` as the canonical Best Buy listing for LEGO Technic Skid-Steer Loader (`30710`, $2.49 clearance vs $4.99 MSRP).
2. **Costco `75646 + 75643` Bundle (`https://www.costco.com/p/-/lego-garps-marine-battle-ship-and-tony-tony-chopper-bundle/4201029986`):** Returned `HTTP 429` under bare Python `urllib`; corroborated via `search_web` as the canonical Costco Item `#2005289` One Piece bundle (`4201029986`).
3. **LEGO.com `40743` (`https://www.lego.com/en-us/product/christmas-table-decoration-40743`):** Returned `HTTP 403` under bare Python `urllib` (Akamai WAF); corroborated via `search_web` as the canonical LEGO.com US product page for Christmas Table Decoration (`40743`).

---

`LINK_CHECKER_APPROVED: YES`
