# Data Model: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [SDD](sdd.md) · [Glossary](glossary.md) · [Security](security.md) · [API](api.md) · [Build](build.md) · [Grounding](grounding.md)

---

> **As-built rule.** The schema in `[MIGRATIONS_PATH]` is the authority for what exists. This document is derived. If they disagree, the schema wins; fix this file in the same change. Derive current behavior from the **whole migration sequence** or from live introspection, not from one early migration.
>
> Do not invent a table, column, or constraint. Verify against the schema first.

---

## 1. Conventions

| Topic | Rule |
|---|---|
| Naming | [e.g., snake_case plural tables, singular enum names] |
| Primary keys | [TYPE and generation] |
| Timestamps | [`created_at`, `updated_at`; timezone rule] |
| Deletion | [Hard / soft / append-only. State per entity in §3] |
| Tenancy | [None / row-level by `[TENANT_COLUMN]`] |
| Numeric values | [Types for money and counts. Never floating point for exact values] |

## 2. Entity Overview

Entity count: [N], counted from the schema, not from this file.

```mermaid
erDiagram
  [ENTITY_A] ||--o{ [ENTITY_B] : "[RELATIONSHIP]"
  [ENTITY_B] }o--|| [ENTITY_C] : "[RELATIONSHIP]"
```

| Group | Entities |
|---|---|
| Identity and access | [ENTITIES] |
| Core domain | [ENTITIES] |
| Audit / evidence | [ENTITIES] |
| Reference data | [ENTITIES] |

## 3. Entity Catalog

Copy this block per entity. Mark PII.

### [ENTITY_NAME]

Purpose: [ONE_SENTENCE]. Deletion: [policy]. Migration: `[FILE]`.

| Field | Type | Null | Default | Constraint | PII | Description |
|---|---|:---:|---|---|:---:|---|
| `id` | [TYPE] | No | [GEN] | PK | No | |
| `[FIELD]` | [TYPE] | [Y/N] | [DEFAULT] | [FK / CHECK / UNIQUE] | [Y/N] | [DESCRIPTION] |

## 4. States and Transitions

State names match [`glossary.md`](glossary.md) §3.

```mermaid
stateDiagram-v2
  [*] --> [STATE_1]
  [STATE_1] --> [STATE_2]: [EVENT]
  [STATE_2] --> [STATE_3]: [EVENT]
```

| Entity | From | To | Allowed when | Enforced at |
|---|---|---|---|---|
| [ENTITY] | `[state_1]` | `[state_2]` | [CONDITION] | [DB trigger / app / both] |

## 5. Constraints and Invariants

| Invariant | Enforced at | Test |
|---|---|---|
| [e.g., confirmed records cannot be edited] | [DB / app] | [TEST_ID in [`test-plan.md`](test-plan.md)] |

Never weaken an append-only, workflow, or integrity rule to make a test pass.

## 6. Access Control per Entity

Policy source: `[POLICY_PATH]`. Live policy count: [N], from introspection. The matrix of roles to actions is in [`security.md`](security.md) §5.

| Entity | Read | Write | Mechanism |
|---|---|---|---|
| [ENTITY] | [ROLES] | [ROLES] | [RLS / API check] |

## 7. Classification and Retention

| Entity | PII | Retention | Disposal | Legal basis |
|---|:---:|---|---|---|
| [ENTITY] | [Y/N] | **TBD** | [METHOD] | **TBD** |

Retention values are decisions. Leave `TBD` until decided (record in an [ADR](adr/README.md)).

## 8. Migrations

| Topic | Rule |
|---|---|
| Location and naming | `[MIGRATIONS_PATH]`, `[NAMING_PATTERN]` |
| Direction | [Forward-only / reversible] |
| Who runs them | [PERSON or PIPELINE] |
| Verification | `[MIGRATION_TEST_COMMAND]` |
| Edited after merge? | Never. Add a new migration |

## 9. Derived Data

| Projection / view / analytics table | Source | Refresh | Used by |
|---|---|---|---|
| [NAME] | [SOURCE] | [TRIGGER or SCHEDULE] | [CONSUMER] |

## 10. Open Data Decisions

| # | Decision | Blocks | ADR |
|---|---|---|---|
| 1 | [DECISION] | [ITEM] | [ADR-NNNN or —] |

---

## Self-Check

- [ ] Entity and enum counts come from the schema
- [ ] Every PII field is marked
- [ ] Every enum value appears in the glossary
- [ ] Every state machine lists enforcement
- [ ] Retention is a decision or `TBD`, never a guess
