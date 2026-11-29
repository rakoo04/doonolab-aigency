# Contributing to Doonolab AIgency

Thank you for contributing to **Doonolab AIgency** (`doonolab-aigency`).

This repository currently begins as a **pure architecture blueprint** (Phases 0–6 in [`BUILD_PLAN.md`](./BUILD_PLAN.md)) designed to be implemented cleanly phase by phase.

---

## Core Architectural Rules (Must Preserve)

Every pull request—whether improving blueprint specs or implementing phases—must respect these invariants:

1. **Declarative & Mutable Registries:** Never hardcode Departments, Teams, Crew roles, Skills, Tools, or Channel Adapters in application code. Keep them declarative in `org/`, `capabilities/`, and `brand/`.
2. **Department Head Governance Gate:** Never allow raw KB links or unreviewed external inputs to auto-overwrite active Skills, Crew playbooks, or Department rules.
3. **Evidence-First Health & Visible `Unknown`:** Never default stale or missing project evidence to `green`. Health reducers must be pure, deterministic, and explainable.
4. **Tier-3 External Action Gates:** External publishing, deploys, public repo pushes, and paid spend must require explicit Founder approval records.
5. **No Secrets or Private Paths:** Never commit API keys, personal home directory paths (`/Users/...`), or private transcripts.

---

## Ways to Contribute

- **Architecture & Spec Improvements:** Refine schemas, edge-case rules, or workflow specs in `docs/` with clear rationale.
- **Implementation Phases:** Follow [`BUILD_PLAN.md`](./BUILD_PLAN.md) in order and include all synthetic verification fixtures for the phase you touch.
- **Channel Adapters & Faceless Workflows:** Propose new channel adapters or faceless production patterns aligned with [`docs/03-CONTENT-ENGINE.md`](./docs/03-CONTENT-ENGINE.md).

---

## Pull Request Checklist

- [ ] Changes align with the blueprint invariants in [`README.md`](./README.md).
- [ ] All relevant docs (`docs/` or `BUILD_PLAN.md`) stay consistent with any schema or workflow changes.
- [ ] No hardcoded secrets, tokens, or local user paths appear anywhere in the diff.
- [ ] New implementation code includes deterministic tests / synthetic fixtures matching its phase gate.
- [ ] Licensed under Apache-2.0 (see [`LICENSE`](./LICENSE)).
