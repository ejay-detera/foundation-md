# Software Architecture Document (SAD): [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BRD](brd.md) · [BPD](bpd.md) · [PRD](prd.md) · [SDD](sdd.md) · [DSD](dsd.md) · [Flow](flow.md) · [Build](build.md) · [Security](security.md) · [Ops](ops.md) · [Grounding](grounding.md) · [Evidence](evidence.md) · [Glossary](glossary.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is the canonical foundation document. Resolve conflicts there first, then propagate.
>
> **This document is as-built.** It describes the architecture that exists in the repository, with file evidence. Where the architecture is intentionally constrained, that constraint is part of the architecture and is stated as such. Evidence rules: [`grounding.md`](grounding.md).

---

## 1. Architectural Overview

### 1.1 Pattern

[PROJECT_NAME] is a **[ARCHITECTURE_PATTERN]**. There are [N] tiers:

1. **[TIER_1_NAME]** — [TIER_1_DESCRIPTION]
2. **[TIER_2_NAME]** — [TIER_2_DESCRIPTION]
3. **[TIER_3_NAME]** — [TIER_3_DESCRIPTION]
4. **[TIER_4_NAME]** — [TIER_4_DESCRIPTION]

### 1.2 The load-bearing architectural decision

**Trust is placed in the [TRUST_LAYER], not in the [CLIENT_OR_API_LAYER].** Evidence:

- [EVIDENCE_1]
- [EVIDENCE_2]
- [EVIDENCE_3]

A compromised or buggy client cannot violate these rules, because the rules do not live in the client.

### 1.3 Structural breakdown

| Component | Location | Responsibility |
|---|---|---|
| Client app | `[CLIENT_PATH]` | [CLIENT_RESPONSIBILITY] |
| Client data layer | `[SERVICES_PATH]` | [SERVICES_RESPONSIBILITY] |
| Client state | `[STATE_PATH]` | [STATE_RESPONSIBILITY] |
| Shared contracts | `[SHARED_PATH]` | [SHARED_RESPONSIBILITY] |
| Backend functions | `[BACKEND_PATH]` | [BACKEND_RESPONSIBILITY] |
| Database | `[DATABASE_PATH]` | [DATABASE_RESPONSIBILITY] |
| [EXTERNAL_SERVICE] | `[EXTERNAL_PATH]` | [EXTERNAL_RESPONSIBILITY] |
| Operational scripts | `[SCRIPTS_PATH]` | [SCRIPTS_RESPONSIBILITY] |

### 1.4 Client surface topology (optional)

If one client hosts several role surfaces behind a redirect guard, list them here. Mobile clients: [`modules/mobile-client.md`](modules/mobile-client.md) §2. Delete this section if there is a single surface.

| Group | Navigator / layout | Screens | Role |
|---|---|---|---|
| `[GROUP_1]` | [LAYOUT] | [SCREENS] | [ROLE] |

---

## 2. Technology Stack

Distinguish **declared compatibility ranges** in manifests (`package.json`, `Cargo.toml`, `pyproject.toml`, etc.) from **resolved lockfile pins** in [`evidence.md`](evidence.md) §5. Keep target architecture separate from verified current architecture (`✅ 🟡 ⬜ ❓`).

| Layer | Technology | Declared range / status | Resolved pin | Rationale / trade-off (and alternatives considered) |
|---|---|---|---|---|
| Client runtime | [CLIENT_RUNTIME] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| | [FRAMEWORK] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| Routing | [ROUTER] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| Language | [LANGUAGE] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| [EXTERNAL_SERVICE_LAYER] | [EXTERNAL_SDK] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| [CONTRACT_LAYER] | [CONTRACT_TECH] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| Backend | [BACKEND_TECH] | [RANGE / STATUS] | — | [RATIONALE] |
| Database + auth | [DATABASE_TECH] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| Device security | [SECURITY_PACKAGES] | [RANGE / STATUS] | — | [RATIONALE] |
| UI / motion | [UI_PACKAGES] (JS/TS *Persuade/Experience* preset: `lenis`, `gsap`, `motion`, `@formkit` per [`dsd.md`](dsd.md) §4.3, §6; *Operate/Read*: native scroll/forms) | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |
| Tests | [TEST_TOOLS] | [RANGE / STATUS] | [`evidence.md`](evidence.md) §5 | [RATIONALE] |

---

## 3. Component Communication

### 3.1 Runtime topology

```mermaid
flowchart TB
  subgraph client [Client]
    UI["UI"]
    SVC["services/ + hooks/"]
  end
  subgraph shared ["shared/ - imported by both sides"]
    CFG["Config guards"]
    CODEC["Wire formats"]
  end
  subgraph backend [Backend]
    API["API / functions"]
    WORKER["Background workers"]
    RT["Shared runtime: auth, rate-limit, redaction"]
  end
  subgraph db [Data store]
    POL["Access policies"]
    INV["Constraints / triggers"]
    TBL["Tables + projections"]
  end
  subgraph external [External services]
    X1["[EXTERNAL_SERVICE_1]"]
  end
  UI --> SVC
  SVC --> API
  SVC --> db
  API --> RT
  RT --> db
  API --> X1
  WORKER --> X1
  WORKER --> db
```

Match the boxes to the real system. Optional modules add their own parts ([`modules/`](modules/)).

### 3.2 Key interaction sequence

```mermaid
sequenceDiagram
  actor U as User
  participant C as Client
  participant A as Backend
  participant D as Data store
  participant X as External service
  U->>C: action
  C->>A: request
  A->>A: authenticate, validate, check idempotency
  A->>D: persist
  A->>X: [EXTERNAL_CALL]
  A-->>C: response
```

Properties this design buys: [LIST, e.g., idempotency, replay safety, decoupled confirmation]. A value-moving system uses the two-phase sequence in [`modules/payments-ledger.md`](modules/payments-ledger.md) §2 instead.

### 3.3 Authorization boundaries

| Boundary | Mechanism |
|---|---|
| Client → Database | [AUTH_JWT_MECHANISM] + RLS |
| Client → Backend | [SESSION_VERIFICATION] |
| Backend → Database | Service-role binding — privileged and never exposed to the client |
| [USER_TYPE] → [EXTERNAL_SERVICE] | [EXTERNAL_AUTH_MECHANISM] |
| [IDENTITY] ↔ [RESOURCE] | [BINDING_MECHANISM] |

### 3.4 External integrations

| Integration | Posture |
|---|---|
| [EXTERNAL_SERVICE_1] | [POSTURE_1] |
| [EXTERNAL_SERVICE_2] | [POSTURE_2] |
| [EXTERNAL_SERVICE_3] | ⬜ Not integrated |

---

## 4. Quality Attributes

### 4.1 Service-level objectives

**No SLO is defined.** The repository contains no latency budget, uptime target, throughput target, or error-rate threshold. Publishing numbers here would be fabrication.

| Attribute | Target | Status |
|---|---|---|
| Availability | — | **TBD** |
| API latency (p95) | — | **TBD** |
| Throughput | — | **TBD** |
| End-to-end transaction time | — | **TBD** |
| Error rate | — | **TBD** |

### 4.2 Correctness and integrity — the strongest attribute

- **[INVARIANT_1]** — [DESCRIPTION]
- **[INVARIANT_2]** — [DESCRIPTION]
- **Fail-closed validation** — [DESCRIPTION]
- **Immutability** — [DESCRIPTION]
- **Workflow legality** — [DESCRIPTION]
- **Property tests** — [DESCRIPTION]

### 4.3 Security

Canonical: [`security.md`](security.md) (assets, trust boundaries, threat model, permission matrix, review status). Summarize only the load-bearing controls here: [KEY_CONTROLS]. Never claim the system is secure.

### 4.4 Privacy

[PRIVACY_DESCRIPTION]

### 4.5 Scalability

Present: [SCALABILITY_PRESENT]

Absent: load testing, capacity targets, horizontal scaling posture. [SCALE_SCENARIO] behavior is unproven.

### 4.6 Availability and operability

[OPERABILITY_DESCRIPTION]. State only what exists. Monitoring, backup, recovery, and incident ownership: [`ops.md`](ops.md). "Deployed" is not "operated".

---

## 5. Architectural Constraints and Debt

| Constraint | Why it exists | Consequence |
|---|---|---|
| [CONSTRAINT_1] | [REASON_1] | [CONSEQUENCE_1] |
| [CONSTRAINT_2] | [REASON_2] | [CONSEQUENCE_2] |
| [CONSTRAINT_3] | [REASON_3] | [CONSEQUENCE_3] |

Known defects and documentation drift are catalogued in [`build.md`](build.md) §[SECTION].

---

## 6. Roadmap Impact on Architecture

| Roadmap item | Architectural work required |
|---|---|
| [ROADMAP_ITEM_1] ⬜ | [ARCHITECTURAL_WORK_1] |
| [ROADMAP_ITEM_2] ⬜ | [ARCHITECTURAL_WORK_2] |
| [ROADMAP_ITEM_3] 🟡 | [ARCHITECTURAL_WORK_3] |

---

## 7. Architectural Decisions

Decisions that shaped this architecture are recorded as [ADRs](adr/README.md). Follow an Accepted ADR; do not re-decide it. Rejected options are listed inside each ADR.

| ADR | Decision | Status |
|---|---|---|
| [ADR-NNNN] | [DECISION] | [Accepted / Proposed] |

---

## Self-Check

- [ ] Pattern, tiers, and load-bearing decisions are stated with evidence (target vs. verified current distinguished)
- [ ] Declared ranges listed here; resolved lockfile pins verified in [`evidence.md`](evidence.md) §5
- [ ] Communication diagrams reflect the actual protocol (or [`modules/payments-ledger.md`](modules/payments-ledger.md) §2 if active)
- [ ] SLOs marked TBD rather than invented
- [ ] Constraints and debt listed explicitly
- [ ] SLOs pending an environment to measure
- [ ] Load and capacity characteristics unproven
