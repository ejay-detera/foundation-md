# API Reference: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [SDD](sdd.md) · [SAD](sad.md) · [Data model](data-model.md) · [Security](security.md) · [Test plan](test-plan.md) · [Grounding](grounding.md)

---

> **As-built rule.** The machine-readable contract (`[CONTRACT_PATH: e.g., OpenAPI 3.2.1 / GraphQL SDL / Protobuf / TypeScript module]`) and code are the authority. Generated clients/types must be reproducible—never maintain independent handwritten schema copies. This file is the human index; never document an operation, field, or error code not found in code or contract, and never force HTTP conventions onto RPC, GraphQL, message queues, or local libraries.
>
> **No API in this project?** Replace this file's body with `N/A — [reason]`.

---

## 1. Conventions

| Topic | Rule |
|---|---|
| Protocol & base URL (no secrets) | [HTTP / GraphQL / RPC / CLI]; `[BASE_URL_PATTERN]` per environment ([`ops.md`](ops.md) §1) |
| Semantics & versioning | Safe reads perform no mutations ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) for HTTP); [PATH / HEADER / none] |
| Auth & authorization | [SCHEME]; deny by default—check action, object ownership, tenant, and field allowlists ([`security.md`](security.md) §5) |
| Input / output validation | Reject unknown mutation fields; bounded body/payload size; output schemas strip forbidden fields |
| Retry safety & idempotency | Define key scope, request fingerprint, atomic reservation, concurrent duplicate behavior, result replay (recheck caller auth on replay), retention, and crash recovery |
| Concurrency & external side effects | Optimistic concurrency / transactions (`409` on conflict); bounded timeouts/backoff; never claim exactly-once without proven mechanism |
| Pagination & query limits | Stable ordering, bounded page size, cursor/offset semantics; apply permission scope **before** returning records or counts |
| Cache safety | Cacheability, invalidation, and tenant/principal partitioning (never leak another principal's cached response) |
| Rate limits & abuse bounds | **TBD** unless configured and tested in code |
| Error envelope | Consistent structure (e.g., [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) or `{ "code", "message", "correlationId" }`); never leak stack traces, SQL, or secrets |
| Timestamps / numbers | [ISO-8601 UTC; timezone rules; exact-value numerics as STRING or INTEGER] |

## 2. Operation Inventory

Include **all** reachable interfaces (public, internal, administrative, deprecated, webhooks, workers). Undocumented routes require explicit disposition.

| ID | Method / Op | Path / Target | Exposure | Auth & Scope | Purpose | Status | Idempotent | Tests |
|---|---|---|---|---|---|---|:---:|---|
| API-01 | [METHOD] | `[PATH]` | [Public/Admin/Internal] | [ROLE + OWNER/TENANT] | [PURPOSE] | [✅ / 🟡 / ⬜ / ❓] | [Y/N] | [TEST_IDS] |

## 3. Reference Operation

Documented in full as the pattern every operation follows. Synthetic examples must be schema-valid (never write type descriptions as real values).

### API-01 — [NAME]

**Request** — `[METHOD] [PATH]` · Owner: `[OWNER]` · Limits: `[TIMEOUT / RATE / SIZE]`

```json
{
  "[FIELD_1]": "example-value",
  "[FIELD_2]": 100
}
```

**Server sequence**

1. Authenticate caller (human or service identity); verify **action, object ownership, tenant isolation, and writable fields** ([`security.md`](security.md) §5).
2. Validate bounded input schema (absent vs. null, reject unknown fields) with `[ERROR_CODE]`.
3. Reserve idempotency key / check precondition & optimistic concurrency state.
4. Execute atomic persistence (`[PERSISTENCE_STEP]`) and emit audit event (no secrets/PII).
5. Return response filtered through explicit output allowlist.

**Response `[STATUS]`**

```json
{
  "[RESPONSE_FIELD_1]": "example-result",
  "[RESPONSE_FIELD_2]": true
}
```

**Negative test gate:** Every changed operation requires contract validation plus invalid-input, unauthenticated, unauthorized, cross-owner/tenant, forbidden-field, and retry/concurrency tests verifying absence of forbidden data and writes (not merely HTTP status).

**Errors:** see §4.

## 4. Error Catalog

| Code | HTTP | Meaning | Client action |
|---|---:|---|---|
| `[ERROR_CODE]` | [STATUS] | [MEANING] | [ACTION] |

## 5. Events, Webhooks, and Async Jobs

> Write `N/A — synchronous request/response only` if unused.

- **Webhooks / events:** Specify payload version, event ID, signature/auth check, replay window, durable deduplication, ordering assumptions, ack boundary, retries/dead-letter, and controlled replay.
- **Async jobs:** Specify submit/status/result/cancel permissions, state transitions, retry ownership, terminal failure, retention, and user-visible recovery (cancellation never falsely promises rollback of completed side effects).

| Event / Job | Producer | Consumer | Auth / Dedup / Ordering | Delivery & Retry | Status |
|---|---|---|---|---|---|
| [EVENT_1] | [PRODUCER] | [CONSUMER] | [SIGNATURE + DEDUP_KEY] | [AT_LEAST_ONCE / DLQ] | [STATUS] |

## 6. External APIs Consumed

| Service | Version | Used for | Auth | Docs and pinned version |
|---|---|---|---|---|
| [SERVICE] | [VERSION] | [USE] | [AUTH] | [`evidence.md`](evidence.md) §5 |

## 7. Change Policy

Breaking changes: [POLICY, e.g., automated schema diff, consumer impact check, deprecation header/migration path, retirement criteria—never invent notice periods]. Contract tests ([`test-plan.md`](test-plan.md) §1) guard shared schemas; obsolete endpoints/deployments require explicit retirement tracking.

---

## Self-Check

- [ ] Every row in §2 (including internal/admin/webhook/worker ops) exists in code or the contract
- [ ] Error codes, idempotency, limits, and auth scopes match implementation
- [ ] ✅ operations have contract + positive + negative (cross-owner/tenant/field) + retry tests
- [ ] No secret, real credential, or invalid type-description JSON literal appears in examples
