# UI Designer Handoff Plan — Personal Brand Copy & Adaptive SVG Upgrade (`bilal-micro`)

> **Handoff Target:** `orchestrator-designer` (UI Style Chat)  
> **Source Plan:** `Plans/Marketing/2026-12-26_21_02_TODO_PLAN.md`  
> **Marketing Blueprint:** `marketing/landing_conversion_spec.md`  
> **Strategy & Story Truth:** `marketing/CAMPAIGN_STRATEGY.md`, `marketing/story_to_funnel_map.md`  
> **Design System Source of Truth:** `docs/DESIGN_SYSTEM.md`

---

## 1. Goal & Theme Alignment Mandate
Upgrade Belal Hassan Saady's GitHub Profile (`README.md`) and custom Light/Dark SVG suite (`assets/*.svg`) from a technical CV summary into a **conversion-engineered personal brand landing page** using the exact verified copy in `marketing/landing_conversion_spec.md`.

- **Strict Token Parity:** Follow `docs/DESIGN_SYSTEM.md` (*Modern Executive Engineering*):
  - Dark Canvas/Surfaces: `#0B1120`, `#0F172A`, `#1E293B`, border `#334155`, text `#F8FAFC` / `#CBD5E1` / `#94A3B8`, accents `#818CF8` & `#38BDF8`, status `#34D399`.
  - Light Canvas/Surfaces: `#F8FAFC`, `#F1F5F9`, `#E2E8F0`, border `#CBD5E1`, text `#0F172A` / `#334155` / `#475569`, accents `#4F46E5` & `#0284C7`, status `#059669`.
- **Theme Switching:** Every local SVG and third-party widget MUST use native HTML `<picture>` with `<source media="(prefers-color-scheme: dark)">` and `<source media="(prefers-color-scheme: light)">`.
- **Tier A Motion & Security:** Subtle GPU-friendly CSS animations (`opacity`, `transform`) with mandatory `@media (prefers-reduced-motion: reduce) { * { animation: none !important; } }` and **zero `<script>` tags**.
- **Privacy & Truth Guard:** Zero personal phone numbers (`+20 ...`), zero edits or exposure of `CVS/`, and **zero invented metrics or fake claims**—every number must match `marketing/landing_conversion_spec.md` verbatim.

---

## 2. Exact Deliverables & Expected Output Paths (Stage 2 Ingestion Contract)

| Deliverable | Exact File Path(s) | Dimensions / Spec |
| :--- | :--- | :--- |
| **Upgraded Hero SVGs** | `assets/hero-dark.svg`, `assets/hero-light.svg` | `1200×320` — Exact conversion copy from `marketing/landing_conversion_spec.md` (Part A, SVG 1), widened top status pill (`~418px`), outcome subtitle, 3 proof chips, `belal.impact.ts` right card |
| **NEW Proof Metrics Strip SVGs** | `assets/impact-strip-dark.svg`, `assets/impact-strip-light.svg` | `1200×128` — 4 equal proof metric cards (`99.9%`, `-80%`, `50%`, `8h → 15m`) with source tags (Part A, SVG 2) |
| **NEW Capabilities Grid SVGs** | `assets/capabilities-dark.svg`, `assets/capabilities-light.svg` | `1200×236` — 3 equal architecture pillar cards with clean inline vector icons (zero emojis inside SVG) and stack footer chips (Part A, SVG 3) |
| **Upgraded Footer SVGs** | `assets/footer-dark.svg`, `assets/footer-light.svg` | `1200×128` — High-intent CTA headline, reliability subline, and contact strip (Part A, SVG 4) |
| **Rewritten Profile Landing** | `README.md` | Full conversion rewrite per Part B of `marketing/landing_conversion_spec.md`: updated `readme-typing-svg` hooks, action-verb CTA badges, quick anchor nav, `<picture>` embeds for all 4 SVG pairs, Before/After table, Outcome-First Case Studies, Open-Source Proof, Tech Stack, GitHub Analytics, and Dual-Track `#-work-with-me` close |
| **Design System Sync** | `docs/DESIGN_SYSTEM.md` | Add `impact-strip-*.svg` (`1200×128`) and `capabilities-*.svg` (`1200×236`) to the local vector asset inventory |

---

## 3. Acceptance Criteria for Stage 2 Resume
1. All **8 SVG files** (`hero`, `impact-strip`, `capabilities`, `footer` × `dark`/`light`) pass valid XML parsing, have zero text overflow/clipping across `1200px` viewBox, maintain WCAG `>= 4.5:1` contrast, include `role="img"` + `<title>`, and include `prefers-reduced-motion`.
2. `README.md` uses valid HTML5 (`&amp;` escaping in query URLs, descriptive `alt` text on every `<img>`), zero horizontal bleed on `<768px` mobile, and all anchor links match their exact GitHub heading slugs (`#-verified-production-impact`, `#-how-i-help`, `#-production-case-studies`, `#-open-source-proof`, `#-tech-stack`, `#-work-with-me`).
3. Every external badge/card URL (`readme-typing-svg`, `img.shields.io`, `skillicons.dev`, `github-profile-summary-cards`, `streak-stats`, `komarev`) is live-verified `HTTP 200`.
4. Zero fake claims added and zero PII (`+20 ...` or `CVS/` links) exposed.
5. Every modified/created file remains well under `600` lines.

---

## Ready-to-Use UI Designer Chat Prompt

```markdown
Please execute the Personal Brand UI & SVG Upgrade for `/home/belal/bilal-micro` strictly following the marketing handoff blueprint:

1. Read these source files first:
   - `Plans/Marketing/2026-12-26_21_02_UI_DESIGNER_PROMPT_PLAN.md`
   - `marketing/landing_conversion_spec.md`
   - `docs/DESIGN_SYSTEM.md`
   - `README.md`
   - `assets/hero-dark.svg`, `assets/hero-light.svg`, `assets/footer-dark.svg`, `assets/footer-light.svg`

2. Implement ALL visual & copy updates using the exact verified copy in `marketing/landing_conversion_spec.md` and the locked 60/30/10 Slate + Electric Indigo + Sky Cyan Light/Dark token system in `docs/DESIGN_SYSTEM.md`:
   - **Update `assets/hero-dark.svg` & `assets/hero-light.svg` (`1200×320`):** Apply Part A / SVG 1 copy (widened top pill `OPEN TO STAFF ROLES & SAAS ADVISORY // REMOTE`, outcome-led subtitle, 3 proof chips, and `belal.impact.ts` right card). Verify zero text overlap or clipping.
   - **Create `assets/impact-strip-dark.svg` & `assets/impact-strip-light.svg` (`1200×128`):** Build a crisp 4-card verified production proof strip (`99.9%`, `-80%`, `50%`, `8h → 15m`) matching Part A / SVG 2.
   - **Create `assets/capabilities-dark.svg` & `assets/capabilities-light.svg` (`1200×236`):** Build a 3-column "How I Help Teams & Founders" visual architecture grid with clean inline SVG line icons (no raw emojis inside SVG) matching Part A / SVG 3.
   - **Update `assets/footer-dark.svg` & `assets/footer-light.svg` (`1200×128`):** Apply Part A / SVG 4 high-intent conversion close copy.
   - **Rewrite `README.md`:** Apply Part B section-by-section (updated `readme-typing-svg` 3 outcome hooks, action-verb CTA badge bar, quick anchor nav, Light/Dark `<picture>` embeds for all 4 SVG pairs, Before/After table, Outcome-First Production Case Studies, Open-Source Proof, Tech Stack, GitHub Analytics, and the Dual-Track `Work With Me` close).
   - **Sync `docs/DESIGN_SYSTEM.md`:** Document the two new local SVG asset pairs (`impact-strip-*.svg` and `capabilities-*.svg`).

3. Verification before finishing:
   - Validate XML syntax, text bounding-box fit, `>= 4.5:1` contrast, `prefers-reduced-motion`, and zero `<script>` tags on all 8 SVGs.
   - Verify HTML5 validity (`&amp;` escaping, descriptive `alt` text), matching anchor links, live `HTTP 200` on every external URL in `README.md`, zero fake claims, and zero PII/phone numbers (keep `CVS/` untouched and private).
   - Report the exact list of updated/created files and any minor micro-copy adjustments made for SVG width fit so the Marketing chat can resume Stage 2 cleanly.
```
