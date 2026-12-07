# Build Guide: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [SAD](sad.md) · [SDD](sdd.md) · [Flow](flow.md) · [Test plan](test-plan.md) · [Ops](ops.md) · [Security](security.md) · [Evidence](evidence.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is canonical. Resolve conflicts there first, then propagate.
>
> **As-built.** This file records the real setup, commands, guardrails, and known issues. Run every command on a clean checkout before listing it. Do not document intent as reality. See [`grounding.md`](grounding.md).

---

## 1. Prerequisites

Versions come from the lockfile or tool output, not memory. Mirror them in [`evidence.md`](evidence.md) §5.

| Tool | Version | Purpose |
|---|---|---|
| [TOOL_1] | [VERSION_RANGE] | [PURPOSE] |

## 2. Initial Setup

```bash
git clone [REPO_URL]
cd [PROJECT_DIR]
[INSTALL_COMMAND]
cp [ENV_TEMPLATE] [ENV_FILE]
# [ENV_EDIT_INSTRUCTIONS]
```

## 3. Environment Variables

Names and purpose only. **Never a value.**

**Client** (`[CLIENT_ENV_FILE]`). Inlined at build time and visible to anyone with the build. Never put a secret here.

| Variable | Purpose | Required for |
|---|---|---|
| `[CLIENT_VAR_1]` | [PURPOSE] | [ENVIRONMENTS or FEATURE] |

**Backend secrets** (git-ignored `[BACKEND_ENV_FILE]`)

| Variable | Purpose | Notes |
|---|---|---|
| `[SECRET_1]` | [PURPOSE] | [NOTES] |

## 4. Local Development

```bash
[START_BACKEND_COMMAND]
[START_CLIENT_COMMAND]
```

**Seed and verify**

```bash
[SEED_COMMAND]
[VERIFY_COMMAND]
```

**Every seed and verification script defaults to the local target.** Confirm the target before running. Running against a hosted environment writes there.

## 5. Running the App

```bash
[RUN_COMMAND_PER_PLATFORM]
```

**Demo / seed accounts** (local/non-production only; **never store credential values or passwords in repository docs**—reference local seed script or git-ignored `[LOCAL_SECRET_FILE]`):

| Role | Identifier / email | Credential source |
|---|---|---|
| [ROLE_1] | [EMAIL_OR_USERNAME] | `[SEED_SCRIPT_OR_LOCAL_ENV_VAR]` |

## 6. Validation

Run applicable checks before every pull request. Mark inapplicable commands `N/A — [REASON]`. Report **actual** exit status, environment, and revision; never report unexecuted placeholder commands or unavailable tools as passing.

```bash
[LINT_COMMAND]
[TYPE_CHECK_COMMAND]
[UNIT_TEST_COMMAND]
[INTEGRATION_TEST_COMMAND]
[VALIDATE_COMMAND]
```

### Definition of Done

- [ ] Every acceptance criterion in [`sprint.md`](sprint.md) is met
- [ ] UI changes comply with [`dsd.md`](dsd.md) §1.1 anti-slop rules and Self-Check (loading states, contrast, `tabular-nums`, consistent icons, no filler badges or banned embellishments)
- [ ] Lint, type check, and tests pass; no new `any`
- [ ] Tests exist per [`test-plan.md`](test-plan.md) §5
- [ ] [`flow.md`](flow.md) status updated in the same change
- [ ] Product-fact changes propagated to [`foundation.md`](foundation.md)
- [ ] New dependencies and versions recorded in [`evidence.md`](evidence.md) §5

## 7. External Service Bootstrap

[One-time, order-dependent setup for any external service. Delete if none.]

```bash
[BOOTSTRAP_COMMAND_1]
[BOOTSTRAP_COMMAND_2]
[VERIFY_COMMAND]
```

| Variable set afterward | Where its value comes from |
|---|---|
| `[VAR]` | [SOURCE] |

## 8. Known Issues and Drift

Honest list. Remove an item only when resolved.

| # | Issue or doc drift | Impact | Status |
|---|---|---|---|
| 1 | [ISSUE] | [IMPACT] | ⚠️ Open |
| 2 | [ISSUE] | [IMPACT] | ✅ Resolved [DATE] |

## 9. Code Patterns and Economy

Reuse order: **existing project code → platform/standard library → installed dependency → smallest justified new implementation**. Check `[SERVICES_PATH]`, `[HOOKS_OR_STATE_PATH]`, `[TYPES_OR_CONTRACTS_PATH]`, `[SHARED_UI_PATH]`, and `[BACKEND_SHARED_PATH]` before writing new code.

- **Cohesion & module boundaries:** Treat large files as a review trigger for responsibility, state ownership, and independent testability—not a blind line-count quota that splits code into thin wrapper files.
- **Types & failure paths:** Keep types close to their owner; share stable contracts that have real consumers. Never add caches, retries, parallelism, or silent fallback values without explicit consistency/failure handling.
- **Shortcuts ledger:** Record justified shortcuts with owner, limit, and upgrade trigger (`shortcut:` comment or §8). Never defer trust-boundary validation, security, data-loss protection, or accessibility.

**Add a feature end to end** (adapt paths to the chosen framework)

1. Domain contracts/types in `[TYPES_OR_CONTRACTS_PATH]`.
2. Data access / service logic in `[SERVICES_PATH]`.
3. Async, loading, and error states in `[STATE_OR_CONTROLLER_PATH]`.
4. UI/handler composes sub-units cleanly (`dsd.md` §4.1).
5. Backend/API change: [`api.md`](api.md) updated and negative/auth tests added.
6. Test at the right level; update [`test-plan.md`](test-plan.md) §3.

**Add a database invariant** (write `N/A — no database` if none)

1. Migration in `[MIGRATIONS_PATH]/`.
2. Verify with `[MIGRATION_TEST_COMMAND]`.
3. Update [`data-model.md`](data-model.md) §5 (including indexes and RLS/access checks).

Active modules add patterns here: [`modules/`](modules/). Example: [`payments-ledger.md`](modules/payments-ledger.md) §3.

## 10. Scripts

```bash
[SCRIPT_1]   # [DESCRIPTION]
[SCRIPT_2]   # [DESCRIPTION]
```

## 11. Build and Deployment

```bash
[DEV_BUILD_COMMAND]
[PREVIEW_BUILD_COMMAND]
[RELEASE_CHECK_COMMAND]
[PRODUCTION_BUILD_COMMAND]
```

**Run `[RELEASE_CHECK_COMMAND]` before any production build.** Production operations: [`ops.md`](ops.md).

## 12. Safety Rules

Project-specific, non-negotiable. Detail lives in [`security.md`](security.md).

- [SAFETY_RULE_1]
- [SAFETY_RULE_2]

## 13. Hosted Non-Production Environment

A hosted **[ENVIRONMENT_TYPE: demo / staging]** environment [exists / does not exist] as of [DATE]. This is not production.

| Item | Status | Verified |
|---|---|---|
| [HOSTED_ITEM_1] | [STATUS] | [DATE and how: introspection, not grep] |
| Monitoring and alerting | ❌ Does not exist | [DATE] |
| Production deployment | ❌ Does not exist | [DATE] |

**Credentials** live in git-ignored `[HOSTED_ENV_FILE]`. Load with `[LOAD_COMMAND]`; clear with `[CLEAR_COMMAND]`. Never paste them into a command line, a commit, or a chat message.

**Irreversible commands:** `[DANGEROUS_COMMAND]`. Ask before running.

**Pre-demo checklist**

- [ ] Load hosted credentials; verify connectivity with `[VERIFY_COMMAND]`
- [ ] Log in with each demo account and reach its first screen
- [ ] Run the core flow end to end
- [ ] Clear hosted credentials afterward

## 14. Git Rules

Inspect freely read-only (`git status`, `git log`, `git diff`). Never commit, amend, or push without explicit permission. See [`git-workflow.md`](git-workflow.md) for automated branch/PR-to-`[STAGING_BRANCH]` flow and the human-gated `[MAIN_BRANCH]` promotion step.

---

## Self-Check

- [ ] Prerequisites are versioned
- [ ] Every command ran on a clean checkout
- [ ] Known issues include impact
- [ ] Hosted state comes from live introspection
- [ ] No secret in any example, variable list, or doc
