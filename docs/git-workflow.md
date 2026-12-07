# Git Workflow & Release Automation: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [Build](build.md) · [Ops](ops.md) · [Test plan](test-plan.md) · [Grounding](grounding.md)

---

> **Purpose.** Standardizes feature/bug/issue/chore branching, automated PR integration into `[STAGING_BRANCH]`, CI verification, and the mandatory human gate before promoting to `[MAIN_BRANCH]`. Write `N/A — [REASON]` if the repository uses a different release model.

---

## 1. Branch Topology

| Branch | Role | Deployment Target | Merge Rule |
|---|---|---|---|
| `feat/*`, `fix/*`, `issue/*`, `chore/*` | Short-lived work branches cut from `origin/[STAGING_BRANCH]` | None | [MERGE_STRATEGY: squash / merge] into `[STAGING_BRANCH]` via PR; delete branch on merge |
| `[STAGING_BRANCH]` (e.g., `staging`) | Integration and verification branch | [STAGING_PREVIEW_TARGET] via `[HOSTING_PROVIDER]` | Receives verified PRs from work branches after `[CI_CHECK_NAME]` passes |
| `[MAIN_BRANCH]` (e.g., `main`) | Protected release branch | [PRODUCTION_TARGET] via `[HOSTING_PROVIDER]` | Protected (`[CI_CHECK_NAME]` + PR required; no direct push, force push, or delete) |

---

## 2. Automated Commit & PR-to-Staging Flow (`[SHIP_COMMAND]`)

Every feature (`feat`), bug fix (`fix`/`bug`), tracked issue (`issue`), or maintenance task (`chore`) uses `[SHIP_COMMAND]` (or manual equivalent) to target `[STAGING_BRANCH]`:

```bash
[SHIP_COMMAND] feat "short description"
[SHIP_COMMAND] fix "short description"
[SHIP_COMMAND] issue [ISSUE_NUMBER] "short description"
[SHIP_COMMAND] chore "short description"
```

### Required automation guardrails

1. **Secret & artifact guard:** Reject `.env*` (except safe templates like `.env.example`), private keys (`*.pem`), unredacted dumps/backups, and local CLI temp state before staging files.
2. **Branch isolation:** Cut `<type>/<slug>` from `origin/[STAGING_BRANCH]` (or reuse the active non-protected work branch). Never commit directly to `[STAGING_BRANCH]` or `[MAIN_BRANCH]`.
3. **Local pre-commit gates:** Run `[LINT_COMMAND]`, `[TYPE_CHECK_COMMAND]`, and `[UNIT_TEST_COMMAND]` before committing; abort on any failure.
4. **Commit & PR:** Commit with Conventional Commits (`feat:`, `fix:`, `chore:`; add `Closes #[ISSUE_NUMBER]` for issues), push to `origin`, and open a PR targeting `[STAGING_BRANCH]`.
5. **Wait & merge to staging:** Wait for `[CI_CHECK_NAME]`, merge into `[STAGING_BRANCH]` using `[MERGE_STRATEGY]` (`--squash --delete-branch` recommended), and sync local `[STAGING_BRANCH]`.
6. **Hard stop:** Never promote or merge into `[MAIN_BRANCH]` automatically.

---

## 3. Human-Gated Promotion to `[MAIN_BRANCH]` (`[PROMOTE_COMMAND]`)

Only the project owner/maintainer initiates promotion from `[STAGING_BRANCH]` to `[MAIN_BRANCH]` after verifying CI and staging preview behavior:

```bash
[PROMOTE_COMMAND]
```

1. Inspect commits in `origin/[MAIN_BRANCH]..origin/[STAGING_BRANCH]`.
2. Require explicit human confirmation before opening the promotion PR (`[STAGING_BRANCH]` → `[MAIN_BRANCH]`).
3. Do **not** auto-merge the promotion PR; review `[CI_CHECK_NAME]` and staging preview checks first, then merge manually.

---

## 4. CI/CD & Branch Protection Baseline

- **CI workflow:** `[CI_WORKFLOW_PATH]` runs `[CI_CHECK_NAME]` (`[LINT_COMMAND]`, `[TYPE_CHECK_COMMAND]`, `[UNIT_TEST_COMMAND]`, `[RELEASE_CHECK_COMMAND]`) on `pull_request` and `push` to `[STAGING_BRANCH]` and `[MAIN_BRANCH]`.
- **Hosting integration:** `[HOSTING_PROVIDER]` deploys `[STAGING_BRANCH]` (preview) and `[MAIN_BRANCH]` (production), or runs via `[CD_WORKFLOW_PATH]` if CLI-managed.
- **Branch protection on `[MAIN_BRANCH]`:**
  - Require pull request before merging (`required_approving_review_count`: `0` for solo owners, `>= 1` for teams).
  - Require status check `[CI_CHECK_NAME]` (`strict: true`).
  - Enable `enforce_admins: true` and block force pushes and branch deletions.

---

## Self-Check

- [ ] `[STAGING_BRANCH]` is cut from `[MAIN_BRANCH]` and tracked on `origin`
- [ ] Automation refuses secrets/backups and never targets `[MAIN_BRANCH]` in normal mode
- [ ] `[CI_WORKFLOW_PATH]` passes on PRs and pushes to `[STAGING_BRANCH]` and `[MAIN_BRANCH]`
- [ ] `[MAIN_BRANCH]` branch protection blocks direct pushes and requires `[CI_CHECK_NAME]`
- [ ] Promotion to `[MAIN_BRANCH]` requires explicit human confirmation
