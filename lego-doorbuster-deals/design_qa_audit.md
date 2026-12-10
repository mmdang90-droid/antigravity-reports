# Post-Website Design & Link QA Audit Report — December 10, 2026 (`commit fb3129a`)

**Scope:** Local committed December 10, 2026 build (`commit fb3129a`, 42 verified deals, 46 WebP images) at `C:\Users\mmmmm\.gemini\antigravity\scratch\antigravity-reports` (audited via ephemeral Python `ThreadingHTTPServer` + headless Chrome `1440px` / `390px` CDP WebSocket inspection, plus live `search_web` corroboration of external retail links; `git push origin main` was gated at the permission prompt).  
**Pages & Files Audited:**
- Hub: `index.html` (`?theme=light`)
- Dashboard: `lego-doorbuster-deals/index.html` (`?theme=light`, `?theme=dark`, Mobile `390×1500` DPR 2, Quick-View `<dialog>`, `SAVEMORE26 Stacker` tab, `Table` view)
- Companion Report: `lego-doorbuster-deals/lego_doorbuster_deals_report.md`

---

## Final Gate Decisions

- **`DESIGN_QA_APPROVED: YES`**
- **`LINK_CHECKER_APPROVED: YES`**

---

## Part A — Visual & Interactive Craft Scores (Headless Chrome + CDP)

| Category | Score | Observed Evidence (Rendered PNGs & CDP Telemetry) |
|---|---:|---|
| **Typography & Hierarchy** | **9.6 / 10** | Crisp `Plus Jakarta Sans` + `JetBrains Mono` display scale (`clamp`), `tabular-nums` alignment across spotlight prices, KPI strip, 42-card grid, `SAVEMORE26` calculator, and 42-row table; clear Tier 1/2 badges, MSRP strikethroughs, and `$60–$75 mkt` secondary-market callout on `77013`. |
| **Photo & Card Framing** | **9.8 / 10** | All `50/50` visible `<img>` elements on the dashboard (verified across scroll), `8/8` Stacker thumbs, `4/4` Hub mosaic images, and `46/46` HTTP `.webp` assets loaded `complete === true` at `640×480` (`0` broken images). Radial-gradient pedestals (`#fff → #eef2f7`) keep cutouts crisp without edge halos. |
| **Dark Mode Contrast** | **9.7 / 10** | Deep `#090d16` (`rgb(9, 13, 22)`) canvas with `#111827` cards, `#f1f5f9` (`rgb(241, 245, 249)`) body text, `#34d399` emerald prices, and vivid rose badges; white product pedestals stay cleanly framed via subtle inset borders. |
| **Mobile Ergonomics (`390×1500`, DPR 2)** | **9.7 / 10** | `document.documentElement.scrollWidth === 390` (`window.innerWidth === 390`, **zero horizontal overflow**). On all 3 Spotlight cards (including card #3 `80118`), `.spot-qv` (`Quick View ›`) stays cleanly on a single unbroken line (`getClientRects().length === 1`), while the 2×2 KPI grid, scrollable tab bar, stacked filter controls, and single-column cards align crisply. |
| **Interactive Controls & State** | **9.8 / 10** | Quick-View `<dialog>` opens natively (`dealDlg.open === true`) over a blurred backdrop (`75425` Mos Eisley Cantina); `SAVEMORE26 Stacker` renders `$212.46 / $300` (`70.8%` fill), `-$30.00` promo, `40904` GWP unlocked (`$17.99 ARV, 126 pcs`), `47.9%` (`5.1¢/pc`), and clamps negative custom price `#cPrice = -50` cleanly to `0` (`$212.46 / $300`, `70.8%` bar); `Table` view renders all `42` rows with `77013` showing `$60–$75 mkt`; `0` console errors and `0` `/favicon.ico` 404s (inline SVG favicon verified). |
| **Hub Page (`index.html`)** | **9.7 / 10** | Balanced centered card layout, `Dec 10, 2026 • 5-Agent Verified • 42 Deals` badge, updated 2×2 studio mosaic (`75425`, `31214`, `75643`, `43258` at `640×480`), `Explore Dashboard →` CTA, zero overflow. |
| **Composite Design Score** | **9.7 / 10** | **Approved.** |

### Runtime CDP Telemetry Summary
- **Desktop Light (`1440×900`):** `42` deal cards rendered, `50/50` visible `<img>` tags verified (`640×480`, `complete: true` after full-page scroll), `scrollWidth: 1425 <= innerWidth: 1440` (`overflow: false`), `0` console errors, `0` `/favicon.ico` 404s, `0` failed requests.
- **Desktop Dark (`1440×900`):** `body` `rgb(9, 13, 22)` / `rgb(241, 245, 249)`, `meta[name="color-scheme"] === "dark"`, `0` console errors, `0` failed requests.
- **Mobile (`390×1500`, DPR `2`, `mobile: true`):** `scrollWidth: 390 === innerWidth: 390` (`overflow: false`), Spotlight `.spot-qv` `getClientRects().length === 1` across cards #1, #2, and #3, `0` console errors.
- **Hub (`1440×900`):** `42 Deals` badge present, `4/4` mosaic images (`75425`, `31214`, `75643`, `43258`) `640×480`, `scrollWidth: 1440 <= innerWidth: 1440`, `0` console errors.
- **Interactive States:** `dealDlg.open === true` (`75425`); `SAVEMORE26 Stacker` default `$212.46 / $300` (`70.8%`), `-$30.00`, `40904` unlocked, `47.9%` (`5.1¢/pc`); negative input clamp `#cPrice = -50` → `$212.46 / $300` (`70.8%`); `Table` view `42` rows with `77013` MSRP `$60–$75 mkt`; `0` console errors.

---

## Part B — 100% Asset & Link Audit

### 1. Hosted `.webp` Image Assets (`46 / 46` Verified)
- **Disk count in `lego-doorbuster-deals/images/`:** `46` `.webp` files (`10345`, `10352`, `10353`, `10459`, `11211`, `21584`, `31214`, `40516`, `40806`, `40820`, `40904`, `42173`, `42204`, `43258`, `43262`, `5009325`, `60493`, `71459`, `72038`, `72151`, `72154`, `72164`, `75403`, `75421`, `75422`, `75424`, `75425`, `75427`, `75430`, `75436`, `75446`, `75636`, `75643`, `75646`, `75684`, `76339`, `76470`, `77013`, `77037`, `77076`, `77079`, `77243`, `77258`, `77259`, `80117`, `80118`).
- **HTTP & Pixel Verification:** `46 / 46` returned `HTTP 200 OK` from the local HTTP server and decoded via Pillow (`13.0.0`) as `WEBP` at `(640, 480)` (`0` broken or mismatched images).
- **Reference Coverage:** `index.html` references `4` of the `.webp` assets (`75425`, `31214`, `75643`, `43258`); `lego-doorbuster-deals/index.html` references all `46 / 46` `.webp` assets (`0` missing, `0` orphans).

### 2. External & Internal Link Audit (`69` Unique `https://` URLs)
- **Redirect Proxy Scan:** `0` `vertexaisearch` or `grounding-api-redirect` URLs across `index.html`, `lego-doorbuster-deals/index.html`, and `lego-doorbuster-deals/lego_doorbuster_deals_report.md`.
- **Link Security Attributes:** `100%` of external `<a>` elements (static and template-rendered) include `target="_blank" rel="noopener noreferrer"`.
- **Newly Added Dec 10 URLs Corroborated via `search_web` (`9 / 9` PASS):**
  - Best Buy `75425`: `https://www.bestbuy.com/site/6647125.p?skuId=6647125` → LEGO Star Wars SMART Play: Mos Eisley Cantina (`75425`, SKU `6647125`).
  - Amazon `77259`: `B0FMYTJ93W` → LEGO Speed Champions Audi Revolut F1 Team R26 Race Car (`77259`).
  - Amazon `42173`: `B0CV2FLSXB` → LEGO Technic Koenigsegg Jesko Absolut Grey Hypercar (`42173`).
  - Amazon `11211`: `B0G2T3D8X7` → LEGO Marvel Iron Man and His Awesome Friends – Loki vs. Team Iron Man (`11211`).
  - Amazon `75424`: `B0FMYWSMDF` → LEGO Star Wars SMART Play: AT-ST Attack on Endor (`75424`).
  - Amazon `72038`: `B0DRW5BYYB` → LEGO Super Mario: Mario Kart – Wario & King Boo (`72038`).
  - Amazon `77258`: `B0FPXDCDNB` → LEGO Speed Champions F1 Academy Race Car (`77258`).
  - Amazon `75436`: `B0FMS521QK` → LEGO Star Wars: The Mandalorian & Grogu's Speeder Bike (`75436`).
  - Amazon `21584`: `B0FMS6KGR3` → LEGO Minecraft: Nether & End Portal Journey (`21584`).

| Channel / Domain | URLs Audited | Verification Status | Notes |
|---|---:|---|---|
| **Amazon (`amazon.com/dp/...`)** | 29 | **PASS** | 21 prior ASINs + 8 newly added Dec 10 ASINs (`B0FMYTJ93W`, `B0CV2FLSXB`, `B0G2T3D8X7`, `B0FMYWSMDF`, `B0DRW5BYYB`, `B0FPXDCDNB`, `B0FMS521QK`, `B0FMS6KGR3`) corroborated to exact LEGO sets. |
| **LEGO.com (`lego.com/en-us/...`)** | 7 | **PASS** | `lego-offers-promotions` (`SAVEMORE26`, `40904`, `5009325`) + 6 canonical product URLs (`80118`, `76470`, `10353`, `77076`, `10345`, `10352`). |
| **Best Buy (`bestbuy.com/site/...`)** | 4 | **PASS** | SKU `6647125` (`75425` Mos Eisley Cantina) + SKUs `6610966` (`75636`), `6603198` (`77243`), `6603133` (`42204`) corroborated. |
| **Walmart (`walmart.com/ip/...`)** | 5 | **PASS** | Item IDs `18711664871` (`77079`), `18677920901` (`72164`), `17048173586` (`75421`), `17709163432` (`72151`), `13987718273` (`10459`). |
| **Target (`target.com/p/-/A-...`)** | 2 | **PASS** | TCINs `A-1006979544` (`75643`) & `A-94152805` (`75430`). |
| **Costco (`costco.com/p/-/...`)** | 1 | **PASS** | Bundle `4201029986` (Item `#2005289`, `75646` + `75643`). |
| **Reddit (`reddit.com/r/...`)** | 2 | **PASS** | `r/Legomarket/comments/1xybriz/...` and `r/legodeal/comments/1ygucy9/...`. |
| **Editorial / Trackers** | 8 | **PASS** | `brickset.com/`, `brickset.com/buy/country-us/vendor-amazon`, `dealnews.com/c186/Gaming-Toys/`, `jaysbrickblog.com/...`, `thebrickfan.com/...`, `9to5toys.com/2026/12/09/...`, `slickdeals.net/f/20503581-...`, `brickfact.com/lego-deals`. |
| **OfferUp Pickup Searches** | 7 | **PASS** | Canonical `offerup.com/search?q=LEGO&condition=new&delivery_param=p...` local-pickup-only URLs across 6 metros + general sealed search. |
| **Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`)** | 4 | **PASS** | Loaded cleanly in Chrome with `0` errors; `http://www.w3.org/2000/svg` is an inline SVG favicon XML namespace URI. |
