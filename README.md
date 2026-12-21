# Faisal Gurwala

Product Builder and solo founder of **SlateOps**, building brand-scoped point-of-sale sell-through software for independent beverage retail.

Before building SlateOps, I spent roughly seven years at a brewery (including two years in sales) followed by several years as an account manager and solo territory sales lead in Massachusetts covering Maine, New Hampshire, and Massachusetts. That field background shapes how I scope software: start with real operator bottlenecks, design strict data boundaries, and verify every output before shipping.

### Featured Live Demos

- **Interactive Product Walkthrough (Synthetic Data):** [slateops-walkthrough.pplx.app](https://slateops-walkthrough.pplx.app)
- **Live Interactive Demo (Synthetic Data):** [slateops-demo.pplx.app](https://slateops-demo.pplx.app)
- **Public Demo Repository:** [LasiafG088/slateops-demo](https://github.com/LasiafG088/slateops-demo)

### How SlateOps 2.0 Is Built

The core SlateOps production codebase remains private while live store connections await Maine compliance review (the live environment currently runs invite-only on synthetic data). Key architectural and verification practices from the build:

- **Bounded AI-agent workflow:** Directed Codex through **34 scoped build slices**, auditing each closeout, test suite, and deployment gate before approving the next slice.
- **Automated verification:** **503 passing automated tests** (**422** offline unit/UI + **81** live PostgreSQL RLS and integration tests) covering POS ingestion, filtering rules, sell-through math, revocation cleanup, and tenant isolation.
- **Multi-tenant & live POS validation:**
  - **90-day multi-tenant soak:** Simulated 3 suppliers, 6 territory-isolated reps, and 3 retail store archetypes across all three intake lanes (POS OAuth, scheduled Auto-CSV, and manual CSV) — reconciling **5,552/5,552 units** at **100% accuracy** with **0** cross-tenant or competitor rows persisted.
  - **Live Auto-CSV & Square Sandbox soak:** Verified end-to-end scheduled email CSV ingestion via a dedicated Cloudflare Worker and real Square Sandbox OAuth + paid orders (~1.25s sync, 100% math accuracy, duplicate protection, and confirmed token invalidation + **100%** database hard-delete on revocation).
- **Privacy and tenant boundaries:** In-memory POS filtering discards non-brand receipt lines before database storage, reinforced by forced PostgreSQL Row-Level Security (RLS) across **34 tables** — including rep-level territory isolation.
- **Deterministic analytics:** Sell-through calculations, SKU cadence, and shelf alerts run in deterministic SQL and code rather than runtime LLM calls, keeping outputs repeatable with zero runtime inference cost.

### Focus Areas

Vertical SaaS | POS & Retail Data Workflows | AI-Assisted Product Delivery | Solutions Architecture & Customer Discovery
