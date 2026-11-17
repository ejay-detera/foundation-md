# System Design Document (SDD): [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BRD](brd.md) · [BPD](bpd.md) · [PRD](prd.md) · [SAD](sad.md) · [DSD](dsd.md) · [Flow](flow.md) · [Build](build.md) · [API](api.md) · [Data model](data-model.md) · [Security](security.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is canonical. Resolve conflicts there first, then propagate.
>
> **As-built vs. target rule.** Mark every subsystem and flow with its actual status (`✅ 🟡 ⬜ ❓`, [`grounding.md`](grounding.md) §3). Never present planned subsystems as built. **Trust observed code over this document**, and fix drift in the same change.

---

## 1. Components and Subsystems

### 1.1 Client subsystems

| Subsystem | Location | Responsibility | Status |
|---|---|---|---|
| Auth and routing | `[AUTH_PATH]` | [DESCRIPTION] | ✅ / 🟡 / ⬜ |
| [SUBSYSTEM_1] | `[PATH_1]` | [DESCRIPTION_1] | [STATUS] |
| Shared contracts | `[SHARED_PATH]` | [DESCRIPTION] | [STATUS] |

### 1.2 Backend services

| Service / function | Location | Responsibility | Auth | Status |
|---|---|---|---|---|
| [SERVICE_1] | `[PATH]` | [RESPONSIBILITY] | [ROLE] | [STATUS] |

Shared runtime (`[BACKEND_PATH]/_shared/`): [SHARED_MODULES]. Check here before writing a new helper.

### 1.3 Data subsystem

[N] entities and [N] migrations, counted from the schema. Detail: [`data-model.md`](data-model.md).

### 1.4 External services

| Service | Used for | Integration status | Pinned version |
|---|---|---|---|
| [SERVICE] | [USE] | ✅ / 🟡 / ⬜ | [`evidence.md`](evidence.md) §5 |

---

## 2. Contracts

The endpoint index, error catalog, and reference endpoint are in [`api.md`](api.md).

**Conventions to preserve in new endpoints:** [LIST: e.g., input validation at the boundary, idempotency key, structured errors with a correlation id, explicit status transitions, parallel dependency fetches].

---

## 3. Data Flow

### 3.1 [MAIN_FLOW] (status)

```mermaid
sequenceDiagram
  actor U as [USER_ROLE]
  participant C as Client
  participant A as Backend
  participant D as Database
  participant X as [EXTERNAL_SERVICE]

  U->>C: [ACTION]
  C->>A: [REQUEST]
  A->>A: authenticate, validate
  A->>D: [PERSIST]
  A->>X: [EXTERNAL_CALL]
  A-->>C: [RESPONSE]
```

### 3.2 [BACKGROUND_OR_ASYNC_PROCESS] (status)

[DESCRIPTION: jobs, queues, reconciliation, scheduled work, retry ownership, dead-letter handling, and transaction boundaries. Write `N/A — synchronous only` if none.]

### 3.3 Gated, simulated, or mocked behavior

| Behavior | Status | Why | Gate (file / flag) | Unlock requires |
|---|---|---|---|---|
| [BEHAVIOR] | 🟡 | [REASON] | `[GATE]` | [DECISIONS_OR_WORK] |

---

## 4. Data Layer

Entities, fields, states, retention, and migrations: [`data-model.md`](data-model.md). Policy matrix: [`security.md`](security.md) §5.

Enforcement patterns used (delete rows that do not apply):

| Pattern | Mechanism | Effect |
|---|---|---|
| Timestamping | [TRIGGER or ORM hook] | Consistent mutation times |
| Immutability | [MECHANISM] | [TABLES] cannot be edited |
| Legal state transitions | [MECHANISM] | [TABLES] |
| Tenant scoping | [MECHANISM] | Cross-tenant writes rejected |
| Terminal-state protection | [MECHANISM] | Settled history is not rewritten |

---

## 5. Configuration and Environments

**Client variables** (names only; never values): [LIST]. No secret in a client-bundled variable.

**Backend secrets** (names only; git-ignored `[BOOTSTRAP_SECRET_FILE]`): [LIST].

**Runtime configuration:** `[CONFIG_FILE]`: [DESCRIPTION]. Demo or simulation mode: [DESCRIPTION or N/A].

Environments: [`ops.md`](ops.md) §1.

---

## 6. Error Handling, Configuration Validation, and Observability

- **Startup configuration validation:** Fail closed on missing/invalid required configuration (`[CONFIG_VALIDATION_BEHAVIOR]`).
- **Integration & transaction failures:** [RETRY_OWNERSHIP, TIMEOUT_BOUNDS, TRANSACTION_ROLLBACK_BEHAVIOR].
- **User-facing recovery:** [HOW_FAILURES_SURFACE_TO_USERS_WITHOUT_SECRET_LEAKS].
- **Observability today:** [Observed state, e.g., structured logs with correlationId / console only / `❓`]. Target: [`ops.md`](ops.md) §4.

---

## 7. AI Component

[Not applicable — no model or inference exists in the runtime.] **or** see [`modules/ai-component.md`](modules/ai-component.md).

---

## 8. Open Design Decisions

Resolve in [`foundation.md`](foundation.md) §14 and record as [ADRs](adr/README.md), not here.

| Area | Question | ADR |
|---|---|---|
| [AREA] | [QUESTION] | [ADR-NNNN or —] |
| SLOs | Measured event boundaries and targets | — |

---

## Self-Check

- [ ] Subsystems listed with real paths
- [ ] Flows match the code, including gated or simulated parts
- [ ] Config lists names only
- [ ] Section 7 is either `Not applicable` or points to the AI module
- [ ] Active modules' content is added where each module's table says
