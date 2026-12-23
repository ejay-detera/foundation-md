# Module: AI Component

**Activate when** the running product calls an LLM or ML model (inference, embeddings, retrieval, prediction). Copy into `docs/modules/ai-component.md` and record activation in `docs/foundation.md` §3.

This module governs AI **inside the product**. Rules for AI **agents building the product** live in `AGENTS.md`.

## 1. Inventory

| Component | Model / provider | Pinned version | Purpose | Input data | Status |
|---|---|---|---|---|---|
| [COMPONENT] | [MODEL] | [PINNED_VERSION] | [PURPOSE] | [DATA] | [planned / partial / verified] |

## 2. Rules

1. **Human-in-the-loop or deterministic policy gate:** Outputs affecting money, identity, safety, legal standing, or access never authorize state mutations alone.
2. **Schema validation:** Parse model output against a strict schema before rendering or invoking actions; reject and fall back safely on invalid output.
3. **Least-privilege tools & tenant isolation:** Tool calls inherit the caller's permissions (`docs/security.md` §3); retrieval enforces tenant/owner filtering before context assembly.
4. **Ground it:** State allowed sources (retrieval corpus, tools). When grounding is absent, return an explicit inability to verify.
5. **Sensitive-data & provider policy:** Keep unnecessary PII/regulated data out of third-party calls; provider retention terms require an accepted ADR.
6. **Untrusted text:** Treat retrieved and user text strictly as data—prompt injection and indirect injection belong in `docs/security.md`.
7. **Pinned provenance:** Track model ID, prompt version (`[PROMPT_PATH]`), and retrieval corpus version in config/code.
8. **Disclose:** Label AI-generated content/recommendations clearly (`[DISCLOSURE_PLACEMENT]`).
9. **Eval gates:** Accuracy, cost, and latency claims require a dated eval run; model, prompt, or retrieval changes block release until evals rerun.

## 3. Evaluation & Failure Modes

| Metric | Method / dataset | Target | Baseline | Status |
|---|---|---|---|---|
| [e.g., factual accuracy] | `[EVAL_SET_PATH]` | **TBD** | Not measured | planned |

| Failure | Detection | Fallback | Owner |
|---|---|---|---|
| Hallucinated output | [EVAL / REPORT] | [FALLBACK] | [OWNER] |
| Prompt injection | [DETECTION] | [FALLBACK] | [OWNER] |
| Provider outage / rate limit | [DETECTION] | [FALLBACK] | [OWNER] |

## 4. Cost, Rate Limits & Logging

Per-user/tenant token & spend budgets: **TBD** (enforce hard caps before provider calls). Redact PII/secrets from prompt/output logs. Retention: **TBD**.

## 5. Self-Check

- [ ] Pinned model, prompt, and retrieval versions tracked
- [ ] High-impact outputs pass a human or deterministic gate
- [ ] Retrieval enforces tenant isolation and tools run least-privilege
- [ ] Injection threats and fallback/timeout paths tested
