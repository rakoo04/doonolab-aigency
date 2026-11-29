# 04 — Routines, Evidence-First Health & Attention System

---

## 1. The 5 Routine & Trigger Engines

All background checks and batch preparations run through 5 defined loops configured in `routines/schedules.yaml` and `routines/triggers.yaml`:

| Routine | Default Cadence | Owners | Scope & Output |
| :--- | :--- | :--- | :--- |
| **1. Daily Health Pulse** | Daily (Morning) | `COO` + `portfolio_telemetry_analyst` | Inspects `P0` & `P1` active pods + due `RND` spikes (skips `P2` unless critical error); recomputes deterministic health; checks tool health & dormancy; generates **1 Morning Brief** (`routines/briefs/`) + updates `COMMAND_BOARD.md` & `APPROVAL_QUEUE.md` |
| **2. Weekly Portfolio & Backlog Groom** | Weekly | `COO` + `CTO` + `Head of Brand & Growth` | Triages `idea` projects, reviews `P0/P1/P2` balance, checks `dormancy` triggers on stale pods, rebalances Crew load, plans weekly priorities |
| **3. Content Pipeline & Batch Prep** | 2x / Week | `Head of Brand & Growth` + Content Crew | Sweeps Proof Artifacts, KB Trend Signals, and `brand/editorial_backlog.md`; applies Type × Channel Matrix & cadence caps; runs Dept Head QA; batches Tier-3 `content` Attention Items |
| **4. Event-Driven Triggers** | Event Inbox (`events` table) | `Event Router` + Target Crew | Processes append-only events:<br>• `kb_link_dropped` → distill & create `kb_patches` for Dept Head<br>• `task_completed_with_artifact` / `milestone_shipped` → docs + Content Engine triage<br>• `tool_health_degraded` → switch to fallback or open Ops blocker |
| **5. R&D, Skill & Tool Audit** | Bi-weekly / Monthly | `tech_tool_scout` + `capability_maintainer` + Dept Heads | Audits unused tools, high-failure/high-edit Skills, overdue `experimental` tools, and stale KB patches; submits upgrade/retire proposals to Dept Heads |

---

## 2. Evidence-First Health Model (Adopted from Control Tower v0.2)

**Core Rule:** Every health state and metric is tagged with **`source_type` (`observed | inferred | asserted`)**, **`evidence_ref`**, and **`freshness_at`**. **`Unknown` is always visible—never silently Green.**

### Deterministic Health Rules (Every Color Explains *Why*)

| Health | Fires When (Evaluated in Priority Order) |
| :--- | :--- |
| **`red`** | • An open Attention Item for this project has been unresolved **> 48 h**<br>• A required routine for this project **failed or missed its expected run**<br>• A target milestone is **overdue**<br>• A required Skill/Tool is `broken` with no healthy fallback |
| **`amber`** | • An open Attention Item has been unresolved **> 24 h**<br>• A milestone is due in **≤ 3 days** with unfinished open tasks<br>• The same tool error occurred **3+ times in 24 h**<br>• Approaching dormancy threshold (e.g., > 75% of dormancy days elapsed) |
| **`unknown`** | • **No fresh `observed` evidence** within the Pod's Priority Tier SLA (`P0`: 24 h, `P1`: 72 h, `P2`: 7 d, `RND`: spike window) |
| **`green`** | • Fresh `observed` evidence exists within SLA **and** zero Red/Amber rules fire |

Every project stores `health_reason` as a human-readable explanation (e.g., `"Red: Attention item att_042 open 52h; routine daily_pulse succeeded 4h ago"`).

---

## 3. Attention Items ("Needs Me") & Owner Overrides

Adopted directly from Control Tower v0.2 to eliminate noisy alerts and premature auto-clearing:

### 3.1 Attention Lifecycle
```text
opened ──► answered | resolved | cancelled | dismissed | snoozed (re-opens at snooze_until)
```
- **Persistence Rule:** An Attention Item **stays `opened` until explicitly closed** by an authorized action or owner decision—never cleared merely because another session/message occurred later.
- **Deduplication Rule:** Re-running a daily routine updates `evidence_freshness_at` on an existing open Attention Item rather than creating duplicate notifications.

### 3.2 Three Founder Approval Buckets (Plus Ops/KB Separation)
In `APPROVAL_QUEUE.md` (and any UI), Founder items are grouped into **3 clean buckets** so urgent product decisions aren't buried under content drafts:
1. **`decisions` (Decisions & Priorities):** New pod activation, `P0` priority shifts, dormancy/kill calls, `RND` spike `Promote/Park/Kill`, major cross-dept architecture shifts.
2. **`releases_spend` (Code, Ops & Spend):** Production deploys, public repo releases, paid API/tool spend approvals, critical `blocked` escalations.
3. **`content` (Content Batch):** Dept-Head-approved channel-tuned posts, newsletters, docs releases, and faceless video production packs.

*(Internal `kb_patches` route to **Department Heads** first; only cross-dept or major policy patches surface in `decisions`.)*

### 3.3 First-Class Owner Overrides
Every Attention Item and Project grouping supports explicit Founder overrides stored cleanly in SQLite (never overwritten by automated reducers):
- **`snooze`** (with `snooze_until` timestamp)
- **`dismiss`** (with optional reason)
- **`false_positive`** (logs why the rule misfired—converted into a rule refinement / regression fixture)
- **`rename` / `reprioritize`** (manual label or tier override)

---

## 4. Circuit Breakers, Guardrails & 3-Tier Action Policy

### 4.1 3-Tier Blast Radius
- **Tier 1 (Autonomous):** Read files/KB, search web, analyze, run read-only checks, draft content/specs locally.
- **Tier 2 (Logged Autonomous):** Atomic SQLite state updates, local git branches/commits, internal `kb/library/` distillation, routine briefs.
- **Tier 3 (Hard Founder Gate):** External publishing (X, LinkedIn, YouTube, Shorts, Newsletter), public repo pushes/releases, production deploys, external API writes, paid spend above cap.

### 4.2 Reliability & Anti-Noise Circuit Breakers
- **Max Retries:** Routines and automated tool steps cap retries at **2 consecutive failures**, then trip the circuit breaker, switch to `fallback_tool_id` (if healthy), or open **one** `releases_spend` / blocker Attention Item.
- **Run Telemetry:** Every routine run logs `items_processed`, `cost_usd`, `status`, and `error_summary` into `routine_runs`.
- **Zero-Alert Clean Runs:** If a routine finds zero blockers and zero new Tier-3 items, it updates freshness timestamps silently without pinging the Founder.
