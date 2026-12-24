# 01 · The Problem: Hallucination in Enterprise RAG

## The one-line problem

Enterprise LLM deployments detect hallucinations *after* the answer has already been produced and shown. By then the damage is done: the user has read a fabricated number, the compute has been spent, and the audit trail records a confident falsehood.

> [!WARNING]
> **Core thesis:** Hallucination is not a post-processing problem. It is a generation-time control problem. Anything that runs after the token stream completes is a smoke alarm, not a sprinkler.

## Why this is fundamentally hard, not just an engineering gap

Large Language Models operate through probabilistic next-token prediction. When faced with a knowledge gap or uncertain context, they don't fail cleanly — they fill it with plausible, fluent, but incorrect information.

As Farquhar et al. establish in their 2024 *Nature* paper on semantic entropy, this is fundamentally a **confabulation problem**: when a model lacks real comprehension and hits a knowledge vacuum, its internal probability distribution flattens as it guesses, producing confident falsehoods rather than admitting uncertainty. This is baked into the model lifecycle itself — noisy training data and fine-tuning stages that treat factual information as statistical co-occurrence, not ground truth. Because any language model is fundamentally a probabilistic system, scaling parameters alone will never push the hallucination rate to zero. This is a structural property of the technology, not a bug to be patched away.

## Why the existing defence line fails

### 1. The detector is itself a hallucinating model

The dominant evaluation frameworks (RAGAS, ARES, FActScore, and most LLM-as-a-judge pipelines) work by asking a second language model whether the first one told the truth, injecting substantial latency that destroys real-time streaming UX. This inherits every weakness of the model being audited — the judge can hallucinate too, is susceptible to sycophancy, and carries position bias. In a regulated enterprise setting, "we asked another probabilistic model and it said the answer looked fine" isn't a control. It's an opinion.

### 2. Confidently wrong output is invisible to uncertainty metrics

This is the single most important empirical finding from our prototype and research, and the finding that motivates the entire Verity Engine redesign.

We measured predictive entropy across grounded and ungrounded generation conditions. Entropy cleanly separates *grounded* from *knowledge-gap* conditions. It does **not** separate a true claim from a false one.

> [!IMPORTANT]
> **The observation:** the model named the *third-slowest* vendor as the slowest, at a mean entropy of **0.117 nats** — deep in the "highly confident" band. It was not guessing. It was certain, and it was wrong.

The mathematics explain why. Low predictive entropy tells you the model has concentrated its probability mass onto one token sequence — it tells you nothing about whether that sequence is *true*. A confidently wrong answer is, mathematically, indistinguishable from a confidently right one by uncertainty alone. Any safeguard built purely on model confidence will let confidently wrong answers straight through.

### 3. Sampling-based detection has been quietly broken by alignment

The intuitive fix for the above is Semantic Entropy: sample the model ten times, cluster the answers by meaning, and treat answer diversity as evidence of guessing. Recent work on the "Alignment Tax" shows this no longer holds. RLHF and DPO systematically suppress response diversity: on TruthfulQA (n=790), aligned models produce a single semantic cluster across ten samples on **40–79%** of questions, robust across clustering methods, sample sizes and temperatures.

The practical consequence: if the model hallucinates a specific vendor entity, drawing ten independent samples returns the *same* hallucinated vendor ten times. On affected questions, sampling-based uncertainty methods have zero discriminative power (AUROC = 0.500) on exactly the failure mode we most need to catch — while costing 10× the inference budget.

### 4. Retrieval doesn't just fail to prevent hallucination — it can actively enable it

RAG is widely assumed to be a hallucination cure. It is also a hallucination *amplifier* when the question itself contains a false premise. We measured this directly:

> **Query:** "Why did our Q3 vendor clearance rate drop below 50 percent?"
> **Reality:** The clearance rate was 91.7 percent. It never dropped.
> **Model behaviour:** the model accepted the premise, retrieved genuine evidence about VND-3311, and constructed a fluent, well-cited causal narrative explaining a decline that never happened.

Every individual retrieved fact was real. The synthesis was fiction. Grounding supplied the raw material that made the fabrication credible. Research on false presuppositions (the CREPE benchmark) establishes that roughly **25%** of information-seeking queries carry a false presupposition, and that QA systems fail catastrophically at detecting them — a retrieval bottleneck, since dense retrieval cannot surface evidence for the non-existence of a phenomenon.

### 5. Structured questions get answered by a similarity engine

Superlative and aggregate queries ("which vendor was slowest?", "what was the largest penalty?") are the most common form of enterprise analytical question and the worst fit for vector retrieval. Embedding similarity and keyword matching cannot compute an extremum over a dataset; they can only surface things that *look* similar to the question. The model ends up handed a plausible-looking subset of records and asked to compute an answer it cannot actually see.

## Why this matters beyond any one deployment

None of this is specific to one vendor, one model, or one architecture — it's a set of structural properties of how autoregressive language models generate text, how alignment training affects their behavior, and how retrieval systems are built. Any organization deploying LLMs against deterministic, auditable enterprise data (financial figures, compliance metrics, process logs) will run into all five of these failure modes eventually, regardless of which model they use — which is why the cost of getting this wrong is measured in real financial and legal terms, not just user trust.

## The cost of the status quo

| Dimension | Consequence of post-hoc detection |
| --- | --- |
| **Trust** | The user reads the fabrication before any flag appears. Retraction does not undo a decision already taken on bad data. |
| **Compute** | The full fabricated answer is generated at full token cost, then discarded. GPU time is spent producing output that must be thrown away. |
| **Latency** | Judge-model and multi-sample approaches add a second inference pass — or ten — on top of the original generation. |
| **Auditability** | A probabilistic verdict from a judge model cannot be reproduced deterministically, which is a poor fit for regulated evidence requirements. |
| **Privacy** | Frontier-model judging typically means shipping enterprise data to a third-party endpoint — often a non-starter in air-gapped environments. |

## What this implies for the solution

Four requirements fall directly out of the failure analysis above, and they define the Verity Engine design:

- The verifier must be **deterministic**, not another probabilistic model, so that its verdict is reproducible and auditable.
- Intervention must be **intra-generation**, inside the decoding loop, so that fabricated tokens never reach the user.
- Detection must combine **uncertainty and attribution** signals, because uncertainty alone is structurally blind to confident fabrication.
- The premise must be checked **before** generation begins, because a false premise poisons everything downstream of it.

That combination — a neural generator bounded at every step by a symbolic verifier — is what we mean by a neuro-symbolic hallucination architecture.

---

[← Back to overview](../README.md)
