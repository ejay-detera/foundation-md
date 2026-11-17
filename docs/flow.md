# [PROJECT_NAME] — App Flow and Feature Scope

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BRD](brd.md) · [BPD](bpd.md) · [PRD](prd.md) · [SAD](sad.md) · [SDD](sdd.md) · [DSD](dsd.md) · [Build](build.md) · [Test plan](test-plan.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is canonical. Resolve conflicts there first, then propagate.
>
> **Purpose.** The honest status map: what is wired, what is gated or simulated, what is only planned. It is the fastest answer to "what actually works?" Status marks are defined in [`grounding.md`](grounding.md) §3. A ✅ needs a named test or command.

**Operating boundary:** [OPERATING_BOUNDARY: e.g., test data only, no real users]

---

## 1. Surfaces — What Lives Where

```mermaid
flowchart TB
  subgraph app ["[PROJECT_NAME]"]
    S0["(public / auth)"]
    S1["([ROLE_1])"]
    S2["([ROLE_2])"]
  end
  S0 --> A1["[STATUS] [AUTH_SCREEN_OR_ENDPOINT]"]
  S1 --> B1["[STATUS] [ROLE_1_FEATURE]"]
  S1 --> B2["⬜ [ROLE_1_PLANNED_FEATURE]"]
  S2 --> C1["[STATUS] [ROLE_2_FEATURE]"]
  S2 --> C2["🟡 [ROLE_2_SIMULATED_FEATURE]"]
```

## 2. Product Journey

Replace lane names and steps with your lifecycle. Keep a mark from [`grounding.md`](grounding.md) §3 (`✅ 🟡 ⬜ ❓ ❌`) on every node; never leave preset `✅` on unverified features.

```mermaid
flowchart LR
  subgraph A ["A — Onboard"]
    A1["[STATUS] [STEP]"]
    A2["[STATUS] [STEP]"]
  end
  subgraph B ["B — Configure"]
    B1["[STATUS] [STEP]"]
  end
  subgraph C ["C — Operate"]
    C1["[STATUS] [STEP]"]
    C2["⬜ [PLANNED_STEP]"]
  end
  subgraph D ["D — Assure / Report"]
    D1["🟡 [STEP]"]
  end
  A1 --> A2 --> B1 --> C1 --> D1
  C1 -.-> C2
```

## 3. Demonstrable Path Today

What can be shown end to end right now. If you cannot run it, it is not listed.

```mermaid
sequenceDiagram
  actor U as [USER_ROLE]
  participant APP as [PROJECT_NAME]
  participant BE as Backend
  participant DB as Database
  U->>APP: [ACTION_1]
  APP->>BE: [REQUEST]
  BE->>DB: [PERSIST]
  BE-->>APP: [RESPONSE]
  APP-->>U: [RESULT]
```

Setup, seeds, and demo accounts: [`build.md`](build.md).

## 4. Feature Scope Matrix

| Capability | Priority | Status | Where (path or table) | Verified by (test/cmd, scope, rev, env) |
|---|---|---|---|---|
| [CAPABILITY_1] | Must | [STATUS: ✅ / 🟡 / ⬜ / ❓] | `[PATH]` | [TEST_ID or cmd · scope · rev · env] |
| [CAPABILITY_2] | Should | 🟡 gated | `[PATH]`; blocked by [GATE] | — |
| [CAPABILITY_3] | Should | 🟡 simulated | `[PATH]` | — |
| [CAPABILITY_4] | Could | ⬜ planned | No code | — |
| [CAPABILITY_5] | — | ❓ not assessed | `[PATH or TBD]` | — |
| [OUT_OF_SCOPE_1] | — | ❌ | [REASON] | — |

Keep this table in step with [`prd.md`](prd.md) §3.

## 5. Gated, Simulated, and Mocked Behavior

| Behavior | Mark | What exists | What does not | Gate | To unlock |
|---|---|---|---|---|---|
| [BEHAVIOR] | 🟡 | [BUILT_PART] | [MISSING_PART] | `[GATE]` | [STEPS] |

State each precisely. Do not imply more or less than is true.

## 6. Roadmap — No Code Today

Canonical roadmap is [`prd.md`](prd.md) §9. This section shows status only.

```mermaid
flowchart LR
  subgraph now ["Built / Verified"]
    N1["[STATUS] [CAPABILITY]"]
  end
  subgraph next ["Planned"]
    P1["⬜ [ROADMAP_ITEM_1]"]
    P2["🟡 [GATED_ITEM] unlock"]
  end
  subgraph blocked ["Decide first"]
    B1["[BLOCKING_DECISION]"]
  end
  now --> next
  P1 --> B1
```

## 7. Actor View

```mermaid
flowchart TB
  U1["[ROLE_1]"] -->|"[STATUS] [ACTIONS]"| APP["[PROJECT_NAME]"]
  U2["[ROLE_2]"] -->|"🟡 [ACTIONS]"| APP
  U3["[ROLE_3]"] -.->|"⬜ not implemented"| APP
  APP -->|"[STATUS] [INTEGRATION]"| X["[EXTERNAL_SERVICE]"]
```

## 8. Verification Commands

Status claims here are checkable:

```bash
[LINT_COMMAND]
[TYPE_CHECK_COMMAND]
[UNIT_TEST_COMMAND]
[INTEGRATION_TEST_COMMAND]
[VALIDATE_COMMAND]
```

Requirement-to-test mapping: [`test-plan.md`](test-plan.md) §3.

---

*Update this file in the same change that alters feature status. A stale status map is worse than none, because it gets quoted under questioning.*
