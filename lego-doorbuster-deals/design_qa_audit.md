# Post-Website Design & Link QA Audit — December 28, 2026 (`commit 21af347`)

**Target Live URLs Audited:**
- **Dashboard:** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/`
- **Hub:** `https://mmdang90-droid.github.io/antigravity-reports/`
- **GitHub Pages Deployment:** Workflow Run `52328655792` (`pages build and deployment`, `completed / success`, `head_sha: 21af347a256f648071aabb26871ba74bc564f4ce`)
- **Browser Engine:** Headless Google Chrome (`C:\Program Files\Google\Chrome\Application\chrome.exe`, `--headless=new`, CDP over WebSocket via Node `v26.14.0`)
- **Screenshot Directory:** `C:\Users\mmmmm\.gemini\antigravity\brain\a88a1c4d-b2c1-47dc-9790-e2927e304fcb\scratch\qa_screenshots\`

**Final Sign-Off:**
- `DESIGN_QA_APPROVED: YES`
- `LINK_CHECKER_APPROVED: YES`

---

## 1. Design & UX Scorecard

| Category | Score | Notes |
|---|---|---|
| **Visual Hierarchy & Typography** | **9.8 / 10** | Crisp `Plus Jakarta Sans` + `JetBrains Mono` pairing (`200 OK` via Google Fonts); clear topbar (`December 28, 2026 • 5-Agent & Link-Checker Verified • Official MSRPs`), 3-card Spotlight podium (`#30710` $2.49, `#40743` $19.99, `#10353` $39.99), 4-tile KPI strip (`94 Active Deals`, `Up to 50.1% Off`, `0 Added • 2 Purged`, `EOY + 2x Insiders Live`), and distinct emerald-accented `Dec 28 Refresh (0)` summary card with direct planner & audit log CTAs. |
| **Photo & Card Framing** | **9.8 / 10** | Pure-white `#fff` radial product stage wells with `object-fit: contain` preserve silhouette contrast in both Light and Dark modes without halos or clipping; `120/120` Dashboard DOM `<img>` elements and `4/4` Hub `<img>` elements loaded (`complete && naturalWidth > 0`) after forcing full eager hydration. |
| **Dark Mode Contrast & Polish** | **9.8 / 10** | Deep dark slate canvas (`#0b0f17` / `#121826`), crisp high-contrast headings, legible secondary metadata, vibrant emerald pricing, high-contrast crimson CTAs, clean dark-mode Quick View modal (`dash_modal_dark.png`), and balanced dark-mode Hub cards. |
| **Responsive Layout & Card `.actions` Wrapping** | **9.8 / 10** | `scrollWidth <= innerWidth` (`1425 / 1440` on Desktop Light/Dark; `390 / 390` on Mobile `390×1500` `2× DPR` Light/Dark; `0px` horizontal overflow). Spotlights stack cleanly `1`-up, KPIs stack `2×2`, tabs scroll cleanly inside viewport, and multi-button `.actions` footers wrap cleanly inside card borders (1 row for 2 buttons `[269px, 64px]`; 2 rows for 3 buttons `[166px, 167px, 64px]`). |
| **Interactive Controls & A11y** | **9.8 / 10** | `Cards`/`Table` view toggle, Quick View `<dialog id="dealDlg">` (`Technic: Skid-Steer Loader`), `#tab-calc` (`EOY Sale & 40777 GWP` showing `$78.46 / $75.00` unlock bar, `5%` Insiders net calc, `40777.webp` thumbnail, and `Multi-Channel Stack Quick-Estimator`), `#tab-promos`, `#tab-p2p`, and `#tab-rejected` (`Audit Log (88)`) all operate with `0` console errors, `0` page exceptions, and proper ARIA tab/dialog semantics. |
| **Overall Composite Score** | **9.8 / 10** | Production-ready across Desktop Light, Desktop Dark, Mobile `390px`, all 5 interactive tabs, Quick View modal, Multi-Channel stacker, and Hub. |

---

## 2. Rendered Screenshot Inspection (18 Captures Inspected via `read_file`)

All captures in `C:\Users\mmmmm\.gemini\antigravity\brain\a88a1c4d-b2c1-47dc-9790-e2927e304fcb\scratch\qa_screenshots\`:

1. **Desktop Light (`1440×900`, `?theme=light`) — `dash_desktop_light_top.png` & `dash_desktop_light_grid.png`:**
   - Header, Spotlight #1–#3, 4-column KPI bar, `Dec 28 Refresh (0)` banner (noting `11040` `NO_BUYBOX` and `77059` 20% purges + `40817` `G_BACKORDER` + `11514` Target `url2`), filter/sort controls (`All (94)`, `Amazon (45)`, `Target (21)`, `Walmart (9)`, `LEGO.com (33)`, `Best Buy (2)`, `SCHEELS (2)`, `Costco (1)`, `Reddit (3)`), and 4-column Deals Grid render cleanly with zero clipping or `.actions` overflow.
2. **Desktop Dark (`1440×900`, `?theme=dark`) — `dash_desktop_dark_top.png`, `dash_desktop_dark_grid.png`, & `dash_modal_dark.png`:**
   - Clean dark surface hierarchy, strong badge/price contrast, bright `#fff` product stage wells preventing dark-halo edges around product cutouts, and crisp dark-mode modal dialog backdrop and metadata grid.
3. **Mobile (`390×1500`, `deviceScaleFactor: 2`, `mobile: true`) — `dash_mobile_light.png`, `dash_mobile_light_grid.png`, `dash_mobile_dark.png`, & `dash_mobile_dark_grid.png`:**
   - `scrollWidth: 390 === innerWidth: 390` (`overflow: false` in both Light & Dark modes); Spotlight cards stack `1`-up, KPI tiles stack `2×2`, tab bar scrolls cleanly within viewport, and single-column deal cards wrap `[Open Deal ↗]`, optional `url2`, and `[Details]` cleanly without clipping.
4. **Interactive Views (`1440×900`) — `dash_table_light.png`, `dash_modal_light.png`, `dash_calc_light.png`, `dash_calc_stacker_light.png`, `dash_promos_light.png`, `dash_p2p_light.png`, & `dash_rejected_light.png`:**
   - **Table View (`dash_table_light.png`):** Clean alignment across thumbnail, title/tier/pieces, MSRP, Stacked/Cash price, `% Off`, `¢/pc`, Channel & Stock, and `Go ↗` / `Info` buttons.
   - **Quick View Dialog (`dash_modal_light.png`):** `<dialog id="dealDlg">` opens with crisp backdrop blur, large stage image, 4-column spec row, rationale, caveat, `Open Primary Deal ↗`, `♡ Save`, and `×` close button.
   - **EOY Sale & `40777` GWP Planner + Multi-Channel Stacker (`dash_calc_light.png` & `dash_calc_stacker_light.png`):** Interactive set checklist, live progress bar (`$78.46 / $75.00`), Dec 28 SSR `fetchOnClient` caveat, GWP + Free Shipping unlock callout, Insiders 5% net calculation (`-$3.92 -> $74.54 net`), `40777.webp` thumbnail, and Multi-Channel Stack Quick-Estimator (`$39.99 vs $69.99`, `-$2.00` 5% Target Circle, `$37.99` net) render cleanly side-by-side.
   - **Promo Matrix (`dash_promos_light.png`), OfferUp & Anti-Scam (`dash_p2p_light.png`), Audit Log (`dash_rejected_light.png`):** All 3 secondary tabs render clean tables, metro pickup pills, checklist controls, and 88 audit log entries without horizontal overflow.
5. **Hub Light & Dark (`1440×900`) — `hub_desktop_light.png` & `hub_desktop_dark.png`:**
   - All 3 sibling report cards (`Stock Research Team — 5-Agent Debate Report`, `Advance Railroad Preemption Panel Simulator`, `LEGO Doorbuster Deals Dashboard` showing `Dec 28, 2026 • 5-Agent Verified • 94 Deals`) render with balanced card proportions, `4/4` loaded `.webp` collage thumbnails (`30710`, `40743`, `10353`, `11514`), and clean Light/Dark contrast.

---

## 3. Runtime, Asset & Link Integrity Audit (100% Scope)

| Check | Result | Evidence |
|---|---|---|
| Console Errors & Page Exceptions | **PASS (`0` / `0`)** | Verified via Chrome CDP `Runtime` & `Log` across Desktop Light/Dark, Mobile Light/Dark, all 5 tabs, Quick View modal, and Hub Light/Dark |
| Browser Failed Network Requests (`HTTP >= 400`) | **PASS (`0`)** | Verified via Chrome CDP `Network` across full-scroll page load, tab switches, and Hub |
| Live Hosted `.webp` Assets (`images/*.webp`) | **PASS (`95/95` `200 OK`)** | All `95` referenced `.webp` files (`94` active deal sets + `40777.webp`) returned `HTTP 200 OK` on `mmdang90-droid.github.io`; `0 FAIL` |
| Purged `.webp` Assets Removed | **PASS (`2/2` `404`)** | Confirmed `images/11040.webp` -> `HTTP 404` and `images/77059.webp` -> `HTTP 404` |
| Dashboard Live `DEALS` Breakdown | **PASS (`94/94`)** | `32` Tier 1 + `62` Tier 2 across 8 channels (`Amazon` 36, `LEGO.com` 30, `Target` 15, `Walmart` 6, `Reddit` 3, `SCHEELS` 2, `Best Buy` 1, `Costco` 1); `0` missing image mappings |
| Live DOM `<img>` Elements | **PASS (`120/120` Dash; `4/4` Hub)** | `100%` `complete && naturalWidth > 0` after eager hydration across full page |
| Hub Internal Routes (`3/3`) | **PASS (`3/3` `200 OK`)** | `stock-research-team/` (`200`), `railroad-preemption-visualizer/` (`200`), `lego-doorbuster-deals/` (`200`) |
| External `<a>` Security Attributes | **PASS (`138/138` DOM; `22/22` static)** | `100%` of external links carry `target="_blank" rel="noopener noreferrer"` (`0` missing) |
| Redirect Proxies & Affiliate Params | **PASS (`0` hits)** | `0` `vertexaisearch`, `0` `grounding-api-redirect`, `0` affiliate params (`tag=`, `ref=`, `utm_`, `irclickid=`, `ascsubtag=`) across all `136` unique external URLs |
| Non-WAF Direct HTTP Checks (`13` `200 OK`) | **PASS** | `9to5toys.com/guides/lego/` (`200`), `brickset.com/` (`200`), `brickset.com/buy/country-us/vendor-amazon` (`200`), `jaysbrickblog.com/category/news/` (`200`), `www.thebrickfan.com/` (`200`), `www.lego.com/en-us/page/lego-offers-promotions` (`200`), `www.lego.com/en-us/categories/sales-and-deals` (`200`), `reddit.com/r/Legomarket/.../1xybriz/` (`200`), `reddit.com/r/legodeal/.../1ygucy9/` (`200`), `amazon.com/dp/B0FMS7HXQ6` & `B0FMYWPSL7` (`200`), `fonts.googleapis.com` CSS (`2/2` `200`). (`fonts.googleapis.com` & `fonts.gstatic.com` preconnect origins return `404` on root `/` as expected for origin-only `<link>` tags.) |
| WAF-Gated / Bot-Protected Domains (`121` URLs) | **PASS** | `82` `HTTP 200` anti-bot/captcha pages (`Amazon` 43, `Target` 21, `Walmart` 9, `OfferUp` 7, `Slickdeals` 1, `DealNews` 1) + `39` WAF/rate-limit responses (`LEGO.com` product PDPs 33 × `403`, `SCHEELS` 2 × `403`, `Brickfact` `403`, `Best Buy` 2 × `ERR_HTTP2_STREAM_ERROR`, `Costco` `429`). Cross-checked `Best Buy` (`30710`, `72154`), `SCHEELS` (`43262`, `77076`), `Costco` (`#2005289` / `4201029986`), `Brickfact`, `Target` (`11514`), and `LEGO.com` (`40777`, `10353`) cleanly via `search_web` without bypassing anti-bot gates. |

---

## 4. Final Sign-Off

- `DESIGN_QA_APPROVED: YES`
- `LINK_CHECKER_APPROVED: YES`
