---
title: MiniMax-M4
type: entity
created: 2026-12-07
updated: 2026-12-07
sources:
  - minimax-m4-technical-report-2026.md
  - mflashkv-minimax-2026.md
family: minimax
predecessor: "MiniMax-M3 (no page; see [[minimax-sparse-attention-lai-2026]])"
parameters: 2.74T total, 66B active
release_date: 2026-12-04
components:
  - [[mflashkv]]
status: draft
importance: medium
tags:
  - model
---

# MiniMax-M4

[[minimax|MiniMax]]'s natively multimodal [[mixture-of-experts]] model, announced on 2026-12-04:
- **Size:** 2.74T total parameters, 66B active per token.
- **Context:** 1M tokens.
- **Layers:** 68, per [[mflashkv-xu-2026]].
- **Weights:** the technical report calls it open-weight. This wiki hasn't checked whether the weights are downloadable yet.

Only the parts relevant to [[mflashkv]] have been ingested. The 78-page technical report (`sources/minimax-m4-technical-report-2026.md`) also covers multi-cluster RL with multi-teacher on-policy distillation (MOPD), training on Huawei Ascend 950DT and Zhenwu M890, and benchmarks against frontier models. Those sections are **not yet summarized** here.

## Attention: MSA2

M4 uses **MiniMax Sparse Attention 2** in every layer. It is the successor to MSA ([[minimax-sparse-attention-lai-2026]]), which powered M3. A small index branch picks KV blocks, and the main branch computes exact softmax over only those blocks.
- **Shared-KV MQA.** All 128 query heads share one 256-dimensional vector per token, used as both key and value. The value reuses only the 192 dimensions without RoPE, which avoids the inverse rotation DeepSeek-V4 needs. The report says this cuts per-token KV **4× relative to MSA**.
- **Finer blocks.** The block size is 16 tokens with top-k = 128 blocks, against 128-token blocks with k = 16 in MSA. The attention budget is the same 2,048 tokens, but selection is 8× finer.
- **A compressed, early indexer.** It has 16 index heads, and a learned pooling ("Softmax Pool") turns every 4 index keys into 1. It reads layer n−2's pre-MoE hidden state (the 2-layer lookahead), so the blocks layer n needs are known two layers in advance. That lookahead is what lets [[mflashkv]] fetch KV from SSD in time.

## Lineage

MSA (M3) → MSA2 (M4):
- **Kept:** the two-branch design, with an indexer that selects blocks and exact attention over them.
- **Changed:** shared-KV MQA, 16-token blocks, a 4× pooled FP4 index, and a lookahead taken from 2 layers earlier.
- **Added at the system level:** [[mflashkv]], so the KV can live on SSD.

## References

- [[mflashkv-xu-2026]]
- [[minimax-sparse-attention-lai-2026]]
- [MiniMax-M4 repository and report](https://github.com/MiniMax-AI/MiniMax-M4) · [MiniMax M4 blog post](https://www.minimax.io/blog/m4)
