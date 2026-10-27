# Architecture and Decision Records: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](../foundation.md)
**Related:** [Foundation §14](../foundation.md) · [Grounding](../grounding.md) · [Evidence](../evidence.md)

---

> **Purpose.** Each open decision in [`foundation.md`](../foundation.md) §14 is resolved here, once, with the reasoning kept. An agent that finds an accepted ADR **follows it**; it does not re-decide.
>
> **An ADR records a decision, not an implementation.** Whether it is built is answered by [`flow.md`](../flow.md).

---

## 1. Rules

1. One decision per file: `ADR-NNNN-short-title.md`. Copy [`ADR-0000-template.md`](ADR-0000-template.md).
2. **Accepted ADRs are immutable.** To change one, write a new ADR that **supersedes** it and mark the old one `Superseded by ADR-NNNN`.
3. A decision that answers a `foundation.md` §14 question: update that row's **Status** and **ADR** columns in the same change. If the decision changes a product fact, update `foundation.md` too.
4. Decide with evidence. Cite [`evidence.md`](../evidence.md) rows; record assumptions as `A-NN`.
5. Record **rejected options** and why. This is what prevents an agent re-proposing them.
6. Statuses: `Proposed` → `Accepted` / `Rejected` → (`Superseded`).

## 2. When to Write One

Write an ADR when the decision is hard to reverse, affects more than one document, constrains future work, or was debated. Examples: stack choice, auth model, tenancy model, data retention, integration approach, a deliberate scope cut, a deliberate gate.

Do **not** write one for reversible implementation detail.

## 3. Index

| ADR | Title | Status | Date | Answers | Supersedes | Affects |
|---|---|---|---|---|---|---|
| ADR-0001 | [DECISION_TITLE] | Proposed | [DATE] | Foundation Q[N] | — | [DOCS] |

## 4. Decision Ownership

| Decision area | Owner | Approver |
|---|---|---|
| Product scope | [OWNER] | [APPROVER] |
| Architecture | [OWNER] | [APPROVER] |
| Security and privacy | [OWNER] | [APPROVER] |
| Legal and procurement | [OWNER — counsel not engaged = TBD] | [APPROVER] |

## Self-Check

- [ ] Every Accepted ADR appears in §3
- [ ] Every answered `foundation.md` §14 row links its ADR
- [ ] No Accepted ADR has been edited after acceptance (supersede instead)
- [ ] Rejected options are recorded
