# UI Execution Plan — CV-Grounded Content Upgrade (`bilal-micro`)

## Initiating user prompt
> I put CVs for u so u can edit the content bro :)

---

## Open Questions & Confirmed Decisions
- **Authoritative Source of Truth:** 20 real tailored CVs supplied in `CVS/` (latest: June 2026 `BackendEngineerNasiv.pdf`, May 2026 `SoftwareEngineerBelal.pdf`, `FullStackDeveloperBelal.pdf`, `Python Developer - AI Expert Belal.pdf`, `Senior Back-End Engineer.pdf`, April 2026 `AI&AUTOMATION_belal.pdf`).
- **Confirmed Identity & Links (all live-verified `HTTP 200`):**
  - Name: **Belal Hassan Saady** (Hero display: **Belal Hassan**)
  - Positioning: **Senior Backend & Full-Stack Architect** (5+ years production experience in distributed microservices, multi-tenant B2B SaaS, real-time platforms, and AI-powered automation; remote across UAE, Saudi Arabia & Egypt)
  - Portfolio: `https://belal-hassan.com`
  - Flagship Product: `https://ezhealth.cloud` (**EZ Health Platform** — Founder & Backend Architect)
  - Email: `belal.hassan.saady@gmail.com` (replaces older `rhsan1565@gmail.com`)
  - LinkedIn: `https://www.linkedin.com/in/bilal-hassan-8565ba191`
  - Blog: `https://coderroad.blogspot.com/`
- **Privacy Guard:** Phone number from CVs (`+20 ...`) is strictly omitted from public README/SVGs, and user will be reminded not to commit/push the private `CVS/` directory.

---

## Route Inventory & Motion Tier (`[R00]` / `[R09]`)

| Surface / Route | Platform Context | Motion Tier | Rendering Strategy |
| :--- | :--- | :--- | :--- |
| `https://github.com/bilal-micro` (`README.md`) | GitHub Profile Hero & Engineering Portfolio | **Tier A — Expressive Showcase** | Self-hosted Light/Dark animated SVGs (`hero-*.svg`, `footer-*.svg`) + live-verified `<picture>` analytics cards + executive career impact matrix |

---

## Target Personas & Responsive Matrix (`[R04]` / `[R07]`)

| Persona | Primary Scan Question | `<768px` Mobile | `>=1024px` Desktop |
| :--- | :--- | :--- | :--- |
| **Engineering Manager / Staff Recruiter** | "Has he owned real high-availability production systems?" | Responsive SVG hero (`width="100%"`), scannable impact bullets, clean badges, collapsible full stack | Full-width architectural hero + `architect.profile.ts` card, structured Experience & Impact table with quantified outcomes, side-by-side GitHub stats |
| **Founder / CTO / Client** | "Can he take a B2B SaaS or AI platform from 0 to production?" | Direct clickable CTAs (`belal-hassan.com`, `ezhealth.cloud`, LinkedIn, Email) right below hero | Live links to `ezhealth.cloud` and `belal-hassan.com`, clear microservices/ZATCA/Meta Tech Partner milestones |

---

## Image & Media Asset Plan (`[R06]`)

| Slot | Source Strategy | Target Path / Endpoint | Light/Dark Handling |
| :--- | :--- | :--- | :--- |
| **Hero Banner** | Updated local vector asset | `./assets/hero-dark.svg` & `./assets/hero-light.svg` | `<picture>` `prefers-color-scheme` (`1200×320`) |
| **Typing Role Subtitle** | Live-verified `HTTP 200` | `readme-typing-svg.demolab.com` | `<picture>` Sky Cyan `#38BDF8` vs Indigo `#4F46E5` |
| **Tech Stack Grid** | Live-verified `HTTP 200` | `skillicons.dev/icons?i=py,django,flask,cs,dotnet,nodejs,react,ts,postgres,redis,mysql,rabbitmq,docker,nginx,linux,git&perline=8` | `<picture>` `theme=dark` vs `theme=light` |
| **GitHub Analytics** | Live-verified `HTTP 200` | `github-profile-summary-cards.vercel.app` + `streak-stats.demolab.com` | `<picture>` `tokyonight`/Slate dark vs `github`/Indigo light |
| **Footer Banner** | Updated local vector asset | `./assets/footer-dark.svg` & `./assets/footer-light.svg` | `<picture>` `prefers-color-scheme` (`1200×116`) |

---

## UI / UX & Frontend Spec
- Preserve the locked 60/30/10 Slate + Electric Indigo (`#4F46E5` / `#818CF8`) & Sky Cyan (`#0284C7` / `#38BDF8`) token system from `docs/DESIGN_SYSTEM.md`.
- Elevate content hierarchy from generic GitHub-only repo summaries to a true **Senior Architect Profile**:
  1. Hero SVG (real title, EZ Health founder signal, 99.9% uptime, `belal-hassan.com`)
  2. Adaptive Typing Subtitle + Primary Action Bar (`Portfolio`, `EZ Health`, `LinkedIn`, `Email`, `Followers`, `Views`)
  3. **About** (concise senior systems voice)
  4. **Production Systems & Experience** (5 verified production engagements with quantified outcomes)
  5. **Open-Source Highlights** (5 best public repos)
  6. **Tech Stack** (16 CV-matched icons + collapsible `<details>` categorized stack + Education & Languages)
  7. **GitHub Analytics** (Light/Dark adaptive cards)
  8. **Connect** + Adaptive Footer SVG

---

## Atomic Tasks

### Phase 1: Design System Sync
**Task 1.1: Update `docs/DESIGN_SYSTEM.md` with Verified CV Identity**
- [x] Step 1: Sync owner positioning, live URLs (`belal-hassan.com`, `ezhealth.cloud`), and CV-aligned brand voice in `docs/DESIGN_SYSTEM.md` (`Files: docs/DESIGN_SYSTEM.md`).
- [x] Step 2: Review and refactor `docs/DESIGN_SYSTEM.md` for concise clarity (`<600` lines).

### Phase 2: Custom Vector Assets Upgrade
**Task 2.1: Upgrade Hero & Footer Light/Dark SVGs with Real Career Signals**
- [x] Step 1: Update `assets/hero-dark.svg` and `assets/hero-light.svg` with `Senior Backend & Full-Stack Architect`, 5+ years distributed B2B SaaS copy, pillar chips, and `architect.profile.ts` card highlighting EZ Health, 99.9% uptime, core stack, and `belal-hassan.com` (`Files: assets/hero-dark.svg, assets/hero-light.svg`).
- [x] Step 2: Update `assets/footer-dark.svg` and `assets/footer-light.svg` with Belal's signature engineering motto and `belal-hassan.com • ezhealth.cloud • github.com/bilal-micro` (`Files: assets/footer-dark.svg, assets/footer-light.svg`).
- [x] Step 3: Review text lengths, bounding box clearance, contrast (`>=4.5:1`), and reduced-motion rules across all 4 SVGs.

### Phase 3: Profile README Content Upgrade
**Task 3.1: Rewrite `README.md` with CV-Backed Experience, Metrics & Links**
- [x] Step 1: Update `README.md` with Portfolio/EZ Health/new Email badges, real Experience & Production Impact section, curated Open-Source Projects, 16 CV-accurate skill icons, categorized stack + Education/Languages `<details>`, and strict HTML5 `&amp;` escaping (`Files: README.md`).
- [x] Step 2: Review and refactor `README.md` for scannability on `<768px` mobile and `>=1024px` desktop, ensuring zero PII leakage (no phone number).

### Phase 4: Verification, Audit & Index Sync
**Task 4.1: Deterministic `[R12]` Audit, Diff Check & Summary Update**
- [x] Step 1: Run automated SVG XML, HTML5 balance, `alt` coverage, zero-PII, and live `HTTP 200` check on every URL in `README.md`.
- [x] Step 2: Inspect `gitter.git_diff`, update `EXECUTION_SUMMARY.md`, mark all tasks `[x]`, and call `searcher.remap_files`.
