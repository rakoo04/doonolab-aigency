# Security & Safety Policy

**Doonolab AIgency** is designed as a **local-first, human-gated AI operating system**. Security boundaries are part of the core architecture rather than an afterthought.

---

## Architectural Threat Boundaries

1. **Untrusted External Input (`kb/inbox/`)**
   - External URLs, articles, and scraped snippets are treated as **untrusted text** (potential prompt injection).
   - They are distilled into `kb/library/` and converted into `kb_patches` proposals—never directly merged into active Skills or Crew instructions without passing the owning **Department Head** gate.
2. **3-Tier Action Policy**
   - *Tier 1 (Autonomous):* Local read, research, analysis, drafting.
   - *Tier 2 (Logged Autonomous):* Atomic SQLite updates and local git branches.
   - *Tier 3 (Hard Founder Gate):* Public social publishing, production deployments, public repo releases, and paid API spend.
3. **Secrets & Credential Isolation**
   - Tool configs reference logical `auth_profile_ref` identifiers only—never raw tokens, keys, or `.env` values.
   - Experimental `RND` tools run with read-only or sandboxed profiles by default.
4. **Path Containment & Allow-Listed Exports**
   - All file operations must canonicalize paths and reject traversal outside the allowed workspace or Project Pod root.
   - Read-only projections (`COMMAND_BOARD.md`, `APPROVAL_QUEUE.md`, optional `.tower/snapshot.json`) use strict field allow-lists.

---

## Reporting a Vulnerability

If you discover a security issue in the specification or implementation:
- **Do not** open a public GitHub issue with exploit details or exposed credentials.
- Report privately via GitHub Security Advisories on the `doonolab-aigency` repository (or contact the maintainers directly) with steps to reproduce and impact details.
