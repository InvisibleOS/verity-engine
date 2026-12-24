# 08 · Roadmap

## Where things stand

| Component | Status |
| --- | --- |
| Layer 1 — privacy-preserving ingestion (Data Prep Kit, fail-closed) | **Built and working** |
| Layer 2 — hybrid retrieval (BM25 + dense, Milvus Lite) | **Built and working** |
| Layer 3 — streaming entropy circuit breaker, O(1) severance | **Built and working** (raw entropy, fixed τ) |
| Layer 4 — sentence-boundary verification + deterministic CoVe recovery | **Built and working** (regex verifier) |
| Compute/latency benchmark harness | **Built, results measured** |
| POS-CES calibration data | **Partly measured already** — class-separated peak entropies observed in the v1 battery |
| Tier 1 — POS-CES dual reference CDFs | Designed; replaces the fixed τ threshold and the binary claim-span gate |
| Tier 2 — Lookback Lens attention attribution | Designed; feasible on our local model stack |
| Tier 3 — CEDAR Text-to-SQL verification | Designed; replaces the regex verifier |
| Layer 0 — presupposition verification | Designed; failure mode measured and characterised |
| Semantic routing for aggregates | Designed; replaces the retrieve-everything heuristic |
| External benchmark evaluation | Planned |

> [!NOTE]
> The working prototype demonstrates that the **hard part is solved**: intercepting and severing a live generation stream mid-token, deterministically, at production latency. Everything in the "designed" column upgrades the signals feeding that proven machinery rather than rebuilding it.

## Delivery sequence

### Phase 1 — Tier 1 and Tier 2

- Build the F<sub>metric</sub> and F<sub>prose</sub> reference CDFs from known-good generations; switch the operating point from τ in nats to a percentile of the matching CDF. Retire the hand-written discourse stoplist and positional regex.
- Implement Lookback Lens attention extraction in the streaming proxy and train the linear classifier over attention-head features.
- **Target outcome:** detection rate moves decisively above the 28% v1 baseline, with the confident-fabrication class specifically addressed by Tier 2 — the class Tier 1 provably cannot catch.

### Phase 2 — Tier 3, verification generalisation

- Stand up the embedded SQLite replica of the event log.
- Integrate a quantised SQL-coder model for claim-to-query translation with execution-based reconciliation.
- Retire the regex verifier; add derived-quantity claim support (ratios, differences, growth rates).
- **Target outcome:** verification survives schema change and handles multi-hop arithmetic.

### Phase 3 — Scale and premise defence

- Implement query classification and routing to the SQL engine for aggregates and superlatives.
- Implement Layer 0 comparator extraction and pre-generation verification.
- **Target outcome:** O(1) context cost on aggregate queries; false-premise queries rejected with corrections before the model is invoked.

### Phase 4 — Independent validation

- Evaluate on RAGTruth, TabFact, and CREPE with the baselines and ablations set out in the evaluation plan.
- Publish Risk-Coverage curves and AURC, plus per-tier contribution from the ablation study.
- Re-run the compute benchmark at scale to replace the extrapolated ~31% figure with a measured one.
- **Target outcome:** the claims in this space become externally defensible rather than internally measured.

> [!TIP]
> **Why the phasing is ordered this way:** it mirrors the cascade's own cost logic. Tier 1 is the cheapest to build and delivers the compute savings; Tier 2 is the smallest amount of work that closes the most dangerous failure mode; Tier 3 is the largest engineering lift and delivers the correctness guarantee. Each phase is independently demonstrable.

## What the architecture is worth

- **It makes on-premises deployments more competitive.** External symbolic constraints disproportionately benefit smaller models — deterministic middleware can push an 8B on-prem model's factual reliability toward frontier territory, without shipping any data outside the perimeter.
- **It is compute-positive.** A trust mechanism that reduces token spend rather than adding to it is an unusual property. Most safety tooling is a tax; this one pays for itself by refusing to generate output that was going to be discarded.
- **It closes a category no incumbent measures.** False-premise hallucinations pass every faithfulness-based evaluation framework in production today, because the answer is perfectly faithful to its context. It is simply an answer to a question that should never have been answered.
- **It is deployable, not theoretical.** Four of five layers already run against real event-log data. The remaining work upgrades signals inside a proven interception mechanism.
- **It is publishable.** POS-CES, the top-*k* truncation analysis, the confident-fabrication measurement, the deterministic CoVe variant, and pre-generation presupposition verification are each individually contributions to the literature.

> [!NOTE]
> **Where it goes from here.** The immediate priority is Phase 1, which converts the 28% detection baseline into a measured figure against the confident-fabrication class. Phase 4 is what turns every projected number in this space into an externally validated one.

---

[← Back to overview](../README.md)
