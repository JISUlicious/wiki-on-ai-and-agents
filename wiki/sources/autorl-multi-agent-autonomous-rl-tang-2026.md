---
title: "AutoRL: A Multi-Agent System towards Autonomous Reinforcement Learning"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - autorl-multi-agent-autonomous-rl-tang-2026.md
arxiv_id: "2611.17790"
year: 2026
authors:
  - Simon Tang
  - Wenjie Shi
  - Yongjing Yin
  - Keheng Wang
  - Jialin Liu
  - Zheng Zhang
  - Linvo Lin
  - Xiangyuan Xue
  - Kan Ren
  - Jingang Wang
  - Xunliang Cai
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# AutoRL: A Multi-Agent System towards Autonomous Reinforcement Learning

**Simon Tang, Wenjie Shi et al.** (Meituan, [[chinese-university-of-hong-kong|CUHK]], ShanghaiTech, [[fudan-university|Fudan]]) — [arXiv:2611.17790](https://arxiv.org/abs/2611.17790), cs.AI, 13 Nov 2026.

## Summary

AutoRL automates the supervision of a *running* RL job, framed as a building block for [[recursive-self-improvement]]. Prior autonomous-training systems iterate across whole experiments; AutoRL instead intervenes mid-run, the way a human RL researcher watches curves, inspects rollouts, and patches the grader.

It is a [[multi-agent]] system with three roles, each in its own context. Four **Perceptors** (Train, Rollout, Eval, Efficiency) watch the run and raise signals on anomalies, degradation, or stagnation. Three **Proposers** (Tuner: refine existing mechanisms; Innovator: new mechanisms; Reviewer: find defects and counterexamples) diagnose independently, then debate for up to five rounds, run CPU-only checks (e.g. replay stored trajectories against a revised reward rule), rank candidates with Borda scoring and vote (3:0 or 2:1). The **Orchestrator** approves and applies a change as NONE, a HOT online update at a step boundary, or a COLD stop–patch–resume from a checkpoint. Shared records keep evidence, interventions, and checkpoint lineage.

## Key points

- **Setup.** Qwen3-1.7B/4B trained with [[grpo|GRPO]] on DAPO-Math-17K (17,390 problems); LongCat-Flash-Lite on private math (9,340) and 700+ repo-level SWE tasks. Supervisor LLM: gpt-6.1-sol for Qwen runs, [[glm-5-2|GLM-5.2]] for LongCat. Baseline general agent: native Codex with the same gpt-6.1-sol.
- **Qwen3-4B main result.** Beats static-recipe GRPO on all nine benchmarks: [[aime|AIME]] 2024 46.67 → 66.67, AIME 2025 45.00 → 56.67, HMMT 2025 20.00 → 31.67, IMO-AnswerBench 27.00 → 36.75; smaller gains on MMLU-Pro (+1.80), [[gpqa|GPQA-Diamond]] (+2.52), MBPP (+1.70), [[livecodebench|LiveCodeBench]] v6 Hard (+1.08). Also beats the Codex-supervised run on all nine.
- **Qwen3-1.7B.** AIME 2025 21.67 → 30.00; HMMT unchanged at 18.33. The general agent leads on AIME 2024 and IMO-AnswerBench at this scale.
- **Flawed-recipe repair.** LongCat math run with a simple grader and no KL: static run falls to 56.05%, AutoRL climbs 65.53 → 73.16% (17.11-point gap) via four grader fixes and adding KL (0.001, then 0.01), all as HOT updates.
- **Plateau breakthrough.** Qwen3-4B stuck at ≤29.74% for ~100 steps; grader fixes, an anti-loop penalty, and stepped entropy-coefficient increases lift it to 41.58% at step 180 (static best 31.32%).
- **Long coding-agent run.** 352.5 h (14.7 days) on 28×8 GPUs with an [[mixture-of-experts|MoE]] model; 11 failures (7 NaN, 1 dtype, 3 worker/comm) all recovered from checkpoints. SWE pass@1 52.29 → peak 65.13% (+12.84), final 63.20%. Fixes included tighter log-ratio clipping, LR 5e-6 → 2e-6, and FP32 MoE accumulation.
- **vs general agent.** Over 273 training steps, Codex spent 44.7% of steps on repeated training after 4 checkpoint rewinds; AutoRL had 0 rewinds. AutoRL generated 131 candidates vs 21.
- **Limit found.** Of 131 GPT-driven candidates, 20 were deployed, all refinements of the existing recipe. Three tried to redesign the learning rule; none was deployed. Current agents tune and repair well but do not produce methodological breakthroughs.

## Concepts & entities

- [[reinforcement-learning]], [[agentic-rl]] — the training process being automated.
- [[grpo]] — the starting recipe for all Qwen runs.
- [[recursive-self-improvement]] — the stated long-term motivation.
- [[multi-agent]] — role-split supervision with shared memory.
- [[qwen]] — Qwen3 models trained in the main experiments.
- [[glm-5-2]] — supervisor backbone in LongCat runs.
- [[codex-cli]] — the general-agent baseline (Codex).
- [[swe-bench]] — the coding-agent evaluation is on "SWE-related tasks".
- [[training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026]] — related work on agents automating post-training.

## References

- [arXiv:2611.17790](https://arxiv.org/abs/2611.17790)
- Shao et al. 2024 (GRPO); Yu et al. 2025 (DAPO-Math-17K).
