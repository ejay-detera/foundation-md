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

1. **Human-in-the-loop vs. deterministic policy gate:** Any output affecting money, identity, safety, legal standing, or access requires human approval or a reviewed, deterministic policy gate—the model alone never authorizes state mutations.
2. **Output-to-action schema validation:** Parse model output against a strict schema before rendering or invoking actions. Reject and fall back safely on validation failure; never execute unvalidated or unescaped output.
3. **Tool permission scopes & retrieval tenant isolation:** Model tool calls inherit the caller's least-privilege permissions (`security.md` §5); retrieval corpora enforce strict tenant/owner filtering before context assembly.
4. **Ground it:** State allowed sources (retrieval corpus, tools). If grounding is absent, the response must state it cannot verify.
5. **Sensitive-data & provider policy:** No unnecessary personal or regulated data goes to third-party providers; zero-retention/provider data-handling terms require an accepted [ADR](../adr/README.md).
6. **Treat all retrieved and user text as untrusted:** Prompt injection and indirect injection are threats in [`security.md`](../security.md) §4.
7. **Versioned artifacts & provenance:** Track pinned model ID, prompt version (`[PROMPT_PATH]`), and retrieval index/corpus version in [`evidence.md`](../evidence.md) §5.
8. **Disclose:** Users know when content or recommendations are AI-generated: [DISCLOSURE_PLACEMENT].
9. **Eval gates & no invented performance:** Accuracy, cost, and latency claims require a dated evaluation run in [`evidence.md`](../evidence.md) §3. Model, prompt, or retrieval changes block release until evals rerun.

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

## 5. Cost, Rate Limits, and Logging

Per-user/tenant token & spend budgets: **TBD** (enforce hard caps before provider calls). Log prompts and outputs only with PII/secret redaction ([`security.md`](../security.md) §7). Retention: **TBD**.

## Self-Check

- [ ] Every component names pinned model, prompt, and retrieval versions
- [ ] High-impact outputs pass a human or reviewed deterministic gate
- [ ] Retrieval enforces tenant/permission isolation and tools run least-privilege
- [ ] No unmeasured accuracy, cost, or latency claim appears
- [ ] Injection threats and fallback behaviors are tested and in [`security.md`](../security.md) §4
