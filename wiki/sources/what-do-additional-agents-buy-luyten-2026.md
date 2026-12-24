---
title: "What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - what-do-additional-agents-buy-luyten-2026.md
arxiv_id: "2612.28759"
year: 2026
authors:
  - Max Ruiz Luyten
  - Rahul Duggal
  - Tomas Pfister
  - Mihaela van der Schaar
  - Jinsung Yoon
tags:
  - 2026
  - paper
status: complete
importance: high
---

# What Do Additional Agents Buy?

**Max Ruiz Luyten, Rahul Duggal, Tomas Pfister, Mihaela van der Schaar, Jinsung Yoon** (University of Cambridge; Google Cloud AI Research, [[google|Google]]) — [arXiv:2612.28759](https://arxiv.org/abs/2612.28759), cs.AI, 17 Dec 2026.

## Summary

Multi-agent systems (MAS) are often compared with a plain single agent (SAS). This paper gives both sides the same optimization effort and the same per-task limits, and defines the difference narrowly: a SAS answers from one context (which may be compacted), a MAS from two or more separate contexts.

On the newest models tested (Claude Sonnet 5, Gemini 3.8 Flash), the best SAS matches or beats the MAS, usually at lower cost. Separate contexts raise accuracy only on the older Sonnet 4.6 and the weaker Qwen3-235B, in open-ended document search. The authors recommend optimizing a single agent first and adding agents only when a controlled comparison shows a gain.

## Key points

- **Hand-designed systems, matched optimization (MAS minus SAS, points):**

| Benchmark | Sonnet 5 | Gemini 3.8 Flash | Sonnet 4.6 | Qwen3-235B |
|---|---|---|---|---|
| BrowseComp-Plus | −1.7 [−3.9, +0.4] | −2.7 [−4.5, −0.9] | −1.8 [−4.8, +1.1] | – |
| SWE-bench Lite | −1.7 [−5.8, +1.4] | −3.0 [−6.3, −1.3] | −1.5 [−3.3, 0.0] | −1.2 [−4.3, +4.0] |

- **Weak baselines flatter MAS.** On SWE-bench Lite with Gemini, the MAS beats the starting agent by 5.8 points; tuning the single agent adds 8.8 and reverses the order.
- **Automated search.** An optimizer allowed to build either kind returned a MAS in 1 of 24 searches on BBEH and 1 of 28 on BrowseComp-Plus.
- **Same workflow, one context.** Running each MAS's exact roles in sequence in one context does as well or better outside BrowseComp-Plus. There, separate contexts help Sonnet 4.6 and 5 (+2.9 to +7.0) because a single context cuts later phases short.
- **Extra compute, BrowseComp-Plus at 4× budget.** The communicating MAS's gain over one continuing agent shrinks with model strength: +15.8 (Qwen3-235B), +5.4 (Sonnet 4.6), +1.6 (Sonnet 5), −0.3 (Gemini 3.8 Flash). At 1× budget, splitting *hurts* Sonnet 5 by 11.1 points.
- **Published MAS.** HyperAgent on SWE-bench Lite (Sonnet 4.6): 60.0% at $1.29 vs. SAS 66.2% at $0.87. A-MapReduce, optimized, on WideSearch (Sonnet 5): row F1 43.9 at $8.94 vs. SAS 49.5 at $3.14. ScientistOne's discovery stage (Gemini 3.1 Pro): the SAS matches or beats it on four systems problems and leads on average over five SkyDiscover problems at equal spend (78.4 vs. 60.8 points).
- **Cost and speed.** One context reuses its cached prefix; a MAS pays for fresh contexts and handoff reports. Parallel subagents do cut slow-case time: 90th-percentile latency 0.68–0.88× on the two newest models in the budget study.
- **Claude Code check.** With subagents enabled, Sonnet 5 used them in 0 of 300 SWE-bench Lite runs.

> [!note] Newsletter vs paper
> "Single agents match multi-agent systems" is true here for the newest models, not for all. The body also has exceptions the abstract smooths over. In the automated survey, the MAS wins on AutomationBench with Gemini 3.8 Flash (+8.8 [+5.2, +12.5]). The authors explain that the selected SAS overfit validation, and that the winning workflow scores 55.5% vs. 56.0% when run in one context. On the larger 509-query test set (appendix), the 4× MAS beats the continuing single agent on Sonnet 5 by +3.0 [+0.2, +5.7].

**Limitations.** Short to medium tasks: limits are 30–90 minutes on the main benchmarks and eight hours on the discovery problems. No day-long builds. The MAS tested are role-based, map-reduce or coordinator–researcher designs. Large flat teams with shared workspaces are not tested. "Newest" means two models. Mixed-model teams get one small check (Sonnet 5 with Haiku 4.5: cheaper, much less accurate). The authors built the single agents themselves; they acknowledge possible bias and list controls.

## When do more agents help?

- **Agrees:** [[single-agent-vs-multi-agent-tran-2026]] (equal thinking budgets, multi-hop reasoning); [[harnesstax-coding-agent-harness-cost-pan-2026]] (subagents add cost, not success); [[science-of-autonomous-research-mars-jiang-2026]] (teams buy wall-clock time, not compute savings).
- **Partly agrees:** [[evidence-from-scaling-agents-anthropic-2026]] also finds that smaller teams reach the same score given time. It has no single-agent arm in its main test.
- **Fits the model-strength trend:** [[parallel-agent-teams-test-time-compute-wang-2026]] gets its team gains mainly with Qwen3.8-27B, on 12-hour tasks where only the best verified result counts.
- **Different case:** [[more-agents-more-echo-huang-2026]] studies information already split between agents, as does half of [[recursive-collective-intelligence-he-2026]]. The other half (shared information) agrees that interaction adds nothing.

> [!warning] Contradiction
> [[agensh-1-5-multi-agent-cost-performance-song-2026]] reports 16 agents beating one agent at equal agent-hours and most spending levels, with Claude Opus 5.5 and GPT 6.1 Sol. Possible reasons are task length (96 agent-hours) and an untuned single agent; neither paper isolates them.

## Concepts & entities

- [[multi-agent]] · [[subagents]] — what separate contexts add.
- [[context-compaction]] · [[long-context-llm]] — how one context handles long tasks; [[test-time-compute]] — where most MAS gains come from.
- [[gepa]] · [[adas]] — optimizers for prompts and agent designs; [[swe-bench]] · [[agent-evaluation]] — baseline practice.
- [[google]] · [[claude-code]] · [[qwen]]

## References

- [arXiv:2612.28759](https://arxiv.org/abs/2612.28759)
- Xu et al., *OneFlow* (2026); Kim et al., *Towards a Science of Scaling Agent Systems* (2026); Phan et al., *HyperAgent* (2025); Chen et al., *A-MapReduce* (2026); Meng et al., *ScientistOne* (2026).
