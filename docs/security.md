# Security: [PROJECT_NAME]

**Updated:** [DATE] · **Risk tier:** `[Low / Medium / High]` · **Owner:** [TEAM_NAME] · **Source of truth:** [`foundation.md`](foundation.md)

> Lists concrete controls and verification status. Never claim the system "is secure" or "compliant". A control is `verified` only when a named test, scan, or dated review exists. **No secret values anywhere in docs, git, logs, or chat.**

## 1. Trust Boundaries & Load-Bearing Rules

| Boundary | Enforcement mechanism | Verified by |
|---|---|---|
| Client → API / Backend | [e.g., session/JWT verification + schema validation] | [TEST_OR_UNVERIFIED] |
| Backend → Data store | [e.g., parameterized queries, RLS / tenant scoping] | [TEST_OR_UNVERIFIED] |
| System → External service | [e.g., timeouts, webhook signature/replay check] | [TEST_OR_UNVERIFIED] |

## 2. Assets & Data Classification

| Asset | Class (`Secret / Restricted / Internal / Public`) | Stored in | Retention |
|---|---|---|---|
| [ASSET_1] | [CLASS] | [LOCATION] | [TBD_OR_POLICY] |

## 3. Authorization Matrix

Deny by default server-side / in the data layer across list, search, export, bulk, file, job, cache, and admin paths. Client checks are UX only. Use `Allow` / `Deny` / `Conditional` (never checkmarks).

| Action / Resource | [ROLE_1] | [ROLE_2] | Anonymous | Scope / constraint | Negative test |
|---|:---:|:---:|:---:|---|---|
| [ACTION_1] | Allow | Conditional | Deny | Owner / tenant + excluded fields | `[TEST_ID_OR_TBD]` |

## 4. Secrets, Inputs & Supply Chain

- **Secrets:** live in `[SECRET_STORE]` (local: git-ignored `[LOCAL_ENV_FILE]`). Never place secrets in client-bundled vars (`[CLIENT_PUBLIC_VAR_PREFIX]*`). Rotation policy: `[TBD_OR_POLICY]`.
- **Input & transport:** validate all external inputs and third-party responses with strict schemas (reject unknown fields); enforce CSRF/CORS/security headers and safe redirects where web-facing.
- **Abuse & SSRF:** rate limits per principal/tenant (`[TBD_OR_CONFIG]`); restrict outbound destinations/schemes if fetching user-supplied URLs.
- **Logging:** redact tokens, passwords, and PII from logs and error responses.
- **Supply chain:** commit lockfiles, run `[AUDIT_COMMAND]`, review new dependencies (source, maintenance, permissions) before adding.

## 5. High-Risk Change Gate & Review Status

PRs touching **auth, authorization, secrets, payment/custody boundaries, or destructive DB migrations** always pause for human review—even when targeting `staging` ([`git-workflow.md`](git-workflow.md)).

| Review | Status | Reviewer / Date / Evidence |
|---|---|---|
| Threat model / authz review | `[Unreviewed / Reviewed]` | [DATE_OR_TBD] |
| Dependency audit (`[AUDIT_COMMAND]`) | `[Not run / Passed]` | [DATE_OR_TBD] |
| Secrets scan | `[Not run / Passed]` | [DATE_OR_TBD] |
| Legal / privacy review (if PII/regulated) | `[Outstanding / N/A]` | [DATE_OR_TBD] |

**Non-waivable release blockers:** exposed credentials, cross-user/tenant data access, or broken integrity checks. Exceptions require a named human owner, rationale, expiry date, and tracked remediation.
