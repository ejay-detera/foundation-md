# Sprint Backlog: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BRD](brd.md) · [PRD](prd.md) · [Flow](flow.md) · [Test plan](test-plan.md) · [Glossary](glossary.md)

---

> **Source-of-truth rule.** This document is the reference for all sprint work. Read it before starting, estimating, splitting, assigning, closing, or reporting on any sprint item.
>
> **Status rule.** A story is **Done** only when every acceptance criterion in its block is satisfied, not when the happy path renders. Update the story block in the same change as the code. Evidence rules: [`grounding.md`](grounding.md).

**Status legend (work items):** ⬜ To Do · 🔄 In Progress · 🟡 Partial · ⛔ Blocked · ✅ Done. Other marks: [`grounding.md`](grounding.md) §3.

---

## §1. How to Use This Document

- **Definition of Ready (before starting a story):** Blocking `foundation.md` §14 / security / contract decisions resolved; positive + negative/denial acceptance criteria defined; public test boundary named; authorization tier identified (`AGENTS.md` §8).
- **Planning:** Before estimating or committing to a story, read its full acceptance criteria block and check `flow.md` for current feature status.
- **Execution:** Update the story's `Status` and `Developer` fields when work begins. Update acceptance criteria checkboxes as they are met.
- **Review & Completion Evidence:** A story is Done only when all criteria pass, impacted docs (`flow.md`, `api.md`, `data-model.md`, `test-plan.md`) are updated, and completion evidence (command, env, rev/state, date, exit code) is recorded.
- **Scope changes:** Record any addition, removal, or re-prioritization in §8 Change Log with a reason. Product-level acceptance criteria live in [`prd.md`](prd.md) §4 unless delivery adds distinct operational/testing criteria.

---

## §2. Backlog Conventions

| Field | Meaning |
|---|---|
| **ID** | Unique story identifier. Format: `[PREFIX]-NN` where prefix indicates the role or domain. |
| **Priority** | P1 = Must ship · P2 = Should ship · P3 = Could ship |
| **Points** | Story point estimate (Fibonacci). TBD = not estimated. |
| **Status** | Current state of the story. |
| **Developer** | Assigned team member. Blank = unassigned. |
| **Authorization / Blockers** | Tier (`Tier 1/2/3`) and any blocking decision or dependency. |
| **Impacted docs** | Docs to update in the same change (`flow.md`, `api.md`, etc.). |
| **Completion evidence** | Command, env, rev, date, and result before marking ✅ Done. |
| **Traces** | Business requirement, product story, and test IDs this story satisfies. Required before a story can be Done ([`test-plan.md`](test-plan.md) §3). |

---

## §3. Sprint Stories

---

### [PREFIX]-01 — [STORY_1_TITLE]

| Field | Value |
|---|---|
| Priority | P1 |
| Points | TBD |
| Status | ⬜ To Do |
| Developer | — |
| Authorization / Blockers | Tier 2 · Blockers: [NONE or Q-NN] |
| Impacted docs | `flow.md`, `test-plan.md` |
| Completion evidence | — (Not started) |
| Traces | BR-[NN] · US-[NN] · tests [T-NNN] |

> **As a [ROLE_1]**, I want [GOAL_1] so that [OUTCOME_1].

**Acceptance criteria:**

- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].
- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].
- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].

**Notes:** [ADDITIONAL_NOTES]

---

### [PREFIX]-02 — [STORY_2_TITLE]

| Field | Value |
|---|---|
| Priority | P1 |
| Points | TBD |
| Status | ⬜ To Do |
| Developer | — |
| Authorization / Blockers | Tier 2 · Blockers: [NONE or Q-NN] |
| Impacted docs | `flow.md`, `test-plan.md` |
| Completion evidence | — (Not started) |
| Traces | BR-[NN] · US-[NN] · tests [T-NNN] |

> **As a [ROLE_2]**, I want [GOAL_2] so that [OUTCOME_2].

**Acceptance criteria:**

- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].
- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].

**Notes:** [ADDITIONAL_NOTES]

---

### [PREFIX]-03 — [STORY_3_TITLE]

| Field | Value |
|---|---|
| Priority | P1 |
| Points | TBD |
| Status | ⬜ To Do |
| Developer | — |
| Authorization / Blockers | Tier 2 · Blockers: [NONE or Q-NN] |
| Impacted docs | `flow.md`, `test-plan.md` |
| Completion evidence | — (Not started) |
| Traces | BR-[NN] · US-[NN] · tests [T-NNN] |

> **As a [ROLE_3]**, I want [GOAL_3] so that [OUTCOME_3].

**Acceptance criteria:**

- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].
- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].

---

### [PREFIX]-04 — [STORY_4_TITLE]

| Field | Value |
|---|---|
| Priority | P2 |
| Points | TBD |
| Status | ⬜ To Do |
| Developer | — |
| Traces | BR-[NN] · US-[NN] · tests [T-NNN] |

> **As a [ROLE]**, I want [GOAL] so that [OUTCOME].

**Acceptance criteria:**

- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].

---

### [PREFIX]-05 — [STORY_5_TITLE]

| Field | Value |
|---|---|
| Priority | P2 |
| Points | TBD |
| Status | ⬜ To Do |
| Developer | — |
| Traces | BR-[NN] · US-[NN] · tests [T-NNN] |

> **As a [ROLE]**, I want [GOAL] so that [OUTCOME].

**Acceptance criteria:**

- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].

---

### [PREFIX]-06 — [STORY_6_TITLE]

| Field | Value |
|---|---|
| Priority | P3 |
| Points | TBD |
| Status | ⬜ To Do |
| Developer | — |
| Traces | BR-[NN] · US-[NN] · tests [T-NNN] |

> **As a [ROLE]**, I want [GOAL] so that [OUTCOME].

**Acceptance criteria:**

- [ ] Given [PRECONDITION], when [ACTION], then [RESULT].

---

## §4. Current Sprint Summary

| Sprint | Dates | Goal | Status |
|---|---|---|---|
| Sprint 1 | [START_DATE] – [END_DATE] | [SPRINT_1_GOAL] | ⬜ Not started |

### Sprint 1 scope

| Story ID | Title | Points | Status |
|---|---|---|---|
| [PREFIX]-01 | [STORY_1_TITLE] | TBD | ⬜ |
| [PREFIX]-02 | [STORY_2_TITLE] | TBD | ⬜ |
| [PREFIX]-03 | [STORY_3_TITLE] | TBD | ⬜ |

---

## §5. Velocity and Metrics

| Sprint | Planned points | Completed points | Velocity |
|---|---|---|---|
| Sprint 1 | TBD | — | — |

---

## §6. Roles and Capabilities Assumed by the Backlog

The following roles appear in user stories but may not be fully implemented in the codebase. Check `flow.md` for current status before estimating or building.

| Role | In backlog | In code | Notes |
|---|---|---|---|
| [ROLE_1] | Yes | [STATUS] | [NOTES] |
| [ROLE_2] | Yes | [STATUS] | [NOTES] |
| [ROLE_3] | Yes | [STATUS] | [NOTES] |
| [ROLE_4] | Yes | Partial | [NOTES] |

---

## §7. Out of Scope for Current Backlog

The following are explicitly not in scope. Any story that touches these requires a scope change decision recorded in §8.

- [OUT_OF_SCOPE_1]
- [OUT_OF_SCOPE_2]
- [OUT_OF_SCOPE_3]
- [OUT_OF_SCOPE_4]
- [Production deployment, unless scoped. Readiness: [`ops.md`](ops.md) §9]

---

## §8. Change Log

| Date | Change | Reason | Stories affected |
|---|---|---|---|
| [DATE] | Initial backlog created | — | All |

---

## §9. Backlog Integrity Rules

1. **Status comes from `flow.md`, not from this document.** This document describes intended work; `flow.md` records what is actually built.
2. **A story is Done only when all criteria are met.** Partially met criteria mean the story is In Progress.
3. **Scope changes must be logged in §8.** Adding, removing, or re-prioritizing a story without a change log entry is not allowed.
4. **Acceptance criteria are not edited to fit the implementation.** If the implementation diverges from the criteria, the implementation is a defect.
5. **The backlog is not evidence of capability.** An entry in this document does not mean the feature is built. Check `flow.md`.
