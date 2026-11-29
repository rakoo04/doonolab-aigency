# BUILD_PLAN — Phased Implementation Roadmap for Claude Code

This document defines the strict build order, constraints, and verification gates for implementing **Doonolab AIgency** from the blueprint in [`README.md`](./README.md) and [`docs/`](./docs/).

---

## 0. Before Writing Any Code (Personal Agency Onboarding Gate)

Doonolab AIgency is an open-source **personal AI agency kit**—each person installing it customizes the workspace for their own studio, brand, and projects.

1. Read [`README.md`](./README.md) and [`docs/01`–`05`](./docs/) completely.
2. Confirm with the Operator / Founder installing this repo:
   - **Agency profile & focus:** Agency/studio name, primary project mix (SaaS, client work, AI automations/R&D, personal brand), and which Departments/Crew to enable at start.
   - **Personal brand & video mode:** Active channels (from X, LinkedIn, YouTube, Shorts/Reels, Newsletter/Blog, GitHub/Docs), initial Core Persona tone, and `video_mode` (`faceless` *(default)*, `hybrid`, or `on_camera`).
   - **Implementation language for `src/`:** TypeScript (Node/Bun + SQLite) vs. Python (stdlib/uv + SQLite).
   - **Initial concrete tools** to bind in `capabilities/tools/` (e.g., GitHub CLI, Remotion/HyperFrames, TTS provider, social scheduler/drafting tools).
   - **Initial 1–2 active Project Pods** to seed alongside `pod_personal_brand` and `pod_agency_rnd`.
3. **Never** overwrite or delete existing blueprint docs in `docs/` without explicit instruction; treat them as the living specification.

---

## 1. Phase-by-Phase Build Order

### Phase 1 — Declarative Registries & Atomic SQLite Core
**Goal:** Establish the mutable Org/Capability config layer and the rock-solid operational database.

**Deliverables:**
- `org/` starter YAML/MD registries (`management.yaml`, `departments.yaml`, `teams.yaml`, starter `crew/`).
- `capabilities/` (`interfaces.yaml`, `policies.yaml`, starter `skills/`, starter `tools/`).
- `brand/` (`persona.md` template, 6 channel adapters in `brand/channels/`, `editorial_backlog.md`).
- `state/agency.db` with numbered SQLite migrations (`projects`, `tasks`, `executions`, `attention_items`, `events`, `kb_patches`, `routine_runs`) + `PRAGMA foreign_keys = ON`.
- Schema validator CLI for `org/`, `capabilities/`, and `projects/*/charter.yaml` (ensures editing/adding/removing roles, skills, or tools fails loudly on broken references rather than silently).

**Done When (Verification Gate 1):**
- Adding, editing, or removing a Crew member, Skill, or Tool in YAML passes validation with zero code edits.
- Migrations run deterministically from empty DB and idempotently on existing DB.
- Synthetic fixture tests pass for atomic commits, foreign-key integrity, and path-containment rejection (`../` escape blocked).

---

### Phase 2 — Health Reducer, Attention Lifecycle & Read-Only Projections
**Goal:** Deliver the trustworthy "Needs Me" core, explainable health, and single-pane Markdown views.

**Deliverables:**
- Pure, deterministic **Health Reducer** (`green | amber | red | unknown`) implementing exact rules and `health_reason` strings from `docs/04-ROUTINES-HEALTH-AND-ATTENTION.md`.
- **Attention Item Manager** (`opened → answered | resolved | cancelled | dismissed | snoozed`), `dedupe_key` enforcement, and **Owner Overrides** (`snooze`, `dismiss`, `false_positive`, `reprioritize`).
- **Dormancy Evaluator** respecting `P0 / P1 / P2 / RND` SLAs.
- **Projection Renderer** generating `state/COMMAND_BOARD.md`, `state/APPROVAL_QUEUE.md` (3 buckets), and `projects/_portfolio.md`.
- Optional `.tower/page.json` + `.tower/data/snapshot.json` exporter (strictly secret-free allow-list).

**Done When (Verification Gate 2):**
- Synthetic time-travel tests verify: stale `P0` > 24h flips to `unknown` (never `green`); Attention > 24h → `amber`, > 48h → `red`; snoozed item stays hidden until `snooze_until` and re-opens cleanly.
- Deduplication test confirms re-running checks updates freshness without duplicating open Attention Items.
- Export-leakage fixture test confirms secrets/auth values cannot appear in `COMMAND_BOARD.md`, `APPROVAL_QUEUE.md`, or `.tower/snapshot.json`.

---

### Phase 3 — Event Bus, Global Raw-Link KB Pipeline & Dept Head Gates
**Goal:** Turn raw link dumps into distilled library notes and Dept-Head-gated capability patches.

**Deliverables:**
- Append-only `events` processor with max-2 retry circuit breaker and dead-letter handling.
- **KB Ingestion Pipeline** (`kb/inbox/` → `kb/library/` → `kb/patches/`):
  - Distills raw URLs/notes into tagged Markdown summaries.
  - Routes trend hooks to `brand/editorial_backlog.md`, tool candidates to `dept_ai_lab` (`experimental`), and Skill/Crew/Dept upgrades to `kb/patches/`.
- **Department Head Gate CLI/Workflow:** lists `pending_dept_head` patches by Department, validates diff containment, records `merged | rejected` + `reviewed_by`, and applies approved updates cleanly.

**Done When (Verification Gate 3):**
- Dropping a synthetic link in `kb/inbox/` emits `kb_link_dropped`, creates a clean note in `kb/library/`, and generates a `kb_patches` proposal routed to the right Department Head—**never** mutating `org/` or `capabilities/` directly before approval.
- Approving the patch via Dept Head gate applies the update with source traceability; rejecting preserves clean state.

---

### Phase 4 — Build-in-Public & Faceless Multi-Channel Content Engine
**Goal:** Connect build Proof Artifacts and Brand Sparks to channel-tuned, faceless content batches.

**Deliverables:**
- `content/routing_matrix.yaml` implementing the **Source Type × Target Channel** rules (`X`, `LinkedIn`, `YouTube Faceless`, `Shorts Faceless`, `Newsletter/Blog`, `GitHub/Docs`).
- **Proof Artifact Intake** + Anti-Slop worthiness scorer + weekly per-channel cadence cap enforcer.
- **Channel-Tuned Drafting & Faceless Video Spec Generator** (produces scene-by-scene visual/screen-demo/motion-graphics/caption/optional-TTS specs without camera/live mic).
- **Two-Step Gate:** `Head of Brand & Growth` review state (`dept_head_approved = 1`) before creating Tier-3 `content` Attention Items.
- **Voice Calibration Handler:** captures `founder_feedback` from edited/rejected items and queues calibration updates to `brand/persona.md` / `brand/channels/`.

**Done When (Verification Gate 4):**
- Synthetic `milestone_shipped` event produces Proof Artifact → selects correct channels via `routing_matrix.yaml` → generates channel-distinct drafts + faceless video spec → blocks Founder queue entry until `dept_head_approved = 1`.
- Cadence-cap test confirms overflowing weekly channel quotas queues/defers drafts rather than flooding the Founder batch.
- Tier-3 guard test confirms **zero** external publish calls can fire without an approved `attention_items` record.

---

### Phase 5 — Routine Runners, Runner Adapters & End-to-End Integration
**Goal:** Wire the 5 scheduled/event loops and runner adapters (`Claude Code`, `Antigravity`, `Codex`, `local_script`).

**Deliverables:**
- Implementations for all 5 routines (`daily_pulse`, `weekly_groom`, `content_batch_prep`, `event_drain`, `rnd_capability_audit`) writing `routine_runs` telemetry and Morning Briefs (`routines/briefs/`).
- Pre-flight Tool Health & `cost_tier` router (verifying `healthy` tools or `fallback_tool_id` before executing tasks).
- Runner Adapter interface + at least one live adapter recording `executions` (model, tokens, cost, skill, tools) into `agency.db`.
- Optional lightweight local dashboard/UI or Control Tower `.tower/` live binding validation.

**Done When (Verification Gate 5):**
- Full end-to-end dry run with synthetic multi-project load (`P0 SaaS`, `P1 Personal Brand`, `P2 Maintenance`, `RND Spike`) completes Daily Pulse, Weekly Groom, Content Prep, KB Link Dump, and R&D Audit cleanly with accurate `executions` spend and zero duplicate alerts.

---

### Phase 6 — Final QA, Open-Source Polish & SEO/AEO Release Readiness
**Goal:** Verify production-grade quality across tests, security, documentation, and public GitHub discoverability before tagging an open-source release.

**Deliverables:**
- Full test suite pass (migrations, health reducer, Attention overrides, KB Dept Head gate, Content cadence/Tier-3 guards, path containment, secret-leakage fixtures).
- Synthetic demo dataset + one-command local bootstrap/demo script so new open-source users can evaluate the system in under 2 minutes without personal data.
- Documentation & SEO/AEO sync: update `README.md` with verified quickstart commands, CLI examples, architecture diagrams, and FAQ answers matching the implemented code; keep GitHub description and topics aligned.
- Repository hygiene audit: verify `LICENSE` (Apache-2.0), `CONTRIBUTING.md`, `SECURITY.md`, `.gitignore`, zero hardcoded local paths or tokens in tracked files, and clean git history ready for release tag (e.g., `v0.1.0`).

**Done When (Verification Gate 6):**
- Clean clone in a fresh directory runs bootstrap + full test suite + synthetic demo with zero failures.
- Secret/path scan confirms zero private paths, tokens, or personal data in tracked files.
- Release checklist passes and the repository is ready to publish/tag on GitHub.

---

## 2. Explicit Non-Goals (Do Not Build Prematurely)

- **Do NOT** hardcode org charts, crew roles, or tool vendors inside `src/` orchestration logic—always load from `org/` and `capabilities/`.
- **Do NOT** build a full Jira/Linear clone UI before Phases 1–4 pass CLI + Markdown projection tests.
- **Do NOT** auto-publish to any social platform or auto-deploy without an explicit Tier-3 Founder approval record.
- **Do NOT** scrape or copy raw personal transcripts into public exports or `.tower/snapshot.json`.
- **Do NOT** touch unrelated external projects or private repositories outside this workspace.
