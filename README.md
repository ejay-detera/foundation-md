# foundation-md

A reusable documentation suite for software projects, built so humans and AI agents work from **evidence, not guesses**. Copy it into a new repository and fill in the `[PLACEHOLDER]` tokens.

---

## Layout

```
foundation-md/
├── README.md              this file (do not copy)
├── AGENTS.md              copy to the project root
└── docs/                  copy to <project>/docs/
    ├── index.md           map, fact-ownership matrix, conventions
    ├── foundation.md      source of truth; lifecycle stage; active modules
    ├── brd.md  bpd.md  prd.md                       business and product
    ├── sad.md  sdd.md  dsd.md                       architecture and design
    ├── flow.md  build.md  sprint.md                 status, setup, backlog
    ├── data-model.md  api.md  security.md           engineering reference
    ├── test-plan.md  ops.md
    ├── grounding.md  evidence.md  glossary.md       anti-hallucination and terms
    ├── adr/               decision records (README + template)
    └── modules/           optional: payments-ledger, mobile-client, ai-component
```

## Core vs optional

- **Core** (always): everything except `modules/`.
- **Modules** (opt-in): domain-specific rules and sections. Activate in `foundation.md` §0; delete the files you do not use. Core files stay generic; a module tells you which core sections to extend.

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

### 2. Find placeholders

```bash
grep -rhoE "\[[A-Z][A-Z0-9_]+\]" docs AGENTS.md | sort -u
```

```powershell
Select-String -Path docs\*.md,docs\*\*.md,AGENTS.md -Pattern '\[[A-Z][A-Z0-9_]+\]' -AllMatches |
  ForEach-Object { $_.Matches.Value } | Sort-Object -Unique
```

### 3. Fill in this order

1. `foundation.md`: lifecycle stage, source basis, active modules, identity, open decisions.
2. `glossary.md` and `evidence.md`: terms, sources, assumptions, pinned versions.
3. `brd.md` → `prd.md` → `bpd.md`.
4. `sad.md` → `sdd.md` → `data-model.md` → `api.md` → `security.md`.
5. `dsd.md`, `test-plan.md`, `build.md`, `ops.md`.
6. `flow.md`, `sprint.md`.
7. `AGENTS.md` and `index.md`.
8. Record each answered `foundation.md` §14 question as an ADR.

### 4. Delete what does not apply

Remove inactive modules, and write `Not applicable — [reason]` in a core section that does not apply. Never leave an unfilled placeholder in a section you keep.

### 5. Verify links

Every relative link must resolve after you rename or delete files.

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
