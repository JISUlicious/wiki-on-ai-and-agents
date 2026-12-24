---
title: KV-Cache
type: concept
created: 2026-05-16
updated: 2026-12-23
sources:
  - em-llm-fountas-2024.md
  - mflashkv-minimax-2026.md
  - model-driven-context-management-devoto-2026.md
  - activation-contexts-harness-model-co-design-ngom-2026.md
status: draft
importance: medium
tags:
  - 2024
---

# KV-Cache

The **key/value cache** in [[transformer-architecture|Transformer]] attention: when generating token *t+1*, the model needs the keys and values of all previous tokens *1..t*. Rather than recompute them every step, those projections are cached. The KV-cache **is** the model's working memory during autoregressive generation — its size grows linearly with context length and dominates the memory footprint of long-context inference.

[[em-llm]] ([[em-llm-fountas-2024|Fountas et al. 2024]]) repurposes the KV-cache as the *physical substrate* for episodic memory: coherent spans of KV pairs are bounded into "events" via Bayesian-surprise segmentation, then retrieved by similarity plus temporal contiguity. This is a fundamentally different substrate from **external-store** memory systems like [[memgpt]] or [[mem0]], which keep memory as text/JSON outside the model and reload it via prompts.

## Where it appears

- [[em-llm]] — segments the KV-cache itself into events and retrieves spans of cached KV pairs.
- [[transformer-architecture]] — the original locus of the cache.
- Contrast with external-store memory: [[memgpt]], [[mem0]] keep memory as serialized text reloaded into context.

## References

- [[em-llm-fountas-2024]]

## KV-cache quantization

The cache is a memory consumer independent of parameter count, scaling with context length — for Llama-2-7B at 32k context it **exceeds the FP16 weights**. Quantizing it (`q8_0`/`q4_0` in [[llama-cpp]], or KVQuant/KIVI in research) is a distinct lever from weight quantization, with its own quality and safety profile. See [[quantization-performance]].

## Inference efficiency

- [[prefix-caching]] — reusing cached KV so repeated prompt content is never prefilled twice — the highest-leverage prompt-processing optimization
- [[paged-attention]] — OS-style paging of the cache; lifts effective utilization from 20–38% to 96.3% and enables ref-counted prefix sharing
- [[grouped-query-attention]] — the architectural lever that shrinks the cache itself

- [[cross-model-kv-cache-transfer]] — reusing one model's KV in a *different* model so the receiver skips prefill — the cross-model counterpart to prefix caching

## Related

- [[linear-attention]] — the architectural way to not have one — Kimi Linear cuts KV cache 75% via a 3:1 hybrid

## Related 2026 sources

- [[mflashkv-xu-2026]] — MiniMax's MFlashKV: the model is trained to pick KV blocks two layers early, so the KV can live on a disaggregated SSD pool (one 16-token FP8 block = one 4 KiB page) at 99.3% of all-HBM throughput. See [[kv-cache-offloading]]
- [[toktier-exact-stateful-tokenization-zhang-2026]] — once prefix caching works the bottleneck moves upstream: tokenization grows to 64% of TTFT, because caching cannot start until token IDs exist
- [[sparse-prefill]] — every token-dropping method leaves dropped tokens with **no KV entry** — gone for the generation and later turns; only LazyLLM and SlimInfer can revive them
- [[token-pruning]] — distinct from KV *eviction* (SnapKV, H2O): pruning skips the tokens' attention and FFN during prefill, eviction prefills everything then forgets
- [[weight-streaming]] — the KV cache competes with the streamed-expert cache for one RAM budget, and KV wins: a 126 GB MoE streamed on a 64 GB Mac falls from 4.65 tok/s at 512 context to **0.32 at 40K**, and KV quantization restores it to 4.16. At long context, quantizing the KV cache is the precondition for streaming, not an optimization of it
- [[residual-vector-reconstruction-long-context-recall-ryu-2026]] — replaces the KV cache for a discarded document with a bounded store of per-fact residual vectors; response-time GPU memory stays within about 1 GB of the bare model from 4K to 2M tokens
- [[deepseek-v4.1-flash-kv-cache-compression-deepseek-2026]] — DeepSeek-V4.1-Flash: encoder–decoder prefill split, cross-layer sparse KV reuse, FP4 KV; indexer cut to 32 heads, top-k 512
- [[hysparse2-hybrid-sparse-attention-two-level-kv-sharing-wei-2026]] — HySparse2 (Xiaomi): YOCO-style KV bridging plus token-level sparse KV reuse; prefill exits at half depth
- [[memory-attention-kang-2026]] — Memory Attention: values = keys + a per-layer token-ID embedding, no value projection; tables offloadable to CPU
- [[what-a-task-costs-on-opus-5-5-osmani-2026]] — Worked cost model for an agentic Claude Code task on Opus 5.5; what the "40% cheaper" claim actually means
- [[lessons-from-building-claude-code-prompt-caching-is-everything-shihipar-2026]] — How Claude Code is built around prefix caching: static-first layout, no mid-session swaps, cache-safe compaction
- [[model-driven-context-management-devoto-2026]] — Model-driven compaction via a collapse() API: GPT-6.1 Sol OfficeQA 21% → 56% at 32K; some models show 'context anxiety' and compact too early
- [[activation-contexts-harness-model-co-design-ngom-2026]] — trained KV entries are written straight into the cache; only the non-uniform KV variant reaches the full-context score on LongHealth.

## Lineage sources

- [[kv-cache-size-vs-active-parameters]] — the cached elements per token equal the K/V projection parameters divided by d. Covers the dense-MHA `T* ≈ 6d` crossover, GQA/MLA/hybrid reductions, and why MoE active parameters predict compute but not cache size
- **KV-compression primary sources (2026-10-23 batch):**
  - [[multi-query-attention]] ([[fast-transformer-decoding-one-write-head-shazeer-2019]]) and [[multi-head-latent-attention]] ([[deepseek-v2-deepseek-ai-2024]]): fewer or compressed heads;
  - [[cross-layer-kv-sharing]] ([[cross-layer-attention-kv-cache-brandon-2024|CLA]], [[you-only-cache-once-yoco-sun-2024|YOCO]]): fewer layers;
  - [[sliding-window-attention]] ([[mistral-7b-jiang-2023]]) and [[kv-cache-eviction]] ([[streamingllm-attention-sinks-xiao-2023|StreamingLLM]], [[h2o-heavy-hitter-oracle-zhang-2023|H2O]], [[snapkv-li-2024|SnapKV]]): fewer tokens;
  - [[kv-cache-quantization]] ([[kivi-2bit-kv-cache-quantization-liu-2024|KIVI]], [[kvquant-10-million-context-kv-quantization-hooper-2024|KVQuant]]): fewer bits;
  - hybrids ([[jamba]]): fewer attention layers.

  Map: [[key-value-compress-kv-cache-compression-survey-2025]].
