# [PROJECT_NAME] — Agent Rules

## 1. Source of Truth and Reference Order

**`docs/foundation.md` is the canonical source of truth for this project.** Confirm any product fact there first. If another document or this file conflicts with it, resolve the conflict in `docs/foundation.md`, then propagate.

**`docs/grounding.md` is the anti-hallucination protocol.** Every agent must follow its evidence hierarchy, canonical status marks (✅ 🟡 ⬜ ❌), claim rules, and stop-and-ask triggers. Never invent facts, numbers, dates, partners, or capabilities.

**`docs/` is the first place to look for context** — before reading code and before asking. Use this **Task-Based Context Router** instead of reading all 19 docs linearly:

| Task type | Load these documents |
|---|---|
| **Every task (baseline)** | `docs/foundation.md` (§0 + TL;DR), `docs/grounding.md` (§3, §4), `docs/evidence.md` (§4–§5 if using dependencies/claims) |
| **UI / Design / Frontend** | + `docs/dsd.md`, `docs/flow.md`, `docs/glossary.md` |
| **API / Service / Integration** | + `docs/api.md`, `docs/sdd.md`, `docs/data-model.md`, `docs/security.md` (§5) |
| **Database / Schema / Migration** | + `docs/data-model.md`, `docs/build.md` (§4, §9), `docs/security.md` (§5–§7) |
| **Security / Auth / Secrets** | + `docs/security.md`, `docs/ops.md` (§6–§7), `docs/api.md` |
| **Sprint / Planning / QA** | + `docs/prd.md`, `docs/sprint.md`, `docs/test-plan.md`, `docs/flow.md` |
| **Decisions / Architecture** | + `docs/sad.md`, `docs/adr/README.md` |
| **Git / CI / Release** | + `docs/git-workflow.md`, `docs/build.md` (§14), `docs/ops.md` (§2) |

`docs/index.md` maps the whole suite and defines single-owner fact boundaries. Keep inactive-module references valid (`docs/foundation.md` §0).

---

## 2. Mandatory Universal Agent Skills

Every agent operating on this codebase must adhere to these five universal execution skills:

1. **`caveman` (Communication & Token Efficiency):**
   - Active at all times in chat and status output.
   - Terse, technical, answer-first. All fluff, pleasantries, hedging, and ceremony deleted.
   - Every file path, symbol, line number, command, error, and code snippet preserved verbatim.

2. **`ponytail` (Code Economy & Anti-Bloat):**
   - The best code is code never written. Solve tasks with the smallest complete working diff.
   - Reuse existing utilities, hooks, types, and components before adding new code.
   - Zero speculative code, unnecessary wrappers, or premature abstractions (YAGNI).
   - Never cut: security, validation at trust boundaries, error handling, accessibility, or non-trivial tests.
   - Always conclude completions with 1-2 lines on what was skipped/untested and known risks.

3. **`impeccable` (Frontend Design & UI/UX Craft):**
   - Mandatory for every UI screen, component, styling, layout, or design token task.
   - Strictly follow tokens and anti-slop rules in `docs/dsd.md` §1.1 (no arbitrary hex colors, filler/pill badges, redundant labels, random italics, decorative mono, `FIG//`, gradients, glassmorphism, or emoji icons).
   - Enforce visual hierarchy, spacing-first grouping, concentric radii (`inner = outer - padding`), `tabular-nums`, balanced headlines, minimum 44x44 touch targets, WCAG contrast, smooth loading states, and useful-feedback motion.

4. **`grill-me` (Requirement Clarification & Stop-and-Ask):**
   - Trigger when requirements, edge cases, acceptance criteria, or `TBD` decisions are ambiguous.
   - Interview the user to lock down choices before writing code, rather than guessing. Follow `docs/grounding.md` §6 triggers.

5. **`tdd` (Test-Driven Verification):**
   - Enforce Red-Green-Refactor at an agreed public behavioral boundary for new behavior or defect fixes: write one failing behavioral test first, implement the smallest passing change, then refactor.
   - Documentation-only changes use document checks (`node scripts/check-docs.mjs` when available); never install a test runner solely to test prose.
   - Never mark a feature or story ✅ without actual passing test execution per `docs/test-plan.md`.

**Skill portability fallback:** All five behaviors remain active via the plain rules in this file and `docs/grounding.md` even when external skill files are unavailable. If an invoked skill is missing, disclose it and follow the documented repository fallback; never claim an unavailable skill ran. Terse `caveman` chat must never degrade clarity inside persisted specification files.

---

## 3. Active Domain Modules

Check `docs/foundation.md` §0 for active modules. If active, their rules are non-negotiable:

- **Payments and ledger active?** Follow `docs/modules/payments-ledger.md` (two-phase prepare/submit, server-side key prohibition, append-only ledger, fail-closed numerics, reconciliation).
- **Mobile client active?** Follow `docs/modules/mobile-client.md` (44x44 targets, safe-area insets, secure storage, biometric fallbacks, offline states).
- **AI component active?** Follow `docs/modules/ai-component.md` (human-in-the-loop, schema validation of outputs, prompt injection defenses, versioned evals).

---

## 4. Code & Component Architecture (Engineering Economy)

**Split by cohesion and responsibility, not a blind line quota.** Treat large screens, components, or services (~150+ lines) as a **review trigger**—split only when separating state ownership, independently testable logic, or repeated UI improves clarity. Exclude generated files and test fixtures from manual size checks.

Rules:
- **Reuse order:** Existing project code → platform/standard library → installed dependency → smallest justified new implementation. Justify every new dependency, service, cache, or abstraction with version/source and maintenance/security impact (`docs/evidence.md` §5).
- **Framework-appropriate boundaries:** Keep entry/view shells thin where it fits the chosen framework (`[UI_OR_ROUTE_DIR]`, `[COMPONENTS_OR_FEATURE_DIR]`), without forcing React/TypeScript conventions onto non-JS backends, CLIs, or libraries.
- **Type & error discipline:** Keep types close to their owner; share stable contracts with real consumers (`[TYPES_PATH]/`). No `any` or unchecked casts unless strictly unavoidable. Never swallow exceptions or disguise authorization/validation failures as empty success.
- **Failure & performance discipline:** Never add caches, retries, parallelism, or silent fallback values without explicit consistency/failure semantics. For data-heavy paths, check query shape, FK indexes, bounded limits, and N+1 queries before adding optimization machinery.
- **Shortcuts:** Record justified shortcuts with owner, known limit, and upgrade trigger (`shortcut:` comment or `docs/build.md` §8). Never defer trust-boundary validation, security, data-loss protection, or accessibility.

---

## 5. Design System & Frontend

`[THEME_FILE_PATH]` is the token authority. Full specification: `docs/dsd.md`.

- Brand colors: `[BRAND_COLORS_DESCRIPTION]`. Use tokens from `[THEME_FILE_PATH]` — never hardcode hex values.
- Typography: `[PRIMARY_FONT]` for all UI. `[DISPLAY_FONT]` is display-only — never body copy, numerals, or amounts. Mono only for code/hashes/measurements; `tabular-nums` on numbers (`docs/dsd.md` §2.4).
- Appearance: `[SUPPORTED_APPEARANCE_MODE]` is the supported appearance. Other modes are TBD (`docs/dsd.md` §3.2).
- Status presentation: every status must pair a label with an icon or shape, never color alone (`docs/glossary.md` §3).
- Anti-slop & motion: follow `docs/dsd.md` §1.1 & §6 (consistent SVG icons, no filler badges/embellishments, smooth loading states, useful-feedback animation).

---

## 6. Data Layer & Backend

- **Reuse first.** Check existing services, hooks, shared utilities, and shared runtime before writing new code.
- Screens and UI consume data through services/hooks. Do not introduce mock/placeholder arrays when a real service or schema exists.
- Invariants, state machine rules, and authorization boundaries must be enforced server-side or in the database layer, not client-side (`docs/security.md` §5).

---

## 7. Environments & Secrets

- **Never put a secret in client-bundled variables (`[CLIENT_PUBLIC_VAR_PREFIX]*`)**, repository files, logs, or chat.
- **Hosted non-production environments** are demo/test only (`docs/build.md` §13). Never describe them as "live" or "in production."
- **Irreversible commands** (`[DANGEROUS_COMMAND]`): ask before running.
- Default to local stack for all seed and migration scripts. Confirm targets before running.

---

## 8. Git & Development Workflow (Tiered Plan-First Gate)

- Inspect freely in read-only mode (`git status`, `git log`, `git diff`).
- **Branch & release flow:** Follow `docs/git-workflow.md` (work branches → `[STAGING_BRANCH]` via PR/CI; explicit human gate before promoting `[STAGING_BRANCH]` → `[MAIN_BRANCH]`).
- **Tiered authorization by blast radius:**
  - **Tier 1 (Execute directly):** Read-only inspection, single-file doc/copy edits explicitly requested by the user, and running existing non-destructive checks/tests.
  - **Tier 2 (Plan once per story/task, confirm, then execute):** Multi-file feature/refactor implementation, schema or API contract edits, new dependencies, or architectural changes. State: (1) files created/modified, (2) specific changes, (3) gotchas/shared impacts—then execute the approved scope without re-asking at each step.
  - **Tier 3 (Hard stop — explicit permission every time):** `git commit`, `git amend`, `git push`, destructive/irreversible commands, env/secret changes, and auth/custody/payment-boundary changes.
- If a blocking decision or acceptance criterion is missing or ambiguous, **stop and ask** (`docs/grounding.md` §6) rather than guessing; continue independent authorized work when safe.

---

## 9. Validation & Quality Gates

Run applicable checks before every completion report (write `N/A — [REASON]` for inapplicable commands; never report unavailable or unexecuted placeholder commands as passing):
```bash
[LINT_COMMAND]         # zero warnings tolerated
[TYPE_CHECK_COMMAND]   # no new `any` or type errors
[UNIT_TEST_COMMAND]    # tests must pass
```

Quality criteria:
- Record exact command, environment, revision/working-tree state, date, exit status, and any `Not run` / `Blocked` checks (`docs/grounding.md` §8).
- Every acceptance criterion in `docs/sprint.md` (including error/denial paths) must be satisfied for a story to be Done.
- Tests use `[TEST_RUNNER]`. Adding or swapping a test runner requires an ADR (`docs/adr/`).
- Run `[RELEASE_CHECK_COMMAND]` before any release build (`docs/ops.md` §2).

---

## 10. Keeping Documentation True

- Any change to feature status must update `docs/flow.md` in the same change.
- Any change to a product fact must update `docs/foundation.md` in the same change.
- Any new architectural decision or resolved question from `foundation.md` §14 must be recorded in `docs/adr/`.
- Any new claim, number, or external dependency must be recorded in `docs/evidence.md`.
- Never document an unbuilt capability as working. Use `docs/grounding.md` status marks.
