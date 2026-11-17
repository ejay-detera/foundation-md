# Test Plan: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [PRD](prd.md) · [BRD](brd.md) · [Sprint](sprint.md) · [Build](build.md) · [Security](security.md) · [Grounding](grounding.md)

---

> **Evidence rule.** A test is "passing" only with a command, environment, revision/working-tree state, last-run date, and an actual exit/output result. A requirement with no test is `⬜`, `🟡`, or `❓` in [`flow.md`](flow.md), never `✅`. Keep template checks (`node scripts/check-docs.mjs --mode=template`) separate from project application tests.
>
> **No invented coverage numbers.** Targets stay `TBD` until a baseline is measured. Never weaken a test or write test theater (mirroring code, happy-path-only mocks, unreviewed snapshots) to make it pass.

---

## 1. Test Levels

Mark a level `N/A — reason` if it does not apply.

| Level | Purpose | Tool | Command | In CI |
|---|---|---|---|:---:|
| Static (lint, types) | Catch defects without running | [TOOLS] | `[LINT_COMMAND]`, `[TYPE_CHECK_COMMAND]` | [Y/N] |
| Unit | Logic in isolation | [RUNNER] | `[UNIT_TEST_COMMAND]` | [Y/N] |
| Integration | Real dependencies (DB, services) | [RUNNER] | `[INTEGRATION_TEST_COMMAND]` | [Y/N] |
| Contract | API and shared schemas ([`api.md`](api.md)) | [TOOL] | `[CONTRACT_COMMAND]` | [Y/N] |
| Property / invariant | Rules & numeric/idempotency bounds ([`data-model.md`](data-model.md) §5) | [TOOL] | `[PROPERTY_TEST_COMMAND]` | [Y/N] |
| End-to-end & DOM craft | Real journeys + negative auth + automated DOM anti-slop checks ([`dsd.md`](dsd.md) §1.1) | [TOOL] | `[E2E_COMMAND]` | [Y/N] |
| Security & auth negative | Cross-tenant/owner/field denial, replay, SSRF ([`security.md`](security.md) §4–5) | [TOOLS] | `[SECURITY_COMMAND]` | [Y/N] |
| Performance | SLOs in [`sad.md`](sad.md) §4.1 | [TOOL] | `[PERF_COMMAND]` | [Y/N] |
| Accessibility | Keyboard, focus, contrast, reflow, reduced motion ([`dsd.md`](dsd.md) §7) | [TOOLS + manual] | `[A11Y_COMMAND]` | [Y/N] |
| Doc integrity (template/project) | Links, balanced fences, status/placeholder rules | `scripts/check-docs.mjs` | `node scripts/check-docs.mjs --mode=project` | [Y/N] |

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

- [ ] Story meets Definition of Ready ([`sprint.md`](sprint.md) §1)
- [ ] All acceptance criteria (including invalid input, denial, and error states) pass at a public test boundary
- [ ] New logic/bug fix has behavioral TDD tests (failing before fix, passing after)
- [ ] §3 updated with exact command, env, rev, date, and exit status
- [ ] Lint and type check clean; no new `any`
- [ ] Status docs updated in the same change

**Per release (by lifecycle stage: Concept / Build / Pilot / Production)**

- [ ] `[VALIDATE_COMMAND]` passes
- [ ] `[RELEASE_CHECK_COMMAND]` passes
- [ ] No open Sev-1 or Sev-2 defect
- [ ] Manual checklist (§6) run and recorded
- [ ] [`security.md`](security.md) §9 reviewed
- [ ] Rollback verified ([`ops.md`](ops.md) §3)

## 6. Visual Review, Automated DOM Checks & Manual Checklist

Where UI exists, automated DOM/style assertions complement manual visual review across compact and wide viewports—never mark UI done on compilation or a happy-path screenshot alone:

- **Automated DOM anti-slop assertions (when E2E/Playwright runs):** fail on `backdrop-filter: blur` on non-allowlisted card surfaces, `-webkit-background-clip: text` gradients, numeric tables/amounts missing `tabular-nums`, interactive targets `< 44×44` platform units, and unicode emoji inside icon slots.

| # | Scenario / Surface (Route · Viewport · Theme · Rev) | Roles | Expected | Findings & Result | Date | Tester |
|---:|---|---|---|---|---|---|
| 1 | [CORE_JOURNEY_END_TO_END] | [ROLES] | [EXPECTED] | | | |
| 2 | [ERROR_AND_RECOVERY_PATH] | [ROLES] | [EXPECTED] | | | |
| 3 | [PERMISSION_BOUNDARY_ATTEMPT] | [ROLES] | Denied (no leakage/write) | | | |
| 4 | UI craft, full state matrix & accessibility ([`dsd.md`](dsd.md) §1.1, §4.4, §6–7: loading/empty/error states, contrast, `tabular-nums`, concentric radii, keyboard/focus, reduced-motion, no filler badges/embellishments) | [ROLES] | Pass at compact + wide viewports | | | |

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
