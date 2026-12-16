---
title: Mixture of Experts (MoE)
type: concept
created: 2026-06-19
updated: 2026-12-16
sources:
  - glm-5-2-zai-2026.md
  - nemotron-3-super-nvidia-2026.md
  - minimax-m2-series-minimax-2026.md
  - scalable-moe-training-megatron-core-yan-2026.md
  - mai-thinking-1-microsoft-2026.md
  - no-second-run-cai-2026.md
  - mini-frontier-lab-zhu-2026.md
status: complete
importance: high
tags:
  - 2026
---

# Mixture of Experts (MoE)

A **Mixture of Experts (MoE)** is an architecture that replaces a dense feed-forward layer with **many parallel "expert" sub-networks plus a router (gating network)** that, for each token, activates only a small subset of experts. This decouples **total parameters** (capacity) from **active parameters** (per-token compute): a model can hold trillions of parameters while each token only pays for a few billion. MoE is the dominant way 2026 frontier models scale capacity without proportional inference cost — most large models in this wiki are MoE.

## How it works

- **Experts**: N independent FFN blocks per MoE layer.
- **Router / gating**: a learned function scores experts per token and selects the **top-k** (often k=1–2). Only selected experts run.
- **Sparsity**: "active params" = the experts actually fired per token; "total params" = all experts summed. E.g. [[glm-5-2|GLM-5.2]] is 744B total / 40B active; [[mai-thinking-1|MAI-Thinking-1]] is 1T total / 35B active.
- **Load balancing**: auxiliary losses (or loss-free schemes) spread tokens across experts so capacity isn't wasted on a few hot experts — a central training difficulty.

## Why it matters

MoE breaks the dense scaling law's tie between capability and serving cost. The trade-offs are systems-level: routing adds communication, experts must be sharded across devices, and memory holds *all* experts even though compute touches few — which is why MoE progress is as much a **training-infrastructure** story as an architecture one. See [[scalable-moe-training-megatron-core-yan-2026|Megatron-Core MoE training]] for the systems side.

## Examples in this wiki

- [[glm-5-2]] — 744B/40B-active, coding-first, 1M context.
- [[mai-thinking-1]] — 1T/35B-active, "hill-climbing machine."
- [[nemotron-3-super-nvidia-2026|Nemotron 3 Super]] — MoE hybrid Mamba-Transformer.
- [[minimax-m2-series-minimax-2026|MiniMax-M2]] — MoE LLM series.
- [[scalable-moe-training-megatron-core-yan-2026]] — scalable MoE training systems.
- [[attention-residuals-kimi-team-2026]], [[composer-2-technical-report-cursor-2026]] — further MoE-based systems.

## Related

- [[transformer-architecture]] — MoE swaps the dense FFN sublayer for routed experts.
- [[scaling-laws]] — MoE changes the compute/capacity frontier.
- State-space models / Mamba — often hybridized with MoE (e.g. Nemotron 3's hybrid Mamba-Transformer).

## References

- [[scalable-moe-training-megatron-core-yan-2026]] · [[glm-5-2-zai-2026]] · [[nemotron-3-super-nvidia-2026]] · [[minimax-m2-series-minimax-2026]] · [[mai-thinking-1-microsoft-2026]]

## Related 2026 sources

Surfaced via newsletter ingests; see [[index]] for full grouping.

- [[attention-to-mamba-cross-architecture-distillation-moudgil-2026]] — Attention to Mamba A Recipe for Cross Architecture
- [[massive-activations-attention-sinks-sun-2026]] — The Spike, the Sparse and the Sink Anatomy
- [[minimax-sparse-attention-lai-2026]] — MiniMax [[sparse-attention|Sparse Attention]]
- [[nemotron-3-puzzle-75b-a9b-nvidia-2026]] — heterogeneous expert pruning + per-layer top-k (22 → 4–18) compressing Nemotron-3-Super 120.7B → 75.3B
- [[moonshot-ai]] — Kimi K3 pairs KDA + AttnRes with Stable LatentMoE at 16-of-896 sparsity
- [[distributed-training]] — expert parallelism as a fourth dimension alongside DP/TP/PP
- [[qwen3.8-flash-next]] — 512 experts, 10 routed + 1 shared, 6B activated of 125B — plus a 51B n-gram embedding table offered as a cheaper parameter-scaling axis than more experts; see [[n-grams-and-llm-embedding-layers]]
- [[weight-streaming]] — the 2026 consequence of routing sparsity: because the router names the *k* experts before their weights are needed, a MoE can be run from SSD with only the active experts in RAM and **no accuracy change by construction** — a 397B model on a 48 GB laptop at ~4 tok/s. Dense models cannot do this without a lossy activation predictor
- [[no-second-run-cai-2026]] — 801-30B-A3B (30B total, 3B active, 48 MoE layers): expert over-balancing fixed by global-batch load balancing; base average 73.13, second among 30B-class MoE bases
- [[next-generation-llm-architectures-survey-teng-2026]] — frames MoE plus MLA as two separate budgets (active parameters, retained history) that are often configured together.
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch

## Lineage sources

- [[gemini-1-5]] — Gemini 1.5 (Feb 2024), an MoE frontier model
- [[gemini-1-5-technical-report-2024]] — Gemini 1.5 Pro, a sparse MoE
- [[kv-cache-size-vs-active-parameters]] — experts never enter the KV cache: `c_tok = P_KV/d` depends only on the attention configuration, so MoE becomes bound by KV bandwidth at shorter contexts than a dense model of the same total size
- [[deepseek-v2-deepseek-ai-2024]] — DeepSeekMoE (2 shared + 160 routed, 6 active) plus MLA. [[jamba-hybrid-transformer-mamba-lieber-2024]]: Mixtral and Jamba have similar active parameters but KV caches 8× apart; experts don't set the cache ([[kv-cache-size-vs-active-parameters]]).
- [[fine-tuning-hardware-requirements-local-llms]] — fine-tuning an MoE needs memory for **total**, not active, parameters (Qwen3.5-35B-A3B bf16 LoRA 74 GB); 4-bit MoE QLoRA is discouraged
- [[sage-a1-5-capability-composition-shanghai-ai-lab-2026]] — Sage-A1.5: a 35B-total, 3B-active MoE agent model
