# Link & Asset Audit Report — LEGO Doorbuster Deals (Dec 20, 2026)

- **Audited Live Deployment:** Commit `3a20282` (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/` & `https://mmdang90-droid.github.io/antigravity-reports/`)
- **Audited Files:**
  - `lego-doorbuster-deals/index.html`
  - `lego-doorbuster-deals/lego_doorbuster_deals_report.md`
  - `index.html` (Hub)
  - `lego-doorbuster-deals/images/*.webp` (97 hosted WebP assets)
- **Auditor:** `web-design-qa-director`
- **Date:** December 20, 2026

## 1. Hosted `.webp` Asset Audit
- **Total Hosted `.webp` Files Checked:** `97` (`https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/<set>.webp`)
- **HTTP `200 OK`:** **`97 / 97`**
- **Failed / Non-200:** **`0`**

## 2. Redirect Proxy & Anchor Attribute Audit
- **`vertexaisearch` / `grounding-api-redirect` URLs:** **`0`** across `lego-doorbuster-deals/index.html`, `lego-doorbuster-deals/lego_doorbuster_deals_report.md`, and `index.html`.
- **External `<a>` `target="_blank" rel="noopener noreferrer"` Check:**
  - Static external `<a>` tags missing attributes in `lego-doorbuster-deals/index.html`: **`0`**
  - JS-rendered `<a>` template tags missing attributes in `lego-doorbuster-deals/index.html`: **`0`**
  - Static external `<a>` tags missing attributes in Hub `index.html`: **`0`**

## 3. External & Internal URL Audit (`134` Unique Live URLs)
*(Excludes 2 `<link rel="preconnect">` origins and 1 inline `data:image/svg+xml` favicon.)*

| Domain | Total | Direct HTTP `200` | Bot-Gated (`403`/`429`/TLS) | Verified Live via Cross-Check (`search_web` / Chrome) | Broken / Mismatched |
|---|---:|---:|---:|---:|---:|
| `amazon.com` | 45 | 45 | 0 | 45 / 45 | 0 |
| `target.com` | 20 | **20** | 0 | **20 / 20** (`77984` fixed → `A-94976840`) | 0 |
| `lego.com` | 15 | 2 | 13 (`403`) | **15 / 15** (`10459` fixed → `blueys-`) | 0 |
| `walmart.com` | 12 | 12 | 0 | 12 / 12 | 0 |
| `barnesandnoble.com` | 10 | 10 | 0 | 10 / 10 | 0 |
| `bestbuy.com` | 9 | 0 | 9 (Akamai TLS block) | **9 / 9** (`11508` fixed → `JXPLL2W737/sku/6648047`) | 0 |
| `offerup.com` | 7 | 7 | 0 | 7 / 7 | 0 |
| `brickset.com` | 2 | 2 | 0 | 2 / 2 | 0 |
| `fonts.googleapis.com` | 2 | 2 | 0 | 2 / 2 | 0 |
| `mmdang90-droid.github.io` | 2 | 2 | 0 | 2 / 2 | 0 |
| `reddit.com` | 2 | 2 | 0 | 2 / 2 | 0 |
| `9to5toys.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `brickfact.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `costco.com` | 1 | 0 | 1 (`429`) | 1 / 1 (`4201029986`) | 0 |
| `dealnews.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `jaysbrickblog.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| `scheels.com` | 1 | 0 *(200 earlier)* | 1 (`403`) | 1 / 1 (`67341936162.html`) | 0 |
| `slickdeals.net` | 1 | 1 | 0 | 1 / 1 | 0 |
| `thebrickfan.com` | 1 | 1 | 0 | 1 / 1 | 0 |
| **Total** | **134** | **110** | **24** | **134 / 134 Verified Live** | **0** |

## 4. Verification of Commit `3a20282` Repairs
1. **Target `77984` (`id: 138`):** Updated to `https://www.target.com/p/lego-jurassic-world-jurassic-park-jeep-wrangler-77984/-/A-94976840` → verified **`HTTP 200 OK`** (`0` remaining 404s across all 20 Target URLs).
2. **Best Buy `11508` (`id: 140`):** Updated to `https://www.bestbuy.com/product/lego-botanicals-daisies-building-toy-for-kids-11508/JXPLL2W737/sku/6648047` → verified canonical `bestbuy.com` index URL.
3. **LEGO.com `10459` (`id: 31`):** Updated to `https://www.lego.com/en-us/product/blueys-family-house-with-memory-game-10459` → verified canonical `lego.com` index slug.

LINK_CHECKER_APPROVED: YES
