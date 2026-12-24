# 02 · Prior Art: Sentinel-RAG (Hackathon v1)

> [!NOTE]
> This page documents what was built and shipped during the hackathon, preserved with its weaknesses intact, because the measured failures of v1 form the evidence base for the Verity Engine v2 design. The v1 system is referred to as **Sentinel-RAG**.

## Domain and dataset

The prototype operates over **Celonis Order-to-Cash (O2C) event logs**: a deterministic, structured enterprise domain where ground truth is computable. This choice is deliberate. In a domain where the correct answer can be recomputed from source data, a verifier does not need to be a language model — it can be arithmetic. That property is what makes the whole architecture possible.

## Model and runtime

The hackathon solution was built on **IBM Granite**, served locally through Ollama, paired with the **IBM Data Prep Kit** ingestion pipeline described under Layer 1. The IBM stack was chosen because it supplies exactly the properties this architecture depends on:

- **Open weights and local serving** — Granite runs entirely on-premises, which is what makes the air-gapped, no-external-endpoint deployment posture possible in the first place.
- **Full access to internal state** — per-token logits are exposed directly, which is what allows the circuit breaker to read entropy in flight. An architecture built on a closed API endpoint could not implement Layer 3 at all.
- **Enterprise provenance and licensing** — permissive licensing with documented training-data governance, which matters in the regulated verticals this system targets.
- **A complete, coherent pipeline** — Data Prep Kit for fail-closed ingestion and Granite for generation meant a fully local stack could be stood up inside a hackathon timebox.

> **Scope note.** IBM Granite was the model used for this hackathon solution specifically. Everything measured on this page and its child page concerns the **Sentinel-RAG middleware** — its detection coverage, its thresholds, and its severance mechanics — not the generative model beneath it. The failure modes documented here are structural properties of autoregressive generation and are observed across model families and vendors; they are the reason the middleware exists. The Verity Engine is deliberately model-agnostic and wraps any deployment unmodified.

## Layer 1 — Pre-generation: data privacy and preparation

Before any data reaches the model, raw Celonis event logs are processed through the official **IBM Data Prep Kit**. Strict redaction pipelines built on Presidio and Flair NER models strip sensitive PII: emails, IBANs, personal names.

The critical design decision is fail-closed behaviour. If any sensitive data survives the scrub, the pipeline **intentionally fails the build**. Raw sensitive enterprise data can never accidentally reach the vector database, because a partially-clean corpus is treated as a build failure rather than an acceptable outcome.

## Layer 2 — Hybrid retrieval: complete context gathering

Cleaned business data is stored in a local **Milvus Lite** vector database. Retrieval is hybrid — BM25 lexical matching combined with dense semantic retrieval — rather than semantic search alone.

For superlative questions ("which vendor was the slowest?"), the system bypasses standard top-*k* limits and retrieves the complete vendor set. The governing principle: preventing a hallucination by supplying complete context is always cheaper than detecting one afterwards.

## Layer 3 — Intra-generation: the active circuit breaker

This is the core of v1 and the component that survives conceptually into v2. As the model streams its answer token by token, a Python proxy computes **Top-K Logit Shannon Entropy** in flight.

The top 20 candidate probabilities are extracted from the model's live generation process, and entropy is computed with a maximum-entropy correction for the untracked tail:

```
H = -Σ P(xi) · ln P(xi)  -  r · ln( r / (V - k) )

where  r = 1 - Σ P(xi)      residual (untracked) probability mass
       V = 100,352          model vocabulary size
       k = 20               tracked candidates
```

When the model is grounded and certain, H stays low. When it begins guessing, the distribution flattens, H spikes past the calibrated threshold (τ = 1.85 nats), and the circuit breaker severs the connection in O(1) time.

The check is **gated to claim-bearing tokens only** — numbers, names, identifiers — so that ordinary transition words like "The" or "However" cannot trigger a false alarm.

> **Measurement anomaly.** At k = 5, the entropy metric was dominated by the tail-mass correction and the ranking *inverted*: grounded runs scored higher entropy than knowledge-gap runs. With V ≈ 100,352, the penalty term ln(V−k) ≈ 11.5, so even a residual mass of 0.05 injects substantial artificial entropy. Moving to k = 20 collapses r to marginal levels and lets the true head distribution dictate the metric. This is a mathematically inevitable consequence of truncated estimation rather than an implementation bug — and it is why v2 abandons manual thresholding entirely.

## Layer 4 — Streaming verification and recovery (CoVe)

Entropy cannot catch a model that is confidently wrong. If the system invents a false invoice penalty with total conviction, entropy stays low and Layer 3 sees nothing.

Layer 4 addresses this by cross-referencing the model's claims against retrieved ground truth at every sentence boundary. On detecting a contradiction, it retroactively halts the stream and hands off to an autonomous **Chain-of-Verification (CoVe)** subagent, which corrects the answer before the user is misinformed. This CoVe implementation executes pure arithmetic over in-memory chunks without a secondary LLM call — a novel optimisation for latency-sensitive deterministic domains, since standard CoVe requires a second model invocation to draft and answer verification questions.

## What v1 proved

- Intra-generation interception is **technically viable** at production latency. Streaming can be severed mid-token without breaking the client connection.
- Deterministic verification of a computable domain **works**, and it is faster than any judge model.
- Entropy is a **real but partial** signal — it separates grounded from ungrounded, and nothing more.
- Fail-closed privacy preparation is compatible with an air-gapped deployment posture.
- An openly-licensed, locally-served model exposing its own logits is a viable foundation for runtime trust middleware — the access that made Layer 3 possible is itself an argument for open enterprise models.

## What v1 got wrong, and why v2 exists

Every item below is a limitation of the *middleware* — its detection signals, thresholds, and verification strategy — rather than of the underlying model or its serving stack.

| v1 weakness | Root cause | v2 resolution |
| --- | --- | --- |
| Caught only **28%** of hallucinations | Entropy is blind to confident fabrication; regex verifier covers only anticipated patterns | Lookback Lens attribution + CEDAR programmatic verification |
| Arbitrary threshold τ = 1.85 nats | Hand-tuned per model and corpus; no statistical guarantee; volatile tail-penalty term | POS-CES with dual reference CDFs and DKW finite-sample bounds |
| Brittle regex verifier | Corpus-specific patterns cannot survive schema change or handle multi-hop arithmetic, ratios, derived quantities | Text-to-SQL execution against an embedded relational replica |
| "Retrieve everything" for superlatives | Functional at 22 chunks; collapses at 10,000+ records via context saturation | Semantic query routing to a structured execution engine |
| False premises accepted | No pre-generation check; retrieval supplies evidence that dresses an invalid foundation | Layer 0 deterministic presupposition verification |
| Evaluation circularity | The system's own verifier defined what counted as a hallucination; 3 queries × 2 arms is statistically insufficient | External benchmarks (RAGTruth, TabFact) + Risk-Coverage / AURC methodology |

> [!TIP]
> v1 was a working proof that the interception point is correct. Its 28% catch rate measures how much of the problem entropy alone can address. v2 keeps the interception point and replaces the detection signals.

---

[← Back to overview](../README.md)
