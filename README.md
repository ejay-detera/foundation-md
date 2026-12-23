# foundation-md (v2)

A lean, ADR-first documentation starter for software projects built with AI coding agents. Designed around **high autonomy inside hard boundaries**: minimal context bloat, mechanical enforcement over prose manuals, explicit error handling on every new feature, and a safe `staging` → `main` release gate.

---

## Why v2?

v1 shipped 19 mandatory docs (~4,300 lines) with heavy duplication and rule overload. Research and production engineering practice (Lauren Tan's *Inverse Trust Pyramid*, Mitchell Hashimoto's *Harness Engineering*, OpenAI/Anthropic/Augment studies, and real `AGENTS.md` files from Claude Code, OpenCode, Bun, Zed, and Supabase) consistently show the same pattern:

- **Keep `AGENTS.md` short (~90–100 lines)** as the sole root map and pair every "Don't" with a "Do".
- **Move decisions into scoped ADRs (`docs/adr/`)** so agents load only the *why* and rejected options for the files they touch.
- **Ban routine AI comments & unsolicited `.md` files** — future agents copy commented workarounds and treat stray prose as permanent rules.
- **Climb the Trust Pyramid** — enforce mistakes via types, directory boundaries, lint rules, and tests before adding prose.
- **Hard floor, open ceiling** — enforce security, error handling, anti-slop UI craft, and CI gates strictly; grant creative freedom everywhere above them.

---

## Layout

```text
foundation-md/
├── AGENTS.md                     sole root agent map (~90 lines; hard cap 150)
├── README.md                     this file (do not copy)
├── CUSTOMIZING.md                intake, brownfield, Day-1 CI/staging setup (do not copy)
├── .github/workflows/ci.yml      runs check-docs.mjs on PRs to staging & main
├── scripts/check-docs.mjs        zero-dep validator (links, fences, tokens, budget, ADR sync, --check-drift)
├── tests/template-cases.md       synthetic validation cases (do not copy)
├── docs/                         copy this whole folder into <project>/docs/
│   ├── foundation.md             purpose, lifecycle stage, active extras, non-goals, open questions
│   ├── prd.md                    features, user stories, error paths, runtime verification map
│   ├── adr/                      MADR 4.0 minimal + YAML scope frontmatter
│   │   ├── README.md             ADR vs lint/test/PR table + path-scoped index
│   │   └── ADR-0000-template.md
│   ├── architecture.md           trust boundaries, layer rules, code/schema pointers
│   ├── runbook.md                setup, observable dev logs, env var names, deploy/rollback, shortcuts
│   ├── security.md               trust boundaries, authz matrix, secrets, supply chain, review status
│   └── git-workflow.md           feature branch -> PR to staging -> CI auto-squash -> ASK FIRST main
└── extras/                       opt-in only — copy single files when a project needs them
    ├── ci-template.yml           starter GitHub Actions CI workflow
    ├── dsd.md                    UI design system & full anti-slop craft bans (paired Do/Don't)
    ├── spec-template.md          lightweight per-feature execution spec
    ├── business-brief.md         merged BRD + BPD for commercial/client/competition repos
    └── modules/                  payments-ledger, mobile-client, ai-component
```

---

## Quick Start

1. **Copy the core only** (never copy `extras/` wholesale):
   ```bash
   cp -r foundation-md/docs my-project/docs
   cp foundation-md/AGENTS.md my-project/AGENTS.md
   mkdir -p my-project/scripts my-project/.github/workflows
   cp foundation-md/scripts/check-docs.mjs my-project/scripts/check-docs.mjs
   cp foundation-md/extras/ci-template.yml my-project/.github/workflows/ci.yml
   ```
   PowerShell:
   ```powershell
   Copy-Item foundation-md\docs my-project\docs -Recurse
   Copy-Item foundation-md\AGENTS.md my-project\AGENTS.md
   New-Item -ItemType Directory -Force my-project\scripts, my-project\.github\workflows | Out-Null
   Copy-Item foundation-md\scripts\check-docs.mjs my-project\scripts\check-docs.mjs
   Copy-Item foundation-md\extras\ci-template.yml my-project\.github\workflows\ci.yml
   ```
2. **Copy only needed `extras/`** (e.g., `extras/dsd.md` → `my-project/docs/dsd.md` for UI apps, `extras/business-brief.md` for commercial projects, or `extras/modules/*.md`).
3. **Fill `[PLACEHOLDER]` tokens** following [`CUSTOMIZING.md`](CUSTOMIZING.md), then run:
   ```bash
   node scripts/check-docs.mjs --mode=project
   ```
4. **Bootstrap `staging` + branch protection** using [`docs/git-workflow.md`](docs/git-workflow.md) §4.

> **Multi-agent compatibility:** `AGENTS.md` works natively across Codex, Claude Code, Cursor, Windsurf, Copilot, Zed, OpenCode, and Gemini CLI. If a legacy tool requires `CLAUDE.md`, create one containing only `@AGENTS.md`. For large monorepos, keep root `AGENTS.md` lean and add nested `<package>/AGENTS.md` files.

---

## Migrating from v1

v2 removes 15 overlapping v1 files from HEAD (all preserved in git history): `index.md` → folded into `AGENTS.md`; `sad.md` + `sdd.md` → `architecture.md`; `build.md` + `ops.md` → `runbook.md`; `brd.md` + `bpd.md` → `extras/business-brief.md`; `grounding.md` → core invariants in `AGENTS.md`; `flow.md` + `sprint.md` → `prd.md` Feature Map + your issue tracker; `data-model.md`, `api.md`, `evidence.md`, `glossary.md`, `test-plan.md` → replaced by direct code/schema/lockfile pointers. Do **not** overwrite existing project ADRs or verified runtime facts.

## License

Offered without restriction. Use, adapt, and share freely.
