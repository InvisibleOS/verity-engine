# 06 · Constraints and Mitigations

> [!NOTE]
> Every constraint below has a known mitigation, and none is architectural.

| Constraint | Why it exists | Mitigation |
| --- | --- | --- |
| **Requires a computable domain** | Deterministic verification needs a structured source of truth to execute against. Pure free-text corpora with no relational backing cannot be verified this way. | A scoping decision rather than a defect — enterprise data where hallucination costs most (ERP, finance, claims, clinical, logistics) is overwhelmingly structured. Where a domain is mixed, Layer 0 and Tiers 1–2 still operate fully, and Tier 3 verifies the structured subset while free-text claims fall back to flagging. |
| **Requires open model weights** | Logit and attention extraction need access to internal states, so closed API endpoints cannot support Tiers 1 and 2. | Aligns with the target deployment: on-premises models in air-gapped environments. The constraint that rules out third-party APIs is the same one these customers already impose for compliance reasons. |
| **Tier 1 cannot catch confident fabrication** | POS-CES reads logits, and a confident fabrication is a low-entropy object by definition. The measured case (0.117 nats) lands inside the fifth percentile of F<sub>metric</sub>. | This is precisely why Tiers 2 and 3 exist. No percentile that preserves usable coverage would catch it; attention attribution and SQL execution do. |
| **Text-to-SQL introduces a neural step** | Claim-to-query translation uses a model, which in principle could mistranslate. | Contained three ways: fixed narrow schema, execution-based reconciliation, and fail-closed handling so a translation failure becomes over-refusal rather than a false pass. The model proposes a query; arithmetic decides truth. |
| **Over-refusal risk** | Any circuit breaker can halt on a correct answer. v1 never measured this. | Largely dissolved by the percentile operating point: F<sup>−1</sup>(0.99) *is* a 1% per-token false-positive rate on non-hallucinated data. Risk-Coverage curves and AURC then quantify the full trade-off, making aggressiveness a tunable business decision. |
| **POS-CES needs offline calibration** | Two reference CDFs (F<sub>metric</sub>, F<sub>prose</sub>) must be built from known-good generations per model and domain. | A one-time offline pass, automatable in CI — and much of the data already exists. The v1 twelve-query battery separately measured peak entropy across all tokens (2.32 nats) and claim-bearing tokens (1.018 nats): these are the two distributions, already observed apart. |
| **Evaluation not yet independent** | v1 results came from a small query set on one corpus, scored partly by the system's own verifier. | Addressed by adopting RAGTruth, TabFact and CREPE as external benchmarks. This is the top priority in the roadmap. |
| **Cannot reach 100%** | Generative models are statistical; no middleware makes fabrication impossible in principle. | We do not claim elimination. We claim that claims verifiable against structured data are verified deterministically, and that unverifiable claims are withheld rather than displayed. |

> [!TIP]
> Each constraint is either a scoping decision that matches the target market, or an engineering task already on the roadmap. The system's honest limit is that it withholds what it cannot verify — and in a regulated enterprise, withholding is the correct failure mode.

---

[← Back to overview](../README.md)
