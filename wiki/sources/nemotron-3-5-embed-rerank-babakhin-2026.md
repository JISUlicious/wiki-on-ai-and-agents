---
title: "Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - nemotron-3-5-embed-rerank-babakhin-2026.md
arxiv_id: "2612.02850"
year: 2026
authors:
  - Yauhen Babakhin
  - Jiarui Cai
  - Ronay Ak
  - Gabriel Moreira
  - Vinay Raman
  - Oliver Holworthy
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Nemotron 3.5 Embed and Rerank

**Yauhen Babakhin, Jiarui Cai, Ronay Ak, Gabriel Moreira, Vinay Raman, Oliver Holworthy, Radek Osmulski, Bo Liu, Even Oldridge** ([[nvidia]]) — [arXiv:2612.02850](https://arxiv.org/abs/2612.02850), Dec 2026. Technical report; open weights under a commercial-use licence (OpenMDW-1.1).

## Summary

A family of open-weight retrieval models at **8B and 1B**: **Nemotron 3 Embed** (multilingual text embedding), **Nemotron 3.5 Embed** (adds document-image retrieval) and **Nemotron 3.5 Rerank** (pointwise cross-encoder over text, image or both). All are built from [[mistral-ai]]'s Ministral 3 vision-language models (decoder-only LM plus a 410M Pixtral-based vision encoder). Causal attention is replaced with **bidirectional attention** in every layer, all models are fully fine-tuned (no LoRA), and all accept up to 32,768 tokens, including visual tokens.

The main design choice is **incremental multimodality**: Nemotron 3.5 Embed keeps the Nemotron 3 Embed language backbone **frozen** and trains only the vision encoder and projector. Text embeddings stay identical, so an existing text index can be reused when image retrieval is added.

## Key points

- **Embedders** are [[dual-encoder]] models with mean-pooled single vectors: 4,096-d (8B) and 2,048-d (1B), truncatable by slicing the leading dimensions. The 8B text model is trained contrastively, following the llama-embed-nemotron-8b recipe.
- **Retrieval-aware pruning.** The 1B model comes from Ministral-3-3B through two rounds of NAS-based structured pruning (3B → 2B → 1B) plus [[knowledge-distillation]] from the 8B embedder, using cosine and MSE losses. Standard pruning calibrates causally and scores by language-modeling loss. Here calibration uses bidirectional attention, and candidates are scored by how well they preserve the parent's pairwise similarity ranking. The final model has hidden size 2048, 16 layers (down from 26), FFN 6144 and 8 KV heads.
- **Rerankers** are bidirectional cross-encoders with a linear scoring head. The 1B reranker is distilled from the 8B with KL plus listwise cross-entropy.
- **RTEB:** Nemotron 3 Embed 8B scores nDCG@10 74.57 on public and 86.13 on private tasks, the highest private-task average listed. The 1B scores 68.60 / 81.50, and its private average beats every listed Qwen3 embedder, including 8B.
- **Text benchmarks (8B):** MMTEB Retrieval 75.45, ViDoRe v3.1 text-only 60.65, LongEmbed 88.53 (32k context).
- **Visual documents:** both 3.5 Embed models lead single-vector models on ViDoRe v3.1 (26k English/French pages, queries in 6 languages); the 1B beats Qwen3-VL-Embedding-8B. They are also strong on MIRACL-Vision (18 languages), Korean ViDoRe and a private Chinese set. 3.5 Rerank 8B and 1B are state of the art on the ViDoRe v3.1 reranking benchmark (top-50 rerank averaged over four retrievers, as of 30 Nov 2026).
- **Reranking reduces agent cost.** A ReAct retrieval agent (Nemotron 3 Ultra) was run on ViDoRe v3.1, with cost priced at $5 / $30 per M prompt / completion tokens. Adding Rerank-8B to either embedder raises nDCG@10 by about 2.1 points and cuts agent token cost per query by about 14% (8B) and 13% (1B). Rerank-1B on Embed-1B gives +1.8 points and −9%. With Embed-8B as retriever, the Nemotron reranker is about 0.9 points better than Qwen3-VL-Reranker-8B at similar cost. Better ranking means fewer repeated searches and less irrelevant context.

## Concepts & entities

- [[dense-retrieval]], [[dual-encoder]], [[vector-database]] — single-vector embedding retrieval; reusable text indexes.
- [[retrieval-augmented-generation]], [[agentic-search]] — the reranking-reduces-agent-tokens experiment.
- [[knowledge-distillation]] — 8B → 1B for both embedders and rerankers.
- [[multimodal-llm]] — VLM backbone adapted for visual document retrieval.
- [[react]], [[bm25]] — agent harness and lexical baseline.
- [[nvidia]], [[mistral-ai]], [[qwen]] — authors, base model, main competitor family.

## References

- [arXiv:2612.02850](https://arxiv.org/abs/2612.02850)
- llama-embed-nemotron-8b [18]; NV-Retriever [17]; Nemotron ColEmbed V2 [22].
- RTEB [9], ViDoRe v3 / v3.1 [10, 11], MMTEB [14], LongEmbed [15].
- Khattab and Zaharia, *ColBERT* (2020) — late-interaction contrast.
