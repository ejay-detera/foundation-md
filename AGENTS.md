# [PROJECT_NAME] — Agent Map

[ONE_LINE_PROJECT_SUMMARY]. Stack: [STACK_SUMMARY]. Default integration branch: `staging`.

Optional active skills: `[ACTIVE_SKILLS_OR_NONE]` (all rules below apply even without external skills).

## Directory Map

| Path | Purpose |
|---|---|
| `[SRC_PATH]` | Application source code |
| `[TESTS_PATH]` | Automated tests |
| `[THEME_OR_CONFIG_PATH]` | Design tokens / runtime config authority |
| `docs/foundation.md` | Product purpose, lifecycle stage, non-goals, open questions |
| `docs/prd.md` | System features, user stories, error states, runtime verification map |
| `docs/adr/README.md` | Path-scoped architecture & product decision records |
| `docs/architecture.md` | Trust boundaries, layer rules, code/schema pointers |
| `docs/runbook.md` | Setup, env var names, commands, deploy/rollback, known issues |
| `docs/security.md` | Assets, authz matrix, secrets, supply chain, review status |
| `docs/git-workflow.md` | Branching, PR-to-`staging` automation, `staging` → `main` gate |

> Monorepo? Keep this root map lean and place package rules in `<package>/AGENTS.md`. Legacy tool needing `CLAUDE.md`? Put only `@AGENTS.md` inside it.

## Commands

```bash
[INSTALL_COMMAND]      # Install dependencies
[DEV_COMMAND]          # Start local dev server
[LINT_COMMAND]         # Lint / static analysis
[TYPE_CHECK_COMMAND]   # Type check
[UNIT_TEST_COMMAND]    # Automated tests
[BUILD_COMMAND]        # Production build
node scripts/check-docs.mjs --mode=project
```

Keep lint, typecheck, test, and build as separate commands and CI steps so a missing script fails loudly instead of passing silently.

## Repo-Specific Gotchas

- [GOTCHA_1_OR_REMOVE: e.g., generated files not to edit directly, required cwd, custom test runner, dev log path]

## Context Router (load only what the task touches)

| Task | Load |
|---|---|
| Feature / behavior change | `docs/prd.md`, matching `docs/adr/` entries |
| Architecture / schema / API | `docs/architecture.md`, matching `docs/adr/` entries |
| Security / auth / secrets | `docs/security.md`, matching `docs/adr/` entries |
| Setup / deploy / incident | `docs/runbook.md` |
| Git / PR / release | `docs/git-workflow.md` |
| UI / styling (if present) | `docs/dsd.md` + `[THEME_OR_CONFIG_PATH]` |

## Core Invariants (Don't → Do)

1. **No routine comments or unsolicited Markdown.** Don't write inline comments explaining what code does or create unrequested `.md` files → express intent with clear names, types, and tests; put durable *why* only in `docs/adr/`.
2. **Error handling on every new feature.** Don't swallow errors, return silent empty success, or ship happy-path-only code → handle failures explicitly at every boundary (actionable structured server errors, visible UI error/loading/retry states, and ≥ 1 negative/failure test per new feature).
3. **Creative freedom above the hard floor.** Don't settle for generic boilerplate or over-constrain new ideas → keep bugfixes surgical, but on new features, UX, and architecture, freely propose cleaner designs and bolder craft inside non-goals, accepted ADRs, and security/anti-slop floors.
4. **Trust Pyramid (enforce mechanically first).** Don't pile prose rules into `AGENTS.md` for recurring mistakes → fix via `API / types / directory boundaries → lint rule / static check → automated / runtime test → prose (last)`. Delete unused rules and helpers.
5. **Code economy.** Don't add speculative wrappers, duplicate helpers, or unrequested dependencies → reuse existing code and stdlib first; ship the smallest complete diff.
6. **Evidence over guesses.** Don't guess pinned library APIs, invent `TBD` product facts, or report unrun checks as passing → inspect lockfiles/installed types/versioned docs, stop and ask on blocking `TBD`s, and report exact command exit statuses.
7. **Immutable ADR history.** Don't edit accepted ADRs or re-propose rejected options without new evidence → add a new ADR with `supersedes: ADR-NNNN`.
8. **Secrets & release safety.** Don't put secrets in client-bundled vars (`[CLIENT_PUBLIC_VAR_PREFIX]*`), git, logs, or chat; never run destructive commands or promote `staging` → `main` unapproved → use env/secret stores and ask first.
9. **No monoliths or bypassed checks.** Don't pile feature logic into entry files or disable lint, complexity, or boundary limits → split into cohesive feature/logic modules and ask before raising a limit.

## Git & Action Authority

| Action | Policy |
|---|---|
| Read-only inspection, single-file requested edit, non-destructive checks | Run directly |
| Multi-file feature work | Cut `<type>/<slug>` from `origin/staging` (never commit directly to `staging` or `main`). Run local checks + secret guard, commit, always push, and auto-open PR to `staging`. |
| Merge PR into `staging` | Auto-squash-merge and sync local `staging` once CI exists and passes (dispatch `ci.yml` if no PR check attaches). Optional per-project guard: leave open for human review on auth, payment/custody, secrets, or destructive migrations. |
| Promote `staging` → `main`, direct push to `main`/`staging`, force push, history rewrite, irreversible/secret changes | **HARD STOP — ask the user first** with commit log, diff stat, and CI status. |

## Completion Report

Report concisely: **Changed** (files), **Verified** (exact commands + exit status, or `Not run` / `Blocked`), **Risks / untested** (1–2 lines).
