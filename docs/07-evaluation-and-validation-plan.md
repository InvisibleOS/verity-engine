# 07 · Evaluation and Validation Plan

> [!NOTE]
> The v1 evaluation used a small query set scored partly by the system's own deterministic verifier. That introduces circularity and is statistically insufficient to support the claims elsewhere in this space. This plan sets out the methodology that replaces it.

## The two problems to solve

1. **Circularity.** Using the system's own deterministic verifier to define and score what counts as a hallucination guarantees a favourable result against its own definition. Independent ground truth is required.
2. **Unmeasured over-refusal.** A circuit breaker that halts too eagerly looks excellent on hallucination metrics while being unusable in practice. v1 never quantified this trade-off.

## Selective Prediction as the framing

In high-stakes enterprise applications, LLMs must defer or abstain when they are likely to be incorrect. This paradigm is formally studied as Selective Prediction. A circuit breaker that halts generation upon detecting high entropy or a deterministic violation is inherently a selective prediction mechanism, which gives us an established evaluation apparatus rather than bespoke metrics.

- **Coverage** — the percentage of queries the system chooses to answer (does not halt or refuse).
- **Risk** — the error rate on the answered queries.
- **Risk-Coverage curve** — obtained by sweeping the decision threshold across its full range.
- **AURC** (Area Under the Risk-Coverage Curve) — the standard summary metric for balancing over-refusal against hallucination prevention.

A highly reliable system exhibits monotonically decreasing risk as coverage decreases. AURC explicitly quantifies the cost of false positives across the entire operating spectrum, which resolves the concern that over-refusal was previously unmeasured.

> [!TIP]
> POS-CES makes this sweep natural. Because the operating point is already a percentile of a reference CDF, sweeping from F<sup>−1</sup>(0.50) to F<sup>−1</sup>(0.9999) traverses the Risk-Coverage curve directly, with each point carrying a known per-token false-positive rate. Under a fixed τ in nats there was no principled sweep range and no interpretation of intermediate points.

Commercially, this turns "how aggressive should the circuit breaker be?" into an explicit, plotted decision. A bank picks a high-abstention operating point; a research assistant picks a permissive one. Same system, published trade-off curve, customer chooses.

## Mandatory benchmarks

| Benchmark | What it tests | Which tier it stresses |
| --- | --- | --- |
| **RAGTruth** | Word- and sentence-level RAG auditing across summarisation, QA, and structured data tasks | Tier 1 — claim-span gating and calibration under domain shift |
| **TabFact / FEVEROUS** | Scientific and tabular claim verification against complex table structures | Tier 3 — Text-to-SQL and programmatic verification |
| **CREPE** | Open-domain QA with false presuppositions | Layer 0 — presupposition verification |

Externally annotated ground truth removes the circularity entirely: hallucination is defined by human annotators who have never seen the system.

## Mandatory baselines

| Baseline | What it demonstrates | Expected result |
| --- | --- | --- |
| **Semantic Entropy** (Farquhar 2024) | That multi-sample uncertainty fails on confidently wrong, single-cluster outputs due to the Alignment Tax | Near-chance AUROC on confident fabrications, at 10× inference cost |
| **Lookback Lens** alone | An attention-based baseline for contextual hallucination, providing a direct mechanistic comparison to token-level predictive entropy | Strong on contextual hallucination; weaker on knowledge-gap guessing |
| **LLM-as-a-judge** (frontier model) | That deterministic programmatic verification is both faster and less prone to latent hallucination than a neural judge | Higher latency, non-reproducible verdicts, arithmetic errors on numeric claims |
| **Raw entropy at fixed τ** (v1) | That percentile-based calibration beats a hand-tuned magnitude | POS-CES matches or beats detection at a *known* false-positive rate rather than an unknown one |
| **SEP probes** | An alternative Tier 1 implementation, for like-for-like comparison of uncertainty signals | Comparable on knowledge gaps; both blind to confident fabrication |
| **Ungated generation** | The headline safety and compute delta | Establishes the reference point for all savings claims |

## Ablation design

Because the architecture is a cascade, each tier must be shown to pay for itself and to catch something the tier above it does not. Tiers are disabled one at a time against the full stack:

```
Full stack                            → reference

  minus Layer 0 (premise check)       → isolates false-premise contribution
  minus Tier 1 (POS-CES)              → isolates knowledge-gap catch rate
                                        AND the compute savings attributable
                                        to early severance
  minus Tier 2 (Lookback Lens)        → isolates confident-fabrication catch
                                        rate
  minus Tier 3 (SQL verification)     → isolates arithmetic/derived-claim
                                        catch rate
  minus Layer 2 routing               → isolates aggregate-query accuracy gain

  Tier 1 only                         → tests whether calibrated entropy
                                        alone is a cost optimiser rather
                                        than a safety control
```

## Metrics to report

| Category | Metrics |
| --- | --- |
| **Detection** | AUROC, precision/recall on hallucinated spans, per-failure-mode breakdown (knowledge gap vs confident fabrication vs false premise vs arithmetic), per-tier attribution |
| **Selective prediction** | Risk-Coverage curve, AURC, over-refusal rate at each percentile operating point |
| **Efficiency** | Tokens saved by tier, wall-clock generation time excluding queue wait, added per-token overhead, throughput under concurrency |
| **Calibration** | Reliability diagrams for F<sub>metric</sub> and F<sub>prose</sub> separately; empirical vs DKW-predicted false positive rate; CDF transfer across models and tokenizers |
| **Generalisation** | Results across model families and parameter scales; cross-domain results beyond O2C |

## Statistical adequacy

Target scale is hundreds of queries per condition rather than tens, with confidence intervals on every headline figure and significance testing on all cross-arm comparisons. Current results are a directional pilot.

---

[← Back to overview](../README.md)
