# Foundation Document: [PROJECT_NAME]

**Version:** 1.0
**Date:** [DATE]
**Status:** Draft Living Foundation

> This document is the foundation reference for [PROJECT_NAME]'s purpose, product thinking, identity, workflow, and technical direction.
>
> **Terminology.** Source material may be a brief, proposal, discovery interview, or existing codebase (`evidence.md` §2). Keep supplied requirements separate from observed code reality and team context.
>
> **Factual-source boundary:** product intent comes from the source brief or accepted [ADRs](adr/README.md). Observed implementation status comes from code and live checks. Never invent answers where the source is silent—write `Open`, `TBD`, `Not stated`, or `❓` (`grounding.md` §3).
>
> Until the Lifecycle stage in §0 says otherwise, this document is **not** evidence that the described capabilities are implemented, integrated, deployed, certified, or operating. Where the source is silent, write **Open**, **TBD**, or **Not stated**. Never invent an answer. Evidence rules: [`grounding.md`](grounding.md).

---

## 0. Lifecycle Stage, Source Basis, Active Modules

| Item | Value |
|---|---|
| Lifecycle stage | [Concept / Build / Pilot / Production]. Concept: docs describe intent only. Build onward: SAD, SDD, PRD, Flow, Build describe **as-built** status |
| Source basis | [Brief / Proposal / Interview / Discovery / Existing code]: [SOURCE_ID in [`evidence.md`](evidence.md) §2] |
| Context | [Competition / Client / Internal / Startup]: [NAME or none] |

**Active modules.** Activate only what applies. For inactive modules, either mark `N` here and keep as an inactive stub, or prune the file **and** all incoming links together ([`index.md`](index.md) §1).

| Module | Active? | Why | File |
|---|:---:|---|---|
| Payments and ledger | [Y/N] | [REASON] | [`modules/payments-ledger.md`](modules/payments-ledger.md) |
| Mobile client | [Y/N] | [REASON] | [`modules/mobile-client.md`](modules/mobile-client.md) |
| AI component | [Y/N] | [REASON] | [`modules/ai-component.md`](modules/ai-component.md) |

---

## FOR DEVS + TL;DR

> If you read nothing else, read this section. It separates verified/decided product scope from open decisions.

### What we are building

[PROJECT_NAME] is [ONE_SENTENCE_PRODUCT_DESCRIPTION: e.g., web app / CLI / API / mobile app / library]. Core workflows: [STEP_1], [STEP_2], [STEP_3], and [STEP_4].

Architecture & surfaces: [CLIENT_OR_INTERFACE_STACK]; [BACKEND_OR_RUNTIME_STACK]; [PERSISTENCE_OR_NONE]; [EXTERNAL_SERVICES_OR_NONE]. Observed implementation status lives in [`flow.md`](flow.md) (do not infer build status from prose).

### Source-defined product decisions

| Area | Decision | Confidence / basis |
|---|---|---|
| Product category & surfaces | [PRODUCT_CATEGORY_AND_SURFACES] | [S-01 / ADR / Existing code] |
| System context | [Internal tool / Commercial SaaS / OSS library / Client project]: **[CONTEXT_NAME]** | [S-01] |
| Primary actors / operators | [PRIMARY_ACTORS] | [S-01] |
| Explicit non-goals | [HIGH_LEVEL_NON_GOALS] | [`prd.md`](prd.md) §6 |
| Implementation status | [Observed per `flow.md` / Not yet assessed (`❓`) / Planned (`⬜`)] | [`flow.md`](flow.md) |

### Architecture summary in one paragraph

[CLIENT_OR_INTERFACE_SUMMARY]. [BACKEND_OR_CORE_LOGIC_SUMMARY]. [PERSISTENCE_SUMMARY_OR_NONE]. [EXTERNAL_INTEGRATIONS_OR_NONE]. Exact contracts, schemas, and controls live in [`sad.md`](sad.md), [`api.md`](api.md), [`data-model.md`](data-model.md), and [`security.md`](security.md).

### Core workflow at a glance

1. [ACTOR_1] [ACTION_1].
2. [SYSTEM_OR_ACTOR] [ACTION_2].
3. [SYSTEM_OR_ACTOR] [ACTION_3].
4. [OUTCOME_AND_OBSERVABILITY_OR_OUTPUT].

### Scope and status truth table

| Capability | In source scope? | Implementation status |
|---|---:|---:|
| [FEATURE_1] | Yes | [✅ / 🟡 / ⬜ / ❓ — see `flow.md`] |
| [FEATURE_2] | Yes | [STATUS] |
| [FEATURE_3] | Yes | [STATUS] |

### Team / maintainers

| Team / Owner | Member | Responsibility |
|---|---|---|
| [TEAM_NAME] | [MEMBER_1] | [ROLE_OR_TBD] |
| [TEAM_NAME] | [MEMBER_2] | [ROLE_OR_TBD] |

---

## 1. Context & Source Basis

[PROJECT_NAME] originates from [SOURCE_TYPE: brief / discovery / existing codebase] owned by **[TEAM_NAME]** ([CONTEXT_OR_NONE]):

> **[PROJECT_NAME] — [PROJECT_TAGLINE]**

What is **not** established by the source (kept as `Open`, `TBD`, `Not stated`, or `❓`—never invented):

- [UNKNOWN_OR_UNSTATED_ITEMS: e.g., deployment targets, SLAs, retention windows, pricing, or unverified test coverage].

---

## 2. The Problem [PROJECT_NAME] Addresses

[ONE_PARAGRAPH_PROBLEM_DESCRIPTION]. The proposal describes [DOMAIN_OPERATIONS] as constrained by [PROBLEM_1], [PROBLEM_2], [PROBLEM_3], and [PROBLEM_4].

### 2.1 Operational failure points

| Problem identified in the proposal | Operational consequence expressed or implied |
|---|---|
| [PROBLEM_1] | [CONSEQUENCE_1] |
| [PROBLEM_2] | [CONSEQUENCE_2] |
| [PROBLEM_3] | [CONSEQUENCE_3] |
| [PROBLEM_4] | [CONSEQUENCE_4] |
| [PROBLEM_5] | [CONSEQUENCE_5] |

The proposal provides no independent statistics, studies, citations, baseline measurements, or named incident examples for these claims. They are the proposal's product premises.

### 2.2 Why an existing solution is insufficient

The proposal makes a clear category distinction: existing [ALTERNATIVES] handle [NARROW_FUNCTION] but are not designed to manage the complete [DOMAIN] lifecycle. [PROJECT_NAME] is therefore framed around the full operating chain rather than a single event alone:

- [LIFECYCLE_STEP_1];
- [LIFECYCLE_STEP_2];
- [LIFECYCLE_STEP_3];
- [LIFECYCLE_STEP_4];
- [LIFECYCLE_STEP_5]; and
- [LIFECYCLE_STEP_6].

This end-to-end framing is the central product thesis.

---

## 3. The Product Response: A Complete [DOMAIN] Lifecycle

[PROJECT_NAME] is proposed as one connected platform rather than a collection of unrelated tools. The proposal's lifecycle can be understood as [N] linked control planes.

### 3.1 [CONTROL_PLANE_1]

[DESCRIPTION_OF_CONTROL_PLANE_1]

### 3.2 [CONTROL_PLANE_2]

[DESCRIPTION_OF_CONTROL_PLANE_2]

### 3.3 [CONTROL_PLANE_3]

[DESCRIPTION_OF_CONTROL_PLANE_3]

### 3.4 [CONTROL_PLANE_4]

[DESCRIPTION_OF_CONTROL_PLANE_4]

---

## 4. Why the Capabilities Belong Together

The proposal's differentiation depends on convergence across [DIMENSION_1], [DIMENSION_2], and [DIMENSION_3].

### [CAPABILITY_1] without [CAPABILITY_2] is incomplete

[EXPLANATION]

### [CAPABILITY_3] without [CAPABILITY_4] is incomplete

[EXPLANATION]

### Data without learning is incomplete

The live [DASHBOARD] supports current operations, while [ANALYTICS] are intended to make prior [DOMAIN] performance measurable over time.

The resulting thesis is:

> [PROJECT_NAME] is not merely a [NARROW_FUNCTION]. It is a proposed operating system for the creation, delivery, and accountable observation of [DOMAIN].

---

## 5. The Name: [PROJECT_NAME]

The proposal establishes **[PROJECT_NAME]** as the project name and consistently pairs it with **[PROJECT_TAGLINE]**.

The source does not provide a naming story, etymology, or rejected alternatives. A formal explanation of the name is therefore **TBD**.

---

## 6. Product Identity

### 6.1 Established positioning

| Identity element | Source-defined form |
|---|---|
| Product name | **[PROJECT_NAME]** |
| Product descriptor | **[PROJECT_TAGLINE]** |
| Category contrast | Not another [COMPETITOR_CATEGORY]; a purpose-built [PRODUCT_CATEGORY] |
| Primary organizational audience | [PRIMARY_OPERATORS] |
| Core outcome | [CORE_OUTCOME] |

### 6.2 One-line value proposition

> [ONE_LINE_VALUE_PROPOSITION]

### 6.3 Source-backed messaging pillars

1. **Complete lifecycle, not [NARROW_FUNCTION] only.** [LIFECYCLE_COVERAGE]
2. **[PILLAR_2].** [PILLAR_2_DESCRIPTION]
3. **[PILLAR_3].** [PILLAR_3_DESCRIPTION]
4. **Transparent records and easier auditing.** [TECHNOLOGY] is proposed as the record layer.
5. **[PILLAR_5].** [PILLAR_5_DESCRIPTION]

---

## 7. Product Vision: The Unified Workflow

### 7.1 End-to-end operating flow

#### Step 1 — [STEP_1_NAME]

[STEP_1_DESCRIPTION]

#### Step 2 — [STEP_2_NAME]

[STEP_2_DESCRIPTION]

#### Step 3 — [STEP_3_NAME]

[STEP_3_DESCRIPTION]

#### Step 4 — [STEP_4_NAME]

[STEP_4_DESCRIPTION]

#### Step 5 — [STEP_5_NAME]

[STEP_5_DESCRIPTION]

### 7.2 Proposed core features

| # | Feature | Proposal-level behavior |
|---:|---|---|
| 1 | [FEATURE_1] | [BEHAVIOR_1] |
| 2 | [FEATURE_2] | [BEHAVIOR_2] |
| 3 | [FEATURE_3] | [BEHAVIOR_3] |
| 4 | [FEATURE_4] | [BEHAVIOR_4] |
| 5 | [FEATURE_5] | [BEHAVIOR_5] |

### 7.3 What success looks like at proposal level

If the proposal's intended outcomes are realized:

- [INTENDED_OUTCOME_1];
- [INTENDED_OUTCOME_2];
- [INTENDED_OUTCOME_3]; and
- [INTENDED_OUTCOME_4].

These are intended outcomes, not measured results. The proposal supplies no KPI baselines, targets, or production evidence.

### 7.4 Role-oriented product surfaces

| Participant | Proposal-defined jobs or visibility |
|---|---|
| [ROLE_1] | [ROLE_1_JOBS] |
| [ROLE_2] | [ROLE_2_JOBS] |
| [ROLE_3] | [ROLE_3_JOBS] |
| [ROLE_4] | [ROLE_4_JOBS] |

### 7.5 Business model

Canonical home: [`bpd.md`](bpd.md) §4 (write `N/A — [REASON]` for non-commercial tools or libraries). Record only source-backed or decided commercial terms here; leave undecided elements **TBD**.

---

## 8. Target Users and Participants

List participant groups from the source without inventing partnerships or deployment claims.

### 8.1 [USER_GROUP_1]

- [USER_ENTITY_1]
- [USER_ENTITY_2]

### 8.2 [USER_GROUP_2] (Optional)

- [USER_ENTITY_3]

## 9. Proposed Technology and Constraints

Canonical stack & trade-offs live in [`sad.md`](sad.md) §2; resolved versions live in [`evidence.md`](evidence.md) §5. Summarize only high-level source constraints here:

- [CONSTRAINT_OR_STACK_DRIVER_1]
- [CONSTRAINT_OR_SECURITY_INTENT]

---

## 10. Key Technology Rationale (Optional)

> Write `N/A — standard stack choices documented in sad.md §2` if no single technology drives the product thesis.

[KEY_TECHNOLOGY] is selected because [RATIONALE]. Stated assumptions/constraints: [BENEFITS_OR_CONSTRAINTS]. Treat unbenchmarked performance claims as `Not validated` until measured in [`evidence.md`](evidence.md) §3.

---

## 11. Competitive Positioning (Optional)

> Write `N/A — internal tool / no competitive comparison needed` if not applicable.

[POSITIONING_SUMMARY_OR_N/A]. Comparisons remain positioning until competitors, criteria, and dated sources are recorded in [`evidence.md`](evidence.md) §3.

| Capability | [ALTERNATIVE_1] | [ALTERNATIVE_2] | [PROJECT_NAME] |
|---|---:|---:|---:|
| [CAPABILITY_1] | [STATUS] | [STATUS] | [STATUS] |

---

## 12. Goal Alignment (Optional)

> Write `N/A — [REASON]` if not applicable.

[PROJECT_NAME] aligns with:

- **[GOAL_1]** — [GOAL_1_DESCRIPTION]
- **[GOAL_2]** — [GOAL_2_DESCRIPTION]

Only claim measured impact when indicator definitions and baselines exist in [`evidence.md`](evidence.md) §3.

---

## 13. Non-Goals & Operating Boundaries

| Boundary | Reason / source |
|---|---|
| [NON_GOAL_1] | [REASON] |
| [NON_GOAL_2] | [REASON] |
| Runtime/deployment status comes from [`flow.md`](flow.md) and [`ops.md`](ops.md) | Foundation prose alone does not establish live status |
| Named entities are prospective targets until dated agreements exist | [`evidence.md`](evidence.md) §6 |

---

## 14. Open Decisions and Living Questions

List project-relevant open questions here and prune irrelevant rows. Their presence does not imply an answer.

| # | Decision area | Current posture | Why it must be resolved |
|---:|---|---|---|
| Q1 | Scope & MVP release cut | [POSTURE] | Determines build sequence and acceptance criteria |
| Q2 | Identity, tenancy, & authorization policy | [POSTURE] | Required before implementing accounts or multi-tenant isolation |
| Q3 | External integrations & failure posture | [POSTURE] | Defines contracts, timeouts, retries, and fallbacks |
| Q4 | Data classification, retention, & deletion | [POSTURE] | Required for schema, backups, and privacy compliance |
| Q5 | Commercial model (if applicable) | [POSTURE or N/A] | [`bpd.md`](bpd.md) §4 |
| Q6 | Accessibility & localization targets | [POSTURE or N/A] | [`dsd.md`](dsd.md) §7 |
| Q7 | Hosting, observability, backup/restore, & incident ownership | [POSTURE] | [`ops.md`](ops.md) |
| Q8 | Legal, privacy, & security review ownership | [POSTURE] | [`security.md`](security.md) §9 |
| Q9 | Decision ownership & approvers | [POSTURE] | [`adr/README.md`](adr/README.md) §4 |

### 14.1 Resolution tracker

Resolve each question as an [ADR](adr/README.md). Delete questions that do not apply, and add your own. Never answer a question here without an ADR or a dated user decision.

| # | Status | ADR | Decided on |
|---:|---|---|---|
| Q1 | Open | — | — |
| Q2 | Open | — | — |
| Q3 | Open | — | — |
| Q4 | Open | — | — |
| Q5 | Open | — | — |
| Q6 | Open | — | — |
| Q7 | Open | — | — |
| Q8 | Open | — | — |
| Q9 | Open | — | — |
