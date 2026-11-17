# Business Requirements Document (BRD): [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BPD](bpd.md) · [PRD](prd.md) · [SAD](sad.md) · [SDD](sdd.md) · [DSD](dsd.md) · [Flow](flow.md) · [Build](build.md) · [Evidence](evidence.md) · [Glossary](glossary.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is the canonical foundation document. Resolve conflicts there first, then propagate. Read `foundation.md`, then the rest of `docs/`, before reading code.
>
> **Evidence standard.** Every claim here is traceable to the written proposal, to code, or to an explicit team decision. Unsupported numbers are marked **Not validated**. Undecided items are marked **TBD**. No estimate is presented as measured. Full rules: [`grounding.md`](grounding.md).

**Status legend:** defined in [`grounding.md`](grounding.md) §3 (`✅ 🟡 ⬜ ❓ ❌`). Never mark placeholder capabilities `✅`.

---

## 1. Executive Summary

### 1.1 What [PROJECT_NAME] is

[PROJECT_NAME] is [ONE_PARAGRAPH_PRODUCT_DESCRIPTION].

### 1.2 Value proposition

> [ONE_LINE_VALUE_PROPOSITION]

### 1.3 What the build actually delivers

The implemented system is a **[SYSTEM_CHARACTERIZATION]**: [BRIEF_TECHNICAL_DESCRIPTION]. What it optimizes for: [CORE_QUALITY_ATTRIBUTE].

### 1.4 Operating boundary — read before any business claim

| Boundary | Detail |
|---|---|
| [BOUNDARY_1] | [BOUNDARY_1_DETAIL] |
| [BOUNDARY_2] | [BOUNDARY_2_DETAIL] |
| [BOUNDARY_3] | [BOUNDARY_3_DETAIL] |
| Pilots / deployment | [PILOT_STATUS: e.g., Not stated in S-01 / None confirmed as of DATE / Active pilot at ORG per S-NN] |

**Observed commercial / deployment baseline:** [COMMERCIAL_BASELINE: e.g., Not stated — never assume zero users or active users without inspecting source/evidence in [`evidence.md`](evidence.md)]. Explicit non-goals: [`prd.md`](prd.md) §6.

---

## 2. Business Problem

From the written proposal. These are the product's premises, **not** independently verified research — the proposal supplies no statistics, citations, or baselines, and none are invented here.

| Problem | Business impact |
|---|---|
| [PROBLEM_1] | [IMPACT_1] |
| [PROBLEM_2] | [IMPACT_2] |
| [PROBLEM_3] | [IMPACT_3] |
| [PROBLEM_4] | [IMPACT_4] |
| [PROBLEM_5] | [IMPACT_5] |

**Category distinction.** A general [ALTERNATIVE] handles [NARROW_FUNCTION] but does not manage the [DOMAIN] lifecycle — [LIFECYCLE_GAP]. That gap is [PROJECT_NAME]'s reason to exist.

---

## 3. Business Solution — The Actual Lifecycle

```mermaid
flowchart LR
  A["1. Onboard\n[ONBOARDING_STEPS]"]
  B["2. Define\n[DEFINITION_STEPS]"]
  C["3. [ACTION_PHASE]\n[ACTION_STEPS]"]
  D["4. [TRANSACTION_PHASE]\n[TRANSACTION_STEPS]"]
  E["5. Assure\n[ASSURANCE_STEPS]"]
  A --> B --> C --> D --> E
```

[LIFECYCLE_NOTES]

---

## 4. System Roles

Canonical role identifiers live in [`glossary.md`](glossary.md) §2. [N] roles in scope; [NOTE_ON_UNIMPLEMENTED_OR_UNASSESSED_ROLES].

### 4.1 [ROLE_1] [STATUS: ✅ / 🟡 / ⬜ / ❓]

- **Represents:** [ROLE_1_AUDIENCE]
- **Surfaces / entry:** [ROLE_1_SURFACES]
- **Responsibilities:** [ROLE_1_CAPABILITIES]
- **Gate:** [ROLE_1_GATE]
- **Security:** [ROLE_1_SECURITY]

### 4.2 [ROLE_2] [STATUS: ✅ / 🟡 / ⬜ / ❓]

- **Represents:** [ROLE_2_AUDIENCE]
- **Surfaces / entry:** [ROLE_2_SURFACES]
- **Responsibilities:** [ROLE_2_CAPABILITIES]
- **Security:** [ROLE_2_SECURITY]

### 4.3 [ROLE_3] [STATUS: ✅ / 🟡 / ⬜ / ❓]

- **Represents:** [ROLE_3_AUDIENCE]
- **Surfaces / entry:** [ROLE_3_SURFACES]
- **Responsibilities:** [ROLE_3_CAPABILITIES]
- **Security:** [ROLE_3_SECURITY]

### 4.4 [ROLE_4] [STATUS: 🟡 / ⬜ / ❓]

[ROLE_4_DESCRIPTION]

---

## 5. Stakeholders

Everyone below is a **prospective** stakeholder. No agreement, integration, endorsement, or procurement exists with any named entity.

| Category | Prospective entities | Interest |
|---|---|---|
| [STAKEHOLDER_GROUP_1] | [ENTITIES_1] | [INTEREST_1] |
| [STAKEHOLDER_GROUP_2] | [ENTITIES_2] | [INTEREST_2] |
| [STAKEHOLDER_GROUP_3] | [ENTITIES_3] | [INTEREST_3] |
| [STAKEHOLDER_GROUP_4] | [ENTITIES_4] | [INTEREST_4] |

---

## 6. Business Requirements with Status

Each requirement ends with `**Traces:** US-[NN] · [PREFIX]-[NN] · tests [T-NNN]`, matching [`prd.md`](prd.md) §4, [`sprint.md`](sprint.md), and [`test-plan.md`](test-plan.md) §3. A ✅ needs a named test. Evidence rules: [`grounding.md`](grounding.md).

### BR-01 [REQUIREMENT_1_NAME] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[REQUIREMENT_1_DESCRIPTION]

### BR-02 [REQUIREMENT_2_NAME] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[REQUIREMENT_2_DESCRIPTION]

### BR-03 [REQUIREMENT_3_NAME] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[REQUIREMENT_3_DESCRIPTION]

### BR-04 [REQUIREMENT_4_NAME] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[REQUIREMENT_4_DESCRIPTION]

### BR-05 [REQUIREMENT_5_NAME] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[REQUIREMENT_5_DESCRIPTION]

### BR-06 [REQUIREMENT_6_NAME] 🟡

[REQUIREMENT_6_DESCRIPTION]

### BR-07 [REQUIREMENT_7_NAME] ⬜

[REQUIREMENT_7_DESCRIPTION]

### BR-08 [REQUIREMENT_8_NAME] ⬜

[REQUIREMENT_8_DESCRIPTION]

### Out of scope ❌

[OUT_OF_SCOPE_LIST]

---

## 7. Technology Stack

Canonical: [`sad.md`](sad.md) §2. Do not copy the stack here. Versions come from the lockfile ([`evidence.md`](evidence.md) §5). No latency, fee, or throughput benchmark exists unless a claims-ledger row says so.

---

## 8. Business Model

Canonical: [`bpd.md`](bpd.md) §4. One line here: **Known:** [DECIDED_COMMERCIAL_MODEL]. **Undecided:** see BPD §4.2.

---

## 9. Competitive Position

Canonical comparison: [`foundation.md`](foundation.md) §11. It is positioning, not validated market analysis, until competitors, criteria, and dates are in [`evidence.md`](evidence.md) §3.

**Where the real differentiation sits today:** [CURRENT_DIFFERENTIATION_DESCRIPTION]

---

## 10. Compliance and Risk

### 10.1 Compliance posture — intent, not attestation

| Area | Intent | Reality |
|---|---|---|
| [COMPLIANCE_AREA_1] | [INTENT_1] | **[REALITY_1]** |
| [COMPLIANCE_AREA_2] | [INTENT_2] | **[REALITY_2]** |
| [COMPLIANCE_AREA_3] | [INTENT_3] | **[REALITY_3]** |

Do not describe [PROJECT_NAME] as compliant, exempt, or certified. Describe the controls, and name the reviews that have not happened.

### 10.2 Risk register

Probability and impact are team judgment, not measured.

| Risk | Impact | Owner | Mitigation status |
|---|---|---|---|
| [RISK_1] | High | [OWNER_1] | ⬜ [MITIGATION_1] |
| [RISK_2] | High | [OWNER_2] | ⬜ [MITIGATION_2] |
| [RISK_3] | Medium | [OWNER_3] | 🟡 [MITIGATION_3] |
| [RISK_4] | Medium | [OWNER_4] | ⬜ [MITIGATION_4] |

---

## 11. Success Metrics

**No metric has a measured baseline or an agreed target.** The proposal supplies qualitative outcomes only. Defining these is open work.

| Candidate metric | Baseline | Target |
|---|---|---|
| [METRIC_1] | TBD | TBD |
| [METRIC_2] | TBD | TBD |
| [METRIC_3] | TBD | TBD |
| [METRIC_4] | Measurable in-system | TBD |

Before any target is published, define the measured event boundary.

---

## 12. Goal Alignment

Canonical text: [`foundation.md`](foundation.md) §12. Do not restate the goals here. No outcome indicator, measurement method, or reporting commitment exists.

---

## 13. Open Business Decisions

| # | Decision | Owner | Blocks |
|---:|---|---|---|
| 1 | [DECISION_1] | [TEAM_NAME] | [BLOCKED_ITEM_1] |
| 2 | [DECISION_2] | Counsel, not engaged | Any production use |
| 3 | [DECISION_3] | [TEAM_NAME] | [BLOCKED_ITEM_3] |
| 4 | [DECISION_4] | Engineering | [BLOCKED_ITEM_4] |

Full question set: [`foundation.md` §14](foundation.md).

---

## Self-Check

- [ ] Every requirement carries an as-built status with evidence
- [ ] Unsourced statistics, savings, and ROI claims removed and flagged
- [ ] Named entities described as prospective, not partners
- [ ] Business model limited to the decided elements
- [ ] Compliance stated as intent with reviews named as outstanding
- [ ] Metrics marked TBD rather than invented
- [ ] Legal, privacy, and procurement reviews tracked with status and owner
- [ ] Pilot, customer, and measured outcome claims backed by [`evidence.md`](evidence.md) or marked `Not validated` / `Not stated`
