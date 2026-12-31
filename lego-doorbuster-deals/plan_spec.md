# Execution Plan & Verification Specification: LEGO Doorbuster Deals Hunt
## Date: December 31, 2026 (New Year's Eve / Year-End Promotional Finale)

> **Architect / Plan Owner:** Dedicated Planner (5-Agent Engineering & Verification Workflow)  
> **Input Document:** [`research_brief.md`](file:///C:/Users/mmmmm/.gemini/antigravity/scratch/antigravity-reports/lego-doorbuster-deals/research_brief.md) (Audited & Approved by Researcher)  
> **Target Directory:** `C:\Users\mmmmm\.gemini\antigravity\scratch\antigravity-reports\lego-doorbuster-deals`  
> **Hub Path:** `C:\Users\mmmmm\.gemini\antigravity\scratch\antigravity-reports\index.html`  
> **Google Drive Mirror:** `H:\My Drive\Antigravity\lego-doorbuster-deals`  
> **Sign-Off Status:** `PLANNER_APPROVED: YES`  

---

## 1. Objective & Scope Overview

Deliver the authoritative **December 31, 2026** refresh for the LEGO Doorbuster Deals tracker, marking the official close of the 2026 retail year, the final hours of the LEGO.com End-of-Year (EOY) Sale, the expiration of 2x Insiders points on 18 sets, the conclusion of the `40777` Gingerbread Train Ornament GWP, Best Buy's holiday clearance finale, and the midnight retirement cliff for over 300 sets.

The deliverable comprises:
1. **Markdown Comprehensive Dossier:** `lego_doorbuster_deals_report.md` refreshed with Dec 31 dates, full 79-deal tables (26 Tier 1 + 53 Tier 2), day-over-day tracking, promotion expiration alerts, and trap exclusions log.
2. **Interactive HTML Dashboard:** `lego-doorbuster-deals/index.html` refreshed with Dec 31 dates, updated promo banners, full 79-deal cards and table rows, strict `?theme=light|dark` support, `<dialog>` quick-view modals, real-time search, sorting, filtering, and 80 WebP images.
3. **Antigravity Reports Hub:** `index.html` (root) updated with Dec 31 date badge and refreshed summary statistics.
4. **Google Drive Mirroring:** Complete synchronized mirror to `H:\My Drive\Antigravity\lego-doorbuster-deals`.
5. **Production Deployment:** Clean git commit and push to `origin/main` for GitHub Pages live hosting.
6. **Multi-Agent Quality Gates:** Strict sign-offs from Builder, Critic, Detail Inspector, and Web Design QA Director.

---

## 2. Strict Acceptance Criteria & 4-Gate Audit Rules

Every set, link, and visual asset must pass all criteria without exception:

### A. The 4-Gate Consumer Protection Audit
1. **Gate 1 — Canonical MSRP:** Every price must be anchored to the official LEGO.com / Brickset canonical US MSRP. Fabricated or inflated strike-through anchors (e.g. Target listing `21593` at $34.99 with fake $55.99 anchor; Staples listing `43296` at $51.99 with fake $83.19 anchor) are rejected.
2. **Gate 2 — Minimum Discount Floor (≥25.0% Cash or Verified ≥40.0% Stack):**
   - Tier 1 (Doorbusters): ≥35.0% direct cash discount OR verified ≥40.0% stacked discount (e.g. Target Circle 5% RedCard stack).
   - Tier 2 (Must-Buys / Retiring): ≥25.0% direct cash discount.
   - All standard holiday 20.0% markdowns (e.g. Star Wars `75440`/`75402`, Minecraft `21276`/`21585`, Speed Champions `77240`) are strictly eliminated.
3. **Gate 3 — Live 1P Stock & Anti-Scalper Verification:**
   - Must be sold directly by 1P authorized retailers (`Sold by Amazon.com`, `Target.com`, `Walmart.com`, `LEGO.com`, `Best Buy`, `SCHEELS`, `Costco`) or verified sealed community trade with buyer protection (PayPal Goods & Services on `r/Legomarket`).
   - 3P marketplace scalpers (e.g. Walmart 3P `Toysanity`, `Amarazon`, `Kings Leather`; Amazon `NO_BUYBOX`) and in-store-only YMMV deals (e.g. Costco CA-only Shrek `72423` at $59.97) are strictly excluded.
4. **Gate 4 — Clean Canonical URLs:**
   - 100% canonical direct links (`https://www.lego.com/en-us/product/<slug>-<set_id>`, `https://www.amazon.com/dp/<ASIN>`, `https://www.target.com/p/-/<tcin>`).
   - **Zero Tolerance:** ZERO `vertexaisearch.cloud.google.com/grounding-api-redirect/...` URLs, zero tracking redirects, zero affiliate redirects.

### B. Image Assets Audit
- All 79 deal sets must have an accompanying local image at `images/<set_id>.webp`.
- The promotional GWP banner must have `images/40777.webp`.
- Total WebP image count must equal exactly **80 images** (79 sets + 1 GWP banner).
- Zero orphan images, zero 404 image links, and all images must be 640x480 aspect (4:3) with proper `width`, `height`, and `loading="lazy"` (except hero cards with `fetchpriority="high"`).

### C. UX & Interactive Web Standards
- **Theme Switcher:** Seamless handling of `?theme=light`, `?theme=dark`, and system default via `<meta name="color-scheme">` and `localStorage`.
- **Modals:** Accessible `<dialog>` elements for Quick View with backdrop click and `Escape` key listeners.
- **Search & Filters:** Instantaneous client-side filtering across Set ID, Name, Theme, Channel, Tier, and Retiring status.
- **Responsive Layout:** Flawless visual hierarchy across Desktop (`1440px`), Tablet (`768px`), and Mobile (`390px`).

---

## 3. Detailed Work Breakdown Structure (WBS)

### Phase 1: Builder Implementation (`BUILDER_APPROVED: YES`)
1. **Update `lego_doorbuster_deals_report.md`:**
   - Update header: `# LEGO Doorbuster Deals Report — December 31, 2026`.
   - Update metadata badge: `Audit Standard: 4-Gate Audited ... Total Verified Active Deals: 79 (26 Tier 1 • 53 Tier 2)`.
   - Add Section 1: Executive Summary — December 31, 2026 Year-End Finale (EOY sale final hours, 2x Insiders ending 11:59 PM EST, GWP `40777` countdown, Best Buy clearance finale, midnight retirement cliff).
   - Maintain Section 2: Tier 1 Doorbusters table (26 sets) with exact prices, discounts, pieces, ¢/pc, and canonical links.
   - Maintain Section 3: Tier 2 Must-Buys & Retiring table (53 sets) with exact data.
   - Maintain Section 4: Day-over-Day Tracking (Dec 30 → Dec 31 health check: 79 deals verified, stable backorders, zero adverse price bounces).
   - Maintain Section 5: Trap Detection & Exclusions Audit Log (3P scalpers, YMMV warehouse clearance, sub-25% Slickdeals traps).
2. **Update `lego-doorbuster-deals/index.html`:**
   - Update page `<title>` and `<meta>` description to December 31, 2026.
   - Update banner and header text: "Updated December 31, 2026 — Year-End Sale Finale".
   - Highlight expiration callouts: 2x Insiders on 18 sets ending tonight; `40777` GWP final hours; Best Buy `30710` $2.49 doorbuster ending tonight.
   - Verify all 79 deal cards, table rows, and modal markup against canonical data.
   - Verify `images/*.webp` paths for all 79 sets + `40777`.
3. **Update Hub `index.html`:**
   - Update tag to: `Dec 31, 2026 • 5-Agent Verified • 79 Deals • EOY Finale`.
   - Update description to summarize December 31 finale highlights.
4. **Mirror to Google Drive:**
   - Copy `lego_doorbuster_deals_report.md`, `index.html`, `research_brief.md`, `plan_spec.md`, and any updated assets to `H:\My Drive\Antigravity\lego-doorbuster-deals\`.
   - Verify file sizes and timestamps.
5. **Deploy to GitHub Pages:**
   - `git add` updated report files and hub `index.html`.
   - Commit: `feat(lego): update doorbuster deals hunt for dec 31, 2026 eoy finale`.
   - `git push origin main`.
6. **Builder Sign-Off:** Builder issues `BUILDER_APPROVED: YES`.

---

### Phase 2: Critic Architectural & UX Audit (`CRITIC_APPROVED: YES`)
1. **User Experience & Content Hierarchy:**
   - Verify clear distinction between Tier 1 Doorbusters (≥35% / ≥40% stack) and Tier 2 Must-Buys (≥25%).
   - Ensure the urgency of Dec 31 deadlines (EOY sale, 2x Insiders, `40777` GWP) is prominently communicated without alarmism.
2. **Trap Avoidance Integrity:**
   - Verify zero inclusion of known traps (`Toysanity`, `Amarazon`, California-only Shrek `72423`, sub-25% Slickdeals).
3. **Visual Quality & Responsive Flow:**
   - Review card spacing, badge contrast, table legibility, and modal behavior.
4. **Sign-off Condition:** Emit `CRITIC_APPROVED: YES` or invoke 2-strike escalation if defects persist.

---

### Phase 3: Detail Inspector Micro-Verification (`DETAIL_INSPECTOR_APPROVED: YES`)
1. **Mathematical Audit:**
   - Verify MSRP, Cash Price, Circle Stacked Price, and Calculated Discount % for all 79 sets.
   - Verify piece count and price-per-piece calculations (`¢/pc = Price / Pieces * 100`).
2. **Asset Audit:**
   - Confirm exactly 80 `.webp` files in `images/`.
   - Run verification script ensuring zero missing images and zero unreferenced orphans.
3. **URL & Link Integrity:**
   - Inspect all URLs in `index.html` and markdown report: 100% direct, zero grounding redirects, zero broken anchors.
4. **Code Quality:**
   - Check HTML validation, CSS variable consistency, and zero JavaScript errors in console.
5. **Sign-off Condition:** Emit `DETAIL_INSPECTOR_APPROVED: YES`.

---

### Phase 4: Web Design QA Director Pass
In accordance with user global rules:
1. **Headless Chrome Visual Audit:**
   - Capture real rendered screenshots across:
     - Desktop Light (`1440x900`, `?theme=light`)
     - Desktop Dark (`1440x900`, `?theme=dark`)
     - Mobile View (`390x844`)
     - Hub Root View (`1440x900`)
   - Review typography, color-scheme tokens, visual hierarchy, image framing, and dark mode contrast.
2. **Link Checker:**
   - Verify 100% HTTP 200 on internal assets.
   - Ensure external links have `target="_blank" rel="noopener noreferrer"`.
3. **Sign-offs Required:** `DESIGN_QA_APPROVED: YES` and `LINK_CHECKER_APPROVED: YES`.

---

### Phase 5: Final Planner Sign-Off & Task Completion
1. Review all four prior approvals:
   - `RESEARCHER_APPROVED: YES` (Obtained in `research_brief.md`)
   - `PLANNER_APPROVED: YES` (Signed off herein)
   - `BUILDER_APPROVED: YES` (To be obtained post-Phase 1)
   - `CRITIC_APPROVED: YES` (To be obtained post-Phase 2)
   - `DETAIL_INSPECTOR_APPROVED: YES` (To be obtained post-Phase 3)
   - `DESIGN_QA_APPROVED: YES` & `LINK_CHECKER_APPROVED: YES` (To be obtained post-Phase 4)
2. Verify Google Drive mirror synchronization and live GitHub Pages status.

---

## 4. Verification Checklist & Command Matrix

| Step | Verification Target | Command / Check Method | Expected Result |
|---|---|---|---|
| 1 | Image Count & Integrity | `(Get-ChildItem images/*.webp).Count` | Exactly 80 files |
| 2 | Image Reference Match | Python script checking `images/*.webp` vs `index.html` | 0 missing, 0 orphans |
| 3 | Date Consistency | Search `Dec 30` in updated `index.html` & report | Zero stale Dec 30 dates in headers/badges |
| 4 | URL Grounding Check | Search `vertexaisearch` in all repo files | Zero matches |
| 5 | Hub Link & Badge | Inspect `C:\Users\mmmmm\...\antigravity-reports\index.html` | Dec 31 date & 79 deals |
| 6 | Google Drive Sync | `Get-ChildItem "H:\My Drive\Antigravity\lego-doorbuster-deals"` | All files present & updated |
| 7 | Git Status & Deploy | `git status` & `git log -1` | Clean working tree on origin/main |
| 8 | Screenshots QA | Headless Chrome screenshot capture | Visual approval across 4 viewports |

---

## 5. Planner Formal Sign-Off

```
=====================================================
PLANNER SPECIFICATION: COMPLETE & RIGOROUS
AUDIT STANDARDS DEFINED: 4-GATE AUDIT + 80 WEBP AUDIT
EXECUTION ROLES: BUILDER -> CRITIC -> DETAIL INSPECTOR -> QA DIRECTOR
PLANNER_APPROVED: YES
=====================================================
```
