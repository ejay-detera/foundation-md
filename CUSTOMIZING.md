# Customizing `foundation-md` for a Project

> **Template-only guide.** Do **not** copy this file into a downstream project unless you keep it as a team onboarding reference. Copied `AGENTS.md` and `docs/index.md` remain self-contained without linking here.

---

## 1. Template Mode vs. Project Mode

| Mode | Where | Rules |
|---|---|---|
| **Template mode** | This repository | `[UPPER_SNAKE_CASE]` tokens and clearly labeled examples are valid. Never mark placeholder capabilities `✅`. |
| **Project mode** | Downstream copy | Every applicable field holds verified evidence, an approved decision, or an explicit unresolved/unassessed state (`TBD`, `Not stated`, `❓`). |

Canonical status marks ([`docs/grounding.md`](docs/grounding.md) §3): `✅` built & verified · `🟡` partial/simulated/gated/unverified brownfield · `⬜` confirmed absent/planned · `❓` not yet assessed · `❌` out of scope · `N/A — [REASON]` inapplicable section/module.

---

## 2. Minimum Project Profile (Intake)

Collect from the user, source brief, or existing codebase before populating derivative docs. Leave anything unconfirmed as `TBD` or `Not stated`.

1. **System type & surfaces:** Website, web app, CLI, library, backend API, mobile app, or multi-surface.
2. **Lifecycle stage:** `Concept` | `Build` | `Pilot` | `Production` (set in `docs/foundation.md` §0).
3. **Source basis:** Brief/proposal, discovery notes, or existing repository (`S-01` in `docs/evidence.md` §2).
4. **Users, operators, & tenancy:** Primary actors, account model (none / single-tenant / multi-tenant), and trust model.
5. **Scope & explicit non-goals:** Core workflows and what v1 explicitly excludes.
6. **Data & sensitivity:** Persistence type (none / relational / document / files), PII/regulated data, retention owner.
7. **External dependencies & decision owners:** Third-party APIs, auth provider, hosting target, and named decision approvers.

---

## 3. Applicability Matrix

Decide before filling docs. Every project assesses **Security**; individual controls may be `N/A — [REASON]`.

| Capability / Domain | If Applicable | If Not Applicable |
|---|---|---|
| **UI / Client** | Fill `docs/dsd.md` (choose *Persuade/Experience* vs *Operate/Read* surface mode) | Replace `docs/dsd.md` body with `N/A — [REASON]` (e.g., CLI/headless API) |
| **HTTP / RPC API** | Fill `docs/api.md` + link machine contract | Write `N/A — [REASON]` in `docs/api.md` |
| **Persistence / Schema** | Fill `docs/data-model.md` from migrations/schema | Write `N/A — stateless / no persistence` in `docs/data-model.md` |
| **Commercial / Pricing** | Fill `docs/bpd.md` (separate observed vs target vs estimate) | Write `N/A — internal tool / OSS library` in `docs/bpd.md` |
| **Payments & Ledger** | Set `Y` in `docs/foundation.md` §0; keep `docs/modules/payments-ledger.md` | Set `N` in §0; prune file + incoming links together (§7) |
| **Mobile Client** | Set `Y` in `docs/foundation.md` §0; keep `docs/modules/mobile-client.md` | Set `N` in §0; prune file + incoming links together (§7) |
| **Runtime AI / LLM** | Set `Y` in `docs/foundation.md` §0; keep `docs/modules/ai-component.md` | Set `N` in §0; prune file + incoming links together (§7) |

---

## 4. Greenfield Fill Order

1. **`docs/foundation.md`:** Lifecycle stage, source basis, module applicability, identity, workflows, non-goals, open decisions (§14).
2. **`docs/evidence.md` & `docs/glossary.md`:** Source register (`S-NN`), canonical domain terms, roles, and states.
3. **`docs/brd.md` → `docs/prd.md` → `docs/bpd.md`:** Business outcomes, user stories (`US-NN`), non-goals, commercial model.
4. **`docs/sad.md` → `docs/sdd.md` → `docs/data-model.md` → `docs/api.md` → `docs/security.md`:** Architecture, stack rationale, lockfile pins in `evidence.md` §5, invariants, contracts, threats/controls.
5. **`docs/dsd.md` → `docs/test-plan.md` → `docs/build.md` → `docs/ops.md`:** Design tokens/surface modes, validation gates, setup/commands, environments/runbooks.
6. **`docs/flow.md` → `docs/sprint.md`:** Verified status map and ready sprint backlog.
7. **`AGENTS.md` & `docs/index.md`:** Replace `[PLACEHOLDER]` tokens in agent rules and update platform summary.
8. **`docs/adr/`:** Record an ADR for each resolved `foundation.md` §14 decision.

---

## 5. Brownfield Adoption Protocol (Existing Codebases)

When adding `foundation-md` to an existing repository, **never overwrite existing runtime evidence with greenfield defaults**:

1. **Dependencies & Stack:** Parse lockfiles and manifests (`package-lock.json`, `pnpm-lock.yaml`, `composer.lock`, `Cargo.lock`, etc.) → populate resolved versions in `docs/evidence.md` §5 and architecture rationale in `docs/sad.md` §2.
2. **Routes, Schema & Tests:** Scan routes/controllers, migrations/schemas, and test suites → populate `docs/api.md`, `docs/data-model.md`, and `docs/flow.md`. Mark existing unverified code `🟡` (built, unverified) and uninspected areas `❓` (`Not assessed`) until tests actually execute.
3. **Design Tokens:** Inspect `[THEME_FILE_PATH]` or stylesheets → populate `docs/dsd.md` §2 without inventing hex values.
4. **Deployment & Users:** Preserve observed customer/environment facts in `docs/bpd.md` and `docs/ops.md`; never assume "zero users" or "no production" without checking.

---

## 6. Placeholder Contract & Lifecycle Gates

- **Single tokens (`[PROJECT_NAME]`, `[LINT_COMMAND]`):** Required in project mode for applicable sections. Distinguish from choice blocks (`[A / B / C]`), markdown links, and synthetic code examples.
- **Unresolved markers (`TBD`, `Not stated`, `❓`):** Leave intact when genuinely unknown or uninspected. Never fabricate prose to clear a placeholder.
- **Lifecycle gates:**
  - *Concept:* Sourced intent, non-goals, and open questions visible.
  - *Build:* Decisions, API/data contracts, and security boundaries settled for the next deliverable story.
  - *Pilot / Production:* Applicable security reviews, operational runbooks, restore/rollback checks, and measured baselines recorded.

---

## 7. Link-Safe Pruning & Validation Handoff

- **Inactive modules:** Either keep the file marked `N/A — [REASON]` or delete it **and** remove every incoming link/checklist reference across `docs/` (`foundation.md`, `index.md`, `sad.md`, `sdd.md`, `security.md`, `dsd.md`, `test-plan.md`, `build.md`, `ops.md`) in the same commit.
- **Mechanical check:** Run `node scripts/check-docs.mjs --mode=project` (when present) to verify zero broken relative links, balanced code fences, and zero unfilled required `[UPPER_SNAKE_CASE]` tokens.
- **Handoff summary:** Report confirmed scope, remaining `TBD`/`❓` unknowns, active modules, next ready stories, named owners, and actual command outputs.
