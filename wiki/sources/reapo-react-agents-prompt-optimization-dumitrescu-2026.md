---
title: "Simplicity is Enough: ReAct Agents for Prompt Optimization"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - reapo-react-agents-prompt-optimization-dumitrescu-2026.md
arxiv_id: "2611.36061"
year: 2026
venue: NeurIPS 2026
authors:
  - Andrei Dumitrescu
  - Andrei C. Rusu
  - Adrian Catalin Badea
  - Bai Li
  - Cosmin Maria
  - Ion Anghelina
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Simplicity is Enough: ReAct Agents for Prompt Optimization (ReAPO)

**Andrei Dumitrescu, Andrei C. Rusu, et al.** (UiPath) — [arXiv:2611.36061](https://arxiv.org/abs/2611.36061), cs.CL, 26 Nov 2026. NeurIPS 2026. Code: github.com/UiPath/agents-gym-core.

## Summary

Recent prompt optimizers (APO, MIPROv2, [[gepa|GEPA]]) have added more and more outer-loop machinery: evolutionary operators, Pareto archives, mutation heuristics, hand-crafted feedback functions. **ReAPO** asks whether this complexity is needed. It hands the whole optimization loop to a single [[react|ReAct]] agent. The agent decides what to analyze, which prompt to edit and when to revert, and it refines **one greedy prompt lineage** instead of a population. The best training-set round is returned.

The optimizer works through an [[mcp|MCP]] server with five tool groups: agent inspection, prompt editing, results analysis (per-datapoint scores and traces), agent execution, and logging. It has no code execution. The protocol is a task-independent natural-language "skill prompt". Each round, the optimizer studies the 15 worst-scoring datapoints and clusters the failures. In multi-module pipelines it traces data flow to blame the responsible prompt, rather than GEPA's round-robin choice of module. An anti-memorization rule forbids copying training inputs or gold answers into prompts.

## Key points

- **Public benchmarks.** HotpotQA, HoVer, AIME 2025, LiveBench-Math, IFBench and PUPA, using GEPA's DSPy programs and splits.
  - With GPT-4.1 Mini as optimizer and system model, ReAPO matches or beats GEPA on five of six. It loses on PUPA (91.4% vs. 93.0%) because its prompt leaks more private data on GPT-4.1 Mini.
  - With a GPT-5 optimizer, ReAPO leads with non-overlapping CIs on HoVer (59.1 vs. 54.6), AIME (54.0 vs. 44.7) and PUPA (93.1 vs. 91.1).
  - It uses **2–7× fewer evaluation rollouts**; on HotpotQA, 900 vs. 6,871.
- **Open models.** With Qwen3.5-9B or Qwen3.5-122B-A10B as both optimizer and system model, ReAPO is comparable to or better than GEPA. On AIME, GEPA gives no gain over the unoptimized prompt, while ReAPO adds +9.0 and +4.0 points.
- **Enterprise agent tasks** (GPT-5 optimizer and evaluator): ReAPO beats GEPA on Product Questions (+19.3; GEPA fell 10.4 below baseline), Meeting Management (+15.9) and SQL (+4.1). It loses on Claim History (−10.1). There, an early revision told the agent to answer in plain text instead of using the submission tool, and the single lineage inherited the error, which a population-based search could have escaped. On Customer Support Triage neither optimizer beat the baseline.
- **Tool ablation and benchmark saturation.** Without results-analysis tools, a GPT-4.1 Mini optimizer collapses: HotpotQA falls from 68.5% to 39.3%, the baseline. A GPT-5 optimizer loses at most 3.4 points on public benchmarks. On proprietary enterprise workflows, though, it loses up to 35 points (Meeting Management). The authors read this as frontier optimizers distilling prior knowledge of public benchmarks into the prompts. Prompt optimization should therefore be evaluated on less-saturated agentic tasks.
- **Skill-prompt ablation.** Removing the error-analysis and attribution rules, with a 5-datapoint window, costs 2.8–7.4 points.
- **Variance.** Bootstrap CIs over 5 runs show that single-run comparisons on small benchmarks can reorder methods.
- **Limitations.** Protocol adherence is not enforced; a weaker optimizer can deviate from the skill prompt. A single lineage cannot recover from an early bad revision.

## Concepts & entities

- [[prompt-optimization]] — the task; ReAPO argues against elaborate search procedures.
- [[gepa]] — the main baseline (reflective evolution over a Pareto archive).
- [[react]] — the optimizer's loop.
- [[reflection-mechanism]], [[self-reflection]] — error analysis and reflection as the optimization signal.
- [[mcp]], [[agent-skills]] — tool interface and skill-prompt protocol.
- [[dspy]] — the program abstraction and MIPROv2 baseline.
- [[benchmark-contamination]] — the saturation finding on public benchmarks.

## References

- [arXiv:2611.36061](https://arxiv.org/abs/2611.36061)
- Agrawal et al., *GEPA* (2026); Opsahl-Ong et al., *MIPROv2* (2024); Pryzant et al., *APO* (2023); Yuksekgonul et al., *TextGrad* (2025).
- Yao et al., *ReAct* (2023); Khattab et al., *DSPy* (2024).
