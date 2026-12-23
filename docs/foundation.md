# Foundation: [PROJECT_NAME]

**Lifecycle:** `[Concept / Build / Pilot / Production]` · **Owner:** [TEAM_NAME] · **Updated:** [DATE]

> Brief product identity and boundaries only. Architectural and product decisions live in [`adr/README.md`](adr/README.md); features and runtime verification live in [`prd.md`](prd.md). Leave undecided facts as `TBD`—never invent them.

## 1. Purpose

[PROJECT_NAME] is [ONE_PARAGRAPH_PRODUCT_DESCRIPTION: who it serves, what problem it solves, and the core outcome].

- **Primary users:** [PRIMARY_USERS]
- **System context:** [Internal tool / Commercial SaaS / OSS library / Client project]
- **Core surfaces:** [Web app / API / CLI / Mobile app / Library]

## 2. Explicit Non-Goals (v1)

- [NON_GOAL_1] — [SHORT_REASON]
- [NON_GOAL_2] — [SHORT_REASON]
- [NON_GOAL_3] — [SHORT_REASON]

## 3. Active Optional Packs

Copy only needed packs from the template's `extras/` directory into `docs/` (or `.github/workflows/`), then list them here. Keep inactive packs out of `docs/` to avoid context clutter.

| Pack | Active? | Location when active |
|---|:---:|---|
| UI Design System & Anti-Slop | [Y/N] | `docs/dsd.md` |
| Business Brief (merged BRD + BPD) | [Y/N] | `docs/business-brief.md` |
| Per-feature Spec template | [Y/N] | `docs/specs/` |
| Payments and Ledger module | [Y/N] | `docs/modules/payments-ledger.md` |
| Mobile Client module | [Y/N] | `docs/modules/mobile-client.md` |
| AI Component module | [Y/N] | `docs/modules/ai-component.md` |

## 4. Open Blocking Questions

Resolve each question by writing an accepted ADR in [`adr/`](adr/README.md) and removing or marking the row resolved. Never guess an answer here.

| ID | Question | Why it blocks | Status |
|---|---|---|---|
| Q1 | [e.g., Auth / tenancy model] | [IMPACT] | Open (`TBD`) |
| Q2 | [e.g., Hosting, data retention, deletion policy] | [IMPACT] | Open (`TBD`) |
| Q3 | [e.g., External integration failure posture] | [IMPACT] | Open (`TBD`) |
| Q4 | [e.g., Decision approvers & release owner] | [IMPACT] | Open (`TBD`) |
