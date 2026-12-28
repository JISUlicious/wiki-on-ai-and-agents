---
title: "Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - flex-rsi-benchmark-zhang-2026.md
arxiv_id: "2611.08946"
year: 2026
authors:
  - Jingdong Zhang
  - Jionghao Wang
  - Zhengming Yu
  - et al. (Flex-RSI Team)
tags:
  - 2026
status: complete
importance: high
---

# Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents

**Flex-RSI Team**, led by **Jingdong Zhang, Jionghao Wang, Zhengming Yu**, with authors from Texas A&M, Cambridge, NUS, [[nvidia]], [[mit]], MIT-IBM Watson AI Lab, UT Austin, [[cmu]], UPenn, USC, [[purdue-university]], Adobe and [[university-of-toronto]] — [arXiv:2611.08946](https://arxiv.org/abs/2611.08946), cs.AI, 6 Nov 2026. Technical report.

## Summary

Most agent benchmarks fix the harness and score the output, and most existing recursive self-improvement (RSI) evaluations (RSI-Exam, OpenRSI, AutoResearchExam, Vals RSI Index) stay inside ML research. **Flex-RSI** measures whether a frontier agent can improve both its **solution** and its **own harness** on **vision and robotics** tasks under a fixed budget.

Each round has two roles. The **executor** edits the task solution and runs experiments on development data; its candidate is kept only if it also scores higher on a held-out **validation** split. The **improver** then reviews the round and edits the harness: the executor's prompts, tools and workflow, and its own prompts, settings and lessons. Every run starts from the same general-purpose harness and, per task, the same starter solution. The budget caps wall-clock time, GPU hours, model usage, validation calls and rounds. The final solution is scored on a hidden **test** split, and the evaluator, splits and budget accounting cannot be edited.

## Key points

- **24 tasks in six areas:** Action (RoboDojo, RoboCasa365, Active Search, RoboLab-120, LIBERO-PRO, LIBERO-MAX, EmbodiedSWE), Reasoning (including ARC-AGI-1/2/3, physical quantities, Ego-Exo memory), Perception, 3D Reconstruction (scene from photo or video), Creation (image and video editing and generation), and Infrastructure. Main results cover 20 tasks run with at least six models.
- **18 models:** 11 closed (including [[claude-opus-5-5]], [[claude-sonnet-5-5]], [[gpt-6-astra]], GPT-6.1 Sol, GPT-5.6 Sol, Gemini 4 Argon, Gemini 3.8 Flash) and 7 open-weight (Qwen3.8-27B, [[qwen3.8-flash-next]], Qwen3.6-35B-A3B, Gemma-4-31B-it, MiniMax-M3, GLM-5.3 Flash, DeepSeek-V4.1 Flash).
- **Leaderboard** (share of other models beaten per task): Claude Opus 5.5 scores **91.6** (best test score on 11 of 20 tasks), Gemini 4 Argon 89.0 (9 tasks only), GPT-6.1 Sol 77.0, GPT-6 Astra 65.5. The best open model, Qwen3.8-Flash-Next, is fifth at 49.1.
- **Self-improvement works** in 150 of 177 runs (85%), a median gain of +10.4 validation points. Closed models improve in 94% of runs (median +14.9); open models in 76% (+8.5). Mean gain per model ranges from +26.7 (Opus 5.5) to +6.8 (Gemma-4-31B). Most of the gain arrives by round 3–4; Action and Reconstruction tasks take until rounds 6–8.
- **Finding 1, building beats answering.** Single-answer tasks leave little headroom. On build-the-solution tasks with graded scores, models start 0.9 points apart and end 38.8 apart.
- **Finding 2, feedback granularity.** With per-episode graded scores, open models gain a median 9.9 points vs. 28.4 for closed models. With binary success/failure scores (RoboCasa, LIBERO-MAX, LIBERO-PRO, ARC-AGI-3), open models gain only 1.6 vs. 16.9; on RoboCasa the medians are 5.6 vs. 51.2. A binary score rewards a change only once it flips a failure to a success.
- **Finding 3, strict checks.** The gap between best closed and best open model is largest where outputs face hard checks: robot success in simulation (RoboCasa 50.0 points), exact ARC-AGI-2 grids (49.2), physical scene consistency. On Scene from Video, 0% of objects placed by any open model stay stable in simulation, vs. 70.7% for Opus 5.5. The gap is smallest on judge- or tolerance-scored tasks (Video Quality 0.1).
- **Finding 4, harness editing helps.** In paired runs that differ only in whether the improver runs, editing the harness raises the test score in **6 of 7** pairs (Qwen3.8-Flash-Next on Active Search: 21.0 → 59.3).
- **Spend does not buy score.** The median run uses 49.7M tokens. The rank correlation between relative token use and score is −0.05. Opus 5.5, GPT-6.1 Sol and GPT-6 Astra use 0.35–0.61× the median; Gemini 4 Argon uses 1.66×.

## Concepts & entities

- [[harness-evolution]] — benchmarks solution and harness self-improvement on vision and robotics.
- [[recursive-self-improvement]], [[self-improving-agent]] — the capability being benchmarked.
- [[agentic-harness-engineering]] — the improver edits the harness around a frozen model.
- [[agent-benchmark]], [[mle-bench]] — related benchmarks that fix the harness.
- [[darwin-godel-machine]], [[adas]], [[gepa]], [[godel-machine]] — self-modifying and agent-design systems in related work.
- [[embodied-agent]], [[vision-language-action-model]] — robotics tasks.
- [[outcome-based-reward]] — binary vs. graded feedback.
- [[claude-opus-5-5]], [[claude-sonnet-5-5]], [[gpt-6-astra]], [[qwen3.8-flash-next]].
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2611.08946](https://arxiv.org/abs/2611.08946)
- RSI-Exam (2026); AutoResearchExam (Ramesh et al., 2026); Vals RSI Index (Chen et al., 2026).
- Lee et al., *Meta-Harness* (2026); Zhang et al., *Hyperagents* (2026); Xia et al., *RRSI* (2026).
- Chan et al., *MLE-bench* (2025); Wijk et al., *RE-Bench* (2024).
