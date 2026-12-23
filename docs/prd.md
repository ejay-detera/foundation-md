# PRD & Verifiable Feature Map: [PROJECT_NAME]

**Updated:** [DATE] · **Owner:** [TEAM_NAME] · **Source of truth:** [`foundation.md`](foundation.md)

> **Two jobs, one lean file:** defines *what* the system does (features, stories, error paths) and gives coding agents a **Verifiable Feature Map**—where each feature enters the system and how to exercise it at runtime. Status marks: `verified` (backed by named test/check), `partial` (explain what is missing/mocked), `planned` (no code), `unassessed` (not yet inspected), `cut` (out of scope).

## 1. Feature Map

| ID | Feature | Priority | Status | Entry Point (route / command / handler) | Runtime Verification (test / CLI / browser check) |
|---|---|---|---|---|---|
| F-01 | [FEATURE_1] | Must | [planned / partial / verified / unassessed] | `[ROUTE_OR_ENTRY_1]` | `[TEST_CMD_OR_LIVE_CHECK_1]` |
| F-02 | [FEATURE_2] | Must | [planned / partial / verified / unassessed] | `[ROUTE_OR_ENTRY_2]` | `[TEST_CMD_OR_LIVE_CHECK_2]` |
| F-03 | [FEATURE_3] | Should | [planned / partial / verified / unassessed] | `[ROUTE_OR_ENTRY_3]` | `[TEST_CMD_OR_LIVE_CHECK_3]` |
| F-04 | [OUT_OF_SCOPE_FEATURE] | — | cut | — | [REASON] |

## 2. User Stories & Acceptance Criteria

Every story requires at least one **happy-path** criterion and one **error/failure-path** criterion (invalid input, auth denial, timeout, empty state, or conflict).

### F-01 — [FEATURE_1_NAME]

> As a **[ROLE]**, I want [ACTION] so that [OUTCOME].

- **Happy path:** Given [PRECONDITION], when [ACTION], then [EXPECTED_RESULT].
- **Error / edge path:** Given [INVALID_INPUT_OR_FAILURE], when [ACTION], then [EXPLICIT_ERROR_AND_RECOVERY_BEHAVIOR].
- **Error states required:** [e.g., validation message, 401/403 denial, loading + retry UI, actionable server error code].
- **Negative test:** `[TEST_FILE_OR_ID]`

### F-02 — [FEATURE_2_NAME]

> As a **[ROLE]**, I want [ACTION] so that [OUTCOME].

- **Happy path:** Given [PRECONDITION], when [ACTION], then [EXPECTED_RESULT].
- **Error / edge path:** Given [INVALID_INPUT_OR_FAILURE], when [ACTION], then [EXPLICIT_ERROR_AND_RECOVERY_BEHAVIOR].
- **Error states required:** [e.g., conflict/duplicate handling, timeout fallback, empty state].
- **Negative test:** `[TEST_FILE_OR_ID]`

## 3. Personas & Roles

| Role | Job to be done | Access summary (canonical: [`security.md`](security.md)) |
|---|---|---|
| [ROLE_1] | [JOB_1] | [ACCESS_1] |
| [ROLE_2] | [JOB_2] | [ACCESS_2] |

## 4. Creative Scope & Non-Goals

- **Explore freely:** UX polish, interaction speed, cleaner abstractions, and stronger error recovery within the boundaries in [`foundation.md`](foundation.md) §2 and accepted [ADRs](adr/README.md).
- **Complex/net-new feature?** Draft a short execution spec under `docs/specs/<feature>.md` (copy template from `extras/spec-template.md` if needed) before coding, and prune or archive it once shipped.
- **Explicit v1 non-goals:** [`foundation.md`](foundation.md) §2.
