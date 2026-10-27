# Security Document: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [SAD](sad.md) · [Data model](data-model.md) · [API](api.md) · [Ops](ops.md) · [Test plan](test-plan.md) · [Grounding](grounding.md)

---

> **Posture rule.** This document lists controls and how each was verified. It never says the system "is secure". A control is ✅ only when a test, scan, or review is named. Reviews that have not happened stay listed in §9.
>
> **No secret values** here, in client-bundled variables, in logs, or in chat. Names only.

---

## 1. Scope

| Item | Value |
|---|---|
| Lifecycle stage | [Concept / Build / Pilot / Production] |
| In scope | [COMPONENTS_AND_ENVIRONMENTS] |
| Out of scope | [EXCLUDED] |
| Regulatory drivers | [Not stated / LIST]. Compliance is intent, not attestation ([`brd.md`](brd.md) §10.1) |

## 2. Assets and Data Classification

| Asset | Classification (Secret / Restricted / Internal / Public) | Stored in | Owner | Retention |
|---|---|---|---|---|
| [ASSET_1] | [CLASS] | [LOCATION] | [OWNER] | [TBD or [`data-model.md`](data-model.md) §7] |

## 3. Trust Boundaries

| Boundary | Crossing mechanism | Verified at the crossing |
|---|---|---|
| Client → API | [MECHANISM] | [CHECKS] |
| API → Data store | [MECHANISM] | [CHECKS] |
| System → [EXTERNAL_SERVICE] | [MECHANISM] | [CHECKS] |

**Load-bearing trust decision:** [WHERE_TRUST_IS_PLACED]. See [`sad.md`](sad.md) §1.2.

## 4. Threat Model

Likelihood and impact are team judgment, not measurement. Do not delete mitigated rows.

| ID | Threat (STRIDE category) | Asset | Boundary | L / I | Mitigation | Status | Verified by |
|---|---|---|---|---|---|---|---|
| T-01 | [Spoofing / Tampering / Repudiation / Info disclosure / DoS / Elevation]: [THREAT] | [ASSET] | [BOUNDARY] | [L/M/H] / [L/M/H] | [CONTROL] | ✅ / 🟡 / ⬜ | [TEST_ID or REVIEW] |

## 5. Authentication and Authorization

| Topic | Decision | Status |
|---|---|---|
| Authentication methods | [METHODS] | [STATUS] |
| Session / token lifetime | TBD. Do not invent a value | ⬜ |
| MFA / step-up | [REQUIREMENT] | [STATUS] |
| Account recovery | [PROCESS] | [STATUS] |

**Permission matrix.** Roles come from [`glossary.md`](glossary.md) §2.

| Action / resource | [ROLE_1] | [ROLE_2] | Anonymous | Enforced at |
|---|:---:|:---:|:---:|---|
| [ACTION_1] | ✅ | — | — | [DB policy / API / client] |

Enforce authorization server-side or in the data layer. Client checks are UX only.

## 6. Secrets

- Secrets live in [SECRET_STORE]. Local secrets live in git-ignored `[LOCAL_SECRET_FILE]`.
- Never place a secret in a client-bundled variable (`[CLIENT_PUBLIC_VAR_PREFIX]*`).
- Rotation policy: TBD. Compromise procedure: [`ops.md`](ops.md) §7.

| Secret (name only) | Purpose | Stored in | Last rotated | Owner |
|---|---|---|---|---|
| `[SECRET_NAME]` | [PURPOSE] | [STORE] | [DATE or never] | [OWNER] |

## 7. Data Protection, Input Validation, Supply Chain

| Control | Where applied | Status |
|---|---|---|
| Encryption in transit | [WHERE] | [STATUS] |
| Encryption at rest | [WHERE] | [STATUS] |
| Schema validation of all inputs; reject, do not coerce | [WHERE] | [STATUS] |
| Rate limiting (limits TBD) | [WHERE] | [STATUS] |
| Log redaction | [WHERE] | [STATUS] |
| Lockfile committed; `[AUDIT_COMMAND]` run | [WHERE] | [STATUS, last run DATE or never] |
| New dependencies recorded in [`evidence.md`](evidence.md) §5 | [PROCESS] | [STATUS] |

## 8. Optional Modules

- AI/LLM component: add its threats from [`modules/ai-component.md`](modules/ai-component.md).
- Value-moving or key-custody system: add key-handling invariants from [`modules/payments-ledger.md`](modules/payments-ledger.md).
- Mobile client: add device-storage and biometric controls from [`modules/mobile-client.md`](modules/mobile-client.md).

## 9. Review Status

Remove a row only when a dated record exists.

| Review | Status | Date | Reviewer | Record |
|---|---|---|---|---|
| Threat model review | ⬜ Outstanding | — | — | — |
| Dependency audit | ⬜ Outstanding | — | — | — |
| Penetration test | ⬜ Outstanding | — | — | — |
| Privacy review | ⬜ Outstanding | — | — | — |
| Legal / regulatory review | ⬜ Outstanding | — | Counsel not engaged | — |

## 10. Open Security Decisions

| # | Decision | Owner | Blocks | ADR |
|---|---|---|---|---|
| 1 | [DECISION] | [OWNER] | [BLOCKED_ITEM] | [ADR-NNNN or —] |

---

## Self-Check

- [ ] No "secure", "compliant", or "certified" claim appears
- [ ] Every ✅ control names a test, scan, or review
- [ ] Permission matrix matches the glossary roles and the code
- [ ] No secret value appears
- [ ] Threat IDs cited by tests exist in §4
