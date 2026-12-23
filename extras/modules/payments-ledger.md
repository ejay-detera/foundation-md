# Module: Payments and Ledger

**Activate when** the system moves value, keeps a financial ledger, or writes to an external ledger or chain. Copy into `docs/modules/payments-ledger.md` and record activation in `docs/foundation.md` §3.

**Custody model:** `[Self-custody / User-signed | PSP-tokenized / Hosted checkout | Server-custody with HSM/KMS]` — record in an ADR (`docs/adr/README.md`). Never loosen an existing project's custody boundary without an accepted ADR.

These rules are invariants, not suggestions. PRs touching payment or custody boundaries always pause for human review—even when targeting `staging`.

## 1. Universal Financial Invariants

1. **Intent & idempotency before execution.** Validate inputs, dependencies, and idempotency keys (`[IDEMPOTENCY_KEY_DESIGN]`) before submitting to an external rail; retries with identical inputs must never move value twice.
2. **Fail closed on numerics.** Reject out-of-range, negative, or malformed values. Never coerce, round silently, or use floating point for exact amounts.
3. **Append-only evidence & state integrity.** No UPDATE or DELETE on audit, ledger, or evidence tables. Authoritative state transitions and immutability live in the database/backend—not client code.
4. **Environment boundary.** `[ENVIRONMENT_BOUNDARY, e.g., sandbox/testnet only]`. Real-value mode is hard-disabled until an accepted ADR and production readiness checks pass.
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

## 3. Adding a Value-Moving Path

1. `[BACKEND_PATH]/prepare-[name]`: validation, idempotency, intent creation.
2. `[BACKEND_PATH]/submit-[name]`: signed payload, external submit, attempt record.
3. Register in `[CONFIG_FILE]` and add client service `[SERVICES_PATH]/[name]-service`.
4. Add property/negative tests for amount handling, duplicate retries, and reconciliation mismatches.
5. Record financial/regulatory review status in `docs/security.md` §5 (and `docs/business-brief.md` §5 if active).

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

## 5. Self-Check

- [ ] Every value-moving path has explicit intent, idempotency, and negative/retry property tests
- [ ] Custody model matches an accepted ADR (no server-side user signing if user-signed)
- [ ] No UPDATE or DELETE path exists on evidence/ledger tables
- [ ] Real-value mode boundary and human-review gate recorded
