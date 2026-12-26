# Design System — `bilal-micro` GitHub Profile

> Single architectural source of truth for the `bilal-micro` personal engineering brand, GitHub Profile README layout, custom Light/Dark adaptive SVG assets, and visual craft standards.

---

## 1. User Personas, Proficiency & Routines

| Persona | Technical Proficiency | Reading Routine & Context | Derived UX Decisions |
| :--- | :--- | :--- | :--- |
| **Engineering Manager / Tech Recruiter** | Moderate–High | Scans 10–30 GitHub profiles per session on desktop (`1366–1440px`) or mobile LinkedIn-to-GitHub handoff (`375px`); decides whether to click deeper in `<15s` | Lead with an unmistakable Identity Hero (Name + Role + Location), crisp 3-bullet value summary, scannable Featured Projects table, and prominent LinkedIn/Email CTAs above & below the fold |
| **Senior Software Engineer / Collaborator** | Power-User | Inspects architecture quality, real code repositories, language breadth, and active shipping habits in Dark or Light GitHub mode | Keep project descriptions strictly factual and linked to real repositories; avoid inflated fluff or broken third-party stat walls; use collapsible `<details>` for extended tooling |
| **Technical Founder / Client** | Moderate | Evaluates end-to-end delivery breadth (AI Agents, Backend APIs, Full-Stack Web, Desktop/Systems) and looks for a direct contact path | Present clear capability pillars alongside direct one-click Contact badges (LinkedIn, Email, Blog) |

---

## 2. Brand Direction, Imagery Art Direction & Web Benchmarks

### Brand Identity
- **Owner:** Belal Hassan Saady (`@bilal-micro`) — Senior Backend & Full-Stack Architect (Egypt • Remote across UAE, Saudi Arabia & Global).
- **Flagship Links:** Portfolio (`https://belal-hassan.com`), Founder & Backend Architect at EZ Health (`https://ezhealth.cloud`), CoderRoad Technical Blog (`https://coderroad.blogspot.com/p/blog-page.html`), Email (`belal.hassan.saady@gmail.com`).
- **Aesthetic:** **Modern Executive Engineering** — calm Slate surfaces, crisp geometric grid accents, and a unified single-family Electric Indigo + Sky Cyan accent system. Zero carnival-colored badge walls or clashing raw reds/purples.
- **Privacy Guard:** Never publish private CV contact data (e.g., personal phone numbers or raw PDFs inside `CVS/`) on the public GitHub profile.
- **Imagery Art Direction:**
  - **Bespoke Local Vector Anchors:** Four custom Light & Dark SVG pairs committed inside `assets/` for instant GitHub CDN delivery, razor-sharp Retina scaling, zero third-party outages, and exact token parity:
    - `assets/hero-{dark,light}.svg` (`1200×320`) — Conversion-led Hero Banner with widened availability pill, outcome subtitle, 3 proof chips, and `belal.impact.ts` code card.
    - `assets/impact-strip-{dark,light}.svg` (`1200×128`) — 4-card Verified Production Impact strip (`100+` Technical Articles, `-80%`, `50%`, `8h → 15m`) with source attribution tags.
    - `assets/capabilities-{dark,light}.svg` (`1200×236`) — 3-column "How I Help Teams & Founders" executive architecture grid with inline geometric vector stroke icons (zero emojis inside SVGs).
    - `assets/footer-{dark,light}.svg` (`1200×128`) — High-intent conversion close banner with headline, reliability subline, and direct contact strip.
  - **Dynamic Data Visuals:** Only live-verified (`HTTP 200`) adaptive SVG widgets wrapped in native HTML `<picture>` tags so cards never clash with GitHub Light or Dark canvases.

### Verified Web Benchmarks
1. `https://github.com/abhisheknaiidu/awesome-github-profile-readme` (`Minimalistic` section) — 5-layer signal hierarchy (Identity -> Voice -> Featured Work -> Grouped Stack -> Progressive Disclosure).
2. `https://github.com/recodehive/awesome-github-profiles` — Cohesive theme alignment and `<picture>` Light/Dark mode asset swapping.

---

## 3. Semantic Color Tokens (60 / 30 / 10 Budget)

All custom SVGs, badges, and external card query parameters MUST resolve to these tokens (WCAG `>= 4.5:1` body text, `>= 3:1` borders/accents):

| Token | Light Mode (GitHub Light `#FFFFFF`) | Dark Mode (GitHub Dark `#0D1117`) | Usage |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#F8FAFC` | `#0B1120` | Primary SVG banner surface (60%) |
| `--surface-1` | `#F1F5F9` | `#0F172A` | Secondary card / elevated badge surface (30%) |
| `--surface-2` | `#E2E8F0` | `#1E293B` | Subtle chips, geometric accents, dividers |
| `--border-subtle` | `#CBD5E1` | `#334155` | Hairline 1px frame stroke (`>= 3:1` visual separation) |
| `--text-primary` | `#0F172A` | `#F8FAFC` | Hero display name & high-emphasis titles (`>= 12:1` contrast) |
| `--text-secondary` | `#334155` | `#CBD5E1` | Subtitles, focus summary, labels (`>= 7:1` contrast) |
| `--text-muted` | `#475569` | `#94A3B8` | Location, metadata, subtle captions (`>= 4.6:1` contrast) |
| `--accent-primary` | `#4F46E5` | `#818CF8` | Primary brand Indigo (10% accent budget) |
| `--accent-secondary` | `#0284C7` | `#38BDF8` | Secondary Sky Cyan highlight / pulse dot / active line |
| `--status-active` | `#059669` | `#34D399` | Live status indicator dot |

### Theme Persistence & Switching Contract (GitHub GFM)
Always use standard HTML `<picture>` elements instead of deprecated `#gh-dark-mode-only` hash fragments:
```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="..." src="./assets/hero-light.svg" width="100%" />
</picture>
```

---

## 4. Typography & BiDi / Formatting Standards

- **Display / UI Font Stack (SVGs):** `system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif` (weights `400`, `600`, `700`).
- **Monospace Accent Font Stack (SVGs & Code Chips):** `'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`.
- **Legibility Floor:** Minimum readable label size in `1200px` SVG banners is `14px–16px` (`>=13px` at desktop scaling) so text remains legible on mobile viewports (`375px`).
- **Markdown Formatting:** Clean semantic `##` / `###` hierarchy, concise scannable sentences, inline code chips for technical tags, and explicit descriptive `alt` attributes on every `<img>`.

---

## 5. Responsive Layout & Tier A Living Motion

### Responsive Constraints (GitHub Desktop vs. Mobile App)
- **Desktop (`>=1024px`):** GitHub renders profile READMEs inside an `~896px` container. All four local SVG pairs span `width="100%"` with locked `viewBox` dimensions (`1200×320`, `1200×128`, `1200×236`, and `1200×128` — zero CLS). Stats cards sit side-by-side cleanly (`49%` / natural SVG widths that wrap cleanly without clipping).
- **Mobile (`<768px`):** Every image uses relative percentage or bounded widths so `scrollWidth <= innerWidth` (zero horizontal bleed). Secondary tooling sits inside a clean `<details>` accordion to prevent vertical bloat.

### Tier A — Expressive Showcase Motion
- Custom local SVGs use subtle, GPU-friendly CSS `@keyframes` (`opacity`, `transform`) for ambient terminal status pulse and gentle geometric glow drift (`3s–6s` calm cadence).
- **Mandatory Reduced Motion:** Every SVG `<style>` block MUST include `@media (prefers-reduced-motion: reduce) { * { animation: none !important; } }`.
- **Security:** Zero inline `<script>` tags (GitHub sanitizes scripts inside SVG images).

---

## 6. Resilience, External Embeds & Quality Gates

1. **Zero Unverified Endpoints:** Every third-party badge or stats URL MUST be verified `HTTP 200` (`image/svg+xml`) before shipping. Unhealthy providers (`503`/`402`) are never embedded.
2. **Self-Hosted Core Visuals:** Hero, impact strip, capabilities grid, and footer visuals live locally inside `./assets/` so the profile identity and core proof sections never break even if external third-party services experience downtime.
3. **Valid Markup Only:** No unclosed HTML tags, no invalid `</img>` closing tags, no broken Markdown link brackets, and 100% descriptive `alt` attributes.
4. **File Size Discipline:** Keep `README.md`, `docs/DESIGN_SYSTEM.md`, and every individual SVG well under `600` lines.
