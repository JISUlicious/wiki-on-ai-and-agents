---
title: "AnchorOpt: Structured Runtime Optimization in Agent Harnesses"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - anchoropt-runtime-optimization-agent-harnesses-sun-2026.md
arxiv_id: "2612.25069"
year: 2026
authors:
  - Wei Sun
  - Tenzin Gyaltsen
  - Ruofeng Liu
  - Linh Tran
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# AnchorOpt: Structured Runtime Optimization in Agent Harnesses

**Wei Sun, Tenzin Gyaltsen, Ruofeng Liu, Linh Tran** (IBM Research; [[mit|MIT]]) — [arXiv:2612.25069](https://arxiv.org/abs/2612.25069), cs.AI, 15 Dec 2026. Preprint.

## Summary

AnchorOpt keeps the model and the agent loop fixed and learns small if-then controllers, called **anchors**, at set points in the loop. Each anchor names a point (before generation, between generation and execution, or after execution), a condition it can check there, and an action such as re-prompting, blocking or replacing a tool call.

The learned controllers help on several models, but the gains vary widely. On the newsletter's headline model, MiniMax M2.5, plain [[gepa|GEPA]] prompt optimization gained four times as much.

## Key points

- **Search procedure.** An optimizer model reads failed runs, traces each failure back to an earlier decision, and proposes one controller at a time. A controller is kept only if it raises TRAIN success and does not lower DEV success. Failures are then collected again under the updated harness. New signals are added only when the search stalls.
- **BFCL v4 Agent Memory, strict success on held-out TEST queries** (%; "kept" means no change was deployed):

| Host model | Native | GEPA | Self-Harness | AnchorOpt |
|---|---|---|---|---|
| MiniMax M2.5 | 42.7 | **58.7** | kept | 46.7 |
| Qwen3.6-35B | 19.1 | **35.7** | kept | kept |
| Gemma 4 12B | 19.0 | 29.8 | kept | **30.0** |
| Granite 4.1-8B (Opus 5 as optimizer) | 16.7 | 19.1 | 19.8 | **21.4** |
| Granite 4.2-8B | 19.0 | kept | kept | **28.6** |
| Granite 4.2-30B | 25.0 | 35.7 | **38.1** | 34.5 |

- **How to read the table.** Gemma's native and AnchorOpt scores are five-run means; the paper describes the other scores as single runs. Granite, Gemma and Qwen have 84 test queries. MiniMax and Qwen use different splits from the rest, and MiniMax's test size is not stated (its percentages fit 75). The authors say the rows are not fully paired four-way experiments.
- **[[appworld|AppWorld]] task completion.** MiniMax 55.2% → 60.6% (GEPA reaches 62.8% from a separately pooled 54.4%). Granite 4.1-30B 26.7% → 30.0%. The authors warn that identical setups can differ by 2–5 tasks per 90-task pass.
- **Combined with GEPA, without re-tuning** (TEST, of 84): Granite 4.2-30B solves 36, against 30 for GEPA and 29 for AnchorOpt (not significant, p = 0.21). Gemma 4 12B solves 38, against 25 and 27. The bootstrap interval over GEPA is +7 to +20, but this is one run, and a second GEPA-only run scored 18. MiniMax gets 33.2 against 30.0 for GEPA (interval −0.6 to +7.0), and Claude Sonnet barely changes (69.3 vs. 69.0).
- **Transfer.** Granite 4.2-30B's 11 controllers, installed unchanged, raise Gemma by 19.0 points, more than Gemma's own controllers (+11.0). Changes on Granite 4.2-8B (+4.8), MiniMax (+3.3) and Qwen (0.0) are not statistically conclusive. Gemma benefits because it natively answers about 96% of test episodes without looking anything up in memory.
- **Reliability on τ-bench.** With Granite 4.1-30B on 20 airline tasks, success in all four runs rises from 0 to 35%. This does not generalize: on MiniMax airline the same measure falls from 60% to 45%.
- **Cost.** Checking a condition takes about 4 µs, but triggered actions add model calls. Total input tokens rise 18–43% on three BFCL hosts. Learning took 338M–778M tokens per host on those three.
- **Limitations.** Accepted controllers are not guaranteed to be safe or to generalize, and one-at-a-time search can miss useful pairs. Learning is limited to signals and actions the adapter exposes.

> [!note] Newsletter vs paper
> The 42.7% → 46.7% MiniMax figure is correct, but it is a small gain, about three queries if the test set is 75 (inferred from the percentages). The same table row shows GEPA at 58.7%. The "extra gains on two hosts" from combining the methods are also weaker than they sound: one is not statistically significant and the other rests on a single run. Two further hosts showed no clear gain.

## Concepts & entities

- [[harness-evolution]], [[agentic-harness-engineering]] — a constrained alternative to open-ended harness edits. [[harness-r1-learning-to-edit-runtime-harnesses-shao-2026|Harness-R1]] also edits runtime hooks, but trains the editor.
- [[self-harness-harnesses-that-improve-themselves-zhang-2026]] — the closest baseline. It deployed useful changes on only two of six BFCL hosts here, although its own paper reports large Terminal-Bench gains, including on MiniMax M2.5.
- [[gepa]], [[prompt-optimization]] — global prompt changes, which overlap with local controllers: under GEPA, Granite's pre-execution controllers fire far less often.
- [[guides-and-sensors]], [[guardrailing]] — anchors are learned runtime checks of this kind.
- [[bfcl-berkeley-leaderboard]], [[tau-bench]] — benchmarks.

## References

- [arXiv:2612.25069](https://arxiv.org/abs/2612.25069)
- Agrawal et al., *GEPA* (2025); Zhang et al., *Self-Harness* (2026); Lee et al., [[meta-harness-lee-2026|Meta-Harness]] (2026).
