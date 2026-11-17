# Evidence Registers: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [Grounding protocol](grounding.md) · [ADR index](adr/README.md) · [Glossary](glossary.md)

---

> **Purpose.** The ground truth an agent cites instead of guessing. If a fact, number, name, version, or assumption is not in this file (or in code, or in `foundation.md`), it is **not established**.
>
> **Rules.** Append; do not silently edit history. Retire a claim by moving it to §7. Dates use `YYYY-MM-DD`. The vocabulary is defined in [`grounding.md`](grounding.md) §3.

---

## 1. How to Use

| You need to… | Do this |
|---|---|
| Cite a number | Find or add a row in §3 with a source from §2. No row → write `Not validated` |
| Name an organization | Check §6. Default status is **Prospective target** |
| Rely on a guess | Add it to §4 first so it can be challenged |
| Use a library API | Check §5 for the pinned version and docs URL, then read those docs |
| Re-introduce a removed claim | Check §7 first — it was removed for a reason |

---

## 2. Source Register

| ID | Source | Type | Date | Owner | Location / URL | Supports |
|---|---|---|---|---|---|---|
| S-01 | [SOURCE_NAME] | [Brief / Proposal / Interview / Research / Regulation / Vendor doc / Dataset] | [DATE] | [OWNER] | [PATH_OR_URL] | [WHAT_IT_SUPPORTS] |
| S-02 | [SOURCE_NAME] | [TYPE] | [DATE] | [OWNER] | [PATH_OR_URL] | [WHAT_IT_SUPPORTS] |

---

## 3. Claims Ledger

Scope this ledger to **empirical, business, comparative, regulatory, and performance claims**. Section numbers, identifiers, syntax examples, and explicitly chosen policy thresholds are not measurements; record a policy target or estimate with its decision owner, basis, uncertainty, and validation plan rather than labeling it an observed result.

| ID | Claim | Type | Used in (dependents) | Source | Status | Verified (rev / env / date) | Re-verify by |
|---|---|---|---|---|---|---|---|
| C-01 | [CLAIM_TEXT] | [Number / Comparison / Regulatory / Performance] | [DOC §] | S-[NN] | **Validated** / **Not validated** | [REV / ENV / DATE] | [DATE] |

---

## 4. Assumptions Register

| ID | Assumption | Why assumed | Risk if wrong | Validate by | Owner | Affected dependents | Status |
|---|---|---|---|---|---|---|---|
| A-01 | [ASSUMPTION] | [REASON] | [IMPACT] | [DATE_OR_EVENT] | [OWNER] | [DOCS / REQS / TESTS] | Open / Validated / Invalidated |

Rules: an assumption that blocks a P1 story must be validated or escalated before the story starts. An **Invalidated** or stale assumption triggers a review of every listed dependent requirement, document, control, and test.

---

## 5. Verified Technical References

Resolved versions come from the **lockfile** (not manifest compatibility ranges or memory) and note deployed runtime versions where they differ. Re-verify after any dependency change.

| Package / Service | Resolved version | Lockfile / provenance | Official docs (versioned) | Verified (rev / date) | Version-specific notes |
|---|---|---|---|---|---|
| [PACKAGE_1] | [VERSION] | `[LOCKFILE_PATH]` | [DOCS_URL] | [DATE] | [BREAKING_CHANGES_OR_GOTCHAS] |
| [FRAMEWORK] | [VERSION] | `[LOCKFILE_PATH]` | [DOCS_URL] | [DATE] | [NOTES] |
| [EXTERNAL_API] | [API_VERSION] | — | [DOCS_URL] | [DATE] | [NOTES] |

Also record accepted official references (e.g., OWASP ASVS, OpenAPI, RFC 9110/9457, WCAG 2.2) with verification dates here when relied upon by the project.

---

## 6. Entity Register

Organizations, agencies, vendors, and people named anywhere in the suite. Separate **entity identity** (an official source verifies the entity exists) from **relationship status** (never imply customer/partner status without dated evidence).

| Entity | Category | Relationship status | Evidence | Date | Notes |
|---|---|---|---|---|---|
| [ENTITY_1] | [Customer / Partner / Vendor / Regulator / Competitor] | **Prospective target** | None (or S-[NN] for public identity) | [DATE] | No agreement, conversation of record, or endorsement |

Allowed statuses, in order: **Prospective target** → **In conversation** (dated record) → **Agreement signed** (document reference). Only the last may be called a partner or customer.

---

## 7. Retired Claims

Claims removed for lack of source. Kept so they are not re-introduced.

| ID | Claim | Removed | Reason | Was used in |
|---|---|---|---|---|
| R-01 | [REMOVED_CLAIM] | [DATE] | [e.g., no source, source unverifiable, contradicted] | [DOC §] |

---

## Self-Check

- [ ] Every number used in the suite has a §3 row or is marked `Not validated` / `TBD`
- [ ] Every row in §3 cites a §2 source
- [ ] §5 matches the lockfile
- [ ] Every entity in the suite appears in §6 with a status
- [ ] Open assumptions that block P1 work are escalated
- [ ] No row is past its re-verify date without being flagged
