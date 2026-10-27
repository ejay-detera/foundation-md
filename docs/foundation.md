# Foundation Document: [PROJECT_NAME]

**Version:** 1.0
**Date:** [DATE]
**Status:** Draft Living Foundation

> This document is the foundation reference for [PROJECT_NAME]'s purpose, product thinking, identity, workflow, and technical direction.
>
> **Terminology.** Where this document says "the proposal", read **the source brief** named in §0. Rename the word if your source is an interview, a client brief, a discovery workshop, or existing code.
>
> **Factual-source boundary:** product facts come from the source brief. Pitch or context material comes from team-supplied sources. Keep them separate; never merge them.
>
> Until the Lifecycle stage in §0 says otherwise, this document is **not** evidence that the described capabilities are implemented, integrated, deployed, certified, or operating. Where the source is silent, write **Open**, **TBD**, or **Not stated**. Never invent an answer. Evidence rules: [`grounding.md`](grounding.md).

---

## 0. Lifecycle Stage, Source Basis, Active Modules

| Item | Value |
|---|---|
| Lifecycle stage | [Concept / Build / Pilot / Production]. Concept: docs describe intent only. Build onward: SAD, SDD, PRD, Flow, Build describe **as-built** status |
| Source basis | [Brief / Proposal / Interview / Discovery / Existing code]: [SOURCE_ID in [`evidence.md`](evidence.md) §2] |
| Context | [Competition / Client / Internal / Startup]: [NAME or none] |

**Active modules.** Activate only what applies. An inactive module's file is deleted from the copy.

| Module | Active? | Why | File |
|---|:---:|---|---|
| Payments and ledger | [Y/N] | [REASON] | [`modules/payments-ledger.md`](modules/payments-ledger.md) |
| Mobile client | [Y/N] | [REASON] | [`modules/mobile-client.md`](modules/mobile-client.md) |
| AI component | [Y/N] | [REASON] | [`modules/ai-component.md`](modules/ai-component.md) |

---

## FOR DEVS + TL;DR

> If you read nothing else, read this section. It separates the product defined by the proposal from decisions that still need to be made.

### What we are building

[PROJECT_NAME] is [ONE_SENTENCE_PRODUCT_DESCRIPTION]. The platform manages the complete [DOMAIN] lifecycle: [STEP_1], [STEP_2], [STEP_3], and [STEP_4].

The proposal specifies a [CLIENT_STACK] client; [ROUTING_AND_LANGUAGE]; [BACKEND_STACK]; [DATABASE_STACK]; [EXTERNAL_SERVICES]. It does **not** state the current implementation status of these capabilities.

### Proposal-defined product decisions

| Area | Proposal-defined decision | Confidence boundary |
|---|---|---|
| Product category | [PRODUCT_CATEGORY] | Directly stated |
| Proposal context | Submitted for **[COMPETITION_OR_CONTEXT]** | Directly stated |
| Submitting team | **[TEAM_NAME]** | Directly stated |
| Primary operators | [PRIMARY_OPERATORS] | Directly stated |
| Core instrument | [CORE_PRODUCT_INSTRUMENT] | Directly stated |
| [OTHER_KEY_DECISION] | [DECISION_VALUE] | [CONFIDENCE] |
| Implementation status | Not stated in the proposal | Do not infer from feature wording |

### Proposal-defined architecture in one paragraph

The proposed client is [CLIENT_ARCHITECTURE_SUMMARY]. [BACKEND_SUMMARY]. [DATA_SUMMARY]. [EXTERNAL_SERVICE_SUMMARY]. The proposal does not define the exact API contracts, database schema, or protocol interfaces.

### Core workflow at a glance

1. [OPERATOR_ROLE] creates a [PROGRAM_OR_PROJECT].
2. [USERS] are registered and verified using [VERIFICATION_INPUTS].
3. Approved [USERS] are assigned [ENTITLEMENT] under the [PROGRAM].
4. The [OPERATOR] initiates [ACTION], causing [OUTCOME].
5. [PARTICIPANTS] receive [NOTIFICATION] that [EVENT] has occurred.
6. [TRANSACTING_PARTY] [TRANSACTION_ACTION] and the record is confirmed.
7. [OVERSIGHT_PARTY] monitors operations through the [DASHBOARD].

### Scope and status truth table

| Capability | Defined by the proposal | Built or deployed |
|---|---:|---:|
| [FEATURE_1] | Yes | Not stated |
| [FEATURE_2] | Yes | Not stated |
| [FEATURE_3] | Yes | Not stated |
| [FEATURE_4] | Yes | Not stated |
| [FEATURE_5] | Yes | Not stated |

### Team named in the proposal

The proposal lists the following contributors:

| Team | Member | Role in source |
|---|---|---|
| [TEAM_NAME] | [MEMBER_1] | Not stated |
| [TEAM_NAME] | [MEMBER_2] | Not stated |

---

## 1. Where We Started: The Proposal Context

[PROJECT_NAME] appears in a written proposal submitted by **[TEAM_NAME]** for **[COMPETITION_OR_CONTEXT]** under the title:

> **[PROJECT_NAME] — [PROJECT_TAGLINE]**

The proposal establishes the product concept, problem framing, feature set, target users, proposed technology stack, rationale for technology choices, comparative positioning, and aligned goals.

The source does **not** document:

- the date [PROJECT_NAME] was conceived;
- a research methodology or external research sources;
- event dates or prize details;
- development milestones or ownership by team member;
- implementation, testing, deployment, or production status;
- partner agreements or integrations;
- a readable textual business-model description; or
- formal product decisions made after the proposal.

Those omissions are preserved as omissions in this foundation rather than filled from other project documents.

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

Canonical home: [`bpd.md`](bpd.md) §4. This section records only what the source brief states.

The proposal contains a **Business Model** section but the textual content does not state pricing, fees, subscriptions, licensing, funding sources, or revenue allocation.

Accordingly:

- no monetization model is canonical in this foundation;
- no participant should be assumed to pay a fee;
- no financial projection should be inferred; and
- the business model remains **TBD** pending an explicit textual decision from the team.

---

## 8. Target Users and Participants

The proposal names [N] participant groups without ranking them as primary, secondary, or later-phase markets.

### 8.1 [USER_GROUP_1]

- [USER_ENTITY_1]
- [USER_ENTITY_2]

Naming these as target users does not establish endorsement, integration, partnership, procurement, or a pilot.

### 8.2 [USER_GROUP_2]

- [USER_ENTITY_3]
- [USER_ENTITY_4]

These are target examples in the proposal, not confirmed customers or partners.

### 8.3 [USER_GROUP_3]

- [USER_ENTITY_5]
- [USER_ENTITY_6]

---

## 9. Proposed Technology and Architecture

### 9.1 Technology stack stated in the proposal

| Layer | Technology | Proposed role |
|---|---|---|
| [LAYER_1] | [TECH_1] | [ROLE_1] |
| [LAYER_2] | [TECH_2] | [ROLE_2] |
| [LAYER_3] | [TECH_3] | [ROLE_3] |
| [LAYER_4] | [TECH_4] | [ROLE_4] |

### 9.2 Security, privacy, and audit intent

- [SECURITY_INTENT_1]
- [SECURITY_INTENT_2]
- [PRIVACY_INTENT]

---

## 10. Why [KEY_TECHNOLOGY], According to the Proposal

The proposal selects [KEY_TECHNOLOGY] because it is presented as [RATIONALE].

The stated benefits are:

- [BENEFIT_1];
- [BENEFIT_2];
- [BENEFIT_3]; and
- [BENEFIT_4].

These are proposal claims. The source provides no benchmark, test, or comparison with alternatives.

---

## 11. Competitive Positioning

The proposal provides the following capability comparison. It is reproduced as proposal positioning, not as an independently validated market analysis.

| Capability | [ALTERNATIVE_1] | [ALTERNATIVE_2] | [PROJECT_NAME] |
|---|---:|---:|---:|
| [CAPABILITY_1] | Limited | No | Yes |
| [CAPABILITY_2] | No | Limited | Yes |
| [CAPABILITY_3] | No | No | Yes |

The proposal does not name specific competitors, comparison criteria, research dates, or evidence.

---

## 12. Goal Alignment Named in the Proposal

[PROJECT_NAME] is aligned in the proposal with:

- **[GOAL_1]** — [GOAL_1_DESCRIPTION]
- **[GOAL_2]** — [GOAL_2_DESCRIPTION]
- **[GOAL_3]** — [GOAL_3_DESCRIPTION]

The source lists these alignments but does not define outcome indicators, measurement methods, or reporting commitments.

---

## 13. What [PROJECT_NAME] Is Not

| Boundary | Source-backed reason |
|---|---|
| Not merely a [NARROW_FUNCTION] | The proposal explicitly contrasts [PROJECT_NAME] with [ALTERNATIVES] |
| Not a [LIMITED_FRAMING] | The proposal defines the full [DOMAIN] lifecycle |
| Not evidenced as a production system by this document | The factual source is a written proposal and states no implementation status |
| Not evidenced as integrated with named organizations | Organizations are named as target users, not confirmed partners |

---

## 14. Open Decisions and Living Questions

The following questions arise directly from gaps in the proposal. Their presence does not imply an answer.

| # | Decision area | Current source posture | Why it must be resolved |
|---:|---|---|---|
| Q1 | Current implementation status | Not stated | Prevents proposal features from being mistaken for shipped capabilities |
| Q2 | MVP scope and feature priority | All items are called core; no release cut is defined | Determines build sequence and acceptance criteria |
| Q3 | [USER_TYPE] identity policy | [VERIFICATION_INPUTS] are named | Required to define mandatory evidence, exceptions, consent, and review |
| Q4 | External record integrations | [EXTERNAL_RECORDS] are named | Must distinguish manual evidence from authorized live integration |
| Q5 | [CORE_INSTRUMENT] representation | [TECHNOLOGY] is selected | Determines contracts, balances, transfers, and audit events |
| Q6 | [PARTNER] accreditation | [PARTNER] are required | Needs onboarding, due diligence, and settlement terms |
| Q7 | Business model | No textual terms stated | Required for sustainability, procurement, fees, and stakeholder incentives |
| Q8 | Analytics definitions | [N] metrics are named | Needs formulas, event sources, and aggregation windows |
| Q9 | Accessibility and language support | Target users include [ACCESSIBILITY_GROUPS] | Product behavior and supported languages are not specified |
| Q10 | Deployment and operations | Not stated | Needs environments, monitoring, backup, recovery, and incident ownership |
| Q11 | Success metrics | Outcomes are qualitative | Needs baselines, targets, measurement periods, and pilot acceptance gates |
| Q12 | Legal, policy, and procurement review | Not stated | Identity, payments, and any regulated activity require explicit review before production claims |
| Q13 | Team roles and decision ownership | Contributors are listed without roles | Needed to assign the unresolved decisions and implementation work |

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
| Q10 | Open | — | — |
| Q11 | Open | — | — |
| Q12 | Open | — | — |
| Q13 | Open | — | — |
