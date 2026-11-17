# Module: Payments and Ledger

**Activate when** the system moves value, keeps a financial ledger, or writes to an external ledger or chain. Record activation in [`foundation.md`](../foundation.md) §0 (Active Modules). If none apply, mark `N/A — no value movement` or prune the file and all incoming links together ([`index.md`](../index.md) §1).

**Custody model:** `[Self-custody / User-signed | PSP-tokenized / Hosted checkout | Server-custody with HSM/KMS]` — record in an [ADR](../adr/README.md). Never loosen an existing project's custody boundary without an accepted ADR.

**Source of truth:** [`foundation.md`](../foundation.md) · **Grounding:** [`grounding.md`](../grounding.md)

These rules were moved out of the core documents. They are invariants, not suggestions. Where a rule is not yet true in code, mark it ⬜, not ✅.

---

## 1. Universal Financial Invariants

1. **Intent & idempotency before execution.** Validate inputs, dependencies, and idempotency keys (`[IDEMPOTENCY_KEY_DESIGN]`) before submitting to an external rail; retries with identical inputs must never move value twice.
2. **Fail closed on numerics.** Reject out-of-range, negative, or malformed values. Never coerce, round silently, or use floating point for exact amounts.
3. **Append-only evidence & state integrity.** No UPDATE or DELETE on audit, ledger, or evidence tables. Authoritative state transitions and immutability live in the database/backend—not client code.
4. **Environment boundary.** [ENVIRONMENT_BOUNDARY, e.g., sandbox/testnet only]. Real-value mode is hard-disabled until an accepted [ADR](../adr/README.md) and production readiness checks pass.
5. **No secret in client-bundled variables**, source, logs, or docs.
6. **Reconcile.** Every submitted attempt is matched to external settlement evidence (webhook or polling). Mismatches create a recorded issue, never a silent fix.

### Conditional: User-Signed / Self-Custody Invariants (if custody model = User-signed)
- **Two-phase `prepare` / `submit`:** `prepare` creates an intent and returns an unsigned signing package; `submit` accepts the user-signed payload.
- **No server-side user signing:** The user's device signs with its secure key; no user signing material resides on the server.

## 2. Reference Sequence (Conditional: Two-Phase `prepare` / `submit`)

Adapt to PSP-tokenized/webhook flow if not using client-device signing.

```mermaid
sequenceDiagram
  actor U as User device
  participant P as Backend prepare
  participant D as Database
  participant S as Backend submit
  participant X as External service
  participant R as Reconciler

  U->>P: request + context
  P->>D: validate dependencies
  P->>P: fail closed on unsafe values
  P->>D: upsert intent (requested to prepared)
  P-->>U: intentId + signingPackage
  U->>U: user approval and signing
  U->>S: signed payload
  S->>X: submit
  S->>D: attempt record
  R->>X: poll for confirmation
  R->>D: evidence + projections
```

Buys: idempotency, replay safety, no server key custody, confirmation decoupled from submission.

## 3. Adding a Value-Moving Function

1. `[BACKEND_PATH]/prepare-[name]`: validation, idempotency, intent creation.
2. `[BACKEND_PATH]/submit-[name]`: signed package, external submit, attempt record.
3. Register in `[CONFIG_FILE]`.
4. Add client service `[SERVICES_PATH]/[name]-service.ts`.
5. Add property tests for amount handling and idempotency ([`test-plan.md`](../test-plan.md)).

## 4. Reconciliation States

```mermaid
stateDiagram-v2
  [*] --> cursor_read
  cursor_read --> external_poll
  external_poll --> match
  match --> settled: evidence links to workflow
  match --> issue: mismatch or missing evidence
  settled --> projection
  issue --> [*]: record_issue
  projection --> [*]: advance_cursor
```

## 5. External Service Safety Rules

- [SAFETY_RULE_1]: [DESCRIPTION]
- [SAFETY_RULE_2]: [DESCRIPTION]

## 6. Where This Module Adds Content to the Core Docs

| Doc | Add |
|---|---|
| [`sad.md`](../sad.md) §3 | The §2 sequence; trust placed in the database |
| [`sdd.md`](../sdd.md) §1.2 | Workflow table of prepare and submit functions |
| [`data-model.md`](../data-model.md) §5 | Append-only tables, evidence-coupling triggers |
| [`dsd.md`](../dsd.md) §4 | In-flight states; no double-submit; confirm before irreversible action |
| [`security.md`](../security.md) §3 | Key custody; signing boundary |
| [`test-plan.md`](../test-plan.md) §1 | Property tests for amounts and idempotency |
| [`ops.md`](../ops.md) §4 | Reconciler and job-health monitoring |
| [`brd.md`](../brd.md) §10 | Financial and regulatory review status: outstanding until a dated record exists |

## Self-Check

- [ ] Every value-moving path has explicit intent + idempotency + negative/retry property tests
- [ ] Custody model matches ADR (if user-signed, no server-side user signing path exists)
- [ ] No UPDATE or DELETE path exists on evidence/ledger tables
- [ ] Real-value mode boundary and ADR status recorded
