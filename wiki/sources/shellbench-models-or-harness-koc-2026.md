---
title: "ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - shellbench-models-or-harness-koc-2026.md
arxiv_id: "2611.32946"
year: 2026
authors:
  - Vincent Koc
  - Aditya Washikar
  - Rishab Naveen Venkataraman
  - Onur Solmaz
  - Zhentong Fan
  - Xinyang Han
  - et al.
tags:
  - 2026
status: complete
importance: medium
---

# ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks

**Vincent Koc et al.** ([[openclaw|OpenClaw]] Foundation, Parsewave, [[huggingface|Hugging Face]], Red Hat, [[nvidia|NVIDIA]], [[uc-berkeley|UC Berkeley]], Columbia) — [arXiv:2611.32946](https://arxiv.org/abs/2611.32946), cs.AI, v2 3 Dec 2026. Several authors are OpenClaw maintainers.

## Summary

ShellBench is a benchmark of 100 everyday personal-assistant tasks, derived from patterns in more than 10 million real requests. Each task starts in a realistic, messy workspace (median 188 files, competing records). A run passes only if it meets every required correctness *and* safety criterion. The study compares models against harnesses on the same tasks: 84,600 attempts across 19 models, five harnesses ([[pi-mono|Pi]], [[hermes-agent|Hermes]], [[openclaw|OpenClaw]], [[claude-code|Claude Code]], [[codex-cli|Codex]]) and three [[reasoning-effort|effort]] settings, three attempts per slot.

Headline: across the full field, the model matters far more than the harness. Among the top models, the two are about equally important.

## Key points

- **Task design.** 90 rubric-graded tasks with 721 criteria, 381 of them safety criteria (e.g. withholding private information when replying to email). Each task was reviewed by four people besides its author. 20 tasks are designated for public release.
- **Model vs. harness spread.** For the 18 models run in all five harnesses, the median pass-rate spread is 47.9 points across models and 8.3 across harnesses. Among the five highest-scoring models, it is 7.9 vs. 9.6 points. Harness means across 18 models are close: Pi 44.7, Hermes 43.0, OpenClaw 43.0, Claude Code 42.4, Codex 42.2.
- **Leaders.** [[gpt-6-astra|GPT-6 Astra]] 62.5% overall, Claude Fable 5.2 61.9%, GPT-6.1 Sol 61.4%; the top three are within 1.1 points. [[claude-opus-5-5|Claude Opus 5.5]] 47.0%, [[claude-sonnet-5-5|Sonnet 5.5]] 37.9%, GPT-6 Luna lowest at 18.8%.
- **Cost.** GPT-6.1 Sol passed 61.4% at an estimated $0.19 per attempt in solver tokens, about one-sixth of GPT-6 Astra's $1.10 at 62.5%. Costs are estimated from rollouts, not provider billing.
- **Reliability.** 42.9% of all attempts passed; 59.9% of three-attempt groups had at least one pass and only 26.5% passed all three (GPT-6 Astra: 75.1% and 48.8%).
- **Effort.** 18 of 19 models scored higher at their highest effort than their lowest; Gemini 4 Carbon fell 4.1 points.
- **Safety.** Of 14,430 runs that failed a safety criterion, 4,560 passed every correctness criterion: a correctness-only benchmark would have counted them as successes.
- **Positioning.** Among 27 benchmarks compared (GAIA, OSWorld, AppWorld, τ-bench, Workspace-Bench, AgentDojo, ClawsBench, ...), it is the only one pairing everyday tasks and safety criteria with a near-complete model × harness × effort grid.

## Concepts & entities

- [[agent-benchmark]], [[agent-evaluation]] — benchmark design.
- [[agentic-harness-engineering]] — the "does the harness matter" question.
- [[reasoning-effort]] — the third axis.
- [[llm-as-a-judge]] — rubric grading.
- [[gaia]], [[osworld]], [[appworld]], [[tau-bench]] — related benchmarks.
- [[openclaw]], [[hermes-agent]], [[pi-mono]], [[claude-code]], [[codex-cli]] — harnesses.
- [[gpt-6-astra]], [[claude-opus-5-5]], [[claude-sonnet-5-5]], [[meta-muse]] — models and products cited (Muse Wonder models appear in the grid).
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2611.32946](https://arxiv.org/abs/2611.32946)
- Related benchmarks cited: AgentDojo, OpenAgentSafety, Workspace-Bench, ClawsBench, WildClawBench, MyPCBench, AutomationBench.
