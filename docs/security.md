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
| Risk tier & verification depth | [Low / Medium / High — based on exposure & data sensitivity; rationale] |
| In scope | [COMPONENTS, ROLES, ENVIRONMENTS] |
| Out of scope / excluded | [EXCLUDED — requires reason & reviewer for high-risk exclusions] |
| Regulatory drivers | [Not stated / LIST]. Compliance is intent, not attestation ([`brd.md`](brd.md) §10.1) |

Reference baseline (candidate checklist, not proof of compliance): [OWASP ASVS](https://asvs.owasp.org/) — record selected level and version in [`evidence.md`](evidence.md) §5 when used.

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

## 4. Threat Model and Control Register

Likelihood and impact are team judgment, not measurement. Do not delete mitigated rows.

| Threat ID | Threat (STRIDE / abuse case) | Asset | Boundary | L / I | Control ID & requirement | Enforcement location | Owner | Status | Verified (method, rev, date) | Remaining risk |
|---|---|---|---|---|---|---|---|---|---|---|
| TH-01 | [Spoofing / Tampering / Repudiation / Info disclosure / DoS / Elevation / Abuse]: [THREAT] | [ASSET] | [BOUNDARY] | [L/M/H] / [L/M/H] | `SEC-01`: [CONTROL] | [PATH / POLICY] | [OWNER] | ✅ / 🟡 / ⬜ / ❓ | [TEST_ID / SCAN · REV · DATE] | [RESIDUAL_RISK] |

## 5. Authentication and Authorization

| Topic | Decision | Status |
|---|---|---|
| Authentication methods | [METHODS, enumeration defenses, credential checks] | [STATUS] |
| Session / token lifetime | TBD (expiry, rotation, revocation, logout). Do not invent values | ⬜ |
| MFA / step-up | [REQUIREMENT for sensitive actions] | [STATUS] |
| Account recovery | [PROCESS] | [STATUS] |

**Permission matrix.** Roles (human + service identities) come from [`glossary.md`](glossary.md) §2. Use **`Allow`**, **`Deny`**, or **`Conditional`** in cells—never `✅`—and keep implementation/test verification separate.

| Action / resource | [ROLE_1] | [ROLE_2] | [SERVICE_IDENTITY] | Anonymous | Object / tenant / field scope | Enforced at | Verified by |
|---|:---:|:---:|:---:|:---:|---|---|---|
| [ACTION_1] | Allow | Conditional | Deny | Deny | Owner + `[TENANT_COL]`; exclude `[RESTRICTED_FIELDS]` | [DB policy / API] | [NEG_TEST_ID] |

Enforce deny-by-default authorization (action, object ownership, tenant isolation, readable/writable fields) server-side or in the data layer across list, search, export, bulk, file, job, cache, and admin paths. Client checks are UX only.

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
| Encryption in transit | [WHERE: TLS + HSTS] | [STATUS] |
| Encryption at rest & key ownership | [WHERE] | [STATUS] |
| Browser / transport controls (CSRF, explicit CORS origins, headers, safe redirects) | [WHERE] | [STATUS] |
| Schema validation of all inputs + third-party responses; reject unknown fields | [WHERE] | [STATUS] |
| Outbound / SSRF controls (permitted destinations/schemes, block private/metadata IPs, redirect/size bounds) | [WHERE or N/A] | [STATUS] |
| Uploads & generated files (auth, size/type, safe filenames, storage isolation, archive/expiry) | [WHERE or N/A] | [STATUS] |
| Rate limiting & per-principal/tenant abuse bounds (limits TBD until validated) | [WHERE] | [STATUS] |
| Log redaction & audit trail (actor, action, resource, outcome, correlation; no secrets/PII) | [WHERE] | [STATUS] |
| Supply chain: lockfile integrity, install/build script review, `[AUDIT_COMMAND]`, vulnerability triage | [WHERE] | [STATUS, last run REV/DATE or never] |
| New dependencies recorded in [`evidence.md`](evidence.md) §5 | [PROCESS] | [STATUS] |

**Vulnerability reporting & exception gates:**
- Triage channel & owner: [SECURITY_CONTACT_OR_CHANNEL] / [OWNER]. Never publish exploit details or secrets in tickets.
- **Non-waivable release blockers:** known credential exposure, unauthorized cross-user/tenant data access, or failing integrity controls.
- **Exceptions:** require an authorized human owner (never an agent), rationale, compensating controls, expiry date, and tracked remediation.

## 8. Optional Modules

- AI/LLM component: add its threats from [`modules/ai-component.md`](modules/ai-component.md).
- Value-moving or key-custody system: add key-handling invariants from [`modules/payments-ledger.md`](modules/payments-ledger.md).
- Mobile client: add device-storage and biometric controls from [`modules/mobile-client.md`](modules/mobile-client.md).

## 9. Review Status and Re-Verify Triggers

**Keep review history**—append dated outcomes rather than deleting rows. A clean scan does not prove overall security. Any change to auth boundaries, dependencies, data classification, external providers, or topology—or passing the re-verify date—reopens verification for affected controls.

| Review | Status | Env / Rev | Date | Reviewer | Record / Findings | Re-verify trigger |
|---|---|---|---|---|---|---|
| Threat model review | ⬜ Outstanding | — | — | — | — | Auth / boundary change |
| Dependency & supply-chain audit | ⬜ Outstanding | — | — | — | — | Lockfile change / [CADENCE] |
| Authorization & negative tests | ⬜ Outstanding | — | — | — | — | Endpoint / policy change |
| Penetration test | ⬜ Outstanding | — | — | — | — | External exposure |
| Privacy & retention review | ⬜ Outstanding | — | — | — | — | New PII / provider |
| Legal / regulatory review | ⬜ Outstanding | — | — | Counsel not engaged | — | Pre-commercial / Pilot |

## 10. Open Security Decisions

| # | Decision | Owner | Blocks | ADR |
|---|---|---|---|---|
| 1 | [DECISION] | [OWNER] | [BLOCKED_ITEM] | [ADR-NNNN or —] |

---

## Self-Check

- [ ] No "secure", "compliant", or "certified" claim appears
- [ ] Every ✅ control names a test, scan, or review (with env, rev, date)
- [ ] Permission matrix uses `Allow`/`Deny`/`Conditional` (never `✅`), matches glossary roles + service identities, and maps negative tests
- [ ] No secret value appears
- [ ] Threat IDs (`TH-NN`) and Control IDs (`SEC-NN`) match [`test-plan.md`](test-plan.md) §3
