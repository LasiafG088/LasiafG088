# Faisal Gurwala

Product Builder and solo founder of **SlateOps**, building brand-scoped point-of-sale sell-through software for independent beverage retail.

Before building SlateOps, I spent roughly seven years at a brewery (including two years in sales) followed by several years as an account manager and solo territory sales lead in Massachusetts covering Maine, New Hampshire, and Massachusetts. That field background shapes how I scope software: start with real operator bottlenecks, design strict data boundaries, and verify every output before shipping.

### Featured Live Demo

- **Live Interactive Demo (Synthetic Data):** [slateops-demo.pplx.app](https://slateops-demo.pplx.app)
- **Public Demo Repository:** [LasiafG088/slateops-demo](https://github.com/LasiafG088/slateops-demo)

### How SlateOps 2.0 Is Built

The core SlateOps production codebase remains private while live store connections await Maine compliance review (the live environment currently runs invite-only on synthetic data). Key architectural and verification practices from the build:

- **Bounded AI-agent workflow:** Directed Codex through 27 scoped build slices, auditing each closeout before approving the next slice.
- **Automated verification:** 422 passing tests covering ingestion, filtering rules, sell-through math, and tenant isolation.
- **Privacy and tenant boundaries:** In-memory POS filtering discards non-brand receipt lines before database storage (discarding 2,160 of 2,661 non-brand lines in synthetic end-to-end validation), reinforced by forced PostgreSQL Row-Level Security (RLS) across 21 tables.
- **Deterministic analytics:** Sell-through calculations run in deterministic SQL and code rather than runtime LLM calls, keeping outputs repeatable with zero runtime inference cost.

### Focus Areas

Vertical SaaS | POS & Retail Data Workflows | AI-Assisted Product Delivery | Solutions Architecture & Customer Discovery
