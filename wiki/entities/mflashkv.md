---
title: MFlashKV
type: entity
created: 2026-12-07
updated: 2026-12-07
sources:
  - mflashkv-minimax-2026.md
  - minimax-m4-technical-report-2026.md
founders:
  - [[minimax]]
builds-on:
  - [[minimax-sparse-attention-lai-2026]]
status: complete
importance: medium
tags:
  - product
---

# MFlashKV

**MFlashKV** is [[minimax|MiniMax]]'s system for serving block-sparse attention with the KV cache held on SSDs rather than in GPU memory or host DRAM. It was co-designed with [[minimax-m4|MiniMax-M4]] and released on 2026-12-05.
- **The paper:** [[mflashkv-xu-2026]].
- **The code:** [github.com/MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV), MIT licence.

## What it is

- **A model–storage co-design, not a drop-in cache.**
  - The model is trained so each layer picks its KV blocks **two layers early** (a trained lookahead indexer), from a compressed index that stays in HBM.
  - The serving stack fetches the picked blocks from a disaggregated SSD pool during those two layers.
  - Most of the KV stays on SSD. HBM keeps only the index, sink and local blocks, and a shared LRU cache of recently used blocks. There is no host-DRAM KV tier.
- **Its unit is 4 KiB everywhere.** One 16-token FP8 block of the model's shared 256-dimensional KV equals one SSD page, one RDMA read and one HBM cache slot.
- **The GPU drives the I/O.** GPUs post NVMe reads to local and remote SSDs over RDMA, with no per-I/O CPU work at either end.

## The open-source part

The repository holds only the **I/O layer**, not the model or the cache planner:
- a C++17 library letting accelerator kernels read and write 4 KiB NVMe blocks;
- a CUDA backend (SM90+, i.e. Hopper or newer, via DOCA GPUNetIO over RoCEv2);
- an Ascend 950 backend (AIV over UDMA/URMA);
- an SSD-host kernel module (`mflashkv_target.ko`) that takes **exclusive control** of the NVMe controller. Writes bypass the filesystem, so a write can overwrite filesystem metadata.

## Headline numbers (MiniMax's testbed)

From [[mflashkv-xu-2026]]:
- **99.3%** of all-HBM throughput while the KV still fits in HBM.
- **1.5–1.8×** the throughput of Janus, the leading SSD-offload system, at about half its median latency per output token.
- **1.39×** HiCache's best throughput under a 25 ms median-TPOT target.
- Keeps scaling once sessions outgrow HBM and DRAM.

## Relation to other approaches

See [[kv-cache-offloading]] for the tiers.
- DRAM-tier systems (HiCache, HiSparse, ECHO, LMCache) are limited by DRAM's cost and capacity.
- Local-SSD sparse systems (SolidAttention, Janus) keep the model fixed and have to guess reads.
- MFlashKV changes the model instead, which is why it can't be applied to an existing model without continued training.

## References

- [[mflashkv-xu-2026]]
- `sources/minimax-m4-technical-report-2026.md` §3.3.2
