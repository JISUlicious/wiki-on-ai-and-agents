---
title: "Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - agensh-1-5-multi-agent-cost-performance-song-2026.md
arxiv_id: "2612.26966"
year: 2026
authors:
  - Ting Song
  - Zhihao Zhan
  - Li Dong
  - Shundi Wu
  - Maoquan Wang
  - Hanze Dong
  - et al.
tags:
  - 2026
status: complete
importance: medium
---

# Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence

**Ting Song, Zhihao Zhan** (equal contribution), **Li Dong, Shundi Wu, Maoquan Wang, Hanze Dong, Xinxing Xu, Shaohan Huang, Rao Fu, Shengyu Fu, Yan Xia, Furu Wei** ([[microsoft-research|Microsoft Research]] & Code|AI) — [arXiv:2612.26966](https://arxiv.org/abs/2612.26966), cs.CL, 16 Dec 2026. A five-page report that calls itself a technical blog. Code: github.com/microsoft/Agensh.

## Summary

This is the follow-up to [[agensh-scaling-organizational-intelligence-1024-agents-zhan-2026|Agensh 1.0]], a harness with no central orchestrator. Every agent gets the same prompt, claims sub-tasks, and merges work through a shared Gitea repository, a Mattermost message channel and a shared findings log. The 1.0 report had no cost accounting and no matched-compute baseline. This one adds both: one agent for 96 hours against 16 agents for 6 hours, with token spend recorded.

On the average of the five hardest [[programbench|ProgramBench]] tasks, the 16-agent team reaches higher pass rates than one agent at most spending levels, and does so in 6 hours instead of 96.

## Key points

- **Change 1, self-organized lifecycle.** Agents no longer persist for the whole task. An agent finishes its claim, commits, publishes its findings and retires; the harness starts a fresh one in its place. The authors saw persistent agents stay anchored to the area they first claimed.
- **Change 2, suggestions.** An agent can post an improvement for an area someone else owns. The owner adopts it or replies with a reason.
- **One vs. 16 agents, equal agent-hours.** Tasks: FFmpeg, gromacs, pandoc, PHP-src, ctags. Models: [[claude-opus-5-5|Claude Opus 5.5]] (xhigh, [[claude-code|Claude Code]]) and GPT 6.1 Sol (high, [[codex-cli|Codex]]). Final averages, read off Figure 2 because the text gives no numbers: Opus about 76% (16 agents) vs. 72% (1 agent); GPT about 53% vs. 46%.
- **1.5 vs. 1.0, 16 agents for 6 h.** With Opus 5.5, 75.7% at $2,140 per task vs. 75.0% at $2,542. Version 1.0 starts faster; 1.5 leads from the third hour. With GPT 6.1 Sol, 1.5 is ahead at equal spend from about $200.
- **DeepSWE, 20 hardest tasks, 1.5 h, Opus 5.5, 3 seeds.** With 8 agents, 43.3% (1.5) vs. 33.3% (1.0). Wall time is fixed here, so larger teams also spend more; this is not an equal-cost comparison of team sizes.

> [!note] Newsletter vs paper
> The claim that 16 agents beat one on cost and pass rate holds for the five-task *average*, not everywhere. In Figure 1 the single agent ends highest on FFmpeg, and leads at some mid-range budgets on PHP-src and ctags. With GPT 6.1 Sol the full 6-hour team run costs slightly *more* than the 96-hour single run (chart reading); the team wins at equal spend, not on total bill. The $2,140 vs. $2,542 figures compare 1.5 with 1.0, not a team with one agent, and the pass-rate gap there is 0.7 points.

**Limitations.** Five tasks, chosen as the hardest. No seeds or error bars are reported for ProgramBench. The two method changes are not ablated separately. The single agent is not a tuned baseline: there is no best-of-N, no periodic restart and no orchestrator variant. Since 1.5's main change is replacing stale contexts, a single agent with periodic fresh starts is the missing control. Only 16 agents are tested on ProgramBench, so this says nothing about cost at 128 or 1,024.

## When do more agents help?

> [!warning] Contradiction
> [[what-do-additional-agents-buy-luyten-2026]] finds that on the newest models it tests, an optimized single agent matches or beats multi-agent systems, usually at lower cost. Agensh 1.5 finds the reverse on ProgramBench. The setups differ: Agensh runs last 96 agent-hours on whole-program builds with an untuned single agent; Luyten et al. use runs of at most eight hours and tune both sides equally. Neither tests the other's regime.

- [[evidence-from-scaling-agents-anthropic-2026]] agrees on speed but not on cost: averaged over its 14 tests, larger teams use more output tokens to reach the same score.
- [[scaling-discovery-requires-forgetting-tan-2026]] supports the lifecycle change: discarding stale sessions helps single agents and teams alike.
- [[parallel-agent-teams-test-time-compute-wang-2026]] also favors flat teams over a manager, but finds one team stops improving with size.
- [[more-agents-more-echo-huang-2026]] shows a cost of all-to-all messaging. Agensh splits work by claims, so agents hold different information.

## Concepts & entities

- [[multi-agent]] · [[multi-agent-memory]] — orchestrator-free coordination through shared state.
- [[test-time-compute]] · [[inference-time-compute]] — agent count as a way to spend compute.
- [[programbench]] — benchmark; scores are not comparable with 1.0's 19–29%, which used another model.
- [[context-rot]] — the anchoring that fresh agents are meant to avoid.
- [[microsoft-research]] · [[claude-opus-5-5]] · [[claude-code]] · [[codex-cli]]

## References

- [arXiv:2612.26966](https://arxiv.org/abs/2612.26966)
- Zhan et al., *Agensh* (2026); Yang et al., *ProgramBench* (2026); Huang et al., *DeepSWE* (2026).
