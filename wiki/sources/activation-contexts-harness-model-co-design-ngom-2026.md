---
title: "Harness/Model Co-Design at the Architectural Level via Programmable Latent Context (Activation Contexts)"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - activation-contexts-harness-model-co-design-ngom-2026.md
arxiv_id: "2612.15697"
year: 2026
authors:
  - Amadou Latyr Ngom
  - Tim Kraska
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Activation Contexts: Harness/Model Co-Design via Programmable Latent Context

**Amadou Latyr Ngom, Tim Kraska** ([[mit|MIT]] CSAIL) — [arXiv:2612.15697](https://arxiv.org/abs/2612.15697), cs.AI, 9 Dec 2026. Preprint.

## Summary

A harness normally passes everything to the model as text, so long histories get summarized, subagents return only final answers, and retrieval shows only a few results. This paper lets the harness pass **Activation Contexts (ACs)** instead: vectors produced by a small trained encoder and written straight into the model. The main model stays frozen in all four headline experiments.

At roughly 10× compression, ACs match or beat the same information given as text on all four workloads. The tests use small open models (4B and 9B) and need a trained encoder or trained vectors for each workload.

## Key points

- **Three ways to write an AC.** *Input Embeddings* replace token embeddings. *Hidden Residuals* also add to the hidden states of selected layers. Both run on [[vllm|vLLM]], residuals through a plugin. *All-Layer KVs* fill the [[kv-cache]] directly and skip prefill. They need a custom engine and a pure-attention model.
- **Retrieval QA** (1,000 HotpotQA questions, BM25, Qwen3.5-9B reader, 2B encoder). ACs over the top 100 results score 58.0% with 1.3k tokens, against 54.4% with 12.1k tokens as text. Over the top 200 they score 60.5% with 2.6k tokens, against 57.6% with 24.6k. The 19× figure compares ACs at 100 results with text at 200. When the right documents are always included, ACs only tie with text (e.g. 66.5% vs. 66.2% at 200).
- **Corpus compression** (LongHealth, 400 questions, Qwen3-4B, 60k tokens → 6k):

| Method | Accuracy | Training tokens per context |
|---|---|---|
| Correct 12k document as text | 83.8% | – |
| Full 60k context as text | 79.5% | – |
| ACs, non-uniform KVs | 75.8% → 79.5% → 81.5% | 0 → 0.5M → 1M |
| ACs, uniform KVs | 55.8% → 75.8% | 0 → 2.3M |
| Attention Matching (rerun) | 75.3% | 0 |
| Cartridges (number taken from the Attention Matching paper) | 69% | 100M |

- **No encoder in that test.** The vectors themselves are trained per corpus, starting from the Attention Matching solution. Only the non-uniform KV variant reaches the full-context score. Input-only vectors reach 46.8% and residuals 58.0% after 2.3M tokens, and had not converged.
- **Resuming after [[context-compaction]]** (200 bug-localization tasks, Qwen3.5-9B, cut at about 20k tokens). Solve rates are close: ACs 69.5%, full context 69.0%, text summary 70.5%. The benefit is less rework: 17.6k continuation tokens against 21.1k after a summary, and 27.7k against 33.4k on the hardest quarter. Compaction takes 1.09 s against 6.16 s (5.6×).
- **Choosing between subagent runs** (DeepMath-103K, difficulty ≥ 7, three runs per problem). On the 1,124 problems where one or two runs are right, ACs pick a correct run 86.6% of the time, against 76.5–77.2% for textual synthesis and 69.5% for majority vote. A reader fine-tuned on the full text does better still, at 88.3%. Over all 1,709 evaluated problems the scores are 74.4% vs. 68.2–68.6%.
- **Training lessons.** Embedding and residual encoders must first learn to reconstruct text; without that they stall near 21%. With about 90k training questions and a frozen reader, All-Layer KVs reach 75.2%, against 75.7% for a reader fine-tuned on text. Input Embeddings fail with a frozen reader in this ablation.

**What it does not show.** The paper has no limitations section. Text baselines are mostly untrained while ACs are trained on the task, so part of the gain may come from training rather than from the latent channel. The fine-tuned text references support that reading. Compaction is tested once per run, on 20k-token histories. No frontier-size model is tested, and the approach needs access to model internals, so it cannot be used through ordinary closed APIs.

## Concepts & entities

- [[context-compaction]], [[subagents]] — the two lossy hand-offs that ACs replace.
- [[prompt-compression]] — compression to vectors, not to fewer words; unlike LLMLingua, the encoder is trained for each task.
- [[kv-cache]], [[cross-model-kv-cache-transfer-heo-2026]] — related work on writing KV entries that the model did not compute itself.
- [[retrieval-augmented-generation]], [[context-engineering]] — more retrieved results for the same token budget.
- [[co-evolving-harnesses-and-models-on-policy-correction-yu-2026]] — co-design through weight updates, where the text interface stays the same.
- [[system-one-model]] — the authors note that ACs can turn a frozen reader into a decision model.
- [[lora]], [[qwen]] — encoder adapters and models.

## References

- [arXiv:2612.15697](https://arxiv.org/abs/2612.15697)
- Eyuboglu et al., *Cartridges* (2025); Zweiger et al., *Fast KV Compaction via Attention Matching* (2026), [arXiv:2602.16284](https://arxiv.org/abs/2602.16284).
- Mu et al., *Gist tokens* (2023); Cheng et al., *xRAG* (2024).
