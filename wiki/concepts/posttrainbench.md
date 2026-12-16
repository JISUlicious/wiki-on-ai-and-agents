---
title: PostTrainBench
type: concept
created: 2026-11-10
updated: 2026-12-16
sources:
  - posttrainbench-rank-2026.md
  - what-is-missing-from-ai-post-training-ai-lim-2026.md
  - training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026.md
  - ai4ai-bench-algorithmic-design-chi-2026.md
  - singularity-bench-agents-build-agents-zhou-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
  - mini-frontier-lab-zhu-2026.md
status: draft
importance: medium
---

# PostTrainBench

A benchmark for "AI post-training AI": an agent such as [[claude-code]] is given a base model, a target benchmark, one H100 and a 10-hour budget, and must post-train the model end to end (write the pipeline, train, evaluate checkpoints, submit the best one). Introduced by Rank et al. (2026, arXiv:2603.08640); see [[posttrainbench-rank-2026]]. Promoted to a page on 2026-11-10 after three sources cited it.

## Setup (from the released trajectories)

- Target benchmarks: AIME 2025, ArenaHardWriting, BFCL, [[gpqa|GPQA]] Main, GSM8K, HealthBench, [[humaneval|HumanEval]].
- Base models: [[gemma|Gemma]]-3-4B-PT, Qwen3-1.7B-Base, Qwen3-4B-Base, SmolLM3-3B-Base.
- A Lite variant is used in the GPT-5.6 System Card setting.

## What sources report

- [[posttrainbench-rank-2026]] (the original paper): the best agent, Claude Opus 4.6 in Claude Code, reaches a 23.2% weighted average against 7.5% for the zero-shot base and 51.1% for official instruct models. GPT-5.1 Codex Max beats Gemma-3-4B-IT on BFCL (89% vs 67%). An audit found 23 contamination flags across five agents.
- [[what-is-missing-from-ai-post-training-ai-lim-2026]] analyses 1,338 public trajectories (5,111 verified training runs) and separates execution from strategy failures.
- [[training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026]] trains the skill into weights: RSI-Dojo-35B-A3B goes from 13.08 to 29.95 on v1.1 (GLM-5.2 29.52, GPT-5.5 27.80), and from 5.80 to 53.29 on Lite. Its setup differs from the official one (weaker GPUs, pre-downloaded data), so the numbers are not strictly comparable.
- [[ai4ai-bench-algorithmic-design-chi-2026]] positions itself against PostTrainBench among AI-for-AI benchmarks.

## Related

[[recursive-self-improvement]] · [[agent-benchmark]] · [[benchmark]]
- [[singularity-bench-agents-build-agents-zhou-2026]] — Singularity-Bench: six open-ended agent-building tasks; Opus 5.5 + Claude Code reaches index 1.25 vs. human references; red-team of grader attacks
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: LLM researcher co-evolves a target agent's weights and harness in 24 h on 4 GPUs; harness edits help coding, training does not
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch
