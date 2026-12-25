# Feature Spec: [FEATURE_NAME]

**Status:** Draft / Active / Shipped (delete or archive once merged) · **Owner:** [OWNER] · **PRD ref:** `[F-NN]` · **Branch:** `feat/[SLUG]`

> Use only for complex or net-new architectural features where a short plan before coding prevents wasted churn. Small features belong straight in `docs/prd.md` and the PR description.

## 1. Goal & Non-Goals

- **Goal:** [1–2 sentences on user outcome.]
- **Non-goals:** [What this PR intentionally skips.]

## 2. Design & Contracts

- **Affected boundaries / ADRs:** [Link matching `docs/adr/` files, or note new ADR needed.]
- **Files / modules touched:** [Name entry points, feature module, logic module(s), and boundary/I/O adapter functions before coding; mark inapplicable layers `N/A`.]
- **Data / API shape changes:** [Schema migration, endpoint contract, or `None`.]
- **High-risk boundary?** `[No | Yes — auth / payment / custody / secrets / destructive migration → stop for human review even on staging PR]`

## 3. Failure Modes & Error Handling

| Failure case | Expected backend / core behavior | Expected UI / caller behavior | Negative test |
|---|---|---|---|
| Invalid input | [Reject with typed error] | [Inline error, preserve input] | `[TEST_NAME]` |
| Unauthorized / forbidden | [Deny server-side, zero leak] | [Clear denial state] | `[TEST_NAME]` |
| Timeout / dependency down | [Timeout + bounded retry or fail closed] | [Retry option, no blank crash] | `[TEST_NAME]` |

## 4. Verification Plan

- [ ] Failing test written first (or agreed public boundary test)
- [ ] Happy path + error paths covered
- [ ] Runtime check executed (`[COMMAND_OR_FLOW]`)
