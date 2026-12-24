---
title: "Budget-Distribution Reinforcement Learning (BDRL)"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - budget-distribution-reinforcement-learning-li-2026.md
arxiv_id: "2612.18022"
year: 2026
authors:
  - Xiaomin Li
  - Aakash Goel
  - Shengjie Ma
  - Gaurav Mittal
  - Yu Hu
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Budget-Distribution Reinforcement Learning (BDRL)

**Xiaomin Li, Aakash Goel** (co-first), **Shengjie Ma, Gaurav Mittal, Yu Hu** ([[microsoft|Microsoft]]; Li now at MatrAIx) — [arXiv:2612.18022](https://arxiv.org/abs/2612.18022), cs.LG, 11 Dec 2026.

## Summary

RL from verifiable rewards usually maximizes the chance that one sample is correct (pass@1). Deployed systems often draw several samples, and the number varies by request. BDRL trains for expected success when the number of attempts K follows a chosen distribution. The practical effect is a different weight per prompt. With success rate p, a budget of k gives weight k(1−p)^(k−1), so larger budgets move learning signal toward hard prompts. Expected-reward RL (K=1), fixed pass@k optimization and MaxRL's *truncated* maximum-likelihood objective (budget probabilities ∝ 1/k) are special cases.

The main finding: **[[grpo|GRPO]] raises pass@1 but solves fewer distinct problems than the starting model when many samples are allowed; training for a larger fixed budget often avoids that loss.** Every policy was trained once, with one seed.

## Key points

- **Setup.** SmolLM2-360M-Instruct is trained and tested on [[gsm8k|GSM8K]] data. Qwen3-1.7B-Base and Qwen3-4B-Base are trained on POLARIS-53K and tested on AIME 2025, BeyondAIME, MATH-500 and Minerva. That makes nine model–benchmark pairs. For code, Qwen3.5-9B-Base is trained on 2,048 TACO problems and tested on 131 [[livecodebench|LiveCodeBench]] problems. Baselines are GRPO and MaxRL.
- **Method.** BDRL replaces GRPO's division by the group standard deviation with a weight computed from the group's observed pass rate. The authors call it a biased plug-in approximation of the true gradient. Fixed-budget pass@k optimization itself is prior work (Walder and Karkhanis, 2025).
- **Coverage in math.** GRPO improves pass@1 in all nine pairs and falls below the base model at the largest budget in all nine. In seven, at least one fixed-budget BDRL policy improves pass@1 while matching or beating base coverage. The exceptions are Qwen3-1.7B on AIME 2025 and on Minerva.

| Qwen3-4B, BeyondAIME (100 problems) | pass@1 | pass@16 | pass@4096 |
|---|---|---|---|
| Base | 4.00% | 14.51% | 65.00% |
| GRPO | 9.42% | 22.49% | 55.00% |
| MaxRL | 9.54% | 27.91% | 75.00% |
| BDRL-K8 | 9.59% | 31.92% | 83.00% |
| BDRL-K16 | 8.91% | 32.88% | 87.00% |

- **The cost can be large.** On SmolLM2, BDRL-K64 reaches 88.61% at 128 attempts (GRPO 46.79%, MaxRL 60.80%), but its pass@1 is 19.33% against 30.35% for GRPO and 30.94% for MaxRL.
- **Code.** The small-budget mixture (1/2/5 attempts at 50/30/20%) has the highest pass@1, 46.03%, and 64.89% at pass@128. The 8/16/32 mixture scores 41.19% and 70.23%: 4.8 points lower and 5.3 points higher. GRPO does not lose coverage here (63.36% vs 45.04% for Base at 128).
- **Matching the training budget to deployment is not reliably best.** Scored under the 1/2/5 distribution, the 1/2/5 mixture wins on only one of nine math pairs and trails MaxRL on all four Qwen3-4B benchmarks. In the tables this mixture also ends below base coverage in all nine pairs. The authors treat the training distribution as a hyperparameter.
- **Limitations stated by the authors.** One training seed (no seed variance); hardware differs across some arms, so there is no equal-compute claim; MaxRL is not a matched reproduction; some training records are incomplete; coding outputs are often truncated. AIME 2025 has 30 questions, and the tested leads over MaxRL there (k=4 and k=24) have confidence intervals that include zero. Pass@K assumes a correct sample can be recognized and returned, so without a [[verifier]] it measures coverage, not delivered accuracy.

> [!note] Newsletter vs paper
> The newsletter's numbers are correct, but it leaves out MaxRL, the closest baseline. On LiveCodeBench MaxRL reaches 43.99% pass@1 and 71.76% pass@128, better on both than the 8/16/32 mixture. The small mixture's pass@1 lead over MaxRL is +2.05 points with a 95% CI of [−0.67, 4.51], so it is not established.

## Concepts & entities

- [[grpo]] — the baseline whose coverage loss is measured; BDRL changes only its advantage weighting.
- [[inference-time-compute]], [[test-time-compute]] — the sampling budget becomes part of the training objective.
- [[sharpening-tax-in-post-training-oh-2026]] — reports the same pattern (higher pass@1, lower coverage at large K) for post-trained models on agentic tasks.
- [[vector-policy-optimization-bahlous-boldi-2026]] — another replacement for GRPO's advantage aimed at multi-sample search, using vector rewards instead of budgets.
- [[outcome-based-reward]] — binary verifier rewards. Benchmarks: [[aime]], [[livecodebench]], [[gsm8k]].

## References

- [arXiv:2612.18022](https://arxiv.org/abs/2612.18022)
- Tajwar et al., *Maximum Likelihood Reinforcement Learning* (2026) — MaxRL; Walder and Karkhanis, *Pass@K Policy Optimization* (2025); Shao et al., *DeepSeekMath* (2024) — [[deepseekmath-shao-2024]].
