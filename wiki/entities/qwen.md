---
title: Qwen
type: entity
created: 2026-08-30
updated: 2026-12-16
sources:
  - qwen3.8-flash-next-model-card-2026.md
  - anthropic-threat-intelligence-report-september-2026.md
  - neuron-explorer-lyramakesmusic-2026.md
  - weight-space-programming-takehi-2026.md
  - lore-orchestrate-own-exploration-wu-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
family: qwen
status: draft
importance: high
tags:
  - model
---

# Qwen

**Qwen** (通义千问) is [[alibaba|Alibaba]]'s family of open-weight language models, and — alongside [[llama|LLaMA]] — one of the two default substrates for open research in this wiki's corpus. Where LLaMA dominated the 2023–2024 literature, Qwen checkpoints (Qwen2.5, Qwen3, Qwen3.5) are the base model of choice across most 2026 sources here: [[agentic-rl|agentic RL]] work, memory systems, harness studies, and distillation experiments overwhelmingly report Qwen backbones.

Its significance is availability at many sizes. The family ships dense models from ~0.5B to ~70B and MoE variants above that, all under permissive-ish community licences, which makes it the practical choice for ablations that need several capability tiers of the *same* model — the design that [[sample-more-reflect-less-mirzaei-2026|scale-sweep studies]] depend on.

## Lines in this wiki

- **Qwen2.5 / Qwen3** — the workhorse research backbones; appear across the corpus as fine-tuning and RL substrates.
- **[[qwen3.8-flash-next]]** — 2026 open-weight multimodal MoE on the new `qwen4_exp` architecture: hybrid Gated DeltaNet + Qwen [[sparse-attention|Sparse Attention]], 512-expert MoE, n-gram embeddings, 256K native context extensible to 1M via [[rope-scaling|YaRN]].
- **Qwen3.8-Flash** — the hosted Qwen Cloud productization of the above, with 1M context enabled by default.
- **Qwen3.8-27B** — the dense sibling used as the in-family comparator.

> [!note] Draft
> Created to close a long-standing gap: Qwen is referenced by over a hundred pages in this wiki with no page of its own. Earlier model generations, the Qwen2.5-VL / Qwen-CUA multimodal line, and release chronology are not yet recorded.

> [!warning] Distillation allegation against Qwen 3.5–3.7 (2026)
> Anthropic's September 2026 [[anthropic-threat-intelligence-report-september-2026|threat report]] states that Claude reasoning traces harvested by Alibaba-affiliated operators were "used to distill Claude's capabilities into Qwen 3.5, 3.6, and 3.7." Alibaba has not confirmed this in any source held here, and Qwen 3.8 is not named. This is Anthropic's allegation against a competitor. The report calls its attribution "high confidence" but publishes no attribution method, and the lab's response is not recorded here. Details and caveats are on [[illicit-distillation]]. Benchmark comparisons on this wiki that involve those Qwen generations are not adjusted for the claim, since it concerns how the capability was obtained, not what was measured.

## Related

- [[alibaba]] · [[qwen3.8-flash-next]]
- [[llama]] · [[deepseek]] · [[moonshot-ai]] — the other open-weight families this corpus builds on.
- [[linear-attention]] · [[mixture-of-experts]] · [[rope-scaling]]

## References

- [[qwen3.8-flash-next-model-card-2026]]

## Related 2026 sources

- [[weight-space-programming-takehi-2026]] — GPT-6 Astra edits 0.016% of Qwen3.5-0.8B's weights to remove a thinking loop the model card warns about; MATH-500 7.9% → 48.1% (see [[weight-space-programming]])
- [[omlx-specprefill-github-2026]] — the community-recommended pair: Qwen3.5-0.8B as SpecPrefill draft for Qwen3.8-27B — same tokenizer (vocab 248,320), both with MTP heads, target is dense
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE: trained orchestrator delegating complementary directions to parallel executors counters exploration contraction (TCSBench 11.1 → 34.2 at 9B)
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: LLM researcher co-evolves a target agent's weights and harness in 24 h on 4 GPUs; harness edits help coding, training does not

## Lineage sources

- [[microsoft-decision-1]] — Qwen3.5-9B post-train by Microsoft
- [[unsloth-qwen3.5-fine-tune-guide-2026]] — Qwen3.5 bf16 LoRA VRAM by size (3 → 256 GB); avoid 4-bit QLoRA. [[dgx-spark-bf16-lora-qwen3.5-35b-a3b-forum-2026]]: 35B-A3B bf16 LoRA on DGX Spark.
- [[qwen-scope]]: the official all-layer SAE suite for Qwen3/3.5 (May 2026); see [[qwen-scope-sparse-features-development-tools-deng-2026]]
- [[neuron-explorer-lyramakesmusic-2026]] — per-neuron steering atlas of Qwen3.5-4B (32 layers × 9,216 MLP neurons); [[evil-qwen]]: L14 N8949 +1 / L13 N7956 −1 flips it hostile
