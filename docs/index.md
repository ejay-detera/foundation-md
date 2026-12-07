# Documentation Index: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Lifecycle stage:** [Concept / Build / Pilot / Production]. Set in [`foundation.md`](foundation.md) §0
**Source of truth:** [`foundation.md`](foundation.md)

---

## 1. Start Here

[`foundation.md`](foundation.md) is the **canonical source of truth**. Any developer or AI agent confirming a product fact reads it first. If a document here conflicts with it, resolve the conflict in `foundation.md`, then propagate.

`docs/` is the **first place to look** for context, before reading code and before asking. AI agents follow [`grounding.md`](grounding.md) (cite evidence, never invent) and the **Task-Based Context Router** in [`AGENTS.md`](../AGENTS.md) §1 to load only task-relevant documents instead of reading the full suite blindly.

**Template vs. Project mode.** In template mode, `[UPPER_SNAKE_CASE]` tokens and labeled examples are allowed. In project mode, every applicable field must hold evidence, an approved decision, or `TBD`/`Not stated`/`❓` (`grounding.md` §3). Write `N/A — [REASON]` for inapplicable core sections; when removing an inactive module (§2.4), remove incoming links to that module in the same change.

---

## 2. Documentation Suite

Read in this order.

### 2.1 Core

| # | Document | File | What it answers |
|---:|---|---|---|
| 1 | Foundation | [foundation.md](foundation.md) | Why this exists, what it is, identity, workflow, lifecycle stage, active modules, open decisions |
| 2 | BRD | [brd.md](brd.md) | Business problem, roles, requirements with status, compliance, risk register, metrics |
| 3 | BPD | [bpd.md](bpd.md) | Commercial readiness, customers, **business model (canonical)**, go-to-market sequence |
| 4 | PRD | [prd.md](prd.md) | Personas, features, user stories, non-goals, **roadmap (canonical)** |
| 5 | SAD | [sad.md](sad.md) | Architecture, **tech stack (canonical)**, communication, quality attributes |
| 6 | SDD | [sdd.md](sdd.md) | Subsystems, data flow, configuration, error handling |
| 7 | DSD | [dsd.md](dsd.md) | Design tokens, components, navigation, accessibility |
| 8 | Flow | [flow.md](flow.md) | Honest status map: what works, what is gated or simulated, what is planned |
| 9 | Build | [build.md](build.md) | Setup, commands, guardrails, known issues, Definition of Done |
| 10 | Sprint | [sprint.md](sprint.md) | **Use for anything sprint-related.** Stories with acceptance criteria and traces |

### 2.2 Engineering reference

| Document | File | What it answers |
|---|---|---|
| Data model | [data-model.md](data-model.md) | Entities, fields, states, invariants, retention, migrations |
| API | [api.md](api.md) | Endpoints, conventions, error catalog |
| Security | [security.md](security.md) | Assets, trust boundaries, threat model, permission matrix, review status |
| Test plan | [test-plan.md](test-plan.md) | Test levels, requirement-to-test traceability, quality gates |
| Ops | [ops.md](ops.md) | Environments, deploy, rollback, monitoring, recovery, incidents |
| Git workflow | [git-workflow.md](git-workflow.md) | Branching, commit/PR automation, `[STAGING_BRANCH]` gate, CI, `[MAIN_BRANCH]` promotion |

### 2.3 Grounding and decisions

| Document | File | What it answers |
|---|---|---|
| Grounding protocol | [grounding.md](grounding.md) | Evidence hierarchy, **status vocabulary (canonical)**, prohibitions, stop-and-ask rules |
| Evidence registers | [evidence.md](evidence.md) | Sources, claims ledger, assumptions, pinned versions, named entities |
| Glossary | [glossary.md](glossary.md) | One term, one meaning; roles and states |
| ADRs | [adr/README.md](adr/README.md) | Decisions made, options rejected, why |

### 2.4 Optional modules

Activated in [`foundation.md`](foundation.md) §0. Delete inactive ones from your copy.

| Module | File |
|---|---|
| Payments and ledger | [modules/payments-ledger.md](modules/payments-ledger.md) |
| Mobile client | [modules/mobile-client.md](modules/mobile-client.md) |
| AI component | [modules/ai-component.md](modules/ai-component.md) |

### 2.5 Repository documents

| Document | File | Purpose |
|---|---|---|
| Repository readme | [../README.md](../README.md) | Orientation |
| Agent rules | [../AGENTS.md](../AGENTS.md) | Operating rules for AI agents and developers |

---

## 3. Who Owns Which Fact

Write each fact once, in its owner. Everywhere else, link. Duplicates drift.

| Fact | Owner | Other docs |
|---|---|---|
| Product identity, scope, lifecycle, module applicability | [`foundation.md`](foundation.md) | Link only |
| Open decisions | [`foundation.md`](foundation.md) §14 | Answers live in [ADRs](adr/README.md) |
| Competitive comparison | [`foundation.md`](foundation.md) §11 | BRD §9 links |
| Goal alignment | [`foundation.md`](foundation.md) §12 | BRD §12 links |
| Evidence rules, status marks (`✅ 🟡 ⬜ ❓ ❌`), conflicts | [`grounding.md`](grounding.md) | Never redefine |
| Sources, claims ledger, assumptions, resolved dependency pins | [`evidence.md`](evidence.md) | Other docs cite IDs |
| Canonical terms, roles, state/enum definitions | [`glossary.md`](glossary.md) | BRD/PRD/Data model reference |
| Business model, pricing | [`bpd.md`](bpd.md) §4 | foundation, BRD, PRD link |
| Compliance posture | [`brd.md`](brd.md) §10.1 | BPD links |
| Risk register | [`brd.md`](brd.md) §10.2 | BPD §8.2 holds commercial risks only |
| Roadmap | [`prd.md`](prd.md) §9 | Flow shows status; SAD shows architecture impact |
| Product user stories | [`prd.md`](prd.md) §4 | Sprint cites US IDs |
| Selected architecture and dependency rationale | [`sad.md`](sad.md) §2 | [`evidence.md`](evidence.md) §5 owns resolved versions |
| Feature implementation and verification status | [`flow.md`](flow.md) | Everyone else links |
| Schema | `[MIGRATIONS_PATH]` (code), derived in [`data-model.md`](data-model.md) | SDD links |
| Endpoints and wire schemas | Machine contract + code, indexed in [`api.md`](api.md) | SDD links |
| Threats, security controls, access policy, review status | [`security.md`](security.md) | SDD/Data model/API link |
| Code economy and implementation patterns | [`AGENTS.md`](../AGENTS.md) (§4, §6) & [`build.md`](build.md) §9 | DSD §4.1 defers |
| Design rules, surface modes, anti-slop craft | [`dsd.md`](dsd.md) | Token source owns implemented values |
| Validation strategy, test results, traceability | [`test-plan.md`](test-plan.md) | `build.md` holds commands; `ops.md` holds ops exercises |
| Git branching, CI, and release gate | [`git-workflow.md`](git-workflow.md) | `build.md` §14 and `ops.md` §2 link |

---

## 4. Conventions

- **Status marks, evidence labels:** defined only in [`grounding.md`](grounding.md) §3 (`✅ 🟡 ⬜ ❓ ❌` and inline `N/A — [REASON]`).
- **Placeholders:** `[UPPER_SNAKE_CASE]` in template mode. `TBD`, `Not stated`, and `❓` stay as written when genuinely undecided or unassessed.
- **IDs:** `BR-NN` business requirement, `US-NN` product story, `[PREFIX]-NN` sprint story, `T-NNN` test, `API-NN` endpoint, `TH-NN` threat (or `T-NN` in existing tables — keep unique across threat vs. test IDs), `SEC-NN` security control, `RB-NN` runbook, `ADR-NNNN`, `S-/C-/A-/R-NN` evidence rows.
- **Section references:** `file.md §N`. Renumbering a section requires a link check.

---

## 5. Platform Summary — As Built

```
[PROJECT_NAME] — [OPERATING_BOUNDARY]

  CLIENT:    [CLIENT_TYPE], [N] role surface(s)
             ([ROLE_1]) [CAPABILITIES]   ([ROLE_2]) [CAPABILITIES]
  BACKEND:   [BACKEND_LAYER] — [KEY_ARCHITECTURAL_INVARIANT]
  DATA:      [DATA_LAYER] — [DATA_CONTROLS_SUMMARY]
  EXTERNAL:  [SERVICE_1] ............ [STATUS]
             [SERVICE_2] ............ [STATUS]
```

**Not implemented:** [LIST]. **Simulated:** [LIST]. **Deployed:** [STATUS]. **Out of scope:** [LIST].

---

## 6. Change Log

| Date | Change | Documents |
|---|---|---|
| [DATE] | Initial documentation suite created. | All |

---

## 7. Health Check

- [ ] `foundation.md` is named as source of truth in every suite document
- [ ] Lifecycle stage and active modules are set in `foundation.md` §0
- [ ] Every feature claim carries a status mark from `grounding.md` (`✅ 🟡 ⬜ ❓ ❌`); every ✅ names a test or command with env/rev/date
- [ ] No fact is written in two places (§3)
- [ ] Every empirical/business/perf number is in the claims ledger or marked `Not validated` / `TBD`
- [ ] Every named entity is in the entity register as a prospective target (identity separated from partnership)
- [ ] Each `foundation.md` §14 question is Open or links an ADR
- [ ] Known issues and doc drift are in `build.md` §8
- [ ] Every story in progress has an owner, authorization tier, and Traces
- [ ] Inactive modules are marked `N/A` or pruned with all incoming links removed; relative links resolve (`scripts/check-docs.mjs`)
