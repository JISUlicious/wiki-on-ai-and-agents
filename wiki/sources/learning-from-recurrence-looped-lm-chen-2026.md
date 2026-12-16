---
title: "Learning from Recurrence: Internalizing Depth-Induced Preferences in Looped Language Models"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - learning-from-recurrence-looped-lm-chen-2026.md
arxiv_id: "2611.33468"
year: 2026
authors:
  - Hui Chen
  - Joshua Elsdon
  - Can Goksen
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Learning from Recurrence: Internalizing Depth-Induced Preferences in Looped Language Models

**Hui Chen** (University of Wisconsin–Madison), **Joshua Elsdon, Can Goksen** ([[microsoft]]) — [arXiv:2611.33468](https://arxiv.org/abs/2611.33468), cs.CL, 24 Nov 2026. Preprint.

## Summary

The authors retrofit OLMo-2-1B into a looped model: blocks 1–7 form a non-recurrent prelude, blocks 8–11 a shared recurrent core with input injection (the prelude output is concatenated back in at every pass), and blocks 12–16 a coda. They continue mid-training on Dolmino for 50B tokens with depth sampled from a Poisson-lognormal distribution under a curriculum, giving models with mean depth 4, 8 and 32.

Reading out intermediate passes shows that **extra recurrence mostly reshuffles probability among tokens that already rank high**. In the mean-depth-4 model the top token is unchanged across all four passes at 95.6% of positions; when it does change, 99.4% of the new choices were already in the first pass's top five.

That suggests a training signal. **Preference write-back**: freeze the model, greedily decode continuations at a deep teacher depth, and train *only the shared core through a single pass* on them. No reference answers or correctness filtering are used. The update is then reused at every pass at inference.

## Key points

- **Main result (Table 1).** Mean-depth-4 model on GSM8K: 40.86% (1 pass) / 56.18% (4 passes) before write-back; 48.52% / 62.70% after. After write-back the three models beat a non-recurrent control trained on the same data and tokens on all six math benchmarks, with mean per-task relative gains of 34.9–46.2% (up from 26.5–39.9% before write-back). Write-back helps in 15 of 18 model–benchmark pairs.
- **Depth of the teacher matters.** With the same question pool, four-pass teacher continuations give 62.70% GSM8K vs. 59.29% from one-pass continuations.
- **Beats distillation baselines at equal FLOPs.** On 1,024 GSM8K questions, write-back reaches 60.50% at four passes; its +4.32-point gain is more than twice that of DistiLLM-2 (+2.12), the best knowledge-distillation alternative. GKD, EOPD and gold-answer SFT were also compared.
- **Train shallow, infer deep.** Learning four-pass targets through one pass gives 62.70% vs. 56.86% when learning through all four passes. Under four-pass learning, the gradient reaching the first application is small (5.4% of total per-pass gradient norm vs. 59.1% for the fourth).
- **Updates transfer to later passes.** Using the updated block only on passes 2–4 recovers 6.29 of the 6.52-point gain; using it only on pass 1 gives almost nothing (56.25%).
- **Recipe-dependent.** The one-pass advantage disappears in a matched model without input injection.
- **Other looped models.** One-pass write-back on 1,024 questions helps all four fixed-injection models tested at depth (own model, Retro-OLMo, Retro-LLaMA, Huginn-3.5B). LoopUS's one-pass accuracy jumps from ~0% to 55.65%; Ouro, which does not re-inject a fixed input, loses about 3 points at depth.

## Concepts & entities

- [[looped-transformer]] · [[recurrent-depth-transformer]] · [[parameter-sharing]] · [[universal-transformer]] — the architecture family.
- [[latent-reasoning]] · [[test-time-compute]] — recurrence as per-token latent compute.
- [[knowledge-distillation]] · [[on-policy-distillation]] — self-distillation from the model's own deeper execution.
- [[logit-lens]] — intermediate readouts through the coda.
- [[gsm8k]] — main benchmark.
- Related wiki sources: [[latent-thoughts-looped-transformers-saunshi-2025]], [[parcae-scaling-laws-looped-2026]].

## References

- [arXiv:2611.33468](https://arxiv.org/abs/2611.33468)
- Geiping et al. (2025) Huginn recurrent-depth model; McLeish et al. (2026) retrofitting recurrence (Retro-OLMo/LLaMA); Zhu et al. (2025) Ouro; Zhang et al. (2026) simple self-distillation; Koishekenov et al. (2025) layer partition.
