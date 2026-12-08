---
title: "MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving"
type: source
created: 2026-12-07
updated: 2026-12-07
sources:
  - mflashkv-minimax-2026.md
  - minimax-m4-technical-report-2026.md
venue: MiniMax technical paper (GitHub, MiniMax-AI/MFlashKV)
year: 2026
authors:
  - Weiqi Xu
  - Weiwei Chen
  - Xunhao Lai
  - "... (19 authors; MiniMax, Peking University, UCAS)"
  - Junjie Yan
first_author: Weiqi Xu
introduces:
  - [[mflashkv]]
status: complete
importance: high
tags:
  - 2026
  - paper
---

# MFlashKV (Xu et al., MiniMax, 2026)

**Source**: `sources/mflashkv-minimax-2026.md`, extracted from `docs/MFlashKV-MiniMax.pdf` in [github.com/MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) at commit d9abc9d (2026-12-06). It has no arXiv ID and no venue; it is the companion paper to the [[minimax-m4|MiniMax-M4]] technical report (`sources/minimax-m4-technical-report-2026.md`, §3.3.2).

**Authors**: 19 authors, from Weiqi Xu to Junjie Yan. Weiwei Chen is the corresponding author. Most are at [[minimax|MiniMax]], with one author each from Peking University and the University of Chinese Academy of Sciences.

**Code**: the I/O layer is open source under the MIT licence: a C++17 library for CUDA SM90+ (Hopper or newer) and Huawei Ascend 950, plus an SSD-host kernel module. The lookahead indexer and cache planner are part of the model and its serving stack, not that repository.

## Summary

[[trained-sparse-attention|Sparse attention]] reads only a few KV blocks per step, but which blocks it reads changes from step to step. So the server must keep the **whole KV history** of every agent session, including sessions paused for tool calls.
- In MiniMax's DeepSWE traces, a median session holds 5.48 GB of KV.
- By Little's law, a two-node serving unit holds 1,700–4,000 such sessions: 9.4–21.9 TB, or 2.4–5.5× its 4 TB of DRAM.

Keeping that history in host DRAM, as HiSparse and ECHO do, costs too much: about $10–34/GB against about $1.25/GB for SSD. Earlier SSD systems (SolidAttention, Janus) treat the model as a black box. They have to *guess* which blocks the next layer will need and fix up wrong guesses on the critical path.

**MFlashKV's idea: make the timing of KV selection part of the model's design.** The model is retrained so that each layer's exact read set is known two layers early. The time in between then hides both choosing the blocks and fetching them from a **disaggregated SSD pool**. The design has no host-DRAM tier: only HBM and SSD.

## The four parts

1. **A trained 2-layer lookahead.** Layer ℓ's indexer reads layer ℓ−2's pre-MoE hidden state, with gradients stopped. A training-only KL loss aligns it with the main branch's attention.
   - Attention uses that selection directly, so there is no second indexer pass and no corrective reads.
   - This opens a window of about 1.5 layers: the rest of layer ℓ−2 (its MoE block) plus all of layer ℓ−1.
   - Selection must fit in the MoE block, and fetching in layer ℓ−1.
2. **Learned index compression ("Softmax Pool").** A learned per-layer probe pools every four neighbouring index keys into one, stored in FP4 (72 B per pooled key).
   - The index stays resident in HBM, about 14× smaller per block (4,096 B → 288 B).
   - The scan is 4× shorter and fits inside the MoE block.
   - Uniform average pooling, as in [[qwen3.8-flash-next|Qwen3.8-Flash-Next]], loses too much without retraining: RULER-32K multi-key accuracy falls from 81.8% to 28.2%.
3. **One block = one SSD page.** All 128 query heads share one 256-dimensional KV vector per token (shared-KV MQA, from MSA2).
   - The first 64 dimensions carry RoPE and serve as the key; the other 192 are reused as the value.
   - In FP8, a 16-token block is exactly 4,096 bytes, so each missing block is one aligned 4 KiB SSD read and one HBM slot.
4. **A cache planner and GPU-driven I/O.**
   - One exact-LRU HBM pool per GPU is shared across layers and requests, and warmed from prefill selections. Its hit rate is 93.8%, against 91.9% for per-request, per-layer pools.
   - The GPU posts chained one-sided RDMA writes straight to remote NVMe queues and doorbells, and data returns over GPUDirect RDMA.
   - No CPU does per-I/O work at either end. A separate completion kernel means no polling kernel occupies the GPU while reads are in flight.

## Key results

**Testbed.** [[minimax-m4|MiniMax-M4]] (68 layers, 2.74T total parameters) serving 429 DeepSWE sessions (51,225 requests), each replayed 10 times in closed loop. The average prompt is 114.4K tokens, of which 113.8K is session history. KV lives on 32 NVMe SSDs across 4 nodes over RoCEv2. The paper doesn't name the GPU model.

| Load | Result |
|---|---|
| 768 sessions (KV fits in HBM) | 38.5K tok/s, **99.3%** of all-HBM (38.8K). Waits on reads for 1.7% of decode time. Janus, on the same SSDs, waits 23.4%; MFlashKV gets **1.71×** its throughput at 48.9% lower median latency per output token (TPOT) |
| 1,152 sessions (KV exceeds HBM) | All-HBM collapses to 2.1K tok/s because evicted histories must be recomputed. HiCache (SGLang's DRAM tier) holds 38.6K. MFlashKV's batch grows 1.5× while median TPOT rises only 20% |
| 1,536–1,920 sessions (only SSD holds the KV) | Throughput rises to about 53.8K tok/s; read stalls fall to 0.2–0.3% of decode time. **1.5–1.6×** Janus at about half its median TPOT; 70.0 vs 42.9 requests/s |
| Throughput under a 25 ms median-TPOT target | **1.25×** MFlashKV-on-DRAM, **1.39×** HiCache, **1.39×** all-HBM. Janus meets the target only at no load |
| Fixed batch of 128 requests per rank | 59.1K tok/s, 15.5% above the best DRAM configuration. The miss rate is 2.32% and the KV is ready 0.12–0.28 ms before attention needs it |

**Batching is what makes remote reads affordable.** On one remote SSD, a single 4 KiB read takes 65.6 µs (32.3 µs locally). 64 reads issued as one batch take 137 µs (2.1 µs per block), while 16 serial reads take 802 µs, about as long as a whole decode layer (812 µs).

**Cache size.**
- Cutting the HBM cache quota from 64K to 12K tokens per request per layer multiplies reads by 6 but slows each step by at most 1.7%.
- At 4K, below the 294–311 distinct blocks selected per step, steps take 3.8–5.6× longer.

**Model quality.**
- **Without retraining**, lookahead costs selective-retrieval accuracy: RULER-32K multi-key drops from 81.8% to 70.2% with the 2-layer tap. Combined with Softmax Pool it drops to 32.8%. Perplexity and SWE-bench Verified barely move.
- **After continued training mid-run** (optimizer state and schedule kept), the losses recover:
  - RULER-128K multi-key reaches 99.8% (98.0% before the switch).
  - The RULER-512K average returns to 78.2 (78.5 before) after dropping to 70.2.
  - Recovery takes about 420B tokens.
- **After SFT:**

  | Benchmark | Baseline | Lookahead only | MFlashKV |
  |---|---|---|---|
  | AIME | 87.39 | 91.32 | 88.52 |
  | MMMU-Pro | 73.86 | 74.23 | 73.37 |
  | DeepSWE | 40.22 | 40.22 | **43.48** |

## Caveats

- **All results come from MiniMax's own testbed and one model.** The production-deployment claim can't be checked from outside. The DRAM comparison uses MFlashKV-on-DRAM, which the authors call stronger than HiSparse itself, rather than HiSparse.
- **It needs the model to be trained for it.** Both the lookahead and the pooled index require continued training. You can't drop MFlashKV onto an existing open-weights model the way you can a KV-offload library ([[kv-cache-offloading]]). Training-free, the combination loses heavily on multi-key retrieval.
- **The post-SFT table is mixed.** MFlashKV wins DeepSWE by 3.26 points but is below the lookahead-only variant on AIME and MMMU-Pro. Each variant is a single SFT run, with no error bars.
- **Its hardware assumptions are unusual.** It needs RDMA NICs that GPUs can drive directly, a kernel module that takes exclusive control of the NVMe controller, and many SSDs. The authors also propose a new server layout that attaches SSDs to each GPU's paired NIC.
- **It scales out, not down.** The design targets multi-node clusters serving trillion-parameter models. Nothing in it addresses single-machine or consumer inference.

## Entities mentioned

- [[mflashkv]]: the system and its open-source I/O library.
- [[minimax-m4]]: the model it was co-designed with. [[minimax]]: the lab.
- [[qwen3.8-flash-next]]: the uniform 4× index pooling it improves on.

## Concepts discussed

- [[kv-cache-offloading]]: HBM → DRAM → SSD tiers; MFlashKV drops the DRAM tier.
- [[trained-sparse-attention]] · [[sparse-attention]]: the block-sparse attention that makes offloading possible.
- [[kv-cache]] · [[kv-cache-quantization]] (FP8 KV, FP4 index keys) · [[speculative-decoding]] (a 5-layer draft model proposes 7 tokens per step in the testbed).
- [[minimax-sparse-attention-lai-2026]]: MSA, the predecessor of the MSA2 attention that MFlashKV builds on.

## Notable quotes

> "Our key insight is to make KV selection timing a model design choice." (Abstract)

## References

- [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) (code and paper PDF)
- [MiniMax-M4 technical report](https://github.com/MiniMax-AI/MiniMax-M4) (`docs/MiniMax_M4_Technical_Report.pdf`, §2.1 MSA2, §3.3.2 MFlashKV)
- [MiniMax M4 blog post](https://www.minimax.io/blog/m4)
