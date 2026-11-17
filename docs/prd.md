# Product Requirements Document (PRD): [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BRD](brd.md) · [BPD](bpd.md) · [SAD](sad.md) · [SDD](sdd.md) · [DSD](dsd.md) · [Flow](flow.md) · [Build](build.md) · [Test plan](test-plan.md) · [Glossary](glossary.md) · [Evidence](evidence.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is the canonical foundation document. If this PRD conflicts with it, resolve the conflict in `foundation.md` first, then propagate.
>
> **This document is as-built.** Feature status reflects what exists in the repository today, with file evidence. Intent that is not yet code is marked as roadmap. Do not read a requirement as a shipped capability. Evidence rules: [`grounding.md`](grounding.md).

**Status legend:** defined in [`grounding.md`](grounding.md) §3 (`✅ 🟡 ⬜ ❓ ❌`). Never mark a placeholder or unverified capability `✅`.

---

## 1. Product Purpose and Value Proposition

[PROJECT_NAME] is [ONE_PARAGRAPH_PRODUCT_DESCRIPTION].

**Value proposition (from the foundation document):**

> [ONE_LINE_VALUE_PROPOSITION]

**What the build optimizes for.** [CORE_QUALITY_ATTRIBUTE]: [TECHNICAL_DESCRIPTION].

**Operating boundary.** [OPERATING_BOUNDARY_DESCRIPTION]. [If applicable: no requirement in this PRD implies real [VALUE_TYPE] movement.]

---

## 2. Target Personas

### Primary — [PERSONA_1_NAME]

- **Who:** [PERSONA_1_DESCRIPTION]
- **Jobs:** [PERSONA_1_JOBS]
- **Surfaces:** [PERSONA_1_SURFACES]
- **Gate:** [PERSONA_1_GATE]

### Primary — [PERSONA_2_NAME]

- **Who:** [PERSONA_2_DESCRIPTION]
- **Jobs:** [PERSONA_2_JOBS]
- **Surfaces:** [PERSONA_2_SURFACES]

### Primary — [PERSONA_3_NAME]

- **Who:** [PERSONA_3_DESCRIPTION]
- **Jobs:** [PERSONA_3_JOBS]
- **Surfaces:** [PERSONA_3_SURFACES]

### Roadmap — [PERSONA_4_NAME] ⬜

No [PERSONA_4_NAME] role, route, table, or component exists in the codebase. [PERSONA_4_SUBSTITUTE_DESCRIPTION]. A [PERSONA_4_NAME] persona is roadmap scope (§9).

---

## 3. Core Features, Priorities, and Status

MoSCoW priority is the product judgment. Status is the code reality.

| # | Feature | Priority | Status | Evidence |
|---:|---|---|---|---|
| 1 | [FEATURE_1] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_1] |
| 2 | [FEATURE_2] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_2] |
| 3 | [FEATURE_3] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_3] |
| 4 | [FEATURE_4] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_4] |
| 5 | [FEATURE_5] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_5] |
| 6 | [FEATURE_6] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_6] |
| 7 | [FEATURE_7] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_7] |
| 8 | [FEATURE_8] | Must | [STATUS: 🟡 **built, tested, gated** / ⬜] | [EVIDENCE_8] |
| 9 | [FEATURE_9] | Should | [STATUS: 🟡 **simulated** / ⬜] | [EVIDENCE_9] |
| 10 | [FEATURE_10] | Should | [STATUS: ✅ / 🟡 / ⬜ / ❓] | [EVIDENCE_10] |
| 11 | [FEATURE_11] | Should | ⬜ **roadmap** | [EVIDENCE_11] |
| 12 | [FEATURE_12] | Should | ⬜ **roadmap** | [EVIDENCE_12] |
| 13 | [FEATURE_13] | Could | ⬜ **roadmap** | [EVIDENCE_13] |
| 14 | [OUT_OF_SCOPE_1] | — | ❌ | [OUT_OF_SCOPE_REASON_1] |
| 15 | [OUT_OF_SCOPE_2] | — | ❌ | [OUT_OF_SCOPE_REASON_2] |

Canonical feature implementation status lives in [`flow.md`](flow.md) §4; keep rows aligned. Measurable nonfunctional targets (latency, availability, accessibility) link to [`sad.md`](sad.md) §4 and [`dsd.md`](dsd.md) §7 or stay `TBD`.

---

## 4. User Stories and Acceptance Criteria

Product-level stories. [`sprint.md`](sprint.md) holds delivery-level stories that cite these `US-` IDs. End each story with `**Traces:** BR-[NN] · [PREFIX]-[NN] · tests [T-NNN]` ([`test-plan.md`](test-plan.md) §3). Do not duplicate acceptance criteria in both files; sprint links here when criteria are identical.

### US-01 — [USER_STORY_1_TITLE] [STATUS: ✅ / 🟡 / ⬜ / ❓]

> As a **[ROLE_1]**, I want [GOAL] so that [OUTCOME].

- Given [PRECONDITION], when [ACTION], then [RESULT].
- Given [INVALID_OR_DENIED_INPUT], when [ACTION], then [FAILURE_OR_RECOVERY_RESULT].

### US-02 — [USER_STORY_2_TITLE] [STATUS: ✅ / 🟡 / ⬜ / ❓]

> As a **[ROLE_2]**, I want [GOAL] so that [OUTCOME].

- Given [PRECONDITION], when [ACTION], then [RESULT].
- Given [EDGE_CASE_OR_CONFLICT], when [ACTION], then [RECOVERY_RESULT].

### US-03 — [USER_STORY_3_TITLE] [STATUS: ✅ / 🟡 / ⬜ / ❓]

> As a **[ROLE_1]**, I want [GOAL] so that [OUTCOME].

- Given [PRECONDITION], when [ACTION], then [RESULT].
- Given [PRECONDITION], when [ACTION], then [RESULT].

### US-04 — [USER_STORY_4_TITLE] [STATUS: ✅ / 🟡 / ⬜ / ❓]

> As a **[ROLE_3]**, I want [GOAL] so that [OUTCOME].

- Given [PRECONDITION], when [ACTION], then [RESULT].
- Given [PRECONDITION], when [ACTION], then [RESULT].

### US-05 — [USER_STORY_5_TITLE] ⬜

> As a **[ROLE]**, I want [GOAL] so that [OUTCOME].

Acceptance criteria are **not yet specified** because no implementation or protocol decision exists. Before this story can be built, the open items in [`foundation.md` §14](foundation.md) must be closed.

---

## 5. Key User Flows

**Authentication and routing ([STATUS: ✅ / 🟡 / ⬜ / ❓]).** [AUTH_FLOW_DESCRIPTION]

**[MAIN_FLOW] ([STATUS: ✅ / 🟡 / ⬜ / ❓], [RAIL_NAME]).**
1. [STEP_1]
2. [STEP_2]
3. [STEP_3]
4. [STEP_4]
5. [STEP_5]

**[ALTERNATE_FLOW] ([STATUS: 🟡 / ⬜]).** [ALTERNATE_FLOW_DESCRIPTION]

Full status matrix and diagrams: [`flow.md`](flow.md).

---

## 6. Non-Goals for v1

- [NON_GOAL_1]
- [NON_GOAL_2]
- [NON_GOAL_3]
- [NON_GOAL_4]
- [NON_GOAL_5]

---

## 7. Business Model

Canonical: [`bpd.md`](bpd.md) §4. **Known:** [DECIDED_BUSINESS_MODEL]. **Not yet decided:** see BPD §4.2. Do not add detail here.

---

## 8. Dependencies and Assumptions

**Dependencies**

- [DEPENDENCY_1]
- [DEPENDENCY_2]
- [DEPENDENCY_3]

**Assumptions**

- [ASSUMPTION_1]
- [ASSUMPTION_2]
- [ASSUMPTION_3]

---

## 9. Roadmap — Declared Intent, No Code Yet

| Item | Intended scope | Blocking decisions |
|---|---|---|
| **[ROADMAP_ITEM_1]** ⬜ | [SCOPE_1] | [BLOCKING_DECISIONS_1] |
| **[ROADMAP_ITEM_2]** ⬜ | [SCOPE_2] | [BLOCKING_DECISIONS_2] |
| **[ROADMAP_ITEM_3]** ⬜ | [SCOPE_3] | [BLOCKING_DECISIONS_3] |
| **[GATED_FEATURE] unlock** 🟡 | [GATED_SCOPE] | [GATED_BLOCKING_DECISIONS] |
| **[ROADMAP_ITEM_4]** ⬜ | [SCOPE_4] | [BLOCKING_DECISIONS_4] |

**This is the canonical roadmap.** [`flow.md`](flow.md) §6 shows status only; [`sad.md`](sad.md) §6 shows architecture impact only. When an item ships, update this table and `flow.md` in the same change. A blocking decision is answered by an [ADR](adr/README.md).

---

## Self-Check

- [ ] Every Must-Have has a status mark and file evidence
- [ ] Roadmap features are stated with no code
- [ ] Gated features are described as built, tested, and gated, with the gate cited
- [ ] Operating boundary stated
- [ ] Business model records the decided element and names what is undecided
- [ ] `foundation.md` is cited as source of truth
- [ ] Unimplemented acceptance criteria pending design decisions
