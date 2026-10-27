# Module: Payments and Ledger

**Activate when** the system moves value, keeps a financial ledger, or writes to an external ledger or chain. Record activation in [`foundation.md`](../foundation.md) §0 (Active Modules). If none of these apply, delete this file and its row.

**Source of truth:** [`foundation.md`](../foundation.md) · **Grounding:** [`grounding.md`](../grounding.md)

These rules were moved out of the core documents. They are invariants, not suggestions. Where a rule is not yet true in code, mark it ⬜, not ✅.

---

## 1. Invariants

1. **Two-phase on every value-moving path.** `prepare` validates, resolves dependencies, checks idempotency, and creates an intent. `submit` accepts the signed package, calls the external service, and records the attempt. Confirmation comes later from a reconciler.
2. **Idempotency.** A retry with the same inputs never moves value twice. Key and scope: [IDEMPOTENCY_KEY_DESIGN].
3. **Never sign for a user server-side.** Backend returns an unsigned signing package. The user's device signs with its secure key. No user signing material on the server.
4. **Fail closed on numerics.** Reject values outside the safe range. Never coerce, round silently, or use floating point for exact amounts.
5. **Append-only evidence.** No UPDATE or DELETE on audit, ledger, or evidence tables. Never add a trigger or policy that allows it.
6. **Database enforces state.** Legal state transitions, immutability, and evidence coupling live in the database, not only in app code.
7. **Environment boundary.** [ENVIRONMENT_BOUNDARY, e.g., test network only]. Real-value mode is hard-disabled until an accepted [ADR](../adr/README.md) says otherwise.
8. **No secret in client-bundled variables**, source, logs, or docs.
9. **Reconcile.** Every submitted attempt is matched to external evidence. Mismatches create a recorded issue, never a silent fix.

## 2. Reference Sequence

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

- [ ] Every value-moving function has prepare and submit
- [ ] No server-side signing path exists
- [ ] No UPDATE or DELETE path exists on evidence tables
- [ ] Real-value mode is disabled and the ADR status is recorded
