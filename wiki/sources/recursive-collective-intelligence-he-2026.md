---
title: "Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - recursive-collective-intelligence-he-2026.md
arxiv_id: "2611.32606"
year: 2026
authors:
  - Lixuan He
  - Shengqu Cai
  - Fang Wu
  - Li Fei-Fei
  - Leonidas Guibas
  - Yejin Choi
  - Yining Hong
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Recursive Collective Intelligence

**Lixuan He, Shengqu Cai, Fang Wu, Shikang Zheng, Liwei Jiang, Manling Li, Yi Ma, Li Fei-Fei, Leonidas Guibas, Gordon Wetzstein, Yejin Choi, Yining Hong** ([[stanford-university|Stanford]], [[uc-berkeley|UC Berkeley]], [[nvidia|NVIDIA]], Northwestern) — [arXiv:2611.32606](https://arxiv.org/abs/2611.32606), cs.MA, 24 Nov 2026. Code: github.com/lixuan27/RCI-official.

## Summary

[[multi-agent|Multi-agent]] LLM teams are usually credited for beating a single agent, even though they spend many times the tokens, and a plain majority vote already explains most of the gain. The paper proposes the **equal-budget ladder**, which grades a group against independent agents given the same token budget, at three levels:
1. Beat a single agent.
2. Beat a compute-matched majority vote.
3. Beat compute-matched **pass@n**.

The authors prove that pass@n bounds any selection among independent answers. So level 3 shows a gain from *interaction* itself, not from answer selection.

On this ladder, **Recursive Collective Intelligence (RCI)** is a group whose own output, with no teacher and no external labels, makes its next generation smarter at equal cost.

## Key points

- **Shared information: interaction doesn't help.** On six shared-information benchmarks ([[gpqa|GPQA-Diamond]], [[longbench|LongBench v2]], MMLongBench-Doc, BrowseComp-Plus, [[swe-bench-verified|SWE-bench Verified]], FATE-M), re-implemented multi-agent debate, the blackboard method DeLM and the coordinator method AOrchestra all stay at or below the compute-matched vote (below level 2). When every agent already holds the evidence, messages mostly repeat what the reader knows. On GPQA, confident agents outvote the one correct agent.
- **Split information: forwarding facts reaches level 3.** On HiddenBench (65 hidden-profile decisions), each agent holds part of the decisive facts and the shared facts point to a decoy. Protocols that forward evidence reach level 3 at 9B, 27B and 35B-A3B, beating pass@n by about a third at 27B. Four 27B agents with split facts even beat an equal-budget agent with full information (0.959 vs. 0.942). Debate protocols stay at level 2, because their messages pass on conclusions instead of facts.
- **Emergent organization.** Identical Qwen3.8-27B agents spontaneously form hubs and relays, gaining +18 pp in accuracy. A prompt that describes this organization, written by the model itself, reaches level 3 at less than half the token budget (a descriptive comparison).
- **Label-free self-training.** On SplitBench (697 pooled-fact tasks: 501 train, 196 held out), each generation trains on its parent group's protocol-verified turns. Generation 1 raises the margin at every scale (+0.225 at 9B, +0.421 at 4B; 27B from −0.009 to +0.201). The second 9B generation exceeds pass@n and beats a control trained on base-model turns by 0.115, pooled over seeds. The gain belongs to the group: individual agents are no more accurate alone.
- **Shapley credit for joint deliverables.** When only the team output is scored (a contradiction audit), individual or team rewards make agents over-report claims, and precision collapses. Shapley credit charges each wrong claim to its author and is best on every metric.
- **Gated recursion over generations.** Generations are filtered by a plan simulator, agreement with the base model's full-information answer, or the game score. Each released generation beats its predecessor on unseen problems for 4–6 generations on PlanBench (0.613 → 0.950), HiddenBench and Hanabi. Collective training beats single-agent self-training when information is split.
- **Lessons.** Information structure governs gains both at inference and in training. Recursion is limited by headroom: gains shrink as problems become easy, so a self-improving collective needs new problems at its frontier.
- **Models.** Qwen3.5-4B/9B, Qwen3.6-35B-A3B, Qwen3.8-27B, GLM-4.5-Air and gpt-oss-120b, served with [[vllm|vLLM]].

## Concepts & entities

- [[multi-agent]], [[multi-agent-memory]] — group protocols, shared blackboards and coordinators.
- [[self-consistency]] — the compute-matched majority-vote baseline.
- [[self-improving-agent]], [[recursive-self-improvement]] — label-free, generation-over-generation improvement.
- [[agent-evaluation]], [[benchmark]] — the equal-budget ladder as an evaluation protocol.
- [[gpqa]], [[longbench]], [[swe-bench-verified]] — shared-information benchmarks.
- [[qwen]], [[vllm]] — models and serving.
- [[stanford-university]], [[uc-berkeley]], [[nvidia]] — affiliations.

## References

- [arXiv:2611.32606](https://arxiv.org/abs/2611.32606)
- Du et al., *Multi-agent debate* (2023); Woolley et al. (2010) on collective intelligence in human groups; Stasser and Titus on hidden profiles.
- HiddenBench; PlanBench (Valmeekam et al.); Hanabi (Bard et al., 2020).
