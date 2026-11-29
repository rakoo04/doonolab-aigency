# 01 — Org Structure, Matrix Staffing & Capability Graph

> **Core Invariant:** Every Department, Team, Crew Member, Skill, Capability Interface, and Tool is defined declaratively in config (`YAML` / `Markdown`). Adding, editing, merging, splitting, or retiring any entity must require zero changes to core orchestration logic.

---

## 1. Executive & Governance Tier

| Role | Runtime Cadence | Responsibilities | Gate Authority |
| :--- | :--- | :--- | :--- |
| **Operator / Founder** | Decision & Tier-3 Gates | Vision, priority overrides, brand taste, public launches, external spend/publish sign-offs | Final Tier-3 sign-off; overrides on any Attention Item |
| **Chief of Staff / COO** | Always-on / Scheduled | Portfolio triage, pod staffing, priority/dormancy enforcement, daily/weekly pulses, Attention Queue batching | Dept Head for **Operations & Intelligence**; escalates cross-pod conflicts to Founder |
| **Head of Tech & R&D (CTO)** | Gate-triggered (Planning, Architecture, KB/Skill Patch, Audit) | Cross-project technical standards, shared infra, R&D evaluation, tool security | Dept Head for **Product & Engineering** and **AI Lab & Automations** *(can split later via config)* |
| **Head of Brand & Growth** | Gate-triggered (2x/wk Content Batch, Launches, KB/Skill Patch) | Core Persona fidelity, channel adaptation, Type × Channel balance, anti-slop review | Dept Head for **Brand, Content & Growth** |

### Department Head Governance Rule
- **Mandatory Gate:** Any `kb_patch` proposing changes to a Department's reference patterns, Crew role definitions, Skill SOPs, or Tool bindings **must pass through the owning Department Head** before merging.
- **No Micromanagement:** Department Heads are **not** invoked on every individual coding or drafting turn—they run at **governance gates** (architecture reviews, KB/Skill merges, launch readiness, and 2x/week content QA).

---

## 2. Departments → Teams → Crew / Members (Starter Registry)

> *Note: Departments and Teams are logical capability pools and governance namespaces. Only Management, Dept Heads (at gates), and Crew execute turns.*

### Dept A: Product & Engineering (`dept_product_eng`)
- **Team: Architecture & Backend (`team_arch_backend`)**
  - `systems_architect`: specs, data models, ADRs, API contracts
  - `backend_data_engineer`: core services, databases, auth, integrations
- **Team: Frontend & Product UX (`team_frontend_ux`)**
  - `ui_ux_prototyper`: user flows, wireframes, design systems, UX microcopy
  - `fullstack_builder`: web apps, dashboards, landing pages, end-to-end features
- **Team: QA & Release (`team_qa_release`)**
  - `qa_test_engineer`: test plans, edge-case verification, regression checks
  - `release_devops`: CI/CD, environments, monitoring, release changelogs

### Dept B: AI Lab & Automations (`dept_ai_lab`)
- **Team: Agent & Workflow Engineering (`team_agent_workflow`)**
  - `automation_architect`: scheduled pipelines, webhooks, workflow orchestration
  - `ai_eval_engineer`: prompt systems, eval harnesses, model/MCP benchmarks
- **Team: Tooling & Capability Ops (`team_tooling_ops`)**
  - `tech_tool_scout`: scouts new models, tools, repos, frameworks from KB & web
  - `capability_maintainer`: tests, upgrades, monitors health, and retires Skills & Tools

### Dept C: Brand, Content & Growth (`dept_brand_growth`)
- **Team: Content Strategy & Research (`team_content_strategy`)**
  - `editorial_strategist`: manages Type × Channel matrix, cascade plans, cadence caps
  - `signal_trend_researcher`: mines Proof Artifacts, KB link dumps, audience questions
- **Team: Written & Developer Content (`team_written_devrel`)**
  - `shortform_social_writer`: channel-tuned X & LinkedIn posts/threads/carousels
  - `longform_newsletter_writer`: deep-dive essays, newsletter issues, blog posts
  - `devrel_docs_writer`: READMEs, technical docs, tutorials, public changelogs
- **Team: Faceless Video & Visual Production (`team_video_visual`)**
  - `youtube_faceless_producer`: long-form faceless scripts, visual storyboards, kinetic/UI walkthrough specs
  - `shortform_faceless_producer`: Reels/Shorts/TikTok hook scripts, screen-demo/motion-graphics specs, captions
  - `visual_brand_designer`: architecture diagrams, thumbnails, social graphics, UI showcases

### Dept D: Operations & Intelligence (`dept_ops_intel`)
- **Team: Knowledge & Portfolio Ops (`team_knowledge_ops`)**
  - `knowledge_librarian`: distills KB Inbox, indexes KB Library, routes KB patches, updates Brand Voice from Founder edits
  - `portfolio_telemetry_analyst`: computes health rules, tracks cost/velocity, audits stale pods & routines

---

## 3. Matrix Project Pod Staffing

Active initiatives never clone Departments. Each active Pod declares a **`charter.yaml`** that borrows seats from the Crew pool:
- **Seat Allocation:** Lists `required_roles` (e.g., `systems_architect`, `fullstack_builder`, `devrel_docs_writer`).
- **Context Isolation:** Crew members hold **zero persistent project state**. At execution time, the runner injects:
  1. Crew Role definition + assigned Skill SOP
  2. Target Project Pod's `dossier.md` (+ `brand_kit.md` or `brand/persona.md` + channel adapter if content)
  3. Scoped Tool bindings permitted for the Pod's Priority Tier

---

## 4. Capability Stack (`Crew → Skill → Capability Interface → Tool`)

```text
Crew Role ──(assigned)──► Skill (SOP) ──(requires)──► Capability Interface ──(binds)──► Concrete Tool
```

### Why Capability Interfaces?
Skills never hardcode vendor names (e.g., a specific scraper, TTS engine, or social scheduler). They request abstract interfaces like `capability: web_research`, `capability: programmatic_video_render`, or `capability: social_publish_x`. Swapping a tool updates one binding in `capabilities/tools/` without touching Crew or Skill files.

### 4.1 Skill Definition Contract (`capabilities/skills/<skill_id>.yaml` or `.md`)
Every Skill declares:
- `skill_id`: unique slug (e.g., `spec-architecture`, `draft-x-thread`, `render-faceless-demo`)
- `version`: semver (`1.0.0`)
- `status`: `experimental | active | deprecated`
- `owner_dept` & `owner_team`: governance owner
- `inputs`: typed expected inputs (e.g., `dossier_path`, `proof_artifact`)
- `outputs`: expected output artifact(s)
- `required_capabilities`: list of Capability Interface IDs (+ `optional_capabilities`)
- `action_tier`: `1` (read/draft) | `2` (local write) | `3` (external gate)
- `quality_checklist`: verification criteria + learned guardrails from past Founder edits
- `no_recursion_rule`: Skills execute atomic steps and emit outputs; multi-skill pipelines are chained at the **Task/Workflow** layer, never via Skill-calling-Skill recursion.

### 4.2 Capability Interface Contract (`capabilities/interfaces.yaml`)
- `interface_id` (e.g., `git_scm`, `web_search`, `video_programmatic_render`, `tts_voice_optional`, `image_gen`, `social_scheduler`)
- `description`, `input_contract`, `output_contract`
- `default_tool_id` & `fallback_order`

### 4.3 Tool Registry Contract (`capabilities/tools/<tool_id>.yaml`)
- `tool_id`: unique slug
- `satisfies_capabilities`: list of `interface_id`s
- `adapter_type`: `cli | mcp | api | local_script`
- `cost_tier`: `free_local | low | medium | high_paid`
- `prefer_local_first`: boolean hint for `P2` / `R&D` budget routing
- `auth_profile_ref`: logical credential reference name **only** (never store raw secrets in repo configs)
- `blast_radius`: `read_only | workspace_write | external_write`
- `health_status`: `healthy | degraded | broken | retired`
- `fallback_tool_id`: optional automatic backup tool
- `last_health_check_at`: ISO timestamp

### 4.4 Pre-Flight & Lifecycle Rules
1. **Pre-Flight Check:** Before launching a Task, verify all `required_capabilities` resolve to a `healthy` Tool compatible with the Pod's `cost_tier` policy; otherwise switch to `fallback_tool_id` or mark task `blocked` with `tool_unavailable`.
2. **Skill & Tool Lifecycle:**
   - New tools/skills enter as `experimental` in `dept_ai_lab` (`tech_tool_scout` + `ai_eval_engineer`).
   - Promotion to `active` requires validation + **Department Head** sign-off.
   - Periodic **R&D Audit** flags unused, broken, or high-rejection skills/tools for upgrade or `deprecated`/`retired` cleanup.
