# foundation-md

A reusable documentation suite for software projects, built so humans and AI agents work from **evidence, not guesses**. Copy it into a new repository and fill in the `[PLACEHOLDER]` tokens.

---

## Layout

```
foundation-md/
├── README.md              this file (do not copy)
├── CUSTOMIZING.md         intake, brownfield guide, placeholders, handoff (do not copy)
├── AGENTS.md              copy to the project root
├── scripts/
│   └── check-docs.mjs     optional zero-dep read-only validator (template & project modes)
├── tests/
│   └── template-cases.md  synthetic cases & adversarial agent checks (do not copy)
└── docs/                  copy to <project>/docs/
    ├── index.md           map, fact-ownership matrix, conventions
    ├── foundation.md      source of truth; lifecycle stage; active modules
    ├── brd.md  bpd.md  prd.md                       business and product
    ├── sad.md  sdd.md  dsd.md                       architecture and design
    ├── flow.md  build.md  sprint.md                 status, setup, backlog
    ├── data-model.md  api.md  security.md           engineering reference
    ├── test-plan.md  ops.md  git-workflow.md        validation, ops, branching & CI
    ├── grounding.md  evidence.md  glossary.md       anti-hallucination and terms
    ├── adr/               decision records (README + template)
    └── modules/           optional: payments-ledger, mobile-client, ai-component
```

## Core vs optional

- **Core** (always): everything except `modules/`.
- **Modules** (opt-in): domain-specific rules and sections. Activate in `foundation.md` §0; delete the files you do not use. Core files stay generic; a module tells you which core sections to extend.

## Template Mode vs. Project Mode

- **Template mode (this repo):** Placeholders (`[UPPER_SNAKE_CASE]`) and labeled examples are expected and assert no project status.
- **Project mode (your repo):** See [`CUSTOMIZING.md`](CUSTOMIZING.md) for the full intake, brownfield reverse-engineering workflow, placeholder contract, lifecycle gates, and handoff checklist.

## How to use

### 1. Copy

```bash
cp -r foundation-md/docs/ my-project/docs/
cp foundation-md/AGENTS.md my-project/AGENTS.md
```

PowerShell:

```powershell
Copy-Item foundation-md\docs my-project\docs -Recurse
Copy-Item foundation-md\AGENTS.md my-project\AGENTS.md
```

### 2. Find placeholders and verify structure

```bash
grep -rhoE "\[[A-Z][A-Z0-9_ /:-]+\]" docs AGENTS.md | sort -u
node scripts/check-docs.mjs --mode=project
```

```powershell
Select-String -Path docs\*.md,docs\*\*.md,AGENTS.md -Pattern '\[[A-Z][A-Z0-9_ /:-]+\]' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Sort-Object -Unique
node scripts/check-docs.mjs --mode=project
```

### 3. Fill in this order (details in [`CUSTOMIZING.md`](CUSTOMIZING.md) §4–§5)

1. `foundation.md`: lifecycle stage, source basis, active modules, identity, non-goals, open decisions.
2. `evidence.md` and `glossary.md`: sources, assumptions, lockfile pins, canonical terms/roles/states.
3. `brd.md` → `prd.md` → `bpd.md`.
4. `sad.md` → `sdd.md` → `data-model.md` → `api.md` → `security.md`.
5. `dsd.md`, `test-plan.md`, `build.md`, `ops.md`.
6. `flow.md`, `sprint.md`.
7. `AGENTS.md` and `docs/index.md`.
8. Record each answered `foundation.md` §14 question as an ADR in `docs/adr/`.

### 4. Mark or prune what does not apply

Write `N/A — [reason]` in core sections that do not apply. For inactive modules (`docs/modules/`), either mark them inactive or delete them **along with all incoming links** in the same change (`CUSTOMIZING.md` §7). Never leave an unfilled required placeholder in a section you keep.

### 5. Verify links and template integrity

Run `node scripts/check-docs.mjs --mode=template` on this repository, or `--mode=project` on a customized copy, to verify relative links, balanced code fences, status rules, and placeholders.

### 6. Adopting later template revisions

Compare diffs against upstream `docs/` files by section heading and ID family (`BR-NN`, `US-NN`, `ADR-NNNN`, `S-/C-/A-NN`); never overwrite project-specific decisions or evidence registers with blank templates.

---

## Placeholder conventions

| Pattern | Meaning |
|---|---|
| `[PROJECT_NAME]`, `[PROJECT_TAGLINE]`, `[TEAM_NAME]`, `[DATE]` | Project identity |
| `[ROLE_1]`, `[FEATURE_N]`, `[SECRET_1]` | Numbered items; add or remove rows |
| `[A / B / C]` | Choose one |
| `TBD`, `Not stated`, `Not validated` | Leave as written when true |

**Never invent a value for a placeholder whose real answer is undecided.** Write `TBD`. The templates exist to separate what is known from what is not.

---

## Principles

1. **One source of truth.** `foundation.md` is canonical; conflicts resolve there, then propagate.
2. **Every fact has one owner.** `docs/index.md` §3 names it. Other documents link, never copy.
3. **Evidence hierarchy.** Live checks and code beat docs; docs beat memory. See `docs/grounding.md`.
4. **One status vocabulary** (✅ 🟡 ⬜ ❌), defined once. A ✅ names a test or command.
5. **No invented numbers.** Every figure is in the claims ledger with a source and date, or marked `Not validated` / `TBD`.
6. **Named organizations are prospective targets** until a signed agreement exists.
7. **Compliance and security are controls plus outstanding reviews,** never attestations.
8. **Decisions are recorded.** Open questions in `foundation.md` §14 resolve to ADRs; rejected options are kept.
9. **Requirements trace to tests.** BR → US → story → test, in `docs/test-plan.md` §3.
10. **Domain rules are opt-in modules,** not baked into the core.

## Lifecycle stages

| Stage | What the docs describe |
|---|---|
| Concept | Intent only. SAD, SDD, Flow, Build are mostly `TBD` or ⬜ |
| Build | As-built status begins. Flow and Build must match the code |
| Pilot | Add measured baselines to `evidence.md`; fill `ops.md` and `security.md` reviews |
| Production | `ops.md` §9 readiness checklist is complete with evidence |

## License

This template is offered without restriction. Use it, modify it, and share it as you see fit.
