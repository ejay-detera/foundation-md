# Architecture & Decision Records: [PROJECT_NAME]

Primary decision memory for humans and AI agents. Before editing a subsystem, check the **Scoped Index** below for ADRs matching that path. Follow `accepted` ADRs; do not re-propose rejected options without new evidence.

## 1. Where Should This Rule or Rationale Live?

Climb the **Inverse Trust Pyramid** first—prose is the last resort:

| Situation | Put it here |
|---|---|
| Invalid state or bad import pattern | Type system, API design, or directory boundary |
| Recurring style/bug pattern caught in review | Lint rule, static check, or automated test |
| Durable, hard-to-reverse, or cross-cutting choice (stack, auth, data, custody, tooling, scope cut) | **New ADR here** (`ADR-NNNN-short-title.md`) |
| Small, local, easily reversible implementation choice | PR description |
| Temporary workaround or known limit | `shortcut: <limit>, <upgrade trigger>` (tracked in `runbook.md` if shared) |
| Explaining *what* a line of code does | Nowhere — delete the comment and make the code clearer |

## 2. Rules

1. One decision per file: `ADR-NNNN-short-title.md` copied from [`ADR-0000-template.md`](ADR-0000-template.md).
2. Keep required YAML frontmatter: `id`, `status`, `date`, `scope`, `supersedes`.
3. Never edit an `accepted` ADR's decision body. To change course, add a new ADR with `supersedes: ADR-NNNN` and change only the old ADR's `status` to `superseded`.
4. Add every new ADR to the Scoped Index below (`scripts/check-docs.mjs` enforces frontmatter and index sync).
5. Answer open questions from [`foundation.md`](../foundation.md) §4 here, then update that row.

## 3. Scoped Index

Keep this table in sync with every `ADR-NNNN-*.md` file in this directory (excluding `ADR-0000-template.md`).

| ID | Title | Status | Scope | Date | Supersedes |
|---|---|---|---|---|---|
| — | *(no accepted ADRs yet)* | — | — | — | — |
