# Verity Engine

> [!TIP]
> **Verity Engine is deterministic trust middleware that prevents LLM hallucinations while the response is being generated — not after it has been shown to the user.**

**Developed by:** Shivansh Srivastava · Riddhi Jain · Shadman Nishat

## Executive summary

Every hallucination control in production today runs after generation completes. A second model judges the first model's output, and by the time it returns a verdict the user has already read the fabricated figure and the compute has already been spent. That is a smoke alarm, not a sprinkler.

The Verity Engine intercepts inside the decoding loop. It verifies the question's premise before the model is invoked, then applies a **cost-ordered cascade** of three detectors — calibrated uncertainty, attention attribution, and executable ground truth — severing the stream the instant any tier fails. The architecture is **neuro-symbolic**: a neural model proposes, and a symbolic layer of comparators, arithmetic, and SQL execution disposes. No claim reaches the user on the authority of a language model alone.

## The cascade in one table

| Tier | Mechanism | Catches | Cost |
| --- | --- | --- | --- |
| **0** | Presupposition verification | False premises in the question itself | Negative — model never invoked |
| **1** | POS-CES (logits) | Uncertainty, knowledge gaps, guessing | Free |
| **2** | Lookback Lens (attention) | Confident fabrication | Low |
| **3** | Text-to-SQL (database) | Wrong derived arithmetic | Medium |

Placing the free signal first funds the expensive one. Every token Tier 1 rejects is a token Tiers 2 and 3 never process — which is why a safety mechanism ends up *reducing* total compute rather than adding to it.

## The three findings that shape everything

| Finding | Measured | Why it matters |
| --- | --- | --- |
| **Confident fabrication is invisible to uncertainty metrics** | The model named the third-slowest vendor as slowest at **0.117 nats** — inside the fifth percentile of the safe distribution | Every entropy-based and sampling-based detector on the market is structurally blind to this, *including our own Tier 1*. It is why Tier 2 exists |
| **Grounding can enable hallucination** | A query asserting a Q3 clearance-rate drop was answered with a cited causal narrative; the true rate was **91.7%** and never dropped | Every faithfulness-based framework would score this as a pass. Real citations, real evidence, fictional event |
| **Preventing generation is cheaper than allowing it** | **8.8%** tokens and time saved at only **28%** detection | Safety and cost point the same direction — unusual, and commercially decisive |

## Contents

- [01 · The Problem: Hallucination in Enterprise RAG](docs/01-the-problem-hallucination-in-enterprise-rag.md) — five failure modes, and why post-hoc detection cannot address them
- [02 · Prior Art: Sentinel-RAG (Hackathon v1)](docs/02-prior-art-sentinel-rag-hackathon-v1.md) — what we built, what it proved, what it got wrong

  - [02.1 · Measured Results: Compute and Latency Savings](docs/02.1-measured-results-compute-and-latency-savings.md)
- [03 · The Verity Engine: Neuro-Symbolic Architecture (v2)](docs/03-the-verity-engine-neuro-symbolic-architecture-v2.md) — the five-layer stack

  - [03.1 · Layer 0 — Pre-Generation Presupposition Verification](docs/03.1-layer-0-pre-generation-presupposition-verification.md)
  - [03.2 · Layers 1 & 2 — Ingestion and Semantic Query Routing](docs/03.2-layers-1-and-2-privacy-preserving-ingestion-and-semantic-query-routing.md)
  - [03.3 · Layer 3 — The In-Flight Circuit Breaker (POS-CES + Lookback Lens)](docs/03.3-layer-3-the-in-flight-circuit-breaker-pos-ces-lookback-lens.md)
  - [03.4 · Layer 4 — Programmatic Claim Verification (CEDAR) and CoVe Recovery](docs/03.4-layer-4-programmatic-claim-verification-cedar-and-cove-recovery.md)
  - [03.5 · The Tiered Cascade: Why the Ordering Is Load-Bearing](docs/03.5-the-tiered-cascade-why-the-ordering-is-load-bearing.md)
- [04 · Competitive Landscape](docs/04-competitive-landscape-verity-engine-vs-existing-solutions.md) — SEP, SelfCheckGPT, SELF-RAG, CoVe, RAGTruth, HalMit and others, compared against us
- [05 · Business Case](docs/05-business-case-impact-efficiency-scalability-cost-and-reliability.md) — impact, efficiency, scalability, cost, reliability
- [06 · Constraints and Mitigations](docs/06-constraints-and-mitigations.md) — the honest limits, and how each is addressed
- [07 · Evaluation and Validation Plan](docs/07-evaluation-and-validation-plan.md) — external benchmarks, per-tier ablations, Risk-Coverage/AURC
- [08 · Roadmap](docs/08-roadmap.md) — what is built, what is next, and the delivery sequence
- [09 · References](docs/09-references.md) — verified sources, and what is ours versus what we build on

## The one-slide version

```
PROBLEM     Hallucination is detected after generation, by models that
            themselves hallucinate. Confident fabrications and false-premise
            questions pass every check in production today.

SOLUTION    Neuro-symbolic middleware that intercepts inside the decoding
            loop. Premise verified before generation. Then a cost-ordered
            cascade: free logit calibration (POS-CES), cheap attention
            attribution (Lookback Lens), authoritative SQL execution (CEDAR).
            Stream severed on any tier failure.

PROOF       Working prototype, 4 of 5 layers running. 8.8% compute saved at
            28% detection. Confident fabrication and false-premise failure
            modes measured and characterised.

EDGE        The only approach layering independent signals in cost order,
            with deterministic verification, pre- and intra-generation, at
            zero added inference cost. Compute-positive: it pays for itself.

NEXT        Tier 1 and Tier 2 upgrades, then independent evaluation against
            RAGTruth, TabFact and CREPE.
```
> [!NOTE]
> **Status:** building on the hackathon prototype, which was implemented on **IBM Granite** served locally via Ollama, with ingestion through the **IBM Data Prep Kit**. Figures marked as measured are first-party results from our own harness; figures marked as projected are extrapolations and are labelled as such throughout. Measured figures characterise the coverage of the middleware itself rather than the model beneath it — the failure modes addressed here are structural to autoregressive generation across model families, and the engine is model-agnostic by design.
