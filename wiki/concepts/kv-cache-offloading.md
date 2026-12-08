---
title: KV-Cache Offloading
type: concept
created: 2026-12-07
updated: 2026-12-07
sources:
  - mflashkv-minimax-2026.md
  - from-llm-inference-to-agentic-workloads-chang-2026.md
status: draft
importance: medium
---

# KV-Cache Offloading

**KV-cache offloading** keeps part of the [[kv-cache]] somewhere cheaper and larger than GPU HBM, such as host DRAM, local SSDs or a networked SSD pool. Data is brought back into HBM when attention needs it. It became pressing with agents: a coding-agent session keeps hundreds of thousands of tokens of history, and that history must survive while the agent waits on tool calls.
- [[from-llm-inference-to-agentic-workloads-chang-2026]] measures about 11 GB of KV per Claude Code session.
- [[mflashkv-xu-2026]] reports a median of 5.48 GB per DeepSWE session, and 9.4–21.9 TB in total for a two-node serving unit.

## Tiers

Costs per GB are from [[mflashkv-xu-2026]]:

| Tier | Cost per GB | Capacity per node | Used by |
|---|---|---|---|
| GPU HBM | about $220 | about 100 GB | Every engine; [[paged-attention]] manages it |
| Host DRAM | $10–34 | up to about 4 TB | SGLang HiCache, LMCache, Mooncake (dense KV); HiSparse, ECHO (sparse) |
| Local SSD | about $1.25 | about 10 TB | SolidAttention, Janus (sparse attention, fixed model) |
| Disaggregated SSD pool | about $1.25 | PB scale | [[mflashkv]] |

## Two regimes

- **Dense attention and prefix reuse.** The whole cached prefix is needed, and *which* KV is needed is known before the request runs. So a turn's history can be loaded ahead of time ([[prefix-caching]], prefill–decode disaggregation). The cost is bandwidth, not prediction.
- **Sparse attention.** Each layer reads only the top-k blocks its indexer picks, so very little KV moves per step. But the picks depend on that layer's hidden state, so the read set is known only just before attention. Systems either:
  - reuse the previous step's picks (SolidAttention);
  - guess from an earlier layer and fix misses on the critical path (Janus);
  - or retrain the model so it picks two layers early ([[mflashkv]]).

## Lessons from MFlashKV

From [[mflashkv-xu-2026]]:
- **Match the KV block to the SSD page.** A sub-page read still moves a whole 4 KiB page, so fetching a single 256 B token wastes 94% of the bytes.
- **Batch remote reads.** One remote 4 KiB read takes 66 µs; 64 batched reads take 137 µs in total.
- **Take the CPU out of the I/O path.** CPU-driven random reads use more cores without adding throughput. GPU-initiated reads scale with the number of SSDs.
- **The index becomes the next bottleneck.** Once the main KV is offloaded, the indexer's keys take 53–95% of each request's HBM KV footprint unless they are compressed.

## Related

- [[kv-cache]] · [[kv-cache-eviction]] (throw KV away instead of moving it) · [[kv-cache-quantization]] (make each entry smaller)
- [[trained-sparse-attention]] · [[sparse-attention]]: what makes per-step reads small enough to offload
- [[weight-streaming]]: the same idea applied to model weights
- [[memory-attention-kang-2026]]: offloads value-embedding tables to CPU. Those reads are exact because they're addressed by token ID.

## References

- [[mflashkv-xu-2026]] · [[from-llm-inference-to-agentic-workloads-chang-2026]]
