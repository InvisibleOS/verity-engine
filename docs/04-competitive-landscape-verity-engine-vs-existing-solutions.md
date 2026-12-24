# 04 · Competitive Landscape: Verity Engine vs Existing Solutions

> [!NOTE]
> This page positions the Verity Engine against the significant hallucination detection and reduction approaches in the field, distinguishing between approaches we **replace**, approaches we **absorb as components**, and approaches that are **complementary**.

## The two axes that matter

Nearly every existing approach can be placed on two axes, and the placement explains most of the differences in capability:

```
                    WHEN does it act?
        BEFORE          DURING            AFTER
        ┌───────────────┬─────────────────┬──────────────────┐
  DETER-│               │                 │                  │
  MINIS-│  Layer 0      │   VERITY        │  RAGTruth        │
  TIC   │  (premise)    │   ENGINE        │  (span labels)   │
        │  HalMit       │   Tiers 1-3     │                  │
        ├───────────────┼─────────────────┼──────────────────┤
  PROBA-│               │                 │  RAGAS / ARES    │
  BILIS-│  SELF-RAG     │   SEP probes    │  FActScore       │
  TIC   │  (retrieval)  │   Lookback Lens │  SelfCheckGPT    │
        │               │                 │  CoVe            │
        └───────────────┴─────────────────┴──────────────────┘
                                          ↑
                        Everything here runs after the
                        user has already seen the answer
```

The Verity Engine occupies the top-middle cell: **deterministic verification, during generation**. Most of the field sits bottom-right.

---

# Detailed comparisons

## SEP — Semantic Entropy Probes

**What it does:** Detects hallucinations in a single pass at near-zero compute cost, predicting semantic uncertainty directly from internal model representations. Linear probes are trained on mid-to-late layer hidden states using binarised Semantic Entropy as the target.

**Its limitations:** Does not match the raw accuracy of 10×-sampling SE methods; depends on selecting optimal hidden layers; requires thresholding for binarisation.

> **vs Verity Engine — closest relative, and an illustration of why one tier is not enough.** SEP shares our Tier 1 instinct: read internal state during the forward pass rather than paying for external passes. POS-CES is a stronger version of that idea, conditioning calibration on token class and setting its operating point as a percentile of a reference CDF, so the false-positive rate is fixed by construction rather than by a binarisation threshold. The deeper point is that SEP predicts *semantic entropy*, the exact signal the Alignment Tax degrades, so it inherits the blindness it was trained to approximate. POS-CES does not escape that blindness either — the difference is that we treat calibrated uncertainty as the free first tier of a cascade and place attention attribution and SQL execution behind it, where SEP is offered as a standalone detector producing a score rather than an intervention. **Verdict: complementary.** SEP-style probes are a viable alternative implementation of Tier 1, and cannot substitute for Tiers 2 and 3.

## SelfCheckGPT

**What it does:** A zero-resource, sampling-based approach for black-box models requiring neither probability distributions nor external knowledge. Queries the model repeatedly with stochastic sampling; consistent outputs suggest knowledge, divergent outputs suggest hallucination.

**Its limitations:** High latency and API cost from multiple samples per query; fails to catch systematic, deeply entrenched model biases.

> [!IMPORTANT]
> **vs Verity Engine — superseded on both cost and correctness.** The consistency assumption has been undermined by alignment training. On TruthfulQA, aligned models return a single semantic cluster across ten samples on 40–79% of questions, so ten samples return the same fabrication ten times and sampling-based detection drops to exact chance (AUROC = 0.500) on the confident-fabrication case that matters most. SelfCheckGPT pays 10× inference cost to arrive at a coin flip on the hardest cases, entirely post-hoc. Our cascade runs in a **single forward pass** with no resampling, and intervenes mid-stream. **Verdict: replaced.** Retain only as a black-box baseline where model internals are genuinely inaccessible.

## SELF-RAG

**What it does:** Trains an LLM to adaptively retrieve on demand and evaluate its own output using special reflection tokens, which trigger retrieval only when needed and assess relevance, factual support, and utility.

**Its limitations:** Can still generate claims not fully supported by its citations; performance depends heavily on retriever accuracy.

> **vs Verity Engine — the self-assessment problem.** SELF-RAG is architecturally elegant and shares our conviction that intervention belongs inside the generation loop. The structural weakness is that the model grades its own work: reflection tokens are emitted by the same parameters that produced the claim, so a confident fabrication yields confident reflection tokens. Our Tier 3 judgement comes from **outside the model** — SQL execution against source data — which cannot be talked into agreement. SELF-RAG also requires model fine-tuning; Verity Engine is middleware wrapping an unmodified deployment. **Verdict: complementary.** Reflection token emissions would be useful telemetry alongside Tier 1.

## Chain-of-Verification (CoVe)

**What it does:** Drafts an initial response, plans verification questions to fact-check that draft, answers them independently to avoid bias, then generates a revised final response.

**Its limitations:** Cannot fully eliminate hallucinations; fixes explicit factual errors but not reasoning flaws; increases compute cost by generating more tokens.

> [!TIP]
> **vs Verity Engine — absorbed, and made deterministic.** CoVe is not a competitor; it is our Layer 4 recovery mechanism. Two changes improve it in this setting. First, standard CoVe answers its verification questions with a *second LLM call*, reintroducing hallucination risk at the verification step — ours answers them by **executing SQL and arithmetic**, with no second model. Second, standard CoVe runs after a complete draft exists, so the user waits for a full generate-verify-regenerate cycle; ours triggers **at sentence boundaries mid-stream**, before the sentence is displayed. This also inverts the cost profile: standard CoVe always spends extra tokens, while the cascade saves tokens by terminating bad streams at Tier 1. **Verdict: absorbed and improved.**

## RAGTruth

**What it does:** A large-scale benchmark corpus with word-level annotation of nearly 18,000 naturally generated LLM responses, plus a fine-tuned Llama-2-13B detector for filtering hallucinated responses in RAG applications.

**Its limitations:** Fine-grained span-level detection remains difficult; the fine-tuned model still falls short of reliable detection across all scenarios.

> **vs Verity Engine — a different job entirely.** RAGTruth is a benchmark and an offline detector; it labels spans in completed responses and cannot prevent anything, because by the time it runs the response exists. It also requires a fine-tuned 13B model as a second inference pass. That said, RAGTruth is **the most valuable external asset in this list for us**: it is the independent benchmark needed to escape v1's evaluation circularity, and its word-level annotations are natural material for building and validating the F<sub>metric</sub> / F<sub>prose</sub> reference distributions under domain shift. **Verdict: not a competitor — adopted as a primary evaluation benchmark.**

## RAG for Structured JSON Workflows

**What it does:** Reduces hallucination when translating natural language into structured JSON workflows, using a fine-tuned 110M retriever to find valid step and table JSON objects and prepending them to the prompt for the model to copy.

**Its limitations:** Fails when the retriever misses complex or uncommon steps, or when the model misinterprets logic-heavy constructs (IF, TRY).

> **vs Verity Engine — same instinct, narrower scope.** The shared principle is one we implement in Layer 2: constrain the model by injecting exact valid values into context rather than hoping it recalls them. The difference is what happens when the constraint fails. This approach has no verification stage — if the retriever misses, the hallucination proceeds unchecked. Verity Engine treats prompt-level grounding as a *first* line of defence and adds three cascading tiers behind it, handling arbitrary factual claims rather than schema conformance specifically. **Verdict: subsumed** as a component of Layer 2.

## Root-Cause-Aware Framework

**What it does:** Provides a root-cause-aware framework for systematically managing hallucinations, running a continuous improvement cycle across Model, Context, and Data tiers. Links detection signals to probable root causes and triggers targeted mitigations.

**Its limitations:** Cannot eliminate hallucinations given the statistical nature of generative AI; mitigation is significantly constrained on closed-weight models.

> **vs Verity Engine — governance layer, not a runtime control.** This is a methodology for organising mitigation over time, operating on a feedback-loop timescale of hours to weeks. Verity Engine operates on a token timescale of milliseconds. They are not substitutes and are best deployed together: the framework decides *what* to fix across releases, Verity Engine prevents damage *right now*. One point of agreement — the framework notes its capability collapses on closed-weight models. Tier 2 likewise requires open weights, which is why local deployment is the right substrate for both. **Verdict: complementary at a different timescale.**

## HalMit — independent watchdog and proxy verification

**What it does:** A black-box watchdog framework detecting hallucinations by modelling the generalisation bound of LLM-empowered agents without internal model access, using reinforcement-learning-guided probabilistic fractal sampling to map that boundary in a vector database, then evaluating new queries against it.

**Its limitations:** Effectiveness depends heavily on the comprehensiveness of the generated boundary database; struggles with unstructured, slang-heavy dialogue.

> **vs Verity Engine — closest philosophical cousin at Layer 0.** HalMit shares our most distinctive structural idea: intercept *before* model invocation rather than judging output afterwards. It also shares our diagnosis that global thresholds on semantic entropy fail because high entropy does not reliably indicate hallucination. The difference is the basis for interception. HalMit gates on **probabilistic similarity** to a sampled boundary database — an approximation whose quality depends on sampling coverage, and which still rests on semantic entropy as its underlying signal. Layer 0 gates on **deterministic comparator evaluation** against source data: we do not ask whether a query resembles previously seen answerable queries, we compute whether its stated premise is true. That is exact rather than approximate, requires no boundary-mapping phase, and produces a reproducible audit trace. HalMit's advantage is working fully black-box where Tiers 1 and 2 need model internals. **Verdict: same instinct, exact rather than approximate execution.**

## RAGAS / ARES / FActScore — LLM-as-a-judge frameworks

**What they do:** The dominant evaluation frameworks in production RAG. An auxiliary LLM assesses whether a generated response is faithful to retrieved context; FActScore decomposes into atomic claims but still delegates verification to an LLM judge.

> [!WARNING]
> **vs Verity Engine — the category we replace.** Three structural problems. **(1) The judge hallucinates:** the evaluator is susceptible to hallucination, sycophancy, and position bias — verification is only as trustworthy as the thing being verified. **(2) The judge cannot do arithmetic:** on tabular and numeric claims, where enterprise value concentrates, LLM judges are unreliable. **(3) It is post-hoc:** the user has already read the answer. A fourth point follows from our own measurement — these frameworks assess *faithfulness to retrieved context*, so the Q3 clearance-rate fabrication would score as a clean pass. It was faithful, cited, and false.

---

# Consolidated matrix

| Approach | Intervention point | Verifier type | Extra inference cost | Catches confident fabrication? | Prevents display? | Relationship to us |
| --- | --- | --- | --- | --- | --- | --- |
| **Verity Engine** | **Pre + during** | **Deterministic (SQL)** | **None — single pass** | **Yes (Tiers 2 + 3)** | **Yes** | — |
| SEP | During | Probabilistic probe | Negligible | No | Detection only | Alternative Tier 1 |
| SelfCheckGPT | After | Sampling consistency | 10× generation | No (alignment tax) | No | Replaced |
| SELF-RAG | During | Model self-assessment | Reflection tokens | Partially | Partially | Complementary telemetry |
| CoVe (standard) | After draft | Second LLM call | High (extra tokens) | Sometimes | No | Absorbed, made deterministic |
| RAGTruth | After | Fine-tuned 13B detector | Second model pass | Partially | No | Adopted as benchmark |
| Structured JSON RAG | Before (prompt) | None | Small retriever | No | Prevention only | Subsumed into Layer 2 |
| Root-cause framework | Across releases | Mixed signals | Varies | Indirectly | No | Complementary governance |
| HalMit | Before | Probabilistic boundary | Vector lookup | No | Yes | Same instinct, approximate |
| RAGAS / ARES / FActScore | After | LLM judge | Second model pass | No | No | Replaced |

> [!TIP]
> Almost every row in this table is a *single detector*. The Verity Engine is the only entry that layers independent signals in cost order — free logit calibration, then cheap attention attribution, then authoritative deterministic execution — so that each tier catches what the one above it structurally cannot, at near-zero net overhead. The approaches that share our instincts map onto individual tiers of the cascade rather than competing with the whole of it.

---

[← Back to overview](../README.md)
