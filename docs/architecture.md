# Architecture: [PROJECT_NAME]

**Updated:** [DATE] · **Source of truth:** [`foundation.md`](foundation.md) · **Decisions:** [`adr/README.md`](adr/README.md)

> **Map, not encyclopedia.** Point to real schemas, OpenAPI specs, lockfiles, and code—never copy version lists, field tables, or endpoint payloads here where they will drift.

## 1. Inverse Trust Pyramid (How Quality Is Enforced)

1. **Architecture & Types:** directory layout, module boundaries, and strict types prevent illegal states from compiling.
2. **Static Analysis & Lint Rules:** turn every recurring review catch into a deterministic check (`[LINT_COMMAND]`, `[TYPE_CHECK_COMMAND]`). Configure your stack's native tool on Day 1 (before the first feature) using the starting defaults below — tune per project and exempt tests/generated files where needed:

| Guardrail | Starting default | Notes |
|---|---|---|
| Max file length | `400` lines (skip blank/comment lines) | Split cohesive responsibilities; never slice arbitrarily. |
| Max function length | `150` lines (skip blank/comment lines) | Relax in test files. |
| Cyclomatic complexity | `15` | Extract branches/helpers when a function stops reading linearly. |
| Empty error handlers | Error | Block empty catch/fallback blocks, including comment-only ones. |
| Unhandled async / errors | Error | Enable strict floating-promise / ignored-error checks for the stack. |
| Layer import boundaries | Error | Enforce the table in §2 mechanically via `[IMPORT_BOUNDARY_CHECK]`. |
| Inline rule disables | Review / error | Do not silence limits locally; ask before raising a threshold. |

> Size limits cannot judge whether a split makes sense. In review, verify each extracted file owns one clear responsibility instead of slicing one big file into arbitrary chunks. Stylesheet/layout bloat may need its own check outside code lint rules.
3. **Automated & Runtime Verification:** unit/integration/negative tests + exercising live flows from [`prd.md`](prd.md) §1.
4. **Prose (`AGENTS.md` / ADRs):** judgment calls only. Keep prose minimal.

## 2. System Topology

```mermaid
flowchart LR
  U["User / Caller"] --> C["[CLIENT_OR_INTERFACE]"]
  C --> B["[BACKEND_OR_CORE]"]
  B --> D["[DATA_STORE_OR_NONE]"]
  B --> X["[EXTERNAL_SERVICES_OR_NONE]"]
```

- **Load-bearing trust decision:** [WHERE_AUTHORITATIVE_VALIDATION_AND_AUTHZ_LIVE: e.g., server + DB constraints, never client UI].
- **Dependency direction:** `[DEPENDENCY_DIRECTION]` (forbidden cross-layer/reverse imports enforced by `[IMPORT_BOUNDARY_CHECK]` — linter rule, architecture test, compiler visibility, or module checker).

| Layer | Path | Holds | Boundary rule |
|---|---|---|---|
| Entry / composition root | `[ENTRY_POINT_PATH]` | App wiring, routing, top-level layout | No feature or domain logic |
| Feature modules | `[FEATURES_PATH]/<feature>/` | One screen or use-case, its parts, and local assets/styles | Does not import sibling features |
| Shared UI / presentation | `[SHARED_UI_PATH]` (or `N/A — no UI`) | Reusable presentation components | No I/O, DB, or backend calls |
| Stateful / domain logic | `[LOGIC_PATH]` | State, orchestration, pure rules (one concern per module) | No UI markup or transport code |
| Boundary / I/O adapter | `[IO_OR_API_PATH]` | Network, IPC, DB, or external SDK calls | Sole layer allowed to talk to external systems |

## 3. Code & Contract Pointers

| Concern | Authoritative location (code wins over prose) |
|---|---|
| Manifest & pinned versions | `[MANIFEST_AND_LOCKFILE_PATH]` |
| Database schema & migrations | `[MIGRATIONS_OR_SCHEMA_PATH]` (or `N/A — stateless`) |
| API / RPC contract | `[API_ROUTES_OR_OPENAPI_PATH]` (or `N/A — no API`) |
| Shared domain types & validation | `[TYPES_OR_SCHEMAS_PATH]` |
| Auth / permission enforcement | `[AUTH_POLICY_PATH]` (details: [`security.md`](security.md)) |
| Error types & boundary handling | `[ERROR_HANDLING_PATH]` |
| Feature entry points | [`prd.md`](prd.md) §1 |

## 4. Error Handling Standard

Every new feature or integration must handle failures explicitly—never swallow errors or return silent empty success:

- **Trust boundaries (API / CLI / workers):** parse and validate untrusted inputs; return typed, actionable errors (code, safe message, correlation ID; never stack traces or secrets to callers).
- **External calls & async flows:** explicit timeouts, bounded retries only where idempotent, and clear failure surfacing (no infinite hangs or silent fallback values).
- **User-facing surfaces:** explicit loading, empty, error, and retry/recovery states.
- **Verification:** at least one negative/failure test per new feature proving error and denial paths work.

## 5. Key Boundaries & External Integrations

| Dependency | Failure posture (timeout / retry / fallback) | ADR |
|---|---|---|
| [EXTERNAL_SERVICE_1] | [POSTURE_OR_TBD] | [ADR-NNNN or —] |

## 6. Architectural Constraints & Debt

- [CONSTRAINT_1] — [WHY_IT_EXISTS] ([ADR-NNNN or —]).
- Track temporary workarounds with `shortcut: <limit>, <upgrade trigger>` and mirror shared debt in [`runbook.md`](runbook.md) §5.
