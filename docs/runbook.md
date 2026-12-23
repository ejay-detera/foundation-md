# Runbook: [PROJECT_NAME]

**Updated:** [DATE] · **Owner:** [TEAM_NAME] · **Source of truth:** [`foundation.md`](foundation.md)

> Operational reality only. If monitoring, backups, or production do not exist yet, state **none / does not exist**. Never call a hosted demo/staging environment "live" or "in production".

## 1. Local Setup & Fast Feedback

Prerequisites: check `[MANIFEST_OR_VERSION_FILE]` (exact versions come from lockfiles, not this doc).

```bash
git clone [REPO_URL]
cd [PROJECT_DIR]
[INSTALL_COMMAND]
cp [ENV_TEMPLATE] [ENV_FILE]
[DEV_COMMAND]
```

- **Observable dev feedback:** [e.g., where dev server logs, auth/magic links, or test artifacts appear so agents can inspect them without manual guesswork].
- **Seed / reset local data:** `[SEED_COMMAND]` (must default to local only; confirm target before running against any hosted environment).

## 2. Environment Variable Names (names only — never values)

| Scope | Variable | Purpose |
|---|---|---|
| Client (public — NO secrets) | `[CLIENT_VAR_1]` | [PURPOSE] |
| Server / CI (secret — git-ignored) | `[SECRET_VAR_1]` | [PURPOSE] |

## 3. Verification & Build Commands

```bash
[LINT_COMMAND]
[TYPE_CHECK_COMMAND]
[UNIT_TEST_COMMAND]
[BUILD_COMMAND]
node scripts/check-docs.mjs --mode=project
```

Mark inapplicable commands `N/A — [REASON]`. Never report an unrun command as passing.

## 4. Environments, Deploy & Rollback

| Environment | Exists? | Branch / trigger | Hosting / target | Data | Verified |
|---|:---:|---|---|---|---|
| Local | yes | Working tree | Local machine | Seeded | [DATE] |
| Staging / Preview | [yes / no] | `staging` | [HOST_OR_NONE] | Non-prod test data | [DATE or —] |
| Production | [yes / no] | `main` (human-gated) | [HOST_OR_NONE] | [DATA] | [DATE or —] |

- **Deploy:** push/merge to `staging` (preview) or human-approved `main` (prod) per [`git-workflow.md`](git-workflow.md); release check: `[RELEASE_CHECK_COMMAND]`.
- **Rollback:** App: `[APP_ROLLBACK_METHOD]` · DB migration: `[FORWARD_FIX_OR_RESTORE]` · Status: `[Tested DATE / Unproven]`.
- **Monitoring & alerting:** `[Provider / none yet]`.
- **Backups & restore:** `[Method + last tested restore DATE / none yet (Unproven)]`.
- **Irreversible commands:** `[DANGEROUS_COMMANDS]` — always ask before running.

## 5. Known Issues, Doc Drift & Shortcuts

Track open defects, stale docs that cannot be fixed right now, and justified `shortcut:` limits.

| # | Item | Impact | Owner | Trigger / Status |
|---|---|---|---|---|
| 1 | [ISSUE_OR_SHORTCUT] | [IMPACT] | [OWNER] | Open |

## 6. Incident Quick-Response

1. Contain (disable flag/feature, revoke exposed credential, preserve logs before cleanup).
2. Notify owner `[INCIDENT_OWNER_OR_TBD]` via `[CHANNEL_OR_TBD]`.
3. Roll back or fix forward (§4), verify recovery, and add a dated note here or a postmortem ADR.
