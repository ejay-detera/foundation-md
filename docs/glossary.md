# Glossary: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [Grounding](grounding.md) · [Data model](data-model.md) · [BRD](brd.md) · [PRD](prd.md)

---

> **Rule.** One term, one meaning. Use the **canonical** term in code identifiers, UI copy, API fields, and documents. If you need a new term, add it here in the same change. If a term is not here and its meaning is not obvious, ask — do not guess a definition.

---

## 1. Domain Terms

| Term (canonical) | Definition | Do **not** use | Defined in | Code identifier |
|---|---|---|---|---|
| [TERM_1] | [ONE_SENTENCE_DEFINITION] | [SYNONYMS_TO_AVOID] | [DOC §] | `[CODE_NAME]` |
| [TERM_2] | [DEFINITION] | [SYNONYMS] | [DOC §] | `[CODE_NAME]` |

## 2. Roles

One name per role across docs, code, database, and UI.

| Role (canonical) | Who this is | Code / DB value | Surface | Status |
|---|---|---|---|---|
| [ROLE_1] | [DESCRIPTION] | `[role_value]` | [SURFACE] | [STATUS: ✅ / 🟡 / ⬜ / ❓] |
| [ROLE_2] | [DESCRIPTION] | `[role_value]` | [SURFACE] | [STATUS: ✅ / 🟡 / ⬜ / ❓] |

## 3. States and Statuses

Every enum or state machine value, with its meaning. The legal transitions live in [`data-model.md`](data-model.md) §4. Implementation status marks (`✅ 🟡 ⬜ ❓ ❌`) and inline `N/A — [REASON]` live in [`grounding.md`](grounding.md) §3; keep decision readiness (`Approved`, `TBD`) separate.

| Entity | State | Meaning | Terminal? | UI label |
|---|---|---|:---:|---|
| [ENTITY] | `[state_1]` | [MEANING] | No | [LABEL] |
| [ENTITY] | `[state_2]` | [MEANING] | Yes | [LABEL] |

## 4. Acronyms and Abbreviations

| Acronym | Expansion | Notes |
|---|---|---|
| BRD / BPD / PRD / SAD / SDD / DSD | Business Requirements / Business Product / Product Requirements / Software Architecture / System Design / Design System Document | Suite documents — see [`index.md`](index.md) |
| ADR | Architecture and Decision Record | See [`adr/README.md`](adr/README.md) |
| [ACRONYM] | [EXPANSION] | [NOTES] |

## 5. Ambiguous or Banned Terms

Words that mean different things to different readers.

| Word | Problem | Use instead |
|---|---|---|
| "partner" | Implies an agreement | "prospective target" until signed ([`evidence.md`](evidence.md) §6) |
| "live" / "production" | Implies real users or real value | State the actual environment ([`ops.md`](ops.md) §1) |
| "compliant" / "certified" | Implies an attestation | Describe the control and name the outstanding review |
| "done" | Ambiguous | Use the status vocabulary in [`grounding.md`](grounding.md) §3 |
| [AMBIGUOUS_WORD] | [PROBLEM] | [PREFERRED_TERM] |

## Self-Check

- [ ] Every role in code appears in §2 with the same spelling
- [ ] Every enum value in [`data-model.md`](data-model.md) appears in §3
- [ ] No synonym listed under "Do not use" appears in code or UI copy
- [ ] Terms used in the PRD and BRD are defined here
