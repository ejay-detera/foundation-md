# Git Workflow & CI/CD: [PROJECT_NAME]

**Updated:** [DATE] · **Integration branch:** `staging` · **Release branch:** `main` · **Source of truth:** [`foundation.md`](foundation.md)

```mermaid
flowchart LR
  S0["origin/staging"] -->|"1. Fresh branch per feature"| FB["feat/slug or fix/slug"]
  FB -->|"2. Checks + commit + push"| PR1["Auto PR -> staging"]
  PR1 -->|"3. CI green -> auto squash merge"| S1["staging (preview/QA)"]
  S1 -->|"4. HARD STOP: Ask human first"| G{"Explicit approval?"}
  G -->|"No / wait"| S1
  G -->|"Yes"| PR2["PR staging -> main (merge commit)"]
  PR2 -->|"5. CI green + human merge"| M["main (production)"]
```

## 1. Branch Topology

| Branch | Purpose | Deployment | Merge rule |
|---|---|---|---|
| `feat/*`, `fix/*`, `chore/*`, `docs/*` | One short-lived branch per feature/fix, cut from `origin/staging` | None | Always pushed; auto PR + CI green + auto squash-merge into `staging`; delete branch on merge |
| `staging` | Integration & QA preview | Preview / non-prod host | PR + CI required; no direct commits |
| `main` | Protected production release | Production host | PR + CI + **explicit human approval**; merge commit (never squash) |
| `hotfix/*` | Urgent prod fix cut from `origin/main` | None | PR to `main` (ask first), then backport PR `main` → `staging` |

## 2. Automated Feature Workflow (Branch → Push → PR → Merge to `staging`)

Run this sequence end to end for every completed change so no local branch is left unpushed:

### Step 1 — Sync and cut a fresh branch from `origin/staging`

```bash
git fetch origin staging
git checkout -b <type>/<slug> origin/staging
```

### Step 2 — Local checks & secret guard (before committing)

```bash
git status --short
git diff --cached --name-only
```

- Reject `.env*` (except `.env.example`), `*.pem`, keys, unredacted dumps, and local CLI temp state.
- Run project lint, typecheck, tests, and `node scripts/check-docs.mjs --mode=project`. Abort on any failure.

### Step 3 — Commit, always push, and auto-open PR to `staging`

```bash
git push -u origin <type>/<slug>
gh pr create --base staging --head <type>/<slug> --title "<type>: <short summary>" --body "<what changed, tests run + exit codes, risks>"
gh pr checks --watch --fail-fast
```

- If GitHub does not attach a `pull_request` run on `staging` (e.g., default branch rules or workflow triggers), dispatch CI explicitly and watch until green:
  ```bash
  gh workflow run ci.yml --ref <type>/<slug>
  gh run watch <run-id> --exit-status
  ```
- Use Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`). Include `Closes #<issue>` when closing an issue.

### Step 4 — Auto-squash-merge to `staging` and sync local `staging`

```bash
gh pr merge --squash --delete-branch
git checkout staging && git pull --ff-only origin staging
```

Auto-squash-merge to `staging` requires:
1. Required CI checks **exist** on the repo and **pass** (no `--admin` bypass; never merge on CI failure, missing checks, or conflicts).
2. Optional per-project guard: pause with the PR open for human review when touching auth, authorization, secrets, payment/custody boundaries, or destructive DB migrations.

## 3. Promotion: `staging` → `main` (ALWAYS ASK FIRST)

Agents must **never** create a PR to `main`, push to `main`, or merge `staging` → `main` without explicit user approval in the current session.

Before asking, show the user:

```bash
git fetch origin
git log --oneline origin/main..origin/staging
git diff --stat origin/main..origin/staging
gh run list --branch staging --limit 5
```

Include any DB migrations, breaking changes, or new env vars. **Only after explicit human approval:**

```bash
gh pr create --base main --head staging --title "release: promote staging to main" --body "<release summary + staging verification>"
gh pr checks --watch
```

Wait for final human confirmation before merging with a **merge commit** (not squash — squashing `staging` into `main` causes permanent branch divergence and repeat merge conflicts):

```bash
gh pr merge --merge
```

## 4. Day-1 Repo Bootstrap (CI + Branch Protection)

Run once per new repository copied from `foundation-md`:

1. **Add starter CI:** copy `extras/ci-template.yml` to `.github/workflows/ci.yml`, fill in install/lint/typecheck/test commands, and verify with `actionlint`.
2. **Create `staging`:**
   ```bash
   git branch staging main
   git push -u origin staging
   ```
3. **Protect `main` (and optionally `staging`)** — adjust check name (`ci`) to match your workflow job name:
   ```bash
   gh api --method PUT repos/<OWNER>/<REPO>/branches/main/protection -H "Accept: application/vnd.github+json" --input - <<'EOF'
   {
     "required_status_checks": { "strict": true, "contexts": ["ci"] },
     "enforce_admins": true,
     "required_pull_request_reviews": { "required_approving_review_count": 0 },
     "restrictions": null,
     "allow_force_pushes": false,
     "allow_deletions": false
   }
   EOF
   ```
   *(Teams: set `required_approving_review_count` to `1` or higher. Hosting CD: connect `staging` to preview deployments and `main` to production in your host dashboard.)*
