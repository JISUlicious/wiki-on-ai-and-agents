---
title: "QDA: Closed-Loop LLM Quantization Design with Agents"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - qda-llm-quantization-design-agents-li-2026.md
arxiv_id: "2611.23388"
year: 2026
authors:
  - Xingyang Li
  - Tianlang Zhao
  - Song Han
  - Ligeng Zhu
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# QDA: Closed-Loop LLM Quantization Design with Agents

**Xingyang Li\*, Tianlang Zhao\*, Song Han, Ligeng Zhu** ([[mit|MIT]], [[nvidia|NVIDIA]]; \*equal contribution) — [arXiv:2611.23388](https://arxiv.org/abs/2611.23388), cs.LG, 17 Nov 2026.

## Summary

A post-training [[quantization]] checkpoint comes from a **recipe**: stacked methods (transformations, rounding, scale tuning), their settings and their calibration data. The best recipe differs by model and precision. On Qwen3.5-9B, AWQ beats GPTQ by 5.1 points at W4A16 but loses by 12.3 at W3A16. Today experts redesign recipes by hand; NVIDIA ModelOpt keeps one hand-written recipe for each of 28 models.

QDA lets a coding agent ([[claude-code|Claude Code]] with [[claude-opus-5-5|Claude Opus 5.5]], high effort) design the recipe in a closed loop: propose → build → score → occasionally check long generations. Two pieces make the loop affordable:

1. **KL proxy.** Each candidate is scored by the mean per-token KL divergence of its next-token distribution from the original model's, on reasoning traces the original wrote. The agent never sees these traces. The original's top-128 tokens plus a "rest" bucket are cached, and the candidate side is reduced inside [[vllm]]. Scoring takes minutes, 350–990× cheaper than a full evaluation (23–86 GPU-hours).
2. **Composable library.** 21 PTQ methods built on llm-compressor. Each takes a vLLM-loadable checkpoint and returns one, so methods stack in any order and run on new architectures without per-model code.

## Key points

- **Setup.** Four reasoning models: Qwen3.5-9B and Qwen3.8-27B ([[gated-deltanet|Gated DeltaNet]] hybrids), Qwen3.6-35B-A3B (256-expert hybrid [[mixture-of-experts|MoE]]) and [[deepseek-r1|DeepSeek-R1]]-Distill-Llama-8B. Formats: W4A16, W4A8, W3A16. Each search gets 64 GPU-hours (8 GH200 × 8 h) and $19–75 of agent tokens.
- **Headline.** Average gains over the strongest public recipe (GPTQ, AWQ, QuaRot+GPTQ, ParoQuant, GSQ) are **+0.9 / +1.4 / +2.2 points** at W4A16 / W4A8 / W3A16. The best case is +6.1 points over GPTQ on R1-Distill-Llama-8B at W3A16. On Qwen3.8-27B at W4A16 QDA is 0.3 points above BF16.
- **KL is a better proxy.** Over 44 checkpoint pairs, KL ranks 82% in the same order as accuracy, vs. 73% for layer-wise error. The top-k estimate is 0–0.4% below the full KL.
- **Long-generation checks matter.** On Qwen3.6-35B-A3B, calibrating on self-generated data cut KL by 30%, but the checkpoint cut off 12 of 191 answers at the length limit, vs. 3 for the original. The agent then added scale distillation on 1,200 of the quantized model's own long answers. The final checkpoint beats the best public recipe by 1.3 points.
- **320B NVFP4.** On GLM-5.3-Flash (288 experts, [[z-ai|Z.ai]]) at NVFP4 W4A4, one 6.5-hour search on 16 GB300s ($69 of tokens) recovers **98.3%** of FP8 accuracy, vs. 96.9% (NVIDIA) and 96.3% (Red Hat AI) releases. It is also the smallest checkpoint: 183.6 GiB.
- **Ablations (Qwen3.6-35B-A3B).** Greedy search and ASHA on the same library lose by 0.2–1.2 points at W4A8/W3A16. The same agent with ModelOpt's workflow is 0.5–1.3 points behind, even though it selects on the test benchmarks. Without the library the agent writes 3.1k vs. 1.1k lines of code and is 0.2–0.5 points worse.
- **No universal recipe.** Each published practice lowers KL on one model and not another. Five of 12 final recipes share a pattern (self-generated-data GPTQ + scale distillation), but as a fixed recipe it is still 2.2 and 5.0 points below QDA on Qwen3.5-9B at W4A8/W3A16.
- **No inference overhead.** Checkpoints keep the GPTQ/AWQ formats and kernels. QDA decodes 1.30–1.75× faster than ParoQuant at W4A16, and its answers are 4% shorter than the best public recipe's.

## Concepts & entities

- [[quantization]], [[quantization-quality]], [[quantization-performance]] — PTQ formats, accuracy recovery, serving kernels.
- [[large-reasoning-model]] — long reasoning traces make full evaluation expensive.
- [[knowledge-distillation]] — scale distillation on the model's own long answers.
- [[mixture-of-experts]], [[gated-deltanet]], [[linear-attention]] — architectures the library handles without per-model ports.
- [[claude-opus-5-5]], [[claude-code]] — the agent.
- [[vllm]] — serving engine and KL evaluator host.
- [[mit]], [[nvidia]] — affiliations.

## References

- [arXiv:2611.23388](https://arxiv.org/abs/2611.23388)
- [[gptq-frantar-2022]], [[awq-lin-2023]] — base public recipes.
- [[quantization-hurts-reasoning-liu-2025]] — related evidence that reasoning models are sensitive to quantization.
