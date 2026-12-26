# UI Upgrade Plan — Personal Brand Copy & Adaptive SVG Suite (`bilal-micro`)

> **Date:** 2026-12-26 21:05
> **Mode:** UI Style (`orchestrator-designer`) — UI/SVG/Docs/README only, zero backend edits, `CVS/` untouched.
> **Handoff Blueprint:** `Plans/Marketing/2026-12-26_21_02_UI_DESIGNER_PROMPT_PLAN.md` & `marketing/landing_conversion_spec.md`
> **Design System Source of Truth:** `docs/DESIGN_SYSTEM.md`

---

## Initiating user prompt

> Please execute the Personal Brand UI & SVG Upgrade for `/home/belal/bilal-micro` strictly following the marketing handoff blueprint:
>
> 1. Read these source files first:
>    - `Plans/Marketing/2026-12-26_21_02_UI_DESIGNER_PROMPT_PLAN.md`
>    - `marketing/landing_conversion_spec.md`
>    - `docs/DESIGN_SYSTEM.md`
>    - `README.md`
>    - `assets/hero-dark.svg`, `assets/hero-light.svg`, `assets/footer-dark.svg`, `assets/footer-light.svg`
>
> 2. Implement ALL visual & copy updates using the exact verified copy in `marketing/landing_conversion_spec.md` and the locked 60/30/10 Slate + Electric Indigo + Sky Cyan Light/Dark token system in `docs/DESIGN_SYSTEM.md`:
>    - **Update `assets/hero-dark.svg` & `assets/hero-light.svg` (`1200×320`):** Apply Part A / SVG 1 copy (widened top pill `OPEN TO STAFF ROLES & SAAS ADVISORY // REMOTE`, outcome-led subtitle, 3 proof chips, and `belal.impact.ts` right card). Verify zero text overlap or clipping.
>    - **Create `assets/impact-strip-dark.svg` & `assets/impact-strip-light.svg` (`1200×128`):** Build a crisp 4-card verified production proof strip (`99.9%`, `-80%`, `50%`, `8h → 15m`) matching Part A / SVG 2.
>    - **Create `assets/capabilities-dark.svg` & `assets/capabilities-light.svg` (`1200×236`):** Build a 3-column "How I Help Teams & Founders" visual architecture grid with clean inline SVG line icons (no raw emojis inside SVG) matching Part A / SVG 3.
>    - **Update `assets/footer-dark.svg` & `assets/footer-light.svg` (`1200×128`):** Apply Part A / SVG 4 high-intent conversion close copy.
>    - **Rewrite `README.md`:** Apply Part B section-by-section (updated `readme-typing-svg` 3 outcome hooks, action-verb CTA badge bar, quick anchor nav, Light/Dark `<picture>` embeds for all 4 SVG pairs, Before/After table, Outcome-First Production Case Studies, Open-Source Proof, Tech Stack, GitHub Analytics, and the Dual-Track `Work With Me` close).
>    - **Sync `docs/DESIGN_SYSTEM.md`:** Document the two new local SVG asset pairs (`impact-strip-*.svg` and `capabilities-*.svg`).
>
> 3. Verification before finishing:
>    - Validate XML syntax, text bounding-box fit, `>= 4.5:1` contrast, `prefers-reduced-motion`, and zero `<script>` tags on all 8 SVGs.
>    - Verify HTML5 validity (`&amp;` escaping, descriptive `alt` text), matching anchor links, live `HTTP 200` on every external URL in `README.md`, zero fake claims, and zero PII/phone numbers (keep `CVS/` untouched and private).
>    - Report the exact list of updated/created files and any minor micro-copy adjustments made for SVG width fit so the Marketing chat can resume Stage 2 cleanly.

---

## Open Questions & Confirmed Decisions

- **No open questions:** Brand tokens, exact conversion copy, dimensions, and deliverables are fully locked in `docs/DESIGN_SYSTEM.md`, `marketing/landing_conversion_spec.md`, and `Plans/Marketing/2026-12-26_21_02_UI_DESIGNER_PROMPT_PLAN.md`.
- **Contrast Hardening:** In Light mode SVGs, small accent text uses `#0369A1` (`>= 5.5:1`) and `#047857` (`>= 5.1:1`) on `#FFFFFF`/`#F8FAFC` surfaces to strictly guarantee WCAG AA `>= 4.5:1` on all text while preserving `#0284C7` / `#059669` for borders, dots, and large decorative accents.
- **Top Hero Pill Width:** Widen the pill rectangle to `418px` (at `12.5px` mono, `letter-spacing="0.5"`) so `OPEN TO STAFF ROLES & SAAS ADVISORY // REMOTE` never clips across OS monospace font fallbacks (`+27px` margin even on wide DejaVuSansMono) while leaving generous clearance before the `x=744` card.
- **SVG Text Legibility Floor:** Use `>= 12px` mono/sans across all SVG labels (`12px` source tags / kickers / footer chips, `13.5px` body, `18–54px` headings) and verify rendered bounding boxes directly.
- **Privacy Guard:** Zero phone numbers (`+20 ...`) and zero edits or references to `CVS/`.

---

## Route Inventory & Motion Tier

| Route / Surface | Type | Motion Tier | Theme Support |
| :--- | :--- | :--- | :--- |
| `README.md` (`github.com/bilal-micro`) | Customer-Facing Personal Brand Landing | **Tier A (Expressive Showcase)** | Native `<picture>` (`prefers-color-scheme: dark/light`) |
| `assets/hero-{dark,light}.svg` | Hero Banner (`1200×320`) | **Tier A** (pulse dot, blinking cursor, subtle orb drift + `prefers-reduced-motion`) | Dark & Light token parity |
| `assets/impact-strip-{dark,light}.svg` | Proof Metrics Strip (`1200×128`) | **Tier A** (calm hairline/dot pulse + `prefers-reduced-motion`) | Dark & Light token parity |
| `assets/capabilities-{dark,light}.svg` | 3-Pillar Architecture Grid (`1200×236`) | **Tier A** (calm ambient accent glow + `prefers-reduced-motion`) | Dark & Light token parity |
| `assets/footer-{dark,light}.svg` | Conversion Close Banner (`1200×128`) | **Tier A** (gentle wave opacity pulse + `prefers-reduced-motion`) | Dark & Light token parity |

---

## Target Personas & Responsive Matrix

| Persona | Desktop (`>=1024px`, GitHub ~896px container) | Mobile (`<768px`, GitHub Mobile / 375px) |
| :--- | :--- | :--- |
| **Engineering Manager / Tech Recruiter** | Scans Hero + Action Bar + 4-card Impact Strip above the fold (`<10s`), verifies case studies & GitHub analytics side-by-side | All `<picture>` SVGs scale cleanly at `width="100%"` with locked `viewBox` (zero horizontal bleed), quick anchor nav jumps directly to Impact / Case Studies / Work With Me |
| **Startup Founder / CTO** | Evaluates 3-pillar Capabilities Grid + Before/After table + EZ Health live proof + Dual-Track `Work With Me` table | Action-verb CTA badges wrap cleanly, collapsible `<details>` prevents vertical stack bloat, direct mailto/portfolio links accessible immediately |
| **Senior Engineer / Collaborator** | Reviews `belal.impact.ts` code card, Open-Source Proof repos, and categorized stack | Crisp readable typography (`>=12px` SVG floor), dark/light theme parity with zero blinding backgrounds |

---

## Image & Media Asset Plan

| Visual Slot | Asset Type | Local Path / Provider | Dimensions |
| :--- | :--- | :--- | :--- |
| Hero Banner | Local Vector SVG Pair (Upgraded) | `./assets/hero-dark.svg`, `./assets/hero-light.svg` | `1200×320` |
| Verified Impact Strip | Local Vector SVG Pair (**NEW**) | `./assets/impact-strip-dark.svg`, `./assets/impact-strip-light.svg` | `1200×128` |
| Capabilities Grid | Local Vector SVG Pair (**NEW**) | `./assets/capabilities-dark.svg`, `./assets/capabilities-light.svg` | `1200×236` |
| Conversion Footer | Local Vector SVG Pair (Upgraded) | `./assets/footer-dark.svg`, `./assets/footer-light.svg` | `1200×128` |
| Typing Outcome Hook | Live-Verified External SVG | `readme-typing-svg.demolab.com` (`<picture>` Dark/Light) | `760×36` |
| Action Bar Badges | Live-Verified External SVG | `img.shields.io` + `komarev.com` | `height="30"` |
| Tech Stack Icons | Live-Verified External SVG | `skillicons.dev` (`<picture>` Dark/Light, 16 icons, `perline=8`) | Responsive |
| GitHub Analytics | Live-Verified External SVG | `github-profile-summary-cards.vercel.app` + `streak-stats.demolab.com` | `100%` / `49%` |

*(No external photographic/Creative Handoff needed — all custom visual sections are crisp local vector SVGs in `assets/`.)*

---

## UI / UX & Frontend Spec

### Phase 1: Upgrade Hero & Footer SVGs (`1200×320` & `1200×128`)
**Task 1.1: Upgrade `assets/hero-dark.svg` & `assets/hero-light.svg`**
- [x] Step 1: Update top status pill (`width="436"`, `OPEN TO STAFF ROLES & SAAS ADVISORY // REMOTE`), outcome subtitle (`Backend & AI Systems Architect for High-Scale SaaS`), value subline (`Founder @ EZ Health • 5+ yrs shipping 99.9%-uptime microservices & AI automation.`), 3 proof chips (`99.9% Uptime SaaS`, `50+ Node AI Flows`, `Meta Partner · ZATCA`), and right `belal.impact.ts` card.
  - `Files:` `assets/hero-dark.svg`, `assets/hero-light.svg`
  - `Viewport notes:` Locked `viewBox="0 0 1200 320"`, zero text overlap before `x=744`, `>= 4.5:1` contrast in both themes.
- [x] Step 2: Review and refactor SVG defs, contrast values, and animation reduced-motion rules.

**Task 1.2: Upgrade `assets/footer-dark.svg` & `assets/footer-light.svg`**
- [x] Step 1: Resize canvas to `1200×128` and apply Part A / SVG 4 conversion close copy (headline, reliability subline, contact strip) with `prefers-reduced-motion` and accessible `<title>`/`<desc>`.
  - `Files:` `assets/footer-dark.svg`, `assets/footer-light.svg`
  - `Viewport notes:` Locked `viewBox="0 0 1200 128"`, waves placed cleanly below text baseline.
- [x] Step 2: Review and refactor SVG markup for minimalism and contrast compliance.

### Phase 2: Create New Impact Strip & Capabilities Grid SVGs
**Task 2.1: Create `assets/impact-strip-dark.svg` & `assets/impact-strip-light.svg`**
- [x] Step 1: Build `1200×128` 4-card grid (`274×96`, `16px` gap, `rx="14"`) displaying `99.9%`, `-80%`, `50%`, `8h → 15m` with outcome labels, source tags, subtle top accent hairlines, and `prefers-reduced-motion`.
  - `Files:` `assets/impact-strip-dark.svg`, `assets/impact-strip-light.svg`
  - `Viewport notes:` Crisp readable `30px` metric + `13.5px` label + `12px` source tag across desktop and mobile scaling.
- [x] Step 2: Review and refactor alignment, contrast, and clean vector defs.

**Task 2.2: Create `assets/capabilities-dark.svg` & `assets/capabilities-light.svg`**
- [x] Step 1: Build `1200×236` 3-column executive architecture grid (`376×204`, `16px` gap, `rx="16"`) with clean inline geometric stroke icons (zero emojis), kickers (`01`–`03`), headlines, cleanly wrapped 2-line value copy, and proof footer chips.
  - `Files:` `assets/capabilities-dark.svg`, `assets/capabilities-light.svg`
  - `Viewport notes:` Locked `viewBox="0 0 1200 236"`, uniform vertical alignment across all 3 cards.
- [x] Step 2: Review and refactor SVG geometry, line wrapping, and token parity.

### Phase 3: Rewrite `README.md` & Sync `docs/DESIGN_SYSTEM.md`
**Task 3.1: Rewrite `README.md` with Conversion Copy & All 4 Adaptive SVG Pairs**
- [x] Step 1: Implement Part B section-by-section: Hero `<picture>`, updated 3-hook `readme-typing-svg`, action-verb CTA badge bar, quick anchor nav, Verified Production Impact (`impact-strip-*.svg` + positioning lead), How I Help (`capabilities-*.svg` + Before/After table), Outcome-First Production Case Studies, Open-Source Proof, Tech Stack + `<details>`, GitHub Analytics, and Dual-Track `Work With Me` + Footer `<picture>`.
  - `Files:` `README.md`
  - `Viewport notes:` Valid HTML5 (`&amp;` escaping, descriptive `alt`), zero horizontal bleed on `<768px`, matching GitHub heading slugs.
- [x] Step 2: Review and refactor copy accuracy, link targets, and privacy rules (zero phone numbers / `CVS/` references).

**Task 3.2: Sync `docs/DESIGN_SYSTEM.md`**
- [x] Step 1: Document `assets/impact-strip-{dark,light}.svg` (`1200×128`), `assets/capabilities-{dark,light}.svg` (`1200×236`), and updated `assets/footer-{dark,light}.svg` (`1200×128`) in the local vector asset inventory and responsive layout notes.
  - `Files:` `docs/DESIGN_SYSTEM.md`
- [x] Step 2: Review and refactor `docs/DESIGN_SYSTEM.md` keeping it well under 600 lines.

### Phase 4: Verification, Audit Gate (`[R12]`) & Index Remap
**Task 4.1: Automated SVG/HTML5/Contrast/Live-URL Validation & Visual Inspection**
- [x] Step 1: Validate XML syntax, zero `<script>` tags, `role="img"`, `<title>`, `prefers-reduced-motion`, WCAG `>= 4.5:1` contrast, and bounding-box fit (rendering SVGs if a local renderer is available) across all 8 SVGs.
- [x] Step 2: Validate `README.md` HTML5 escaping (`&amp;`), `alt` attributes, anchor slug parity, zero PII, and live `HTTP 200` on every external URL.
- [x] Step 3: Run `gitter.git_diff`, update `EXECUTION_SUMMARY.md`, mark all plan checkboxes complete, and run `searcher.remap_files` on all modified/created files.
