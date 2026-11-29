# 03 — Dual-Track, Channel-Tuned & Faceless Content Engine

The Content Engine powers **both Personal Brand and Project-specific channels** across **6 platforms**, matching output **by work type and target channel** and configured around each operator's own brand persona and production style (with **faceless & voice-optional** supported out of the box).

---

## 1. Dual-Track Streams & Context Isolation

| Track | Owning Pod | Context Injected | Purpose |
| :--- | :--- | :--- | :--- |
| **Personal Brand Track** | `pod_personal_brand` (`Head of Brand & Growth`) | `brand/persona.md` + `brand/channels/<channel>.md` | Founder authority, build-in-public stories, AI/product teardowns, curated KB takes |
| **Project Tracks** | Each active `Project Pod` | `projects/active/<id>/brand_kit.md` + channel rules | Product value prop, launch demos, docs/tutorials, changelogs, user onboarding |

**Strict Isolation Rule:** Drafting for a SaaS product loads that product's `brand_kit.md` (not casual founder tweets), and Personal Brand drafts load `brand/persona.md` + the specific Channel Adapter—preventing voice bleed.

---

## 2. Core Persona + Channel-Tuned Adapters

Content must **always be channel-tuned** while staying anchored to **one Core Brand Persona**:

### 2.1 `brand/persona.md` (Core Brand Persona)
- Worldview, core themes/pillars, technical depth level, values, tone boundaries
- Hard **Taboo List** (banned AI clichés, hype words, formatting quirks you hate)
- Golden examples of writing you love (updated continuously from your edits)

### 2.2 `brand/channels/` (6 Channel Adapters)
Each channel defines its own hook mechanics, pacing, length, formatting, and CTA style:
1. **`x.md` (X / Twitter):** Sharp hooks, high signal-to-noise, builder punchlines, concise threads, visual/GIF demos.
2. **`linkedin.md` (LinkedIn):** Structured founder narratives, lessons/frameworks, readable whitespace, carousel/diagram briefs.
3. **`youtube_faceless.md` (YouTube Long-Form — Faceless):** Retention-driven chapter structure, visual/UI/architecture storytelling, screen-demo cues, programmatic motion specs, thumbnail + title pairs.
4. **`shorts_faceless.md` (Shorts / Reels / TikTok — Faceless):** 3-second visual/text hook, 30–60s tight pacing, kinetic typography, zoomed UI/code motion, burnt-in captions.
5. **`newsletter.md` (Newsletter / Blog):** Deep-dive essays, architectural breakdowns, curated KB roundups, clear narrative arc.
6. **`github_docs.md` (GitHub / Open-Source / Docs):** Zero-fluff READMEs, quickstarts, architecture diagrams, honest benchmarks, crisp changelogs.

---

## 3. Configurable Video Standard (Faceless-First, Voice-Optional, or On-Camera)

Every operator can configure `video_mode` in `brand/persona.md` (or per channel in `brand/channels/`):
- **`faceless` *(Recommended Zero-Friction Default)*:** No camera or live microphone required:
  1. **Programmatic / Motion-Graphics Video** (HTML/React video rendering, kinetic text, animated architecture/flow diagrams, data charts)
  2. **Clean Screen Demos & UI Walkthroughs** (scripted cursor paths, callouts, zoom/pan highlights)
  3. **B-Roll / Visual Slide Reels** (generated diagrams, stylized screenshots, step-by-step cards)
- **`hybrid` / `on_camera` *(Optional)*:** Adds talking-head intro/outro hooks, teleprompter scripts, and A-roll/B-roll shot lists alongside screen demos.
- **Audio Modes (Configurable per Video/Channel):**
  - *Silent + Dynamic Captions + Background Track* (ideal for fast X/Shorts demos)
  - *Consistent AI Voiceover / Synth Voice* via `capability: tts_voice_optional` (with timed script & pronunciation notes)
  - *Operator Live Voiceover* (narration script + recording cue sheet)
- Every video deliverable outputs a **Production Spec Bundle** (narration/caption script, scene-by-scene visual cues, asset list, and rendered preview or render job manifest) before Operator review.

---

## 4. Type × Channel Routing Matrix (`content/routing_matrix.yaml`)

`editorial_strategist` uses the **Source Type** to choose *which tracks and channels* activate—never blasting every update everywhere:

| Source / Work Type | Personal Brand Channels | Project Channels |
| :--- | :--- | :--- |
| **SaaS Launch / Major Milestone** | X thread (builder story) · LinkedIn narrative · Newsletter deep-dive · Faceless Short launch hook | Product YouTube faceless walkthrough · GitHub/Docs release & quickstart · Launch visuals |
| **Incremental Feature / UI Polish** | X visual GIF/clip *(only if visually compelling)* · Faceless Short tip *(optional)* | Release changelog · Docs update |
| **AI Automation / R&D Spike** | X technical teardown · LinkedIn breakdown · Faceless YouTube / Newsletter walkthrough · Faceless Short | Open-source GitHub repo / gist / README *(if public)* |
| **KB Link Dump / Trend / Founder Take** | X fast take · LinkedIn commentary · Newsletter curated roundup · Faceless Short explainer | *None* (unless directly relevant to a project's domain blog) |
| **Postmortem / Benchmark / Failure** | X & LinkedIn "what broke & lesson" · Newsletter case study | Internal ADR + Public technical post/docs *(if applicable)* |

---

## 5. Production Pipeline, Anti-Slop Filter & Feedback Loop

1. **Capture:** Builds emit **Proof Artifacts** (`what changed`, `why it matters`, `screenshot/clip/metrics`, `surprising lesson`) into `projects/active/<id>/artifacts/`; KB dumps or Founder Sparks feed `brand/editorial_backlog.md`.
2. **Anti-Slop Worthiness Filter:** `editorial_strategist` scores each signal (`novelty`, `proof`, `audience_relevance`). Low-value chores ("updated deps") are dropped—never turned into filler posts.
3. **Anchor-to-Derivative Cascade & Cadence Caps:**
   - One strong insight can cascade (*1 Long-Form YouTube/Newsletter → 2–3 Faceless Shorts + 1 LinkedIn post + 1 X thread*).
   - Enforces configurable **per-channel weekly caps** in `capabilities/policies.yaml` so 4 active projects never flood your feed.
4. **Two-Step Gate:**
   - **Gate 1 — `Head of Brand & Growth`:** Checks Persona fidelity, Channel Adapter fit, accuracy against Proof Artifact, and spacing.
   - **Gate 2 — Founder `Content Batch` Attention Item:** Batched 2x/week (`Approve | Edit | Hold | Kill`). **Nothing publishes externally without passing Tier 3.**
5. **Voice Calibration Loop:** Every Founder edit or rejection (`edited` / `rejected` + `founder_feedback`) triggers `knowledge_librarian` to append learned rules to `brand/persona.md`, the relevant `brand/channels/<channel>.md`, or the Content Skill's `quality_checklist`.
