# 02 — Portfolio, Backlogs, Event Bus & Global Knowledge Base

---

## 1. Two-Level Backlog Architecture (Uncapped WIP, Priority-Governed)

Doonolab AIgency allows **flexible, uncapped simultaneous projects**, governed by explicit lifecycle states, **Priority Tiers**, and **Auto-Dormancy** so multiple concurrent initiatives never devolve into zombie clutter.

### 1.1 Level 1 — Portfolio & Project Backlog (Managed by `COO`)
Every project uses a **stable `project_id`** (never keyed by raw folder path, so moving/renaming directories or git worktrees never fractures history) and separates three independent dimensions (adopted from Control Tower v0.2):

- **`type` (Category):** `saas` | `automation_rnd` | `personal_brand`
- **`stage` (Configurable Maturity):** `idea` | `prototype` | `build` | `launch` | `growth` | `maintenance` | `sunset`
- **`status` (Operational State):** `active` | `paused` | `dormant` | `archived`

*(Ideas sit in `stage: idea, status: paused/triage` until promoted into an active Pod by COO/Founder.)*

### 1.2 Level 2 — Execution Task Backlogs
Operational tasks live in `state/agency.db` scoped by `project_id`, covering:
- Every active **Project Pod**
- Two permanent standing Pods:
  - **`pod_personal_brand`**: Standalone Personal Brand editorial & audience growth tasks
  - **`pod_agency_rnd`**: Tool scouting, KB ingestion/patches, internal automations, Skill upgrades

#### Task Contract
- `task_id`, `project_id`, `type` (`build | research | automation | content | kb_patch | bug_qa`)
- `status`: `backlog` → `ready` → `in_progress` → `blocked` / `review_gate` → `done` | `cancelled`
- `priority`: `urgent | high | normal | low`
- `assigned_role`, `required_skill`, `depends_on`
- `blocked_reason`: mandatory non-empty string when `status = blocked`
- `emits_artifact`: boolean — if `true`, completion creates a Proof Artifact and emits `task_completed_with_artifact`

---

## 2. Priority Tiers & Auto-Dormancy Rules

Every `status = active` Pod carries a **Priority Tier** determining routine cadence, crew tie-breakers, and tool budget:

| Priority Tier | Use Case | Health Freshness SLA (`Unknown` threshold) | Routine Cadence | Tool Cost Policy |
| :--- | :--- | :--- | :--- | :--- |
| **`P0` — Primary Focus** | Flagship SaaS / top launches | 24 h | Daily Pulse + fast escalation | Full toolset allowed |
| **`P1` — Steady Build** | Parallel builds & Personal Brand | 72 h | Daily light check / 2–3x wk push | Standard budget |
| **`P2` — Slow Burn / Maint.** | Side bets & shipped maintenance | 7 days (168 h) | Weekly Groom only | `prefer_local_first` |
| **`RND` — Timeboxed Spike** | Experiments, new tools, prototypes | Spike deadline (e.g., 48–72 h) | Evaluated at deadline | Sandboxed; auto-triggers `Promote / Park / Kill` Attention Item |

### Anti-Zombie Auto-Dormancy Rule
If any `P1` or `P2` Pod records **zero real execution or Founder interaction** for its dormancy threshold (default: `14 days` for `P1`, `21 days` for `P2`), the Weekly Groom routine raises a single **`Decisions & Priorities` Attention Item** recommending transition to `status: dormant` (stopping daily polling until reactivated).

### Single-Pane Cross-Project Rollup (`COMMAND_BOARD.md`)
Instead of forcing you to inspect 6 folders, the system computes one deterministic rollup sorted by:
1. Open **Needs Me** Attention Items (by age & severity)
2. `ready` / `blocked` tasks ranked by `(Pod Priority Tier × Task Priority × Age)`

---

## 3. Single-Writer Ownership & Append-Only Event Bus

- **Ownership Rule:** A Pod or Crew only writes inside its own `project_id` scope (and its own `projects/active/<id>/` folder). It **never** directly edits another Pod's dossier or another Department's config.
- **Event Bus (`events` table in `agency.db`):** Cross-cutting side-effects emit append-only events:
  - `kb_link_dropped` → triggers KB Ingestion & Routing
  - `task_completed_with_artifact` / `milestone_shipped` → triggers Docs + Content Engine triage
  - `tool_health_degraded` → triggers Capability Maintainer repair/fallback + blocks dependent tasks
  - `founder_feedback_recorded` → triggers Knowledge Librarian voice/skill calibration

---

## 4. Global Raw-Link Knowledge Base (`KB Inbox → Library → Dept Head Patches`)

You will continuously dump raw links, articles, repos, videos, and snippets into **`kb/inbox/`**. The KB system turns raw dumps into structured knowledge and **safe, governed updates** across Departments, Crew, Skills, and Tools.

### 4.1 Pipeline Stages

```text
Raw Dump (kb/inbox/) ──► Distill & Tag (kb/library/) ──► Smart Fan-Out Router
                                                                │
       ┌────────────────────────┬───────────────────────────────┼────────────────────────┐
       ▼                        ▼                               ▼                        ▼
Reference Archive        Content Signal                  New Tool Candidate       Capability Patch
(Domain Notes)           (Brand / Trend Hook)            (AI Lab: experimental)   (kb/patches/ → Diff)
                                                                                         │
                                                                                         ▼
                                                                             [DEPARTMENT HEAD GATE]
                                                                             Approve / Reject / Edit
                                                                                         │
                                                                                         ▼
                                                                             Merge into Dept / Crew /
                                                                             Skill / Tool Config
```

### 4.2 Safety & Anti-Corruption Rules
1. **No Direct Overwrites from Raw Links:** External web pages/links are untrusted input. `knowledge_librarian` + `tech_tool_scout` first distill content into structured Markdown (`source_url`, `ingested_at`, `trust_score`, `summary`, `key_takeaways`, `applicable_targets`) inside `kb/library/`.
2. **Deduplication & Conflict Check:** Before proposing a patch, check if the insight duplicates or contradicts existing Skill SOPs/ADRs; note conflicts explicitly in the patch proposal.
3. **Mandatory Department Head Gate:**
   - Every `kb_patches` record targets `(target_dept, target_type: dept|crew|skill|tool, target_id)` with a clear **unified diff or proposed section update** stored in `kb/patches/`.
   - **Must be approved by the owning Department Head** (`CTO` for Product Eng & AI Lab, `Head of Brand & Growth` for Brand/Content, `COO` for Ops) before merging into `org/` or `capabilities/`.
   - Major structural changes or conflicting rules escalate to a Founder `Decisions` Attention Item.
4. **Traceability:** Merged updates record `source_kb_id` and `reviewed_by` in frontmatter/patch log so every rule in a Skill traces back to why it exists.
