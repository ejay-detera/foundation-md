# Module: AI Component

**Activate when** the running product calls an LLM or ML model (inference, embeddings, retrieval, prediction). Record activation in [`foundation.md`](../foundation.md) §0 (Active Modules). If none exists, delete this file and write `Not applicable` in [`sdd.md`](../sdd.md) §7.

**Source of truth:** [`foundation.md`](../foundation.md) · **Grounding:** [`grounding.md`](../grounding.md)

This module governs AI **inside the product**. Rules for AI **agents building the product** are in [`grounding.md`](../grounding.md) and `AGENTS.md`.

---

## 1. Inventory

| Component | Model / provider | Pinned version | Purpose | Input data | Output used for | Status |
|---|---|---|---|---|---|---|
| [COMPONENT] | [MODEL] | [VERSION: verify in [`evidence.md`](../evidence.md) §5] | [PURPOSE] | [DATA] | [USE] | ✅ / 🟡 / ⬜ |

## 2. Rules

1. **Human in the loop** for any output that affects money, identity, safety, legal standing, or access. The model advises; a person or a deterministic rule decides.
2. **Validate output.** Parse against a schema. Reject and fall back on failure. Never execute or render model output unescaped.
3. **Ground it.** State the allowed sources (retrieval corpus, tools). If grounding is absent, the answer must say it cannot verify.
4. **No unnecessary personal data** goes to a provider. Any exception needs an accepted [ADR](../adr/README.md).
5. **Treat all retrieved and user text as untrusted.** Prompt injection is a threat in [`security.md`](../security.md) §4.
6. **Version prompts.** Prompts live in `[PROMPT_PATH]`, reviewed like code.
7. **Disclose.** Users know when content is AI-generated: [DISCLOSURE_PLACEMENT].
8. **No invented performance.** Accuracy, cost, and latency figures need an evaluation run recorded in [`evidence.md`](../evidence.md) §3.

## 3. Evaluation

| Metric | Method | Dataset | Target | Baseline | Status |
|---|---|---|---|---|---|
| [METRIC: e.g., factual accuracy] | [METHOD] | [`[EVAL_SET_PATH]`] | **TBD** | Not measured | ⬜ |

Rerun on any model, prompt, or retrieval change.

## 4. Failure Modes

| Failure | Detection | Fallback | Owner |
|---|---|---|---|
| Hallucinated content | [EVAL / USER REPORT] | [FALLBACK] | [OWNER] |
| Prompt injection | [DETECTION] | [FALLBACK] | [OWNER] |
| Provider outage or rate limit | [DETECTION] | [FALLBACK] | [OWNER] |
| Model drift after provider update | Pinned version + evals | [FALLBACK] | [OWNER] |

## 5. Cost, Latency, Logging

Budgets: **TBD**. Log prompts and outputs only with redaction ([`security.md`](../security.md) §7). Retention: [TBD].

## Self-Check

- [ ] Every component names a pinned model version
- [ ] High-impact outputs have a human or deterministic gate
- [ ] No unmeasured accuracy, cost, or latency claim appears
- [ ] Injection threats are in the threat model
