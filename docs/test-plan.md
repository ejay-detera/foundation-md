# Test Plan: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [PRD](prd.md) · [BRD](brd.md) · [Sprint](sprint.md) · [Build](build.md) · [Security](security.md) · [Grounding](grounding.md)

---

> **Evidence rule.** A test is "passing" only with a command, a last-run date, and an actual result. A requirement with no test is ⬜ or 🟡 in [`flow.md`](flow.md), never ✅.
>
> **No invented coverage numbers.** Targets stay `TBD` until a baseline is measured. Never weaken a test to make it pass.

---

## 1. Test Levels

Mark a level `N/A — reason` if it does not apply.

| Level | Purpose | Tool | Command | In CI |
|---|---|---|---|:---:|
| Static (lint, types) | Catch defects without running | [TOOLS] | `[LINT_COMMAND]`, `[TYPE_CHECK_COMMAND]` | [Y/N] |
| Unit | Logic in isolation | [RUNNER] | `[UNIT_TEST_COMMAND]` | [Y/N] |
| Integration | Real dependencies (DB, services) | [RUNNER] | `[INTEGRATION_TEST_COMMAND]` | [Y/N] |
| Contract | API and shared schemas ([`api.md`](api.md)) | [TOOL] | `[CONTRACT_COMMAND]` | [Y/N] |
| Property / invariant | Rules that hold for all inputs | [TOOL] | `[PROPERTY_TEST_COMMAND]` | [Y/N] |
| End-to-end | Real user journeys | [TOOL] | `[E2E_COMMAND]` | [Y/N] |
| Security | Threats in [`security.md`](security.md) §4 | [TOOLS] | `[SECURITY_COMMAND]` | [Y/N] |
| Performance | SLOs in [`sad.md`](sad.md) §4.1 | [TOOL] | `[PERF_COMMAND]` | [Y/N] |
| Accessibility | [`dsd.md`](dsd.md) §7 | [TOOLS + manual] | `[A11Y_COMMAND]` | [Y/N] |

Runners excluded by decision: [EXCLUDED_RUNNERS or none]. Adding one needs an ADR.

## 2. Environments and Data

Tests never touch production and never use real personal data. Seed commands state their target environment. Local seed and reset: [`build.md`](build.md) §4.

## 3. Traceability Matrix

Every requirement traces to at least one test. Gaps stay visible.

| Requirement (BR / US / story) | Acceptance criterion | Test ID | Level | Status | Last run | Command |
|---|---|---|---|---|---|---|
| BR-01 / US-01 / [PREFIX]-01 | [CRITERION] | T-001 | [LEVEL] | Passing / Failing / Not written / Manual | [DATE] | `[COMMAND]` |
| BR-02 / US-02 / [PREFIX]-02 | [CRITERION] | — | — | **Not written** | — | — |

Each threat in [`security.md`](security.md) §4 marked ✅ lists a test ID here.

## 4. Coverage

| Metric | Target | Baseline |
|---|---|---|
| Line / branch coverage | **TBD** | Not measured |
| Requirements with a test (§3) | **TBD** | [COUNT from §3] |

Publish no target until a baseline exists.

## 5. Quality Gates

**Per story** (also [`build.md`](build.md) §6)

- [ ] All acceptance criteria in [`sprint.md`](sprint.md) met
- [ ] New logic has tests at the right level
- [ ] §3 updated
- [ ] Lint and type check clean; no new `any`
- [ ] Status docs updated in the same change

**Per release**

- [ ] `[VALIDATE_COMMAND]` passes
- [ ] `[RELEASE_CHECK_COMMAND]` passes
- [ ] No open Sev-1 or Sev-2 defect
- [ ] Manual checklist (§6) run and recorded
- [ ] [`security.md`](security.md) §9 reviewed
- [ ] Rollback verified ([`ops.md`](ops.md) §3)

## 6. Manual Checklist

| # | Scenario | Roles | Expected | Result | Date | Tester |
|---:|---|---|---|---|---|---|
| 1 | [CORE_JOURNEY_END_TO_END] | [ROLES] | [EXPECTED] | | | |
| 2 | [ERROR_AND_RECOVERY_PATH] | [ROLES] | [EXPECTED] | | | |
| 3 | [PERMISSION_BOUNDARY_ATTEMPT] | [ROLES] | Denied | | | |
| 4 | UI craft & anti-slop check ([`dsd.md`](dsd.md) §1.1, §6–7: loading states, contrast, `tabular-nums`, concentric radii, reduced-motion, no filler badges/embellishments) | [ROLES] | Pass | | | |

## 7. Defect Severity

| Severity | Definition | Response |
|---|---|---|
| Sev-1 | Data loss, breach, or core flow unusable | Stop release; fix now |
| Sev-2 | Major feature broken, no workaround | Fix before release |
| Sev-3 | Degraded, workaround exists | Schedule |
| Sev-4 | Cosmetic | Backlog |

Tracker: [TRACKER]. Unresolved defects: [`build.md`](build.md) §8.

## 8. Known Test Gaps

| Gap | Risk | Plan |
|---|---|---|
| [GAP_1] | [RISK] | [ACTION or TBD] |

---

## Self-Check

- [ ] Every §1 command ran on a clean checkout
- [ ] Every "Passing" row has a date and command
- [ ] Every Must story has a test or a listed gap
- [ ] No coverage figure without a measured baseline
