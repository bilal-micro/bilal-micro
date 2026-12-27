# Project Context — `bilal-micro` GitHub Profile

> Master context pack for the `bilal-micro` profile repository. It documents the profile README, adaptive SVG assets, brand design system, verified public-repository catalog, and safe maintenance workflow. Last verified against `main` at `1f9f88d`.

---

## 1. Executive Overview

`bilal-micro` is a **GitHub Profile README repository** for Belal Hassan Saady, a backend and AI systems architect and founder of EZ Health. Its purpose is to give recruiters, engineering leaders, founders, and collaborators a fast, credible path from high-level positioning to working public code.

The profile is not a deployable application. It is a presentation and routing layer composed of:

- A conversion-oriented GitHub profile [`README.md`](../README.md).
- Four Light/Dark responsive SVG banner pairs in [`assets/`](../assets/).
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
| [`README.md`](../README.md) | Public profile entrypoint | Hero, impact strip, case studies, repo navigator, open-source proof, stack, analytics, contact CTA |
| [`docs/DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) | Brand, token, typography, responsive, motion, and quality rules | Personas, 60/30/10 color tokens, SVG architecture, accessibility and validation gates |
| [`docs/PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) | This master context pack | Repository purpose, public repo catalog, link migration map, maintenance workflow |
| [`docs/flows/01_repo_reference_map.excalidraw`](flows/01_repo_reference_map.excalidraw) | Visual goal → capability → repository map | Excalidraw v2 diagram with bound labels and arrows |
| [`docs/flows/README.md`](flows/README.md) | Diagram index | File purpose, open instructions, source references |
| [`assets/`](../assets/) | Bespoke Light/Dark SVG pairs | Hero, impact strip, capabilities grid, conversion footer |
| [`Plans/Documentary/`](../Plans/Documentary/) | Documentary plans | `2026-12-27_18_04_TODO_PLAN.md` for this repo-navigator update |
| [`EXECUTION_SUMMARY.md`](../EXECUTION_SUMMARY.md) | Change record | Previous implementation summary and validation notes |
| `CVS/` | Private CV exports | Must remain unpublished; contains personal contact data |
| `marketing/` | Marketing briefs and copy specs | Source direction for profile messaging |

### Adaptive SVG asset pairs

| Asset pair | Dimensions | Purpose |
| :--- | :--- | :--- |
| `assets/hero-{dark,light}.svg` | `1200×320` | Identity, value proposition, proof chips, and `belal.impact.ts` code card |
| `assets/impact-strip-{dark,light}.svg` | `1200×128` | Verified production metrics (`100+`, `-80%`, `50%`, `8h → 15m`) with source tags |
| `assets/capabilities-{dark,light}.svg` | `1200×236` | Three-column “How I Help Teams & Founders” capability grid |
| `assets/footer-{dark,light}.svg` | `1200×128` | Conversion close with contact strip and reliability subline |

All SVG pairs are embedded through native HTML `<picture>` elements with `prefers-color-scheme` sources, relative local paths, explicit dimensions/viewBox, and descriptive `alt` text. See [`docs/DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) for the full color-token and motion contract.

---

## 3. Verified Public Repository Catalog

The following repositories were verified through the GitHub API (`HTTP 200`, `archived=false`, default branch `main`) and through their public README/tree contents at documentation time.

### Flagship repositories

| Goal / What visitors want to see | Repository | Verified architecture proof | Primary stack |
| :--- | :--- | :--- | :--- |
| Multi-agent AI & LLM pipelines | [`bilal-micro/CVCustomizerAgents`](https://github.com/bilal-micro/CVCustomizerAgents) | Human-in-the-loop multi-agent LaTeX CV optimization; ATS keyword extraction; deterministic fuzzy + LLM gap analysis; strict scoring gates; BYOK OpenRouter routing; SQLite state; thread-based workers; `docs/flows/` + `showcase/` | Python, Django, DRF, React, TypeScript, SQLite, Docker |
| Semantic search, NLP & bilingual retrieval (EN/AR) | [`bilal-micro/hybrid-vector-search-engine`](https://github.com/bilal-micro/hybrid-vector-search-engine) | Django REST Framework + `intfloat/multilingual-e5-small` 384-dim dense retrieval; PostgreSQL relational price filtering; `transaction.on_commit` vector sync; side-by-side SQL lexical benchmark; `docs/flows/` + `showcase/` | Python, DRF, SentenceTransformers, PostgreSQL, Redis/Celery wiring, Docker |
| Web scraping, ETL & resilient data pipelines | [`bilal-micro/LeadForge`](https://github.com/bilal-micro/LeadForge) | Plugin scraper architecture (`BaseScraper`); Google Maps and marketplace/directory harvesting; anti-block HTTP core with rate limiting, backoff, UA rotation, proxy support; deterministic dedupe; atomic checkpoints; JSON/JSONL/CSV/HMAC webhook exporters; `showcase/` | Python, Playwright, CLI, Chrome Extension |
| High-concurrency VoIP & C#/.NET architecture | [`bilal-micro/SIP-Handler`](https://github.com/bilal-micro/SIP-Handler) | Multi-threaded Windows WPF/MVVM workbench; bulk SIP account verification; concurrent outbound dialing; automated call transfers; event-chained Ozeki SDK orchestration; `docs/flows/` + `showcase/` | C#, .NET Framework, WPF, MVVM, Ozeki SDK |
| Zero-server desktop apps & cloud workflow automation | [`bilal-micro/branch-report-hub`](https://github.com/bilal-micro/branch-report-hub) | WPF desktop client; Firebase Realtime Database + Storage for lab accounts and monthly `.xlsx` reports; Google Drive API v3 upload + permissions; Gmail API v1 distribution; no custom backend; `docs/flows/` + `showcase/` | C#, .NET, WPF, Firebase, Google APIs |
| Linux automation, shell tooling & DevOps | [`bilal-micro/UbuntuCustomization`](https://github.com/bilal-micro/UbuntuCustomization) | Interactive Bash `theme-switcher.sh`; 8 palettes; selective shell/tmux/starship/terminal/editor/bar/GTK/MOTD theming; timestamped backups and rollback; Verity assistant helper | Bash, Python, Linux, SSH |
| Enterprise API docs & messaging integrations | [`bilal-micro/WHSender-API-Docs`](https://github.com/bilal-micro/WHSender-API-Docs) | Public REST reference for WhatsApp automation endpoints: send, send-url, pause/resume queue controls | REST API documentation |

### Secondary public repositories

| Repository | Verified scope |
| :--- | :--- |
| [`bilal-micro/USSD-APP`](https://github.com/bilal-micro/USSD-APP) | Android/Java application package `com.example.vodafone_cash` with SQLite helper (`DBConnections.java`), single-transfer and mass-transfer flows, and USSD code management |
| [`bilal-micro/robot-car-nodemcu`](https://github.com/bilal-micro/robot-car-nodemcu) | NodeMCU `.ino` firmware, Android joystick APK, and Python ASGI/TCP-WebSocket bridge server |
| [`bilal-micro/LeetCode`](https://github.com/bilal-micro/LeetCode) | C# algorithm and data-structure practice solutions |

### Exclusions and security notes

- **`google-account-orchestrator`** is intentionally omitted from [`README.md`](../README.md) until its repository README’s credential-history warning is remediated. Do not link it publicly while live credentials or populated data remain in git history.
- **`CVS/`** contains private CV exports and personal contact data. Keep it untracked/unpublished and do not move its contents into `README.md` or public assets.
- Forked repositories, scratch/test repos (`TEST`, `theme`), and legacy duplicate docs (`WHSender-APIDocs`) are excluded from the profile navigator.

---

## 4. Canonical Link Migration Map

Several repositories were renamed after earlier README revisions. Use the canonical URLs below in all future profile updates.

| Legacy link previously in `README.md` | Canonical repository URL | Notes |
| :--- | :--- | :--- |
| `CV-Customizer-Agents` | [`bilal-micro/CVCustomizerAgents`](https://github.com/bilal-micro/CVCustomizerAgents) | Renamed; old URL redirected |
| `SearchEngine-NLP` | [`bilal-micro/hybrid-vector-search-engine`](https://github.com/bilal-micro/hybrid-vector-search-engine) | Renamed; old URL redirected |
| `File-Sharing` | [`bilal-micro/branch-report-hub`](https://github.com/bilal-micro/branch-report-hub) | Renamed; old URL redirected |
| *(new)* | [`bilal-micro/LeadForge`](https://github.com/bilal-micro/LeadForge) | Added as flagship scraping/ETL repository |

---

## 5. README Structure and Content Flow

Current section order in [`README.md`](../README.md):

1. Adaptive hero `<picture>` + animated headline + primary CTA badges + GitHub social proof.
2. Quick anchor navigation (includes `Find a Repo`).
3. `## 📈 Verified Production Impact` — local impact-strip SVG and positioning quote.
4. `## 🧭 How I Help` — capabilities SVG and bottleneck → fix → proof table.
5. `## 🏗️ Production Case Studies` — EZ Health, WhSender, Intishar, File Express, SieraNet.
6. `## 🔎 Find What You're Looking For` — goal/strength → verified repository routing table.
7. `## 🚀 Open-Source Proof` — flagship repository cards plus collapsible secondary-public-repo list.
8. `## 🛠️ Tech Stack` — skill icon grid and collapsible stack/education details.
9. `## 📊 GitHub Analytics` — adaptive summary, stats, language, and streak cards.
10. `## 🤝 Work With Me` — dual-track recruiter/founder CTA and direct contact links.

### Markup and accessibility conventions

- Escape ampersands in HTML tables/markup as `&amp;`.
- Use native `<picture>` with `prefers-color-scheme: dark` and `light` sources for every local SVG pair.
- Use descriptive `alt` text and `width="100%"` on local banner images.
- Use GitHub GFM anchor slugs for internal navigation. For headings with leading emoji, verify the generated slug includes the leading hyphen (for example, `## 🚀 Open-Source Proof` → `#-open-source-proof`).
- Prefer concise tables for scannable proof; put secondary/older material in `<details>`.
- Keep `README.md` under 300 lines and all Markdown docs under 600 lines.

---

## 6. Maintenance Workflow

When adding or updating a public repository reference:

1. **Verify repository state:** Confirm the repo is public, non-archived, default branch is known, and the canonical URL returns `HTTP 200` without an unintended redirect.
2. **Verify claims in code/docs:** Read the repository `README.md`, `docs/`, `showcase/`, and relevant source tree before writing architecture claims. Link only paths that exist.
3. **Add to both layers:**
   - Add a goal row to `## 🔎 Find What You're Looking For` if it introduces a new visitor skill/goal.
   - Add or update the repository card in `## 🚀 Open-Source Proof` (or the secondary `<details>` block).
4. **Check security hygiene:** Never link repositories with exposed credentials, live tokens, personal contact data, or `CVS/`-style private exports.
5. **Validate documentation:**
   - Check all new/updated URLs with an HTTP status probe.
   - Check HTML tag balance, `&amp;` escaping, and internal anchor-slug parity.
   - Validate Excalidraw JSON schema, unique IDs, and non-dangling binding references.
   - Inspect `git diff` to confirm only documentation/diagram/plan files changed.
6. **Update records:** Append completed work to [`EXECUTION_SUMMARY.md`](../EXECUTION_SUMMARY.md) and refresh this context pack if the repo catalog, links, or asset inventory changed.

---

## 7. Decision Record

- **Dedicated navigator plus curated proof:** The goal-based routing table answers “if I want to see X, where do I look?” while the proof table supplies architecture detail and stack tags.
- **No live credentials or unverified claims:** The navigator excludes `google-account-orchestrator` and only cites capabilities verified in the linked repository’s public content.
- **Secondary repos behind `<details>`:** Keeps the profile compact on mobile while preserving access to older work.
- **Diagram as code:** The Excalidraw reference map lives in-repo so it can be opened, edited, and version-reviewed like the rest of the documentation.
