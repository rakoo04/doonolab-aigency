# Doonolab AIgency — Local-First AI Agency Operating System Blueprint

> **Doonolab AIgency** is an open-source, local-first **personal AI agency operating system** blueprint. Built for **anyone installing it**—solo founders, indie hackers, creators, and small technical teams—it gives you a customizable **Management → Departments → Teams → Crew → Skills → Tools** registry, atomic **SQLite** state, **evidence-first project health**, **Department-Head-gated knowledge ingestion**, and a **channel-tuned multi-channel content engine** tailored to your own brand and projects.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Architecture_Blueprint_v1.0-emerald.svg)](./BUILD_PLAN.md)
[![Local-First](https://img.shields.io/badge/Storage-YAML_%2B_Markdown_%2B_SQLite-slate.svg)](./docs/05-DATA-MODEL-AND-WORKSPACE.md)

---

## What Problem Does Doonolab AIgency Solve?

Most multi-agent setups break down as soon as you run **multiple simultaneous software builds, R&D experiments, and content channels**:

- **Agent bureaucracy & token burn:** Passing briefs down rigid conversational agent hierarchies wastes context and latency.
- **Context & state drift:** Agents forget project decisions, overwrite shared backlog files concurrently, or lose track across worktrees.
- **Silent zombie projects:** Without explicit freshness SLAs, stale projects look falsely healthy while daily automations keep polling dead bets.
- **Untrusted knowledge ingestion:** Dumping links/bookmarks straight into agent prompts causes drift and prompt-injection risks.
- **Bolt-on generic content:** Cross-posting identical AI summaries across X, LinkedIn, YouTube, Shorts, Newsletter, and GitHub destroys brand voice.

**Doonolab AIgency** solves these with one core architectural split: **separate Capability Supply (who exists and what tools they use) from Work Demand (simultaneous projects, backlogs, and content streams)**—backed by deterministic SQLite state and explicit human approval gates.

---

## Core Architecture at a Glance

```text
                             ┌────────────────────────────┐
                             │       FOUNDER / OWNER      │
                             │ Priorities · Brand Taste · │
                             │ Tier-3 Attention Sign-off  │
                             └─────────────┬──────────────┘
                                           │
                             ┌─────────────▼──────────────┐
                             │    TOP-LEVEL MANAGEMENT    │
                             │  COO · CTO · Head of Brand │
                             │  (Portfolio + Dept Gates)  │
                             └──┬──────────┬───────────┬──┘
                                │          │           │
        ┌───────────────────────┘          │           └───────────────────────┐
        ▼                                  ▼                                   ▼
┌───────────────────┐          ┌───────────────────────┐           ┌───────────────────────┐
│ CAPABILITY SUPPLY │          │  DEMAND & EXECUTION   │           │  CONTEXT & MEMORY     │
│ (Editable YAML)   │          │  (Atomic SQLite)      │           │  (Scoped Injection)   │
│                   │          │                       │           │                       │
│ Depts & Teams     │          │ • Portfolio Backlog   │           │ • Global KB (Inbox →  │
│        │          │          │ • Active Project Pods │           │   Library → Patches)  │
│        ▼          ├─Staffs──►│   (P0/P1/P2/RND +     │◄─Reads/──►│ • Core Brand Persona  │
│ Crew / Members    │  Matrix  │    Dormancy Rules)    │  Writes   │   + Channel Adapters  │
│        │          │          │ • Task Backlogs       │           │ • Project Dossiers    │
│        ▼          │          │ • Runner Executions   │           │   & Brand Kits        │
│ Skills ─► Cap ─►  │          └───────────┬───────────┘           └───────────┬───────────┘
│          Tools    │                      │                                   │
└─────────┬─────────┘                      │ Proof Artifacts                   │
          │                                ▼                                   │
          │                    ┌───────────────────────┐                       │
          │                    │    CONTENT ENGINE     │◄──────────────────────┘
          │                    │ • Type × Channel      │
          │                    │   Routing Matrix      │
          │                    │ • Faceless Video +    │
          │                    │   Channel-Tuned Copy  │
          │                    └───────────┬───────────┘
          │                                │
          ▼                                ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│  ROUTINES, EVIDENCE-BASED HEALTH & ATTENTION SYSTEM                              │
│  • 5 Loops: Daily Pulse · Weekly Groom · 2x/wk Content · Events · R&D Audit      │
│  • Health: Green / Amber / Red / Unknown (Source + Freshness + Explain Why)      │
│  • Needs Me: 3-Bucket Attention Queue + Overrides + Circuit Breakers             │
└──────────────────────────────────────────┬───────────────────────────────────────┘
                                           │ (Tier-3 Gate Passed)
                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│  EXTERNAL BOUNDARY & INTEROP                                                     │
│  • Repos, Deploys, X, LinkedIn, YouTube, Shorts, Newsletter, GitHub              │
│  • Optional read-only mission control projection (.tower/page.json + snapshot)   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Capabilities & Design Pillars

1. **Mutable Matrix Organization (`Management → Departments → Teams → Crew → Skills → Tools`)**
   - Every entity lives in editable YAML/Markdown so you can add, edit, split, or retire roles, skills, and tools without changing orchestration code.
   - Departments and Teams act as logical pools and governance boundaries—eliminating chatty middle-management agent relays.
2. **Skills Decoupled via Capability Interfaces**
   - Skills depend on abstract Capability Interfaces (e.g., `web_research`, `video_programmatic_render`, `git_scm`) rather than hardcoded vendors, making tool swaps and fallbacks single-file changes.
3. **Uncapped Simultaneous Projects with Priority Governance**
   - Projects scale cleanly across `P0` (Primary), `P1` (Steady), `P2` (Slow Burn/Maintenance), and `RND` (Timeboxed Spikes), with automatic dormancy detection to stop polling stale work.
4. **Global Raw-Link Knowledge Base (`kb/inbox → kb/library → kb/patches`)**
   - Drop raw links or snippets anywhere; an ingestion pipeline distills and tags them, routing trend hooks to Content, tool candidates to AI Lab, and Skill/Crew upgrades through **mandatory Department Head approval gates**.
5. **Channel-Tuned Build-in-Public Content Engine (Faceless-First or On-Cam)**
   - Combines **your own Core Brand Persona** with platform-specific adapters for **X, LinkedIn, YouTube, Short-form Video (Reels/Shorts/TikTok), Newsletter/Blog, and GitHub/Docs**, routed via a **Source Type × Target Channel Matrix**.
   - Video workflows support configurable production modes (`faceless | hybrid | on_camera`) and ship **faceless & voice-optional out of the box** (programmatic motion graphics, screen demos, captions, optional AI voiceover) so any builder can publish video without needing a camera or studio mic.
6. **Evidence-First Health & Persistent Attention Items ("Needs Me")**
   - Health is explicitly `green`, `amber`, `red`, or `unknown` (never silently green when evidence is stale), tagged with `source_type` (`observed | inferred | asserted`) and human-readable reasons.
   - Founder sign-offs use persistent **Attention Items** (`opened → answered | resolved | cancelled | dismissed | snoozed`) grouped into 3 buckets (`decisions`, `releases_spend`, `content`) with first-class owner overrides.

---

## How Doonolab AIgency Compares

| Dimension | Generic Multi-Agent Chat Loops | Passive Observability Dashboards | **Doonolab AIgency Blueprint** |
| :--- | :--- | :--- | :--- |
| **Primary Role** | Conversational task chat | Read-only session/cost viewer | Full local-first AI agency operating system |
| **Multi-Project Isolation** | Shared/colliding prompts | Reads existing project folders | Isolated Matrix Project Pods + atomic SQLite (`agency.db`) |
| **Org & Tool Swappability** | Hardcoded agent prompts/tools | N/A | Declarative `YAML/MD` + Capability Interfaces |
| **Knowledge Ingestion** | Manual prompt stuffing | None | `kb/inbox → library → patches` gated by Dept Heads |
| **Health & Alerts** | Implicit / silent failures | Evidence + freshness + `Unknown` | Adopts evidence-first health + persistent Attention lifecycle |
| **Content & Personal Brand** | Ad-hoc prompting | None | Dual-track, channel-tuned, faceless Type × Channel Engine |

---

## Quickstart: Build From This Blueprint

This repository starts as a **verified architecture blueprint** ready to be implemented phase by phase by **Claude Code** or any agentic coding environment:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rakoo04/doonolab-aigency.git
   cd doonolab-aigency
   ```
2. **Read the blueprint docs in order** (listed below), starting with [`BUILD_PLAN.md`](./BUILD_PLAN.md).
3. **Launch Claude Code in the repo root** and paste the handoff prompt from [`CLAUDE_CODE_PROMPT.md`](./CLAUDE_CODE_PROMPT.md) to execute **Phases 0 → 6** with strict verification gates at every step.

---

## Blueprint Documentation Map

| Document | Description |
| :--- | :--- |
| [`README.md`](./README.md) | Overview, architectural principles, comparison, FAQ, and navigation |
| [`docs/01-ORG-AND-CAPABILITIES.md`](./docs/01-ORG-AND-CAPABILITIES.md) | Management, Dept Head gates, Teams, Crew, Matrix Pods, and `Skill → Capability → Tool` graph |
| [`docs/02-PORTFOLIO-BACKLOGS-AND-KB.md`](./docs/02-PORTFOLIO-BACKLOGS-AND-KB.md) | Portfolio lifecycle, Priority Tiers (`P0/P1/P2/RND`), dormancy, Event Bus, and Global KB pipeline |
| [`docs/03-CONTENT-ENGINE.md`](./docs/03-CONTENT-ENGINE.md) | Dual-track Brand + Project content, Type × Channel Matrix, channel-tuned persona, faceless video specs |
| [`docs/04-ROUTINES-HEALTH-AND-ATTENTION.md`](./docs/04-ROUTINES-HEALTH-AND-ATTENTION.md) | 5 routine engines, deterministic health rules, Attention lifecycle, overrides, circuit breakers, 3-tier safety |
| [`docs/05-DATA-MODEL-AND-WORKSPACE.md`](./docs/05-DATA-MODEL-AND-WORKSPACE.md) | Directory structure, `YAML/MD + SQLite` 7-table schema, runner adapters, `.tower/` bridge, security rules |
| [`BUILD_PLAN.md`](./BUILD_PLAN.md) | Phased build roadmap (Phases 0–6), verification fixtures, and non-goals |
| [`CLAUDE_CODE_PROMPT.md`](./CLAUDE_CODE_PROMPT.md) | Copy-paste prompt for building the ecosystem phase by phase with Claude Code |

---

## Frequently Asked Questions (FAQ)

### How does Doonolab AIgency avoid multi-agent bureaucracy and token waste?
Departments and Teams exist as logical capability pools and governance namespaces rather than conversational middle-management agents. Routine tasks go directly to Crew execution, while Top-Level Management and Department Heads only activate at planning, KB merge, architecture, and content-QA gates.

### How does it run multiple simultaneous projects without context drift?
Each active initiative creates an isolated Project Pod (`projects/active/<id>/`) with its own `charter.yaml`, `dossier.md`, and `brand_kit.md`, while operational state lives in `state/agency.db` keyed by immutable `project_id`. Crew members hold no permanent project state and only receive scoped Pod context per run.

### How does the Global Knowledge Base update agent skills safely?
Raw links dropped into `kb/inbox/` are treated as untrusted external input. A distillation pipeline summarizes and tags them into `kb/library/`, then creates structured `kb/patches/` proposals that **must be approved by the owning Department Head** before modifying any Skill, Crew, or Department file.

### Can the Content Engine produce video without showing my face or voice?
Yes. Video workflows default to **faceless, voice-optional production**—generating scripted screen demos, programmatic motion graphics, animated architecture/UI walkthroughs, burnt-in captions, and optional consistent AI voiceovers across YouTube and short-form vertical formats. Operators who prefer recording on camera can switch `video_mode` in config to `hybrid` or `on_camera` for talking-head scripts and shot lists.

### How does it prevent stale or silent failures in background routines?
Project health uses explicit `green`, `amber`, `red`, and `unknown` states backed by `observed | inferred | asserted` evidence timestamps. If fresh evidence is missing beyond a Priority Tier's SLA, health visibly flips to `unknown`, while repeated tool failures trip circuit breakers after two retries and open a single deduplicated Attention Item.

### How does Doonolab AIgency differ from CrewAI, AutoGen, or a passive Control Tower?
Multi-agent chat frameworks focus on in-memory agent conversations, and passive Control Towers observe external agent logs read-only. Doonolab AIgency is a full **local-first agency operating system** combining declarative org/capability registries, persistent SQLite backlogs, governed KB patching, faceless multi-channel content routing, and evidence-first intervention tracking—while remaining compatible with external `.tower/` read-only dashboards.

---

## Contributing, Security & License

- **Contributing:** See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for architectural invariants and PR guidelines.
- **Security:** See [`SECURITY.md`](./SECURITY.md) for local-first threat boundaries, Tier-3 gates, and reporting instructions.
- **License:** Licensed under the **Apache License 2.0** — see [`LICENSE`](./LICENSE).
