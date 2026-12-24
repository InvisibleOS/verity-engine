# 09 · References

Every citation supporting a specific figure or claim in this space has been verified against the published source. Author names, identifiers, venues and quoted figures are as they appear in the original papers.

## What is ours, and what we build on

| Component | Origin |
| --- | --- |
| **POS-CES** — POS-conditioned calibrated entropy with dual reference CDFs | **Ours.** A synthesis of our own claim-span gating with the CES calibration methodology of Villani et al. Neither ingredient is novel alone; conditioning the calibration on syntactic token class is |
| **Deterministic CoVe** — recovery subagent with no second LLM call | **Ours.** Standard CoVe requires a second model invocation; executing pure arithmetic over in-memory chunks instead is an optimisation for latency-sensitive deterministic domains |
| **Pre-generation presupposition verification** via deterministic constraints | **Ours.** CREPE documents the failure and the retrieval bottleneck; the deterministic pre-generation intercept is our contribution |
| **This particular cascade** — POS-CES, then attention attribution, then SQL execution, inside a streaming loop | **Ours in composition.** Cost-ordered cascading is established prior art — Liu's UCBD routes queries through a cost-ordered cascade with 57% exiting at the free first stage. Our contribution is the specific tier composition and its operation as an in-flight circuit breaker rather than an offline router |
| Lookback Lens, CEDAR, ReViSQL, CES, CREPE, RAGTruth, TabVer, SPOTIT | Published work we build on or adopt |

## Load-bearing citations

These support specific figures or mechanisms described elsewhere in this space. Each has been checked against the published source.

| Work | Citation | What we take from it |
| --- | --- | --- |
| **Calibrated Entropy Score** | Villani, M. J., Deshpande, P., Seshadri, A., Yalovetzky, R., & Kumar, N. (2026). *Entropy Distribution as a Fingerprint for Hallucinations in Generative Models.* [arXiv:2605.28264](https://arxiv.org/abs/2605.28264), 27 May 2026 | Hallucination detection as a statistical hypothesis test. CES combines mean and maximum token entropy through a calibrated reference CDF estimated offline from oracle-labelled data, requiring a single forward pass and access to token logits. The calibration base POS-CES conditions on token class |
| **The Alignment Tax** | Liu, M. (2026). *The Alignment Tax: Response Homogenization in Aligned LLMs and Its Implications for Uncertainty Estimation.* [arXiv:2603.24124](https://arxiv.org/abs/2603.24124), 25 Mar 2026 | Why multi-sample Semantic Entropy fails. Source of the 40–79% single-cluster range, the AUROC = 0.500 result, and the AUROC = 0.603 token-entropy figure |
| **Lookback Lens** | Chuang, Y.-S., Qiu, L., Hsieh, C.-Y., Krishna, R., Kim, Y., & Glass, J. (2024). *Lookback Lens: Detecting and Mitigating Contextual Hallucinations in Large Language Models Using Only Attention Maps.* EMNLP 2024, pp. 1419–1436. [ACL Anthology](https://aclanthology.org/2024.emnlp-main.84/) · [arXiv:2407.07071](https://arxiv.org/abs/2407.07071) | The lookback ratio and the linear classifier over attention-head features. The mechanism of Tier 2 |
| **CEDAR** | Jayasekara, T., & Trummer, I. (2025). *CEDAR: A System for Cost-Efficient Data-Driven Claim Verification.* Proc. VLDB Endowment, 18(11), 4492–4504. DOI [10.14778/3749646.3749708](https://dl.acm.org/doi/10.14778/3749646.3749708) · [PDF](https://www.vldb.org/pvldb/vol18/p4492-jayasekara.pdf) · [Code](https://github.com/TharushiJay/CEDAR) | Claim verification recast as semantic query processing: map the claim to SQL, execute against relational data, compare the scalar. The mechanism of Tier 3 |
| **ReViSQL** | Zhu, Y., Jin, T., Choi, Y., & Kang, D. (2026). *ReViSQL: Achieving Human-Level Text-to-SQL.* [arXiv:2603.20004](https://arxiv.org/abs/2603.20004), 20 Mar 2026 | That Text-to-SQL accuracy comes from verified training data and execution-based reconciliation rather than stochastic multi-agent pipelines. Source of the 93.2% vs 92.96% BIRD figures |
| **CREPE** | Yu, X., Min, S., Zettlemoyer, L., & Hajishirzi, H. (2023). *CREPE: Open-Domain Question Answering with False Presuppositions.* ACL 2023. [ACL Anthology](https://aclanthology.org/2023.acl-long.583.pdf) · [arXiv:2211.17257](https://arxiv.org/abs/2211.17257) · [Code](https://github.com/velocityCavalry/CREPE) | That roughly 25% of information-seeking queries contain false presuppositions, and the retrieval bottleneck that prevents QA systems detecting them |
| **Selective prediction / AURC** | Luo, G., Wu, Y., Zhang, S., Deshwal, A., & Sun, J. (2026). *Aligning Language Models with Selective Prediction.* [arXiv:2607.03528](https://arxiv.org/abs/2607.03528), 3 Jul 2026 | Risk-Coverage curves and AURC as the metric balancing over-refusal against hallucination prevention |
| **Semantic Entropy** | Farquhar, S., Kossen, J., Kuhn, L., & Gal, Y. (2024). *Detecting hallucinations in large language models using semantic entropy.* Nature, 630(8017), 625–630 | The baseline method the Alignment Tax undermines; a mandatory evaluation baseline |
| **HalMit** | *Towards Mitigation of Hallucination for LLM-empowered Agents: Progressive Generalization Bound Exploration and Watchdog Monitor* (2025). [arXiv:2507.15903](https://arxiv.org/abs/2507.15903) | Competitive comparison: black-box watchdog using probabilistic fractal sampling to map an agent's generalisation bound, then gating queries against it |
| **RAGTruth** | *RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models.* [arXiv:2401.00396](https://arxiv.org/abs/2401.00396) | Word-level annotated benchmark; our primary external evaluation set |
| **Chain-of-Verification** | Dhuliawala, S., et al. (2023). *Chain-of-Verification Reduces Hallucination in Large Language Models.* [arXiv:2309.11495](https://arxiv.org/abs/2309.11495) | The recovery pattern we adapt into a deterministic, no-second-LLM form |
| **SELF-RAG** | Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2023). *Self-RAG: Learning to Retrieve, Generate and Critique through Self-Reflection.* [EMNLP 2023](https://aclanthology.org/2023.emnlp-main.557/) · [arXiv:2310.11511](https://arxiv.org/pdf/2310.11511) | Competitive comparison: reflection tokens and adaptive retrieval |

## Supporting and background reading

These inform the positioning but do not underpin any specific figure quoted elsewhere in this space.

| Work | Reference |
| --- | --- |
| **TabVer** — tabular fact verification with natural logic | [TACL / MIT Press](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00722/125986/TabVer-Tabular-Fact-Verification-with-Natural) |
| **SPOTIT** — formal verification for Text-to-SQL evaluation | [OpenReview](https://openreview.net/pdf?id=RkCNWIgGWP) |
| **Uncertainty-aware attention heads** | [OpenReview](https://openreview.net/pdf?id=FSOoR1ZFtf) |
| **Semantic Energy** — hallucination detection beyond entropy | [arXiv:2508.14496](https://arxiv.org/pdf/2508.14496) |
| **Entropy calibration of language models** | [arXiv:2511.11966](https://arxiv.org/html/2511.11966v1) |
| **Top-k KL estimator** — truncation bias theory | [Emergent Mind](https://www.emergentmind.com/topics/top-k-kl-estimator) |
| **RAG for structured JSON workflows** | [arXiv:2404.08189](https://arxiv.org/abs/2404.08189) |
| **Table-text alignment for claim verification** | [ACL Findings 2025](https://aclanthology.org/2025.findings-emnlp.135/) |
| **SCOPE** — selective conformal pairwise LLM judging | [arXiv:2602.13110](https://arxiv.org/html/2602.13110v3) |
| **Real-time detection of hallucinated entities in long-form generation** | [Semantic Scholar](https://www.semanticscholar.org/paper/Real-Time-Detection-of-Hallucinated-Entities-in-Obeso-Arditi/7c1b0aee60a5d66d1d6a5d53eb34cb87b0cbbad7) |

## Cited figures, as published

| Figure used in this space | As published |
| --- | --- |
| Single-cluster collapse under alignment | **40–79%** of TruthfulQA questions (n=790) produce a single semantic cluster across 10 i.i.d. samples. The range is robust across clustering methods, sample sizes N=3–10, temperatures T=0.3–1.5, and generation lengths 40–200 tokens |
| Semantic Entropy fails on affected questions | Sampling-based uncertainty methods reach **AUROC = 0.500** — zero discriminative power |
| Token entropy retains signal | **AUROC = 0.603** on affected questions; **0.724** on GSM8K (Cohen's d = 0.81) |
| Alignment is causal | Base model **1.0%** single-cluster rate vs **28.5%** for the instruct model (p < 10⁻⁶); stage ablation localises the cause to DPO (4.0%) rather than SFT (1.5%) |
| False presuppositions in information-seeking queries | Approximately **25%**, per CREPE |
| Text-to-SQL at human level | **93.2%** execution accuracy on expert-verified BIRD Mini-Dev, against **92.96%** proxy human-level |

> [!NOTE]
> Two points of precision. The 40–79% single-cluster figure is a *range* across experimental conditions rather than a single headline number. And CES as published requires token logits rather than full model internals; it is Tier 2 attention extraction, not Tier 1, that strictly requires open weights.

## Our own measurements

First-party results from the prototype and benchmark harness:

- Confident fabrication at **0.117 nats** mean entropy — the third-slowest vendor named as slowest
- False-premise acceptance on the Q3 clearance-rate query, where the true value was **91.7%**
- Entropy ranking inversion between k=5 and k=20 under the maximum-entropy tail correction, with V = **100,352** and tail penalty ln(V−k) ≈ **11.5**
- Twelve-query battery: peak entropy across all tokens **2.32 nats**; peak across claim-bearing tokens **1.018 nats** — the empirical basis for the two POS-CES reference distributions
- **8.8%** token and time savings at **28%** detection across 21 adversarial queries

---

[← Back to overview](../README.md)
