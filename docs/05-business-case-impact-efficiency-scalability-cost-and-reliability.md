# 05 · Business Case: Impact, Efficiency, Scalability, Cost and Reliability

> [!TIP]
> Most AI trust tooling is a cost centre — a latency and compute premium paid for a second judging pass. The Verity Engine is **compute-positive**: it pays for itself by refusing to generate output that was going to be discarded anyway. Safety and cost pull in the same direction.

# 1 · Impact

## Where hallucination costs money

The abstract risk of a model making things up becomes concrete in a specific pattern: a confident, specific, numerically precise claim about enterprise data that a human acts on without verification. Precision is what makes it dangerous — nobody acts on a hedge, everybody acts on "EUR 8,480.75."

| Sector | Failure prevented | Consequence avoided |
| --- | --- | --- |
| **Finance / O2C** | Fabricated penalty amounts, invented vendor rankings, wrong cycle times | Mispriced contracts, incorrect vendor termination, misstated reporting |
| **Regulated reporting** | Confident false figures entering a compliance narrative | Regulatory exposure, restatement, audit findings |
| **Healthcare / legal** | Fabricated citations and figures presented with full confidence | Professional liability, sanctions |
| **Executive analytics** | False-premise questions answered with invented causal narratives | Strategic decisions made on events that never occurred |

## The category nobody else prevents

> [!WARNING]
> The Q3 clearance-rate fabrication — a false-premise question answered with a fluent, correctly-cited causal narrative — would be scored as a **pass** by RAGAS, ARES, and every faithfulness-based framework in production today. It was faithful to its retrieved context. Every citation was real. And it explained an event that never happened. Enterprises running these frameworks have no visibility into this class of failure.

## Strategic impact

- **It strengthens smaller, locally deployed models.** External symbolic constraints disproportionately benefit models with lower intrinsic reasoning capability, because the constraint supplies what the parameters cannot. Deterministic middleware therefore lets a compact on-premises model reach a level of factual reliability its parameter count alone would not support.
- **It makes air-gapped deployment competitive.** The privacy-driven decision to run local models is what grants access to logits and attention tensors — the signals Tiers 1 and 2 depend on. The compliance constraint becomes the technical enabler.
- **It sits alongside existing governance.** Runtime prevention and lifecycle governance operate on different timescales. Verity Engine generates the structured, deterministic event stream that governance dashboards need as input.

# 2 · Efficiency

## Measured

| Metric | Baseline | Sentinel-RAG v1 | Saving |
| --- | --- | --- | --- |
| Total tokens (21 adversarial queries) | 2,444 | 2,228 | **8.8%** |
| Total generation time | 254.41 s | 231.91 s | **8.8%** |
| Detection rate | 0% | 28% | — |

Savings scale approximately linearly with detection rate, because each caught hallucination is one full fabricated answer never generated. At v2's target detection this projects to roughly **31%** compute and latency savings on unsupported queries — a modelled figure, not a measured one.

## Why the overhead is near zero

The architecture is a cascade ordered by marginal cost. Cheap signals fire first and prevent expensive ones from running at all:

| Stage | Added cost | Why |
| --- | --- | --- |
| Layer 0 · Presupposition | **Negative** | On rejection the LLM is never invoked — 100% of that query's generation cost is avoided |
| Layer 1 · Ingestion | Zero at runtime | Build-time only |
| Layer 2 · Routing | **Negative on aggregates** | SQL scalar replaces thousands of context tokens |
| Tier 1 · POS-CES | **Free** | Reads logits the forward pass already materialised; mapping through a reference CDF is a lookup |
| Tier 2 · Lookback Lens | Low | Linear classifier over attention heads already present in memory; no second model, no resampling |
| Tier 3 · SQL verification | Medium, overlapped | Runs in background on an embedded SQLite replica, off the critical path, and only on claims surviving Tiers 1 and 2 |

> [!NOTE]
> For contrast: SelfCheckGPT costs 10× generation. LLM-as-a-judge costs a full second model pass. RAGTruth costs a fine-tuned 13B inference. The first two tiers here cost a single forward pass — the one already being paid for — and give some of it back.

# 3 · Scalability

| Dimension | v1 behaviour | v2 behaviour |
| --- | --- | --- |
| **Corpus size** | Aggregate queries inject all records — breaks past a few dozen | Routed to SQL; context cost is **O(1)** regardless of corpus size |
| **Schema change** | Every regex breaks | Text-to-SQL adapts; no pattern maintenance |
| **New claim types** | Requires a new hand-written pattern each time | Ratios, differences, growth rates handled natively by SQL |
| **New model or tokenizer** | Threshold τ must be retuned by hand, in nats | POS-CES operating point is a **percentile**, so it transfers across models; only the reference CDFs are rebuilt, offline |
| **False-positive rate** | Unknown until measured empirically per corpus | Fixed by construction — F<sup>−1</sup>(0.99) *is* a 1% per-token false-positive rate |
| **Concurrency** | Bad streams occupy VRAM to completion | O(1) severance frees GPU capacity for other queries |
| **New domain** | Corpus-specific throughout | Portable to any domain with a structured source of truth |

> [!TIP]
> Because severance frees VRAM and GPU cycles mid-stream, the throughput advantage *grows under load*. Terminating bad generations early returns capacity to the pool, so the busier the deployment, the more the architecture is worth.

### Portability beyond O2C

The only hard requirement is a structured source of truth against which claims can be executed. That covers ERP and finance systems, insurance claims, clinical trial data, supply chain and logistics, telecom records, and regulatory filings — any domain where the right answer is computable rather than merely retrievable.

# 4 · Cost

## Cost to run

- **No additional model licences.** No judge model, no frontier API calls, no per-token evaluation spend.
- **No additional inference hardware.** Tiers 1 and 2 read state the existing forward pass already produces.
- **Modest supporting infrastructure.** An embedded SQLite replica and a small quantised SQL-coder model, both running on the existing deployment host.
- **Net token spend is negative** on the query classes where hallucination occurs.

## Cost to adopt

| Adoption cost | Assessment |
| --- | --- |
| Model retraining | **None.** Verity Engine is middleware wrapping an unmodified deployment — unlike SELF-RAG, which requires fine-tuning |
| Application changes | Minimal. It sits as a proxy in front of the inference endpoint |
| Data engineering | Moderate — a structured replica of the source data must exist. In most enterprises it already does |
| Calibration | One offline pass to build the two POS-CES reference CDFs. Much of this data already exists from v1 measurements |

## Cost avoided

The asymmetry is the argument. Running the middleware costs fractions of a cent per query. A single acted-upon fabricated figure in a regulated context costs remediation, restatement, legal exposure, and trust that does not return. The break-even is one prevented incident.

# 5 · Reliability

- **Deterministic.** The same claim against the same data always yields the same verdict. No temperature, no sampling, no drift between runs.
- **Reproducible and auditable.** Every verdict has an inspectable execution trace: the extracted claim, the generated SQL, the query result, the comparison. A regulator can re-run it. No LLM-as-a-judge architecture can offer this.
- **Fail-closed by design.** Ingestion fails the build on residual PII. Unverifiable claims halt the stream. Failed SQL translation degrades to over-refusal, never to a false pass. Every failure mode is biased toward saying less.
- **Statistically bounded.** POS-CES supplies finite-sample true and false positive guarantees via the DKW inequality, and its percentile operating point fixes the per-token false-positive rate by construction.
- **Defence in depth, in cost order.** A hallucination must simultaneously defeat premise checking, calibrated uncertainty, attention attribution, and SQL execution. These are independent signals, so failure probabilities multiply rather than add.

## Benefits summary

| Benefit | Because |
| --- | --- |
| Fabrications never reach the user | Intervention is intra-generation, not post-hoc |
| Catches confident fabrication | Tiers 2 and 3 — attention attribution plus executable verification, not uncertainty alone |
| Catches false-premise questions | Layer 0 — a category no incumbent framework measures |
| Cheaper than running without it | Free Tier 1 severs early; Layer 0 avoids generation entirely |
| Tunable false-positive rate | Percentile operating point, not a magnitude in nats |
| Auditable for regulators | Deterministic execution traces, not model opinions |
| Works air-gapped | No external endpoint anywhere in the pipeline |
| No model changes required | Pure middleware over an unmodified deployment |
| Improves as load increases | Severance returns capacity to the concurrency pool |

---

[← Back to overview](../README.md)
