# Prompt for Claude Code — Build Doonolab AIgency From This Blueprint

Copy and paste the prompt below when opening **Claude Code** inside the cloned repository root (`doonolab-aigency`):

---

```text
You are building my personal AI agency ecosystem using the **Doonolab AIgency** architecture blueprint in this repository.

First, read every blueprint file in full before proposing or writing any code:
- README.md
- docs/01-ORG-AND-CAPABILITIES.md
- docs/02-PORTFOLIO-BACKLOGS-AND-KB.md
- docs/03-CONTENT-ENGINE.md
- docs/04-ROUTINES-HEALTH-AND-ATTENTION.md
- docs/05-DATA-MODEL-AND-WORKSPACE.md
- BUILD_PLAN.md
- CONTRIBUTING.md
- SECURITY.md

Non-negotiable architectural invariants you MUST preserve:
1. Supply vs. Demand separation + Declarative Mutable Registry: Departments, Teams, Crew, Skills, Capability Interfaces, Tools, and Channel Adapters live in editable YAML/Markdown so I can add/edit/remove anything without rewriting orchestration code.
2. No middle-management agent bureaucracy: Departments/Teams are logical pools and governance boundaries; Department Heads act as governance gates (mandatory for kb_patches, Skill/Crew edits, and content/architecture QA), not chatty turn-by-turn relays.
3. Uncapped simultaneous projects governed by Priority Tiers (P0, P1, P2, RND) + Auto-Dormancy, using stable project_ids and atomic SQLite (state/agency.db) + append-only events.
4. Global Raw-Link KB pipeline (kb/inbox/ -> kb/library/ -> kb/patches/) MUST treat external links as untrusted input and route Skill/Crew/Dept updates through the owning Department Head gate before merging.
5. Content Engine runs dual-track (Personal Brand + Project Channels) via the Type x Channel matrix across my active channels. Copy must be channel-tuned to my Core Persona, and video workflows MUST support configurable video_mode (faceless default: motion graphics, screen demos, captions, optional synth/AI voiceover; or hybrid/on_camera if I choose).
6. Evidence-first health & Attention Items (Control Tower v0.2 discipline): tag health with source_type + freshness, keep Unknown explicitly visible (never silently Green), persist Attention Items across explicit lifecycle states with deduplication + Owner Overrides, separate 3 Founder Approval buckets, and enforce Tier-3 hard gates before any external publish/deploy/spend.
7. Path containment everywhere and never store raw secrets in configs or export them in Markdown/JSON/.tower projections.

How we will work:
- Follow BUILD_PLAN.md strictly phase by phase (Phase 1 -> Phase 6, including Final QA, synthetic demo data, and open-source/SEO/AEO release readiness).
- Start at Phase 0: ask me the onboarding questions in BUILD_PLAN.md §0 (my agency name & project mix, personal brand channels & video_mode preference, language preference TypeScript vs Python, initial tools to bind, and initial 1-2 projects to seed), and propose your exact implementation plan for Phase 1.
- Do NOT skip ahead or start Phase N+1 until Phase N's verification gate tests pass and I confirm.
```
