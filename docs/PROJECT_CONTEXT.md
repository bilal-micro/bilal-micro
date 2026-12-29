# Project Context — `bilal-micro` GitHub Profile

> Master context pack for the `bilal-micro` profile repository. It documents the profile README, adaptive SVG assets, self-hosted action badges, brand design system, verified public-repository catalog, and safe maintenance workflow. Last verified against `main` at `b0352a4`; audited `2026-12-29` (three Architecture Showcases published, dead/private links removed, `The-Days-of-the-Broken-Bridge-Game` added).

---

## 1. Executive Overview

`bilal-micro` is a **GitHub Profile README repository** for Belal Hassan Saady, a backend and AI systems architect and founder of EZ Health. Its purpose is to give recruiters, engineering leaders, founders, and collaborators a fast, credible path from high-level positioning to working public code.

The profile is not a deployable application. It is a presentation and routing layer composed of:

- A conversion-oriented GitHub profile [`README.md`](../README.md).
- Four Light/Dark responsive SVG banner pairs plus four self-hosted action badges in [`assets/`](../assets/).
- Brand and UI governance in [`docs/DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md).
- A verified public-repository reference map that routes visitors by skill or goal.
- Excalidraw architecture/reference diagrams under [`docs/flows/`](flows/).

Primary audience journeys:

1. **Recruiter / Engineering Manager:** Scan identity, verified production impact, case studies, and CTA path in under 15 seconds.
2. **Senior Engineer / Collaborator:** Inspect real repositories, stack breadth, architecture diagrams, and implementation quality.
3. **Founder / Client:** Evaluate end-to-end delivery capability across AI agents, search/NLP, scraping/ETL, desktop systems, and cloud automation.

---

## 2. Repository Map

| Path | Role | Entry / Key Contents |
| :--- | :--- | :--- |
| [`README.md`](../README.md) | Public profile entrypoint | Hero, self-hosted action badges, impact strip, case studies, repo navigator, categorized open-source proof, stack, contact CTA |
| [`docs/DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) | Brand, token, typography, responsive, motion, and quality rules | Personas, 60/30/10 color tokens, SVG architecture, accessibility and validation gates |
| [`docs/PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) | This master context pack | Repository purpose, public repo catalog, link migration map, maintenance workflow |
| [`docs/flows/01_repo_reference_map.excalidraw`](flows/01_repo_reference_map.excalidraw) | Visual goal → capability → repository map | Excalidraw v2 diagram with bound labels and arrows |
| [`docs/flows/README.md`](flows/README.md) | Diagram index | File purpose, open instructions, source references |
| [`assets/`](../assets/) | Bespoke Light/Dark SVG pairs | Hero, impact strip, capabilities grid, conversion footer |
| [`assets/badges/`](../assets/badges/) | Self-hosted action badges | Portfolio, Email, EZ Health, LinkedIn pure SVG badges |
| [`Plans/Documentary/`](../Plans/Documentary/) | Documentary plans | `2026-12-27_18_04_TODO_PLAN.md` (navigator) and `2026-12-28_00_21_TODO_PLAN.md` (live public-repo sync) |
| [`EXECUTION_SUMMARY.md`](../EXECUTION_SUMMARY.md) | Change record | Implementation summaries and validation notes |
| [`.gitignore`](../.gitignore) | Git hygiene | Prevents `CVS/`, `.DS_Store`, and `*.tmp` from being tracked |
| `CVS/` | Private CV exports | Untracked from the git index (local files kept); must remain unpublished; prior history may still contain the PDFs until rewritten |
| `marketing/` | Marketing briefs and copy specs | Source direction for profile messaging |

### Adaptive SVG asset pairs

| Asset pair | Dimensions | Purpose |
| :--- | :--- | :--- |
| `assets/hero-{dark,light}.svg` | `1200×320` | Identity, value proposition, proof chips, and `belal.impact.ts` code card |
| `assets/impact-strip-{dark,light}.svg` | `1200×128` | Verified production metrics (`100+`, `-80%`, `50%`, `8h → 15m`) with source tags |
| `assets/capabilities-{dark,light}.svg` | `1200×236` | Three-column “How I Help Teams & Founders” capability grid |
| `assets/footer-{dark,light}.svg` | `1200×128` | Conversion close with contact strip and zero-downtime reliability subline |

All SVG pairs are embedded through native HTML `<picture>` elements with `prefers-color-scheme` sources, relative local paths, explicit dimensions/viewBox, and descriptive `alt` text. See [`docs/DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) for the full color-token and motion contract.

### Self-hosted action badges (`assets/badges/`)

Pure GitHub-safe SVGs (`height="28"`, `rx="6"`, inline vector icon, uppercase label, zero `<script>`, zero `foreignObject`, zero external fonts/images) replaced the previous `shields.io` hero action badges. The broken-on-Camo `GitHub Followers` shields badge was removed; the `komarev` Views badge remains as the only third-party hero badge.

| Badge file | Dimensions | Fill | Label | Links to |
| :--- | :--- | :--- | :--- | :--- |
| `assets/badges/portfolio.svg` | `194×28` | `#4F46E5` Indigo | `EXPLORE PORTFOLIO` | `https://belal-hassan.com` |
| `assets/badges/email.svg` | `137×28` | `#0284C7` Sky Cyan | `EMAIL BELAL` | `mailto:belal.hassan.saady@gmail.com` |
| `assets/badges/ezhealth.svg` | `188×28` | `#059669` Emerald | `SEE EZ HEALTH LIVE` | `https://ezhealth.cloud` |
| `assets/badges/linkedin.svg` | `210×28` | `#0A66C2` LinkedIn Blue | `CONNECT ON LINKEDIN` | `https://www.linkedin.com/in/bilal-hassan-8565ba191` |

---

## 3. Verified Public Repository Catalog

The following repositories were verified through the GitHub API (`HTTP 200`, `archived=false`, default branch `main`) and through their public README/tree contents at documentation time.

### Architecture & System Design Showcases

These documentation-only mirrors publish the architecture, ADRs, flows, sanitized contracts, and animated Light/Dark demos for private production systems.

| Goal / What visitors want to see | Repository | Verified architecture proof | Primary stack |
| :--- | :--- | :--- | :--- |
| AI engineering control plane, MCP & deterministic verification | [`bilal-micro/mainflow-architecture-showcase`](https://github.com/bilal-micro/mainflow-architecture-showcase) | Four pillars: Orchestrator Studio (`Plan`/`Edit`/`Review` turns, MCP consent, 3-worker SQLite WAL IPC), Planner/Searcher MCP (Tree-sitter for 8 languages + 768-dim semantic search), safe read-only Git/CI Gitter MCP, and SystemDestructor (Python control plane + Go deterministic data plane, 5 workload runners); `docs/01_overview`–`05_adrs`, `showcase/demo-{dark,light}.svg` | Architecture docs, Python, Go, Tree-sitter, SQLite, MCP |
| Multi-tenant healthcare ERP, offline sync & double-entry ledger | [`bilal-micro/ez-health-architecture-showcase`](https://github.com/bilal-micro/ez-health-architecture-showcase) | Live clinic platform: five client surfaces, zero-trust edge gateway (JWT/HMAC/RBAC), seven database-per-service domains, Flutter offline SQLite mirror with FIFO replay, immutable row-locked double-entry ledger, gateway-terminated WebSocket channels, Go WhatsApp daemon; `docs/01-overview`–`07-adrs`, `showcase/demo-{dark,light}.svg` | Architecture docs, Microservices, PostgreSQL, Redis, WebSockets, Go |
| High-scale multi-tenant messaging & dual-Redis/PgBouncer architecture | [`bilal-micro/WHSender-Showcase`](https://github.com/bilal-micro/WHSender-Showcase) | Multi-tenant WhatsApp platform: edge proxy + identity/API gateway, Meta Cloud API + Go Session Bridge dual channel, dual-Redis broker vs cache/pub-sub isolation, PgBouncer transaction pooling + chatbot DB split, isolated Celery queues, visual chatbot flow engine, live-support inbox; `docs/01-architecture`–`05-adrs`, `showcase/demo-{dark,light}.svg` | Architecture docs, Django, DRF, Go, PostgreSQL, Redis, Celery |

### Flagship engineering repositories

| Goal / What visitors want to see | Repository | Verified architecture proof | Primary stack |
| :--- | :--- | :--- | :--- |
| Multi-agent AI & LLM pipelines | [`bilal-micro/CVCustomizerAgents`](https://github.com/bilal-micro/CVCustomizerAgents) | Human-in-the-loop multi-agent LaTeX CV optimization on Django 6 + React 19; ATS keyword extraction; deterministic fuzzy + LLM gap analysis; HITL Skill Translation; strict scoring gates; Fernet-encrypted BYOK OpenRouter routing; SQLite state; thread-based workers; `docs/flows/` + `showcase/` | Python, Django, DRF, React, TypeScript, SQLite, Docker |
| Semantic search, NLP & bilingual retrieval (EN/AR) | [`bilal-micro/hybrid-vector-search-engine`](https://github.com/bilal-micro/hybrid-vector-search-engine) | Django REST Framework + `intfloat/multilingual-e5-small` 384-dim dense retrieval; `pgvector` HNSW indexing (per repository description; the repo `README.md` still documents an in-memory NumPy flat-file store with a pgvector/FAISS upgrade path); PostgreSQL relational price filtering; `transaction.on_commit` vector sync; side-by-side SQL lexical benchmark; `docs/flows/` + `showcase/` | Python, DRF, SentenceTransformers, PostgreSQL, pgvector, Redis/Celery wiring, Docker |
| Web scraping, ETL & resilient data pipelines | [`bilal-micro/LeadForge`](https://github.com/bilal-micro/LeadForge) | Plugin scraper architecture (`BaseScraper` auto-discovery); Google Maps and marketplace/directory harvesting; anti-block HTTP core with rate limiting, backoff, UA rotation, proxy support; deterministic multi-key dedupe; atomic checkpoints; JSON/JSONL/CSV/HMAC webhook exporters; `showcase/` | Python, Playwright, CLI, Chrome Extension |
| High-concurrency VoIP & C#/.NET architecture | [`bilal-micro/SIP-Handler`](https://github.com/bilal-micro/SIP-Handler) | Multi-threaded Windows WPF/MVVM workbench; bulk SIP account verification; concurrent outbound dialing; Attended/Blind transfers; event-chained Ozeki SDK orchestration; lock-guarded flat-file logging; `docs/flows/` + `showcase/` | C#, .NET Framework, WPF, MVVM, Ozeki SDK |
| Zero-server desktop apps & cloud workflow automation | [`bilal-micro/branch-report-hub`](https://github.com/bilal-micro/branch-report-hub) | WPF desktop client; Firebase Realtime Database + Storage for lab accounts and monthly `.xlsx` reports; role-gated navigation; Google Drive API v3 upload + permissions; Gmail API v1 distribution; no custom backend; `docs/flows/` + `showcase/` | C#, .NET, WPF, Firebase, Google APIs |
| Automotive/ECU binary parsing, XML profiles & fail-closed patching | [`bilal-micro/Tunning-system-WPF`](https://github.com/bilal-micro/Tunning-system-WPF) | Offline-first 6-project layered WPF/MVVM + .NET solution; MaterialDesign shell; XXE-hardened XML vendor-profile loader; ISO 15031-6 DTC binary parser; parameterized `Sum`/`Xor`/`CRC` checksums; fail-closed binary patching with `DryRun` and atomic `.bak` writes; 61 xUnit facts; CI on `windows-latest`; `docs/flows/` + `docs/assets/`; zero OEM firmware bundled | C#, .NET, WPF, MVVM, xUnit |
| Linux automation, shell tooling & DevOps | [`bilal-micro/UbuntuCustomization`](https://github.com/bilal-micro/UbuntuCustomization) | Interactive Bash `theme-switcher.sh`; 8 palettes; live truecolor preview; selective shell/tmux/starship/terminal/editor/bar/GTK/MOTD theming; timestamped backups and rollback; Verity assistant helper | Bash, Python, Linux, SSH |
| Deterministic game engine, Rust, RTL Arabic & multi-platform builds | [`bilal-micro/The-Days-of-the-Broken-Bridge-Game`](https://github.com/bilal-micro/The-Days-of-the-Broken-Bridge-Game) | Default branch `master`. Spoiler-free summary of *Days of the Broken Bridge* («أيام الجسر المقطوع»): deterministic `60 Hz` Rust (`edition 2024`) narrative engine on MindPalace; 20 scenes across 4 chapters; 6 endings; hidden 4-axis psychological/moral state and trust branching; live notebook (74 defined / 32 active entries) and 7-character dossier; pre-shaped Arabic RTL build pipeline (`arabic_reshaper`, `python-bidi`, `fontTools`, `Pillow`) with subsetted *Noto Naskh Arabic* MSDF font atlas; versioned saves; procedural synth audio; 16-bit pixel art (10 backgrounds, 24 portraits); Desktop Host, Android (`cdylib` APK/AAB), and WebAssembly targets; `docs/flows/` + `docs/PROJECT_CONTEXT.md` | Rust, MindPalace, Python, MSDF, Android, WASM |

### Verified visual previews and live demo

All links below returned `HTTP 200` during the `2026-12-28` audit. `README.md` links each showcase to `showcase/demo-dark.svg`, each repo’s **Visual Preview** to its animated `.svg` (never to raw `showcase/demo.html`), and verified HTTP 200 pages as **Live Demo**.

| Repository | Visual Preview URL | Live Demo URL |
| :--- | :--- | :--- |
| `mainflow-architecture-showcase` | `https://github.com/bilal-micro/mainflow-architecture-showcase/blob/main/showcase/demo-dark.svg` | — |
| `ez-health-architecture-showcase` | `https://github.com/bilal-micro/ez-health-architecture-showcase/blob/main/showcase/demo-dark.svg` | `https://ezhealth.cloud` |
| `WHSender-Showcase` | `https://github.com/bilal-micro/WHSender-Showcase/blob/main/showcase/demo-dark.svg` | — |
| `CVCustomizerAgents` | `https://github.com/bilal-micro/CVCustomizerAgents/blob/main/showcase/demo.svg` | — |
| `hybrid-vector-search-engine` | `https://github.com/bilal-micro/hybrid-vector-search-engine/blob/main/showcase/architecture-simulation.svg` | — |
| `LeadForge` | `https://github.com/bilal-micro/LeadForge/blob/main/showcase/demo.svg` | `https://belal-hassan.com/demos/scraper-pipeline` |
| `Tunning-system-WPF` | `https://github.com/bilal-micro/Tunning-system-WPF/blob/main/docs/assets/flow-simulation.svg` | — |
| `SIP-Handler` | `https://github.com/bilal-micro/SIP-Handler/blob/main/showcase/architecture-flow.svg` | — |
| `branch-report-hub` | `https://github.com/bilal-micro/branch-report-hub/blob/main/showcase/simulation.svg` | — |
| `The-Days-of-the-Broken-Bridge-Game` | `https://github.com/bilal-micro/The-Days-of-the-Broken-Bridge-Game/blob/master/title_after.png` (static PNG, linked as **Title Screen**) | — |

`Tunning-system-WPF` links its **Visual Preview** to `docs/assets/flow-simulation.svg`; its pre-rewrite `showcase/demo.html` is intentionally not linked. `The-Days-of-the-Broken-Bridge-Game` uses `master` and its only visual asset is the static `title_after.png`; **Visual Preview** stays reserved for animated SVGs. Architecture Showcases link their ADR folders (`docs/05_adrs` for MainFlow and WHSender, `docs/07-adrs` for EZ Health).

### Secondary public repositories

| Repository | Verified scope |
| :--- | :--- |
| [`bilal-micro/robot-car-nodemcu`](https://github.com/bilal-micro/robot-car-nodemcu) | ESP8266 NodeMCU `.ino` firmware driving a dual H-bridge via PWM, Android joystick over TCP (`:6019`), and Python/Django Channels ASGI TCP→WebSocket bridge; early prototype with documented lab-only security limits |

### Exclusions, removals and security notes

- **Removed on `2026-12-28`: `WHSender-API-Docs`** — `https://github.com/bilal-micro/WHSender-API-Docs` returned `HTTP 404` (`Could not resolve to a Repository`); superseded in the catalog by the live [`WHSender-Showcase`](https://github.com/bilal-micro/WHSender-Showcase).
- **Removed on `2026-12-28`: `USSD-APP`** — returned `HTTP 404` and is no longer publicly accessible (repository now private).
- **Removed on `2026-12-28`: `LeetCode`** — returned `HTTP 404` (`Could not resolve to a Repository`).
- **`google-account-orchestrator`** is intentionally omitted from [`README.md`](../README.md) (`Q1` decision): do not feature a GoLogin/browser-account bot on the executive profile, and its repository README warning remains a security concern.
- **`Tunning-system-WPF`** was promoted from exclusion to the public catalog on `2026-12-27` after its pre-publish audit confirmed the repository is public, OEM firmware dumps and build artifacts were purged from git history, and no secrets remain; the low-severity icon/logo redistribution check remains tracked in its `docs/PRE_PUBLISH_AUDIT.md`. `File Express` remains the WPF/C# production case study.
- **`CVS/`** contains private CV exports and personal contact data. It is now untracked from the git index (`git rm -r --cached CVS/`) and ignored via `.gitignore`, while local PDFs stay on disk. **History caveat:** the 20 PDFs were previously committed (`1f9f88d`) and remain in git history until a separate history rewrite (e.g. `git filter-repo`) and force-push are approved.
- **Removed `GitHub Followers` hero badge** and the **entire `## 📊 GitHub Analytics` section** (`Q2` decision): both duplicated navigation or relied on timing-out/blocked embed providers (`streak-stats.demolab.com`, `github-profile-summary-cards.vercel.app`).
- **Messaging alignment (`Q3`):** Every reliability claim in `README.md` and `assets/footer-{dark,light}.svg` now uses `Zero-Downtime`; zero `99.9%` claims remain.
- Forked repositories, scratch/test repos (`TEST`, `theme`), and legacy duplicate docs (`WHSender-APIDocs`) are excluded from the profile navigator. The 14 verified public non-fork, non-archived repositories consist of this profile repo, the 3 Architecture Showcases, 8 engineering repositories, `robot-car-nodemcu`, and the excluded `google-account-orchestrator`.

---

## 4. Canonical Link Migration Map

Several repositories were renamed after earlier README revisions. Use the canonical URLs below in all future profile updates.

| Legacy link previously in `README.md` | Canonical repository URL | Notes |
| :--- | :--- | :--- |
| `CV-Customizer-Agents` | [`bilal-micro/CVCustomizerAgents`](https://github.com/bilal-micro/CVCustomizerAgents) | Renamed; old URL redirected |
| `SearchEngine-NLP` | [`bilal-micro/hybrid-vector-search-engine`](https://github.com/bilal-micro/hybrid-vector-search-engine) | Renamed; old URL redirected |
| `File-Sharing` | [`bilal-micro/branch-report-hub`](https://github.com/bilal-micro/branch-report-hub) | Renamed; old URL redirected |
| *(new)* | [`bilal-micro/LeadForge`](https://github.com/bilal-micro/LeadForge) | Added as flagship scraping/ETL repository |
| `WHSender-API-Docs` | [`bilal-micro/WHSender-Showcase`](https://github.com/bilal-micro/WHSender-Showcase) | Removed (404); replaced by the live architecture showcase |
| `USSD-APP`, `LeetCode` | *(removed)* | No longer publicly resolvable; deleted from `<details>` on `2026-12-28` |

---

## 5. README Structure and Content Flow

Current section order in [`README.md`](../README.md):

1. Adaptive hero `<picture>` + animated headline + four self-hosted action badges + `komarev` Views badge (no `GitHub Followers` badge).
2. Quick anchor navigation (includes `Find a Repo`; no `Analytics` anchor).
3. `## 📈 Verified Production Impact` — local impact-strip SVG and positioning quote.
4. `## 🧭 How I Help` — capabilities SVG and bottleneck → fix → proof table.
5. `## 🏗️ Production Case Studies` — EZ Health, WhSender, Intishar, File Express, SieraNet.
6. `## 🔎 Find What You're Looking For` — goal/strength → verified repository routing table.
7. `## 🚀 Open-Source Proof` — five categorized tables (**Architecture & System Design Showcases**, **AI, Search & Data Systems**, **Desktop, Systems & Binary Tooling**, **Automation & Infra**, **Interactive Fiction & Game Engineering**) with `Docs & ADRs` / `Diagrams` / `Visual Preview` / `Title Screen` / `Live Demo` links, followed by a collapsible secondary-public-repo list (`robot-car-nodemcu` only).
8. `## 🛠️ Tech Stack` — skill icon grid and collapsible stack/education details.
9. `## 🤝 Work With Me` — dual-track recruiter/founder CTA and direct contact links.

### Markup and accessibility conventions

- Escape ampersands in HTML tables/markup as `&amp;`.
- Use native `<picture>` with `prefers-color-scheme: dark` and `light` sources for every local SVG pair.
- Use descriptive `alt` text and `width="100%"` on local banner images; use self-hosted `./assets/badges/*.svg` (`height="28"`) for hero action badges.
- Use GitHub GFM anchor slugs for internal navigation. For headings with leading emoji, verify the generated slug includes the leading hyphen (for example, `## 🚀 Open-Source Proof` → `#-open-source-proof`).
- Prefer concise tables for scannable proof; put secondary/older material in `<details>`.
- Never link raw `showcase/demo.html` as a simulator; use the repo's verified `showcase/*.svg` as **Visual Preview** and only live-verified pages as **Live Demo**.
- Keep `README.md` under 300 lines and all Markdown docs under 600 lines.

---

## 6. Maintenance Workflow

When adding or updating a public repository reference:

1. **Verify repository state:** Confirm the repo is public, non-archived, default branch is known, and the canonical URL returns `HTTP 200` without an unintended redirect.
2. **Verify claims in code/docs:** Read the repository `README.md`, `docs/`, `showcase/`, and relevant source tree before writing architecture claims. Link only paths that exist.
3. **Add to both layers:**
   - Add a goal row to `## 🔎 Find What You're Looking For` if it introduces a new visitor skill/goal.
   - Add or update the repository card in the matching `## 🚀 Open-Source Proof` category table (or the secondary `<details>` block).
4. **Check security hygiene:** Never link repositories with exposed credentials, live tokens, personal contact data, or `CVS/`-style private exports. Confirm `git ls-files CVS/` returns no output.
5. **Validate documentation:**
   - Check all new/updated URLs with an HTTP status probe.
   - Check HTML tag balance, `&amp;` escaping, and internal anchor-slug parity.
   - Validate all SVGs (XML, `viewBox`, `role="img"`, `<title>`, `prefers-reduced-motion`, zero `<script>`).
   - Validate Excalidraw JSON schema, unique IDs, and non-dangling binding references.
   - Inspect `git diff` to confirm only documentation/diagram/plan/asset files changed.
6. **Update records:** Append completed work to [`EXECUTION_SUMMARY.md`](../EXECUTION_SUMMARY.md) and refresh this context pack if the repo catalog, links, or asset inventory changed.

---

## 7. Decision Record

- **Dedicated navigator plus curated proof:** The goal-based routing table answers “if I want to see X, where do I look?” while the proof table supplies architecture detail and stack tags.
- **No live credentials or unverified claims:** The navigator excludes `google-account-orchestrator` and only cites capabilities verified in the linked repository’s public content.
- **Self-hosted hero badges over shields.io:** Local `assets/badges/*.svg` assets guarantee rendering on GitHub Camo, remove the broken `linkedin` Simple Icons slug, and drop the unnecessary `GitHub Followers` badge.
- **No third-party analytics wall:** Removing `## 📊 GitHub Analytics` avoids timing-out/blocked providers and keeps the profile focused on verified proof and contact CTAs.
- **Zero-Downtime messaging parity:** All reliability copy across `README.md` and footer SVGs uses `Zero-Downtime` to match the hero and impact strips.
- **Secondary repos behind `<details>`:** Keeps the profile compact on mobile while preserving access to older work.
- **Diagram as code:** The Excalidraw reference map lives in-repo so it can be opened, edited, and version-reviewed like the rest of the documentation.
