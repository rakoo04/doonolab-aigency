# 05 — Target Workspace Layout, Data Model & Interop Spec

---

## 1. Hybrid Storage Architecture (`YAML/Markdown + SQLite`)

- **Declarative Config & Knowledge (`YAML` / `Markdown`):** Org registry, Skills, Tools, Policies, Global KB, Brand Persona/Channels, Project Dossiers/Brand Kits, and Content Drafts—human-editable, diffable, and versioned in Git.
- **Operational State (`state/agency.db` — SQLite):** Atomic commits, schema migrations, concurrent-safe updates for Projects, Tasks, Executions, Spend, Attention Items, Events, KB Patches, and Routine Runs.
- **Generated Read-Only Views (`Markdown`):** Deterministic projections rendered from `agency.db` (`state/COMMAND_BOARD.md`, `state/APPROVAL_QUEUE.md`, `projects/_portfolio.md`) so humans and agents can inspect agency state at a glance without mutating DB files by hand.

---

## 2. Target Repository Layout (When Built)

```text
<your-agency-root>/               # e.g., doonolab-aigency/
├── README.md                     # Blueprint overview (already present)
├── BUILD_PLAN.md                 # Phased build plan for Claude Code (already present)
├── docs/                         # Architecture blueprint specs (already present)
│
├── org/                          # Declarative Org Registry (add/edit/remove anytime)
│   ├── management.yaml           # COO, CTO, Head of Brand & Growth + governance matrix
│   ├── departments.yaml          # Dept definitions + Dept Head role bindings
│   ├── teams.yaml                # Team pools under Departments
│   └── crew/                     # One YAML/MD per Crew role (assigned skills & context rules)
│
├── capabilities/                 # Skills & Tools Capability Graph
│   ├── interfaces.yaml           # Abstract capability contracts
│   ├── policies.yaml             # Tier 1/2/3 policies, cadence caps, dormancy & cost limits
│   ├── skills/                   # Versioned Skill SOPs + inputs/outputs + quality checklists
│   └── tools/                    # Concrete tool definitions, adapters, auth_profile_ref, health
│
├── kb/                           # Global Raw-Link Knowledge Base
│   ├── inbox/                    # Raw link dumps, notes, snippets dropped by Founder
│   ├── library/                  # Distilled, tagged permanent KB entries
│   └── patches/                  # Proposed Dept/Crew/Skill/Tool updates awaiting Dept Head gate
│
├── brand/                        # Core Persona & Channel Adapters
│   ├── persona.md                # Core Founder Persona + taboo list + golden examples
│   ├── channels/                 # x.md, linkedin.md, youtube_faceless.md, shorts_faceless.md,
│   │                             #   newsletter.md, github_docs.md
│   └── editorial_backlog.md      # Standalone brand topics, pillars, founder sparks
│
├── projects/                     # Simultaneous Project Pods
│   ├── _portfolio.md             # Auto-generated portfolio view
│   ├── active/<project_id>/
│   │   ├── charter.yaml          # Stable project_id, priority_tier, staffed roles, dormancy_days
│   │   ├── dossier.md            # Scoped project state & architecture summary
│   │   ├── brand_kit.md          # Project-specific positioning & channel tone
│   │   ├── adrs/                 # Architecture Decision Records
│   │   ├── artifacts/            # Proof Artifacts emitted by completed tasks
│   │   └── .tower/               # Optional read-only Control Tower projection (page.json + data/)
│   ├── dormant/                  # Auto-paused / parked pods
│   └── archive/                  # Shipped/retired/killed projects + postmortems
│
├── content/                      # Content Pipeline Workspace
│   ├── routing_matrix.yaml       # Type × Channel routing rules
│   ├── queue/                    # Drafts, faceless video specs, visual briefs in Dept/Founder review
│   └── published/                # Published archive + feedback/performance notes
│
├── routines/                     # Cadence Configs & Briefs
│   ├── schedules.yaml            # Daily, Weekly, 2x/wk Content, R&D Audit definitions
│   ├── triggers.yaml             # Event-inbox handler mappings
│   └── briefs/                   # Generated Morning Briefs & Weekly Grooming Reports
│
├── state/                        # Operational Source of Truth
│   ├── agency.db                 # SQLite DB (migrated, atomic, backed up)
│   ├── COMMAND_BOARD.md          # Auto-generated Needs Me + ranked cross-project queue
│   └── APPROVAL_QUEUE.md         # Auto-generated 3-bucket Founder sign-off view
│
└── src/                          # (Built by Claude Code per BUILD_PLAN.md)
    ├── db/                       # Migrations, store, checkpoints
    ├── engine/                   # Health reducer, Attention lifecycle, Dormancy, Event router
    ├── kb/                       # Link ingestion, distillation, patch generator & merger
    ├── adapters/                 # Runner adapters (Claude Code, Antigravity, Codex, script)
    ├── projections/              # Markdown views + optional .tower/snapshot.json exporter
    └── cli/                      # Clean CLI entrypoints for routines, intake, approvals, KB
```

---

## 3. Conceptual SQLite Schema (`state/agency.db`)

All schema changes must go through numbered migrations (`schema_migrations` table) with atomic transactions and foreign-key enforcement (`PRAGMA foreign_keys = ON`).

### Table 1: `projects`
- `id` (TEXT PK, stable immutable slug)
- `name` (TEXT NOT NULL)
- `type` (TEXT: `saas | automation_rnd | personal_brand`)
- `stage` (TEXT: `idea | prototype | build | launch | growth | maintenance | sunset`)
- `status` (TEXT: `active | paused | dormant | archived`)
- `priority_tier` (TEXT: `P0 | P1 | P2 | RND`)
- `health` (TEXT: `green | amber | red | unknown`)
- `health_reason` (TEXT NOT NULL)
- `health_source_type` (TEXT: `observed | inferred | asserted`)
- `health_freshness_at` (TEXT ISO-8601)
- `dormancy_days` (INTEGER DEFAULT 14)
- `last_activity_at` (TEXT ISO-8601)
- `folder_path` (TEXT, relative contained path)
- `created_at`, `updated_at` (TEXT ISO-8601)

### Table 2: `tasks`
- `id` (TEXT PK)
- `project_id` (TEXT FK → `projects.id`)
- `title` (TEXT NOT NULL)
- `type` (TEXT: `build | research | automation | content | kb_patch | bug_qa`)
- `status` (TEXT: `backlog | ready | in_progress | blocked | review_gate | done | cancelled`)
- `priority` (TEXT: `urgent | high | normal | low`)
- `assigned_role` (TEXT)
- `required_skill` (TEXT)
- `depends_on_json` (TEXT JSON array of task IDs)
- `blocked_reason` (TEXT)
- `emits_artifact` (INTEGER 0/1)
- `artifact_path` (TEXT)
- `created_at`, `updated_at`, `completed_at` (TEXT ISO-8601)

### Table 3: `executions` *(Separates Worker from Run + Tracks Spend)*
- `id` (TEXT PK)
- `project_id` (TEXT FK → `projects.id`)
- `task_id` (TEXT nullable FK → `tasks.id`)
- `worker_role` (TEXT NOT NULL)
- `runner_adapter` (TEXT: `antigravity | claude_code | codex | local_script`)
- `external_session_ref` (TEXT nullable)
- `skill_id` (TEXT nullable)
- `tools_used_json` (TEXT JSON array)
- `model` (TEXT)
- `tokens_in`, `tokens_out` (INTEGER DEFAULT 0)
- `cost_usd` (REAL DEFAULT 0.0)
- `status` (TEXT: `running | succeeded | failed | cancelled`)
- `error_summary` (TEXT)
- `started_at`, `ended_at` (TEXT ISO-8601)

### Table 4: `attention_items` *(Needs Me + Lifecycle + Overrides)*
- `id` (TEXT PK)
- `bucket` (TEXT: `decisions | releases_spend | content`)
- `project_id` (TEXT nullable FK → `projects.id`)
- `title` (TEXT NOT NULL)
- `dedupe_key` (TEXT UNIQUE nullable — prevents duplicate daily re-alerts)
- `source_type` (TEXT: `observed | inferred | asserted`)
- `evidence_ref` (TEXT NOT NULL)
- `evidence_freshness_at` (TEXT ISO-8601)
- `dept_head_approved` (INTEGER 0/1 DEFAULT 0)
- `dept_head_role` (TEXT nullable)
- `status` (TEXT: `opened | answered | resolved | cancelled | dismissed | snoozed`)
- `snooze_until` (TEXT nullable ISO-8601)
- `override_reason` (TEXT nullable — e.g., `false_positive`, user snooze note)
- `founder_feedback` (TEXT nullable — feeds calibration loop)
- `opened_at`, `closed_at` (TEXT ISO-8601)

### Table 5: `events` *(Append-Only Event Inbox)*
- `id` (INTEGER PK AUTOINCREMENT)
- `event_type` (TEXT NOT NULL)
- `source_pod` (TEXT NOT NULL)
- `payload_json` (TEXT NOT NULL)
- `status` (TEXT: `pending | processing | processed | failed`)
- `retry_count` (INTEGER DEFAULT 0)
- `error_summary` (TEXT)
- `created_at`, `processed_at` (TEXT ISO-8601)

### Table 6: `kb_patches` *(Global KB → Dept Head Merge Queue)*
- `id` (TEXT PK)
- `source_kb_id` (TEXT NOT NULL)
- `source_url` (TEXT)
- `target_dept` (TEXT NOT NULL)
- `target_type` (TEXT: `dept | crew | skill | tool | brand`)
- `target_id` (TEXT NOT NULL)
- `diff_path` (TEXT NOT NULL)
- `status` (TEXT: `pending_dept_head | merged | rejected | superseded`)
- `reviewed_by` (TEXT nullable)
- `review_notes` (TEXT nullable)
- `created_at`, `reviewed_at` (TEXT ISO-8601)

### Table 7: `routine_runs` *(Observability & Checkpoints)*
- `id` (TEXT PK)
- `routine_name` (TEXT NOT NULL)
- `status` (TEXT: `succeeded | failed | skipped_circuit_breaker`)
- `items_processed` (INTEGER DEFAULT 0)
- `cost_usd` (REAL DEFAULT 0.0)
- `consecutive_failures` (INTEGER DEFAULT 0)
- `error_summary` (TEXT)
- `checkpoint_json` (TEXT — incremental ingest cursor/offset if applicable)
- `next_due_at`, `ran_at` (TEXT ISO-8601)

---

## 4. Runner Adapter Contract & Control Tower Interop

### 4.1 Pluggable Runner Adapters
Any execution engine (**Claude Code**, **Antigravity**, **Codex CLI**, or **cron/local scripts**) integrates via a narrow adapter contract that:
- Reads scoped Pod context (`charter.yaml`, `dossier.md`, assigned Skill/Tools) without touching other Pods
- Writes standardized `executions` (spend, model, capabilities used), `events`, and optional `artifacts` into `agency.db`
- Supports **incremental offset/mtime checkpoints** when ingesting external session transcripts (matching Control Tower v0.2 reliability)

### 4.2 Optional Control Tower `.tower/` Bridge
For operators using a **Control Tower**–style read-only monitor that reads `<project>/.tower/page.json` and `.tower/data/*.json`:
- Doonolab's projection layer can optionally emit **strictly allow-listed, secret-free** `.tower/data/snapshot.json` and `.tower/page.json` manifests (following a 12-point mission control checklist) per active Pod.
- This lets external read-only mission control dashboards observe Doonolab projects natively **without coupling or bidirectional writes**.

---

## 5. Security, Path Containment & Export Guarantees

1. **Path Containment:** Every file operation triggered by skills, KB patches, or projections must canonicalize and verify paths stay strictly inside the allowed workspace/Pod root.
2. **Secrets Never Stored or Exported:** Tool configs hold only `auth_profile_ref` strings. Generated Markdown dashboards, `.tower/` exports, and content previews pass an **allow-list projection** (never dumping raw env vars, tokens, or unredacted transcripts).
3. **Untrusted Input Boundary:** Raw URLs/articles in `kb/inbox/` are treated as untrusted text—distilled by `knowledge_librarian` into structured notes first and gated by a **Department Head** before modifying any Skill or Crew prompt.
