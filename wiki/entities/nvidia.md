---
title: NVIDIA
type: entity
created: 2026-06-19
updated: 2026-12-30
sources:
  - cosmos-3-omnimodal-world-models-for-physical-ai-nvidia-2026.md
  - nemotron-3-super-nvidia-2026.md
  - scalable-moe-training-megatron-core-yan-2026.md
  - recursive-collective-intelligence-he-2026.md
  - nemotron-3-5-embed-rerank-babakhin-2026.md
  - timetravelcontainer-live-forking-sandbox-guo-2026.md
  - difficulty-aware-rl-hybrid-intelligence-zhang-2026.md
  - model-driven-context-management-devoto-2026.md
  - demystifying-autoresearch-harness-mlevolver-tam-2026.md
  - neural-deformable-optimizer-zhou-2026.md
status: draft
importance: medium
tags:
  - org
---

# NVIDIA

**NVIDIA** is the GPU and accelerated-computing company whose hardware (H100/H800/Blackwell) underpins most large-model training and inference, and whose research arm ships models and infrastructure for LLMs and Physical AI.

## Notable work in this wiki

- [[cosmos-3-omnimodal-world-models-for-physical-ai-nvidia-2026]] — Cosmos 3 omnimodal [[world-model]] for Physical AI.
- [[nemotron-3-super-nvidia-2026]] — Nemotron 3 Super, a [[mixture-of-experts|MoE]] hybrid Mamba-Transformer.
- [[scalable-moe-training-megatron-core-yan-2026]] — scalable [[mixture-of-experts|MoE]] training with Megatron Core.

> [!note] Draft
> Stub anchoring NVIDIA's appearances across the corpus. Expand with the broader Nemotron/Cosmos/Megatron lines and hardware context.

## References

- [[cosmos-3-omnimodal-world-models-for-physical-ai-nvidia-2026]] · [[nemotron-3-super-nvidia-2026]] · [[scalable-moe-training-megatron-core-yan-2026]]

## Related 2026 sources

- **2026-09: NVIDIA agreed to acquire [[huggingface|Hugging Face]].** Reported via newsletter digest (AI Agents Weekly, 2026-09-05), not a first-party filing, and unverified here. If it closes it is a material change to the open-weights distribution layer that most of this wiki's sources depend on — the Hub is where nearly every model card, dataset and checkpoint referenced here is hosted.
- [[salesforce-koa-enterprise-agentic-tool-use-salesforce-2026]] — Salesforce Koa: GRPO on environments built from agent configs; small gains, and its SFT checkpoint beats the RL release on 2 of 3
- [[recursive-collective-intelligence-he-2026]] — Equal-budget ladder for multi-agent teams: interaction rarely beats independent agents on shared information, but evidence forwarding wins on split information
- [[nemotron-3-5-embed-rerank-babakhin-2026]] — Nemotron 3.5 Embed/Rerank (NVIDIA): open 8B/1B multimodal, multilingual embedders and reranker on Ministral 3 with bidirectional attention
- [[timetravelcontainer-live-forking-sandbox-guo-2026]] — TimeTravelContainer: gVisor-based rootless runtime that live-forks a running agent sandbox with copy-on-write for tree search and rollback
- [[difficulty-aware-rl-hybrid-intelligence-zhang-2026]] — Difficulty-aware GRPO for a local Qwen3-4B orchestrator: expert help is rewarded on problems the local model can't solve
- [[model-driven-context-management-devoto-2026]] — Model-driven compaction via a collapse() API: GPT-6.1 Sol OfficeQA 21% → 56% at 32K; some models show 'context anxiety' and compact too early
- [[demystifying-autoresearch-harness-mlevolver-tam-2026]] — Autoresearch harness ablation: per-attempt context folding beats recency truncation; skill-library deletion adds most (+4.1%)
- [[neural-deformable-optimizer-zhou-2026]] — NeDO (Dalian University of Technology / NVIDIA): a 110K-parameter [[learned-optimizer]] for penetration-free cloth simulation, trained in 98 minutes on one RTX 4090

## Lineage sources

- **Motion generation and humanoid control (2025–2026):**
  - [[kimodo]] ([[kimodo-kinematic-motion-diffusion-nvidia-2026]]): text and constraint motion diffusion trained on 700 h of mocap;
  - [[ardy]] ([[ardy-autoregressive-motion-diffusion-zhao-2026]]): its real-time successor;
  - [[sonic]] ([[sonic-supersizing-motion-tracking-luo-2025]]): GEAR's scaled humanoid tracking policy.
- [[dgx-spark]] — the 128 GB unified-memory desktop. Fits bf16 LoRA of Qwen3.5-35B-A3B after a shard-by-shard loading fix ([[dgx-spark-bf16-lora-qwen3.5-35b-a3b-forum-2026]]).
- [[gated-delta-networks-yang-2024]] — Gated DeltaNet (NVIDIA, ICLR 2025): the gated delta rule used in Qwen3.8-Flash-Next and the base of KDA
- [[compoundingkernel-self-improving-kernels-qu-2026]] — tops NVIDIA's SOL-ExecBench boards on the B200
