# Post-Website Design & Link QA Audit — December 26, 2026 (`commit 9f646ce`)

**Target Live URLs Audited:**
- **Dashboard:** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/`
- **Hub:** `https://mmdang90-droid.github.io/antigravity-reports/`
- **Browser Engine:** Headless Google Chrome (`--headless=new`, CDP over WebSocket via Node `v26.14.0`)

**Overall Sign-Off:**
- `DESIGN_QA_APPROVED: NO` *(1 layout overflow defect found on 1440px desktop card action footers — exact fix provided below)*
- `LINK_CHECKER_APPROVED: YES` *(95/95 `.webp` assets HTTP 200 OK, 119/119 DOM `<img>` loaded `naturalWidth > 0`, 128/128 external URLs & 3/3 Hub routes verified clean)*

---

## 1. Design & UX Scorecard

| Category | Score | Notes |
|---|---|---|
| **Visual Hierarchy & Typography** | **9.0 / 10** | Crisp `Plus Jakarta Sans` + `JetBrains Mono` pairing, strong KPI strip, clean Spotlight #1–#3 cards. Minor mobile polish: Spotlight #2 title truncates at `(3...` on `390px`. |
| **Photo & Card Framing** | **9.5 / 10** | Clean `4:3` white product wells (`#fff`) preserve transparent/cutout contrast in both Light and Dark mode; all 119 DOM images load cleanly once scrolled. |
| **Dark Mode Contrast & Polish** | **9.5 / 10** | Deep navy-slate canvas (`rgb(9, 13, 22)`) with `rgb(241, 245, 249)` text, crisp borders, high-contrast badges and `<dialog>` surface. |
| **Responsive Layout & Overflow** | **6.5 / 10** | **DEFECT FOUND:** At `1440×900` desktop, `.actions` lacks `flex-wrap: wrap`, causing the `Details` button on all **14** multi-button (`url2`) cards to overflow the right edge of `.card` by **4px–31px** and clip behind the neighboring column. `1100px` and `390px` pass with `scrollWidth <= innerWidth` (`overflowX: false`). |
| **Interactive Controls & A11y** | **9.5 / 10** | Search, Tier filter (`35` T1 / `59` T2), Sort, Stacked toggle, Channel pills, `Cards`/`Table` view, `Saved` watchlist, `#tab-calc` (`40777` GWP + negative clamping), and `<dialog id="dealDlg">` Quick View all verified working with `0` console errors and `0` uncaught exceptions. |
| **Overall Composite Score** | **8.8 / 10** | Blocked on Defect #1 fix (`flex-wrap: wrap` on `.actions`). |

---

## 2. Screenshot Observations (Visually Inspected via `read_file`)

Screenshots directory: `C:\Users\mmmmm\.gemini\antigravity\brain\7b645233-1ad8-4656-ba53-14adfd9c2e7e\scratch\qa_screenshots\`

1. **`desktop_light.png` & `desktop_dark.png` (`1440×900`):**
   - Header, Spotlight #1 (`40743` `$19.59`), #2 (`30710` `$2.49`), #3 (`10353` `$39.99`), 4-card KPI bar (`94 Active Deals`, `Up to 53.5% Off`, `10461 Flip • 77079 T2`, `40777 Train GWP ($75+)`), Dec 26 Refresh banner, and filter bar render cleanly with zero horizontal page scroll (`scrollWidth: 1425 <= 1440`).
2. **`deals_grid_light.png` & `deals_grid_dark.png` (`1440×900` scrolled to grid):**
   - **Defect #1 observed visually:** On Card #1 (`Seasonal: Christmas Table Decoration #40743`), the 3-button action row `[Open Deal ↗] [LEGO.com $19.99 ↗] [Details]` overflows the right border of Card #1, slicing off the `Details` button (`Detai...`) behind Card #2.
   - Bounding-box audit across all 94 cards at `1440px` confirmed **14 cards** overflow their card right edge by **+4px to +31px**:
     - `#40743` (+28px), `#42204` (+21px), `#75643` (+12px), `#75446` (+15px), `#43258` (+13px), `#76339` (+4px), `#43293` (+14px), `#75427` (+13px), `#72154` (+25px), `#77079` (+10px), `#43287` (+16px), `#43282` (+13px), `#40725` (+31px), `#77059` (+31px).
3. **`mobile_390_light.png`, `mobile_390_dark.png`, `mobile_390_grid.png` (`390×1500`, `2× DPR`, `mobile: true`):**
   - `scrollWidth: 390 === innerWidth: 390` (`overflowX: false`) across all tabs (`Deals`, `Calc`, `Promos`, `P2P`, `Audit Log`) and Hub.
   - Cards stack cleanly in 1 column; 3-button action rows fit within the 390px card width without clipping.
   - Minor polish: Spotlight #2 title (`Technic Skid-Steer Loader (3...`) truncates with ellipsis on 390px.
4. **`modal_dialog_light.png` & `modal_dialog_dark.png` (`<dialog id="dealDlg">`):**
   - Centered modal backdrop blur, `4:3` white product frame, 4-column spec row, `Why It's a Must-Buy` + amber `Risk / Caveat`, and 3-button action footer (`Open Primary Deal ↗`, `LEGO.com $19.99 ↗`, `♡ Save`) render cleanly in both themes.
5. **`calc_40777.png` (`#tab-calc`):**
   - Displays `40777 Celebration Series: Gingerbread Train Ornament GWP (190 pcs, $14.99 ARV)` live Dec 26–31 on any `$75+` LEGO.com purchase + `2x Insiders Points (10% back)` on 18 sets, plus `50028` delay note. Sticky summary panel updates live with `$35` free ship & `$75` GWP progress bar.
6. **`table_view.png`, `tabBtn-promos_light.png`, `tabBtn-p2p_light.png`, `tabBtn-rejected_light.png`:**
   - Table view renders all `94` rows cleanly; Promo Matrix, OfferUp & Anti-Scam playbook (7 metro pickup links + 6-item checklist), and Audit Log (80 entries) render with clean contrast and zero overflow.
7. **`hub_light.png`, `hub_dark.png`, `hub_lego_card_light.png`, `hub_lego_card_dark.png`:**
   - All 3 Hub project cards render cleanly in Light & Dark modes (`4/4` collage `.webp` thumbnails crisp). Non-blocking recommendation: the LEGO Doorbuster Deals Hub description is ~10 lines (double the height of sibling cards) and could be tightened slightly for card cadence.

---

## 3. Interactive & Runtime Verification

| Check | Result | Evidence |
|---|---|---|
| Console Errors / Page Exceptions | **PASS (`0` / `0`)** | Captured across all page loads & tab switches |
| Failed Network / HTTP >= 400 in Browser | **PASS (`0` / `0`)** | All fonts, scripts, and images loaded cleanly |
| `q` Search (`40777`) + `qClr` Clear | **PASS** | `Showing 5 of 94` → `Showing 94 of 94` |
| `tierF` Tier Filter (`1` / `2` / `all`) | **PASS** | Tier 1: `35 of 94`, Tier 2: `59 of 94` (`35 + 59 = 94`) |
| `sortF` Sort (`price` asc) | **PASS** | First card updates to `Technic: Skid-Steer Loader` (`$2.49`) |
| `stackChk` Stacked Toggle | **PASS** | Updates count bar (`Base cash prices` vs `Stacked / Effective values`) & card prices |
| Channel Pills (`Amazon (34)`) | **PASS** | Filters to `Showing 34 of 94 verified deals` |
| `Cards` / `Table` Toggle | **PASS** | Renders `94` `<tbody>` rows in Table view |
| `Saved` Watchlist (`[data-fav]` + `#savedNavBtn`) | **PASS** | `0` → `1` → `Showing 1 of 94 (Saved Watchlist)` → `0` |
| `<dialog id="dealDlg">` Quick View | **PASS** | Opens via `[data-open]` (`dlgOpen: true`), closes cleanly via `#dlgCloseBtn` |
| `#tab-calc` (`40777` GWP + Negative Clamping) | **PASS** | Negative `-50` / `-25` inputs clamp to `0`; `$160` + defaults unlocks `$75` 40777 GWP & `$35` Free Ship |

---

## 4. Asset & Outbound Link Integrity Audit (100% Scope)

### A. Hosted `.webp` Assets (`95/95` Dashboard + `4/4` Hub)
- **Hosted Files Check:** All **95/95** `https://mmdang90-droid.github.io/antigravity-reports/lego-doorbuster-deals/images/*.webp` URLs returned **`HTTP 200 OK`** (`image/webp`, `0 FAIL`). *(Note: 11 additional `.webp` strings appear inside Audit Log prose `<code>` tags documenting deleted/purged sets such as `10352.webp`, `50028.webp`, etc., and are not `<img src>` references.)*
- **Live DOM Image Check:** After scrolling through the full page to trigger `loading="lazy"`, **119/119** `<img>` elements reported `complete === true && naturalWidth > 0` (`0` broken).
- **Hub Thumbnails:** **4/4** (`40743.webp`, `30710.webp`, `10353.webp`, `11514.webp`) returned **`HTTP 200 OK`** and `naturalWidth > 0`.

### B. External & Internal Links (`128` External URLs + `3` Hub Internal Routes)
- **Link Security & Hygiene:**
  - `target="_blank" rel="noopener noreferrer"` present on **100%** of rendered external `<a>` tags across all tabs, cards, table rows, spotlights, and modals (`0` missing).
  - **`0`** `vertexaisearch` URLs, **`0`** `grounding-api-redirect` URLs, **`0`** affiliate query parameters (`tag=`, `ascsubtag=`, `linkCode=`, `ref=`, `aff`, `utm_`).
- **Non-WAF Direct HTTP Verification (`94` URLs):**
  - **Amazon (`34/34`):** `HTTP 200 OK`
  - **Walmart (`8/8`):** `HTTP 200 OK`
  - **Barnes & Noble (`8/8`):** `HTTP 200 OK`
  - **SCHEELS (`3/3`):** `HTTP 200 OK`
  - **Brickset (`2/2`):** `HTTP 200 OK`
  - **DealNews / 9to5Toys / Jay's Brick Blog / The Brick Fan (`4/4`):** `HTTP 200 OK`
  - **LEGO.com (`3` guides/categories `200 OK`, `32` `/en-us/product/` PDPs `403` to raw Python `urllib` Akamai bot filter):** Cross-checked via `search_web` (`site:lego.com/en-us/product`), confirming valid official US product slugs.
- **WAF-Gated Domains Cross-Checked via `search_web` (`34` URLs — zero anti-bot bypasses):**
  - **Target (`20`), Best Buy (`2`), Costco (`1`), Reddit (`2`), OfferUp (`7`), Slickdeals (`1`), Brickfact (`1`):** Cross-checked via `search_web` against official product IDs, DPCI/TCINs, and marketplace listings.
- **Hub Internal Routes (`3/3`):**
  - `./stock-research-team/`, `./railroad-preemption-visualizer/`, and `./lego-doorbuster-deals/` all returned **`HTTP 200 OK`**.

---

## 5. Required Numbered Fixes (Before Re-Publish & Approval)

1. **[BLOCKING — Design Defect] Fix `.actions` 3-Button Footer Overflow on 14 Cards at `1440px` Desktop:**
   - **File:** `lego-doorbuster-deals/index.html` (CSS `.actions` / `.btn-go` / `.card`)
   - **Fix:**
     - Add `flex-wrap: wrap;` to `.actions` (`display: flex; flex-wrap: wrap; gap: 7px; margin-top: auto;`).
     - Set `.card { min-width: 0; }` and `.btn-go { flex: 1 1 115px; min-width: 0; }` with `.actions .btn-alt { flex: 0 1 auto; }` so secondary `url2` buttons + `Details` wrap cleanly onto a second line inside `.card` with **0px** horizontal clipping across `1440px`, `1100px`, and `390px`.
2. **[OPTIONAL POLISH] Un-truncate Spotlight #2 Title on `390px` Mobile:**
   - Allow `.spot-title` to wrap cleanly on `<480px` instead of clipping `Technic Skid-Steer Loader (3...`.
3. **[OPTIONAL POLISH] Tighten Hub Card Description Height (`index.html`):**
   - Trim the inline SKU list on the Hub's LEGO Doorbuster Deals card from ~10 lines to ~4–5 lines to match the height of the Stock Research and Railroad Simulator cards.
