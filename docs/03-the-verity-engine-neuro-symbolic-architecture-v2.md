# 03 · The Verity Engine: Neuro-Symbolic Architecture (v2)

> [!TIP]
> **In one sentence:** The Verity Engine is deterministic trust middleware that sits between the application and the LLM, checking the premise before generation starts, monitoring calibrated uncertainty and attention during generation, and verifying every claim against executable ground truth as it streams — severing the connection the instant any check fails.

## Why "neuro-symbolic"

The term is not decoration. The architecture is a deliberate pairing of two computational paradigms with complementary failure modes:

| Component | Neural half | Symbolic half |
| --- | --- | --- |
| **Role** | Fluency, synthesis, natural language understanding, semantic retrieval | Truth adjudication, arithmetic, constraint enforcement, statistical guarantees |
| **Strength** | Generalises to unseen phrasing; produces readable answers | Reproducible, auditable, cannot itself hallucinate |
| **Weakness** | Fabricates confidently; no notion of truth | Rigid; requires a computable domain |
| **In our design** | LLM generation, dense embeddings, attention signals, Text-to-SQL translation | Comparator logic, SQL execution engine, calibrated hypothesis tests, arithmetic reconciliation |

The governing rule: **the neural half proposes, the symbolic half disposes.** No claim reaches the user on the authority of a language model alone. Every factual assertion is either confirmed by deterministic execution against source data, or the stream is cut. This is the property that makes the system auditable in a way that LLM-as-a-judge architectures fundamentally cannot be.

## The five-layer stack

```
        ┌──────────────────────────── USER QUERY ────────────────────────────┐
        │                                                                    │
        ▼                                                                    │
┌───────────────────────────────────────────────────────────────────┐        │
│ LAYER 0 · PRE-GENERATION PRESUPPOSITION VERIFICATION              │        │
│ Parse comparators from query → verify against source              │  SYMBOLIC
│ False premise?  ── YES ──► REJECT + CORRECT. Never invoke model.  │        │
└──────────────────────────── NO ───────────────────────────────────┘        │
                              ▼                                              │
┌───────────────────────────────────────────────────────────────────┐        │
│ LAYER 1 · PRIVACY-PRESERVING INGESTION (offline, build-time)      │        │
│ IBM Data Prep Kit · Presidio + Flair NER · fail-closed build      │  SYMBOLIC
└───────────────────────────────────────────────────────────────────┘        │
                              ▼                                              │
┌───────────────────────────────────────────────────────────────────┐        │
│ LAYER 2 · SEMANTIC QUERY ROUTING                                  │        │
│ classify_query() ──► aggregate/superlative? ──► SQL ENGINE        │  HYBRID │
│                 └─► narrative? ──► hybrid retrieval (BM25+dense)  │        │
│ Exact scalar answers injected into context as synthesised facts   │        │
└───────────────────────────────────────────────────────────────────┘        │
                              ▼                                              │
┌───────────────────────────────────────────────────────────────────┐        │
│ LAYER 3 · IN-FLIGHT CIRCUIT BREAKER            (per token)        │        │
│  ├─ TIER 1  POS-CES · dual reference CDFs ──► uncertainty breach? │  HYBRID │
│  └─ TIER 2  Lookback Lens attention ratio ──► attribution collapse?│       │
│ Either trips ──────────────────────────► SEVER STREAM ────────────┼────────┤
└───────────────────────────────────────────────────────────────────┘        │
                              ▼                                              │
┌───────────────────────────────────────────────────────────────────┐        │
│ LAYER 4 · PROGRAMMATIC CLAIM VERIFICATION      (per sentence)     │        │
│ TIER 3  Claim → SQL (CEDAR) → SQLite replica → compare scalar     │  SYMBOLIC
│ Mismatch ──► HALT + deterministic CoVe recovery subagent ─────────┼────────┤
└───────────────────────────────────────────────────────────────────┘        │
                              ▼                                              │
                    VERIFIED RESPONSE + AUDIT TRAIL ◄────────────────────────┘
```

## Layer summary

| Layer | Runs | Catches | Key technology | New in v2? |
| --- | --- | --- | --- | --- |
| **0 · Presupposition** | Before generation | False premises in the question itself | Deterministic comparator extraction + verification | **Yes** |
| **1 · Ingestion** | Build time | PII leakage into the vector store | IBM Data Prep Kit, Presidio, Flair NER | Carried from v1 |
| **2 · Routing** | Per query | Aggregate/superlative errors, context saturation | Query classifier + Text-to-SQL + hybrid retrieval | **Yes** (replaces "retrieve everything") |
| **3 · Circuit breaker** | Per token | Knowledge-gap guessing *and* confident fabrication | POS-CES + Lookback Lens | **Upgraded** (both signals are new) |
| **4 · Verification** | Per sentence | Arithmetically or factually wrong claims | CEDAR Text-to-SQL execution + CoVe recovery | **Upgraded** (replaces regex) |

## The cost-ordered cascade

Layers 3 and 4 are not three independent detectors bolted together — they are a **cascade ordered by marginal cost**, where each tier catches a failure mode the tier above it structurally cannot:

| Tier | Mechanism | Catches | Cost |
| --- | --- | --- | --- |
| **1** | POS-CES (logits) | Uncertainty, knowledge gaps, guessing | Free |
| **2** | Lookback Lens (attention) | Confident fabrication | Low |
| **3** | Text-to-SQL (database) | Wrong derived arithmetic | Medium |

Placing the free signal first funds the expensive one: every token Tier 1 rejects is a token Tiers 2 and 3 never have to process. This is what keeps total overhead near zero while still reaching deterministic ground truth. Full argument on the cascade subpage below.

## The defence-in-depth argument

Each layer catches a failure mode the others structurally cannot. This is the core of the technical case, and it is worth stating explicitly because it is what distinguishes the Verity Engine from a single-detector product:

| Failure mode | Caught by | Why no other layer catches it |
| --- | --- | --- |
| Model guesses when it lacks knowledge | Layer 3, Tier 1 (POS-CES) | Deterministic verification only fires once a claim exists; calibrated entropy sees the guess forming first |
| Model is confidently, specifically wrong | Layer 3, Tier 2 + Layer 4 | Every entropy metric — including POS-CES — is structurally blind here: a confident fabrication is a low-entropy object by definition |
| Question contains a false premise | Layer 0 | Nothing downstream can help: every retrieved fact is genuine, only the synthesis is fiction |
| Superlative computed over partial data | Layer 2 | Verification can only check what was asserted; the wrong data was retrieved before generation started |
| Derived arithmetic error (ratios, differences) | Layer 4 (CEDAR) | Attention and entropy carry no arithmetic semantics; regex cannot compose quantities |
| PII exposure | Layer 1 | Runtime layers operate on the corpus that ingestion produced |

> [!NOTE]
> **Design consequence:** a hallucination must defeat every layer simultaneously to reach the user. Given that the layers rely on independent signals — question semantics, probability distribution, attention mass, and executed SQL — the probability of simultaneous failure is the product of individually low probabilities, not the sum.

## What we keep from v1, and what we replace

The Verity Engine is not a rewrite. The interception architecture from Sentinel-RAG was correct and is preserved intact — streaming proxy, O(1) severance, token-class awareness, fail-closed ingestion, and the deterministic no-second-LLM CoVe recovery agent. What changes is the *quality of the signals* feeding that interception machinery:

- Hand-tuned entropy threshold in nats → percentile of a calibrated reference CDF, with a false-positive rate fixed by construction
- Binary claim-span exemption → dual class-conditioned reference distributions (F<sub>metric</sub>, F<sub>prose</sub>)
- Entropy alone → entropy *plus* attention attribution, in cost order
- Corpus-specific regex → general programmatic SQL execution
- Retrieve-everything heuristic → semantic routing to a structured engine
- No premise check → deterministic pre-generation presupposition verification

Each layer is documented in detail on its own subpage below.

---

[← Back to overview](../README.md)
