# Business Product Document (BPD): [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BRD](brd.md) · [PRD](prd.md) · [SAD](sad.md) · [SDD](sdd.md) · [DSD](dsd.md) · [Flow](flow.md) · [Build](build.md) · [Evidence](evidence.md) · [Glossary](glossary.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is the canonical foundation document. Resolve conflicts there first, then propagate. Read `foundation.md` and [`grounding.md`](grounding.md) before filling commercial claims.
>
> **Applicability & evidence standard.** Commercial applicability: **[Applicable / N/A — non-commercial internal tool or library]**. Separate **observed figures** (backed by [`evidence.md`](evidence.md) §3), **approved commercial targets** (with decision owner), and **labeled estimates**. Never present estimates or unverified defaults as facts.
>
> **Status legend:** defined strictly in [`grounding.md`](grounding.md) §3 (`✅ 🟡 ⬜ ❓ ❌`). Never redefine `✅` to mean "decided"; use `Decided` / `Approved` / `Open` for business-model decisions and reserve `✅` for built-and-verified capabilities.

---

## 1. What We Are Selling

### 1.1 Product definition

[PROJECT_NAME] is software for [PRIMARY_OPERATORS] that [MANAGE_DOMAIN] end to end: [KEY_CAPABILITIES_LIST].

### 1.2 Value proposition

> [ONE_LINE_VALUE_PROPOSITION]

### 1.3 What is actually differentiated today

The temptation in a pitch is to lead with the unbuilt features. The defensible story is the opposite — it is the control surface that exists:

| Differentiator | Why it is hard to copy |
|---|---|
| **[DIFFERENTIATOR_1]** | [WHY_HARD_TO_COPY_1] |
| **[DIFFERENTIATOR_2]** | [WHY_HARD_TO_COPY_2] |
| **[DIFFERENTIATOR_3]** | [WHY_HARD_TO_COPY_3] |
| **[DIFFERENTIATOR_4]** | [WHY_HARD_TO_COPY_4] |

**This is a [PRODUCT_CHARACTER] product.** [PRODUCT_CORE_VALUE] is the thing being sold.

### 1.4 What it is not

[WHAT_PRODUCT_IS_NOT_DESCRIPTION]

---

## 2. Commercial Readiness — State This First

### 2.1 Hard boundaries

| Boundary | Detail |
|---|---|
| [BOUNDARY_1] | **[BOUNDARY_1_DETAIL]** |
| [BOUNDARY_2] | **[BOUNDARY_2_DETAIL]** |
| [BOUNDARY_3] | 🟡 **[BOUNDARY_3_DETAIL]** |
| Hosting | [HOSTING_STATUS: e.g., 🟡 Non-prod demo / ⬜ Not deployed / ✅ Production per [`ops.md`](ops.md)] |
| Customers | [CUSTOMER_STATUS: e.g., Not stated / None confirmed as of DATE / N active per S-NN] |
| Revenue | [REVENUE_STATUS: e.g., Not stated / None earned as of DATE / Observed per C-NN] |

**State this first with any external audience** (investor, customer, evaluator). Finding it after a growth claim is far more damaging than leading with it.

### 2.2 The gated differentiator

[GATED_FEATURE_DESCRIPTION]

It is **unreachable from the app**. [GATE_TECHNICAL_DETAIL]

Commercially this matters because [WHY_GATED_FEATURE_MATTERS]. The honest framing: **built, tested at the [LEVEL] level, deliberately gated for the MVP, with a named unlock path**.

---

## 3. Market and Customers

### 3.1 Market sizing — **Not validated**

There is no sizing model in this document. [REMOVED_CLAIMS_DESCRIPTION]

A defensible sizing exercise for [PROJECT_NAME] would need, at minimum:

1. [SIZING_INPUT_1]
2. [SIZING_INPUT_2]
3. [SIZING_INPUT_3]
4. [SIZING_INPUT_4]

Until those inputs come from named, dated sources, **[PROJECT_NAME] has no market size** and should not present one.

### 3.2 The problem being addressed

[PROBLEM_SUMMARY_FROM_BRD]

### 3.3 Customer segments

| Segment | Role in the model | Motivation | Status |
|---|---|---|---|
| **[SEGMENT_1]** | [ROLE_IN_MODEL: Paying customer / Co-operator / Network participant / End user] | [MOTIVATION_1] | ⬜ None engaged |
| **[SEGMENT_2]** | [ROLE_IN_MODEL] | [MOTIVATION_2] | ⬜ None engaged |
| **[SEGMENT_3]** | [ROLE_IN_MODEL] | [MOTIVATION_3] | ⬜ None engaged |
| **[SEGMENT_4]** | [ROLE_IN_MODEL] | [MOTIVATION_4] | ⬜ None engaged |

### 3.4 Buyer objections we cannot yet answer

Naming these is more useful than pretending they are handled:

| Objection | Current answer |
|---|---|
| "[OBJECTION_1]" | Not yet. [HONEST_ANSWER_1] |
| "[OBJECTION_2]" | Unknown. No legal review has been performed. |
| "[OBJECTION_3]" | [ANSWER_3: e.g., Planned with no code (`⬜`) / Built (`✅`)] |
| "[OBJECTION_4]" | [ANSWER_4: cite deployment evidence or `Not validated`] |
| "[OBJECTION_5]" | [ANSWER_5: e.g., Target/estimate or `TBD`] |
| "[OBJECTION_6]" | [ANSWER_6: e.g., Load/capacity unmeasured (`TBD`) or cite C-NN] |

---

## 4. Business Model

> **Canonical home of the business model.** [`foundation.md`](foundation.md) §7.5, [`brd.md`](brd.md) §8, and [`prd.md`](prd.md) §7 link here. Any price, fee, or projection needs a claims-ledger row ([`evidence.md`](evidence.md) §3) or stays `TBD`.

### 4.1 Decided commercial terms (`Approved`)

[DECIDED_BUSINESS_MODEL_DESCRIPTION_OR_TBD]

That is the entire decided commercial model. [REMOVED_CLAIMS_REFERENCE]

### 4.2 Open commercial questions (`Open` / `TBD`)

Each item below changes the revenue model materially. None has been decided.

| # | Open question | Why it matters |
|---:|---|---|
| 1 | [OPEN_QUESTION_1] | [WHY_IT_MATTERS_1] |
| 2 | [OPEN_QUESTION_2] | [WHY_IT_MATTERS_2] |
| 3 | [OPEN_QUESTION_3] | [WHY_IT_MATTERS_3] |
| 4 | [OPEN_QUESTION_4] | [WHY_IT_MATTERS_4] |

### 4.3 Unit economics — [Observed / Labeled Estimate / Unknown]

[FEE_DESCRIPTION] is a revenue line, not a margin. State whether cost per transaction is observed ([`evidence.md`](evidence.md) §3), a labeled estimate, or unknown. Before defending sustainability, establish costs via supplier quotes, infrastructure pricing, or pilot telemetry: [COST_ITEMS_LIST].

---

## 5. Product Offering by Role

What a buyer actually gets today, per role. Detail in [PRD](prd.md).

### 5.1 [ROLE_1] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[ROLE_1_CURRENT_OFFERING]

### 5.2 [ROLE_2] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[ROLE_2_CURRENT_OFFERING]

### 5.3 [ROLE_3] [STATUS: ✅ / 🟡 / ⬜ / ❓]

[ROLE_3_CURRENT_OFFERING]

### 5.4 Not yet part of the offering

| Capability | Status | Commercial consequence |
|---|---|---|
| [MISSING_FEATURE_1] | 🟡 [STATUS_1] | [CONSEQUENCE_1] |
| [MISSING_FEATURE_2] | ⬜ Planned, no code | [CONSEQUENCE_2] |
| [MISSING_FEATURE_3] | ⬜ Planned | [CONSEQUENCE_3] |
| [MISSING_FEATURE_4] | ⬜ Not started | [CONSEQUENCE_4] |

---

## 6. Go-To-Market — Sequence, Not Forecast

This is a dependency sequence. It carries no dates, client counts, or revenue figures, because none can be justified.

### Stage 0 — Pre-commercial (current)

[STAGE_0_DESCRIPTION]

**Exit criteria:** [EXIT_CRITERIA_0]

### Stage 1 — First pilot

One [CUSTOMER_TYPE], one [PROGRAM_TYPE], a bounded [USER_TYPE] count, a small [PARTNER_TYPE] set. **Purpose is measurement, not revenue.** Baselines to capture: [BASELINE_METRICS].

### Stage 2 — [NEXT_CAPABILITY] and [ANOTHER_CAPABILITY]

[STAGE_2_DESCRIPTION]

### Stage 3 — Repeatable deployment

Only after Stage 1 produces measured outcomes. What "repeatable" requires: [REPEATABLE_REQUIREMENTS].

**No stage numbers appear here on purpose.** Claiming large numbers of customers in year two with zero pilots is the exact failure mode this document exists to prevent.

---

## 7. Prospective Ecosystem

Everything below is a **target**, not a partner. No agreement, integration, endorsement, or conversation of record exists with any named entity.

| Category | Prospective entities | Why they would matter |
|---|---|---|
| [ECOSYSTEM_GROUP_1] | [ENTITIES_1] | [WHY_THEY_MATTER_1] |
| [ECOSYSTEM_GROUP_2] | [ENTITIES_2] | [WHY_THEY_MATTER_2] |
| [ECOSYSTEM_GROUP_3] | [ENTITIES_3] | **[BLOCKING_DEPENDENCY]** |
| [ECOSYSTEM_GROUP_4] | [ENTITIES_4] | [WHY_THEY_MATTER_4] |

---

## 8. Compliance and Commercial Risk

### 8.1 Compliance posture — intent, not attestation

Canonical table: [`brd.md`](brd.md) §10.1. Do not copy it here. Never describe [PROJECT_NAME] as compliant, exempt, or certified; name the reviews that have not happened. Security review status: [`security.md`](security.md) §9.

### 8.2 Commercial risk register

Judgment, not measurement.

| Risk | Impact | Status |
|---|---|---|
| [RISK_1] | High | ⬜ No [REVIEW_TYPE] — the top gate before any commercial activity |
| [RISK_2] | High | 🟡 [PARTIAL_MITIGATION] |
| [RISK_3] | High | ⬜ [OPEN_DECISIONS] |
| [RISK_4] | Medium | ⬜ Not assessed |

---

## 9. Social Impact

### 9.1 What the product is designed to do

[IMPACT_DESCRIPTION]. Separate designed capabilities from measured field outcomes—cite [`evidence.md`](evidence.md) §3 for any real-user outcome or mark `Not measured`.

### 9.2 Goal alignment

[GOAL_ALIGNMENT_DESCRIPTION]

Stated alignments only. No outcome indicator, measurement method, or reporting commitment exists.

---

## 10. What a Defensible Business Plan Still Needs

In dependency order. Nothing here can be substituted with an estimate.

1. **Legal review** of [LEGAL_REVIEW_SUBJECTS]. Blocks everything commercial.
2. **[FEE_OR_PRICING] mechanics** — the [N] decisions in §4.2, which together produce the first quotable price.
3. **[PARTNER_TYPE]** — without one there is no [VALUE_CHAIN_ELEMENT].
4. **Market sizing from the named inputs** in §3.1, sourced and dated.
5. **Unit economics verification** from supplier pricing, metered infra telemetry, or pilot measurements.
6. **One pilot [CUSTOMER_TYPE]** with a measured baseline. Every impact and efficiency claim depends on it.
7. **Metric definitions with an agreed event boundary**.
8. **Monitoring and incident response** on the hosted environment.

---

## Self-Check

- [ ] Market sizing removed; replaced with the inputs a real sizing would require
- [ ] Pricing and projection claims removed with no replacement
- [ ] Named organizations described as prospective targets, not partners
- [ ] Commercial readiness stated up front
- [ ] Unit economics stated as unknown rather than modeled
- [ ] GTM expressed as a dependency sequence with exit criteria, not dates or client counts
- [ ] Compliance stated as intent with outstanding reviews named
- [ ] Legal, privacy, and procurement reviews outstanding
- [ ] Commercial status (users, pilots, revenue) backed by [`evidence.md`](evidence.md) or marked `Not validated` / `Not stated`
