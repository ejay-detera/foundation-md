# Customizing `foundation-md` v2

> **Template-only guide.** Do **not** copy this file into downstream repos. Copied `AGENTS.md` and `docs/` stay self-contained without linking here.

---

## 1. Template Mode vs. Project Mode

| Mode | Where | Rules |
|---|---|---|
| **Template mode** | This repository | `[UPPER_SNAKE_CASE]` tokens and labeled examples are valid. Never attach `✅` to placeholder capabilities. |
| **Project mode** | Downstream copy | Every applicable `[TOKEN]` is replaced with verified facts, or left as `TBD` / `Not stated` / `N/A — reason`. Never invent missing answers. |

---

## 2. Minimum Intake (Greenfield)

Gather these before filling core docs (leave unknown answers as `TBD`):

1. **System & stack:** web app, API, CLI, mobile app, library; primary language/framework and real test/lint commands.
2. **Lifecycle stage:** `Concept` | `Build` | `Pilot` | `Production` (`docs/foundation.md`).
3. **Core features & non-goals:** what enters v1 (`docs/prd.md`) and what is explicitly excluded (`docs/foundation.md` §2).
4. **Data, auth & trust boundaries:** persistence type, PII/secrets, roles (`docs/security.md`).
5. **Opt-in `extras/`:** UI (`dsd.md`)? Commercial/client (`business-brief.md`)? Payments/mobile/AI (`modules/`)?

---

## 3. Fill Order

1. **`AGENTS.md`:** snapshot, directory map, real runnable commands, non-obvious gotchas, optional `[ACTIVE_SKILLS]`, and exact public env prefix. Keep under 100 lines (hard gate: `150`).
2. **`docs/foundation.md`:** purpose, lifecycle stage, v1 non-goals, active `extras/`, open blocking questions.
3. **`docs/prd.md`:** feature map (entry points + runtime verification commands), user stories with happy + error/edge criteria.
4. **`docs/adr/`:** record initial durable decisions (stack, auth, DB, hosting, custody) using `ADR-0000-template.md`; add each to `docs/adr/README.md`.
5. **`docs/architecture.md` → `docs/security.md` → `docs/runbook.md` → `docs/git-workflow.md`:** point to real files, lockfiles, and schemas instead of copying tables.
6. **Selected `extras/`:** copy only what applies (e.g., `extras/dsd.md` → `docs/dsd.md`, pointing `[THEME_FILE_PATH]` at your real CSS/theme file).

---

## 4. Brownfield Adoption (Existing Codebases)

Never overwrite live reality with blank greenfield assumptions:

1. Read manifests/lockfiles, routes, migrations, CI files, and test configs first.
2. Populate `AGENTS.md` commands and `docs/architecture.md` code pointers from real paths.
3. Mark inspected features in `docs/prd.md` §1 honestly (`verified` only with a run test/check; `partial` or `unassessed` otherwise).
4. Keep existing customers, deployments, and known tech debt intact in `docs/runbook.md`.
5. For every recurring bug or review comment you hit later, **earn a new line** by climbing the Trust Pyramid first: type/boundary → lint rule → test → `AGENTS.md` (last resort).
6. **Modularity checks on legacy monoliths:** enable size and complexity limits as warnings first, extract one feature module at a time with no behavior change, then switch them to errors.

---

## 5. Day-1 CI, `staging`, and Branch Protection

1. Copy `extras/ci-template.yml` → `.github/workflows/ci.yml`, remove the fail-loud guard step, and replace the commented slots with separate `install`, `lint`, `typecheck` (or remove if dynamic), `test`, and `build` steps for your stack. Validate with `actionlint` if installed.
2. **Before the first feature:** configure your stack's native linter/static checker to enforce the defaults in `docs/architecture.md` §1 (file/function size, complexity, no swallowed errors, strict unhandled async/error check, layer import boundaries, and no unapproved inline rule disables).
3. Push `staging` cut from `main` (`git branch staging main && git push -u origin staging`).
4. Apply branch protection on `main` (and optionally `staging`) using the `gh api` snippet in `docs/git-workflow.md` §4.
5. Connect `staging` → preview deploy and `main` → production deploy in your hosting dashboard.

---

## 6. Monorepos & Keeping Context Lean

- **Monorepo:** keep root `AGENTS.md` as a brief top-level map + workspace commands, and place package-specific rules/gotchas in `<package>/AGENTS.md` (allowed automatically by `scripts/check-docs.mjs`).
- **Delete dead rules:** if a doc, script, or rule stops being useful, remove it rather than keeping it around to mislead future agents.
- **Verify mechanically:** run `node scripts/check-docs.mjs --mode=project` (and optionally `--check-drift` locally with full git history) before opening PRs.
