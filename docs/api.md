# API Reference: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [SDD](sdd.md) · [SAD](sad.md) · [Data model](data-model.md) · [Security](security.md) · [Test plan](test-plan.md) · [Grounding](grounding.md)

---

> **As-built rule.** The machine-readable contract (`[OPENAPI_OR_SCHEMA_PATH]`) and the code are the authority. This file is the human index. Never document an endpoint, field, or error code you have not found in code or the contract. Do not hand-edit generated types.
>
> **No API in this project?** Replace this file's body with `Not applicable — [reason]`.

---

## 1. Conventions

| Topic | Rule |
|---|---|
| Base URL (no secrets) | `[BASE_URL_PATTERN]` per environment ([`ops.md`](ops.md) §1) |
| Versioning | [PATH / HEADER / none] |
| Auth | [SCHEME]; see [`security.md`](security.md) §5 |
| Content type | [e.g., `application/json`] |
| Idempotency | [KEY header and which endpoints require it] |
| Pagination | [STYLE] |
| Rate limits | **TBD** unless set in code |
| Error envelope | `{ "code": "...", "message": "...", "correlationId": "..." }` [adjust to code] |
| Timestamps / numbers | [FORMAT; exact-value numbers as [STRING or INTEGER]] |

## 2. Endpoint Index

| ID | Method | Path | Role | Purpose | Status | Idempotent | Tests |
|---|---|---|---|---|---|:---:|---|
| API-01 | [METHOD] | `[PATH]` | [ROLE] | [PURPOSE] | ✅ / 🟡 / ⬜ | [Y/N] | [TEST_IDS] |

## 3. Reference Endpoint

Documented in full as the pattern every endpoint follows. Copy for others.

### API-01 — [NAME]

**Request** — `[METHOD] [PATH]`

```json
{
  "[FIELD_1]": "[TYPE and meaning]",
  "[FIELD_2]": "[TYPE and meaning]"
}
```

**Server sequence**

1. Authenticate; check role [ROLE].
2. Validate input; reject unsafe or malformed values with `[ERROR_CODE]`.
3. [BUSINESS_RULE_CHECK]
4. [PERSISTENCE_STEP]
5. Return the response.

**Response `[STATUS]`**

```json
{
  "[RESPONSE_FIELD_1]": "[TYPE]",
  "[RESPONSE_FIELD_2]": "[TYPE]"
}
```

**Errors:** see §4.

## 4. Error Catalog

| Code | HTTP | Meaning | Client action |
|---|---:|---|---|
| `[ERROR_CODE]` | [STATUS] | [MEANING] | [ACTION] |

## 5. Events and Webhooks

[None / table: Event · Producer · Consumer · Payload · Delivery guarantee · Status]

## 6. External APIs Consumed

| Service | Version | Used for | Auth | Docs and pinned version |
|---|---|---|---|---|
| [SERVICE] | [VERSION] | [USE] | [AUTH] | [`evidence.md`](evidence.md) §5 |

## 7. Change Policy

Breaking changes: [POLICY, e.g., new version path, deprecation notice period TBD]. Contract tests ([`test-plan.md`](test-plan.md) §1) guard shared schemas.

---

## Self-Check

- [ ] Every row in §2 exists in code or the contract
- [ ] Error codes match the code
- [ ] ✅ endpoints have a test ID
- [ ] No secret or real credential appears in any example
