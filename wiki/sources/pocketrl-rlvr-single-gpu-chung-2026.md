---
title: "PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - pocketrl-rlvr-single-gpu-chung-2026.md
arxiv_id: "2611.37942"
year: 2026
authors:
  - Stephen Chung
  - Wenyu Du
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090

**Stephen Chung, Wenyu Du** (DualverseAI) — [arXiv:2611.37942](https://arxiv.org/abs/2611.37942), dated 27 Nov 2026. Code: `github.com/dualverse-ai/pocketrl`.

## Summary

PocketRL is an open-source code base for reinforcement learning with verifiable rewards (RLVR) that cuts training memory enough to post-train a **7B model on one RTX 5090** and a **27B model on four**, with no CPU offloading. It attacks the two main memory costs of RLVR: the Adam optimizer state, and the FP32 master weights plus a separate 16-bit inference copy.

1. **ActGRA** (activation-fitted gradient compression). Each linear layer's gradient G = Σ g_t x_tᵀ lies in the span of its input activations, which are concentrated in a few directions. ActGRA fits a rank-r basis Q to sampled activations with a randomized range finder (random Gaussian mixing, then one QR factorisation) and stores the gradient and first moment only in that r-dimensional space. The second moment is one scalar per row (LoGRA's RowAdam). The update is lifted back to the full matrix, so every weight still trains, unlike [[lora]]. The basis is refit periodically, and momentum is re-projected as in Flora.
2. **BF16 weights with a 4-bit rounding remainder.** Training keeps BF16 weights and stores the rounding error as a signed 4-bit count (units of 1/16 of the local BF16 spacing), stochastically rounded and added to the next update. Small RLVR updates are no longer lost, and the same BF16 weights serve generation, so no separate inference copy is needed.

Together these reduce persistent memory for a 7B model by **84%, from 113 GiB to 18 GiB**.

## Key points

- **Gradient retention:** at rank 128, a random projection (LoGRA) keeps 7.3% of the squared gradient norm, close to the theoretical 7.35%; ActGRA keeps 45.5%. LoGRA needs rank 512 to match ActGRA at rank 32. Swapping only the basis to random drops MATH-500 avg@8 from 68.2% to 55.4% (1.5B, update 500).
- **Rounding remainder ablation:** plain BF16 falls to 60.9% vs. 69.05% with the 4-bit remainder; 4-bit, 8-bit and FP32 master weights perform alike.
- **Accuracy (avg@8 over six math test sets, Dr. GRPO, three seeds):** 7B ActGRA 43.0% vs. LoGRA 41.8% vs. dense Adam 40.1%; 1.5B 32.9 / 32.5 / 30.3. Compressed training beats dense training, which the authors attribute to low-rank updates fitting less reward noise.
- **Cost:** PocketRL-7B (Qwen2.5-Math-7B base) matches released RLVR models from the same base (43.0% vs. mean 42.1%) for **$4.71** in under 8 hours, 8.7% of the next-cheapest model ($54). 100 RL steps cost $1.40 at 7B and $23.59 at 27B, 78% and 77% below the cheapest alternatives (Oat, LoGRA). On one H100, 100 steps at 7B take 1.8 h vs. 4.6 h for TRL.
- **Scaling test:** Qwen3.8-27B for 100 steps rises from 80.85% to 94.3% on MATH-500 and from 47.87% to 64.7% averaged over six sets.
- **Baselines:** Oat, verl, OpenRLHF, TRL and LoGRA on the same workload (16 prompts × 8 samples per step).
- **Agent-originated research:** the methods and first code base were found by an autonomous agent on the authors' rStation multi-agent research platform, given the goal "train a 7B model on one RTX 5090". The authors then reproduced and extended the results with more models and seeds and rewrote the manuscript.
- **Limits:** only math benchmarks and one model family (Qwen) at three sizes; savings depend on GPU rental prices.

## Concepts & entities

- [[automated-ai-research]] — the method and first code base came from an autonomous research agent.
- [[reinforcement-learning]], [[grpo]], [[outcome-based-reward]] — RLVR with verifiable rewards; Dr. GRPO is the base algorithm.
- [[lora]] — the low-rank alternative that ActGRA avoids by updating all weights.
- [[mixed-precision-training]], [[training-memory-anatomy]] — replacing FP32 master weights with BF16 plus a remainder.
- [[deepseek-r1]] — the RLVR recipe this builds on.
- [[qwen-2-5]], [[qwen]] — base models.
- [[ai-for-science]], [[recursive-self-improvement]] — the method was discovered by an autonomous research agent.

## References

- [arXiv:2611.37942](https://arxiv.org/abs/2611.37942)
- LoGRA (random-projection gradient compression for RLVR) [5]; Zhao et al., *GaLore* (2024); Hao et al., *Flora* (2024).
- Liu et al., *Dr. GRPO / Understanding R1-Zero-like training* (2025); Shao et al., *DeepSeekMath* (2024).
- Halko, Martinsson, Tropp, randomized range finder (2011).
