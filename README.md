# Faisal Gurwala

Product Builder and solo founder of **SlateOps**, building brand-scoped point-of-sale sell-through software for independent beverage retail.

Before building SlateOps, I spent roughly seven years at a brewery (including two years in sales) followed by several years as an account manager and solo territory sales lead in Massachusetts covering Maine, New Hampshire, and Massachusetts. That field background shapes how I scope software: start with real operator bottlenecks, design strict data boundaries, and verify every output before shipping.

### Featured Live Links

- **Live Product Site:** [slateops.io](https://slateops.io)
- **Interactive Product Walkthrough (Synthetic Data):** [slateops-walkthrough.pplx.app](https://slateops-walkthrough.pplx.app)
- **Live Interactive Demo (Synthetic Data):** [slateops-demo.pplx.app](https://slateops-demo.pplx.app)
- **Public Demo Repository:** [LasiafG088/slateops-demo](https://github.com/LasiafG088/slateops-demo)

### How SlateOps Is Built

The core SlateOps production codebase remains private while live store connections await Maine compliance review (the live environment currently runs invite-only on synthetic data). Key architectural and verification practices from the build:

- **Bounded AI-agent workflow:** Started building with AI tools in May 2026 (formed SlateOps LLC July 16, 2026) and shipped the clean-slate SlateOps 2.0 production rebuild from a fresh repo in **18 days (Dec 9–27, 2026)** alongside a 40-hour week — directing Codex through **40 scoped build slices** (including eight pre-pilot hardening and polish slices) and auditing each closeout, migration, test suite, and deploy gate before approving the next slice.
- **Automated verification:** **619 passing automated tests** (**492** offline unit/UI + **127** live PostgreSQL RLS and integration tests) covering POS ingestion, SKU filtering rules, sell-through math, batch expiration, delivery safeguards, revocation cleanup, and tenant isolation.
- **Multi-tenant, soak & POS intake validation:**
  - **72-hour continuous QA soak (Slice 37, server-side filtering, synthetic data):** Validated end-to-end ingestion, alerting, and cleanup against live production infrastructure with **0** warnings, **0** boundary violations, and **0** synthetic rows remaining across all **35** tables post-cleanup.
  - **90-day multi-tenant soak:** Simulated 3 suppliers, 6 territory-isolated reps, and 3 retail store archetypes across three intake lanes in simulation (only scheduled-email CSV is switched on today) — reconciling **5,552/5,552 units** at **100% accuracy** with **0** cross-tenant or other-brand rows persisted.
  - **Intake testing (scheduled-email CSV active; OAuth held):** Verified scheduled email CSV ingestion via a dedicated Cloudflare Worker (the only intake lane switched on today). Square OAuth and Lightspeed X-Series retail POS OAuth syncs were tested with developer accounts on synthetic data (including duplicate protection, token invalidation, and deletion from the active database on revocation; encrypted backups expire on their own schedule) and remain switched off. No store's register is connected.
- **Privacy and tenant boundaries:** In-memory POS filtering discards non-brand receipt lines before database storage, reinforced by **27** additive database migrations and forced PostgreSQL Row-Level Security (RLS) across **35 tables** — including rep-level territory isolation.
- **Deterministic analytics:** Sell-through calculations, SKU cadence, and shelf alerts run in deterministic SQL and code rather than runtime LLM calls, keeping outputs repeatable with zero runtime inference cost.

### Focus Areas

Vertical SaaS | POS & Retail Data Workflows | AI-Assisted Product Delivery | Solutions Architecture & Customer Discovery
