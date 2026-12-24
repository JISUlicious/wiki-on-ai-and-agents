---
title: "Evidence from scaling agents at Anthropic"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - evidence-from-scaling-agents-anthropic-2026.md
year: 2026
authors:
  - Zhengdong Wang
  - Marina Favaro
  - Jack Clark
tags:
  - 2026
status: complete
importance: medium
---

# Evidence from scaling agents at Anthropic

**Zhengdong Wang**, with research direction from **Marina Favaro** and **Jack Clark** (The Anthropic Institute, [[anthropic|Anthropic]]) — [technical report](https://www.anthropic.com/institute/scaling-agents), 15 Dec 2026, 22 pages. Not on arXiv and not peer reviewed.

> [!warning] Vendor self-reported data
> Every number here is Anthropic describing its own staff, platform and models. The tests are internal and mostly unnamed; the report gives no error bars, run counts or released data. Anthropic also sells the models being measured.

## Summary

The report has two parts. The first describes how Anthropic used [[claude|Claude]] agents from March to October 2026. The second runs controlled tests of team size and proposes a **team scaling factor** λ, fitted as T(N) = W / N^λ, where T(N) is the time a team of N agents needs to reach a given score. At λ = 0 extra agents add nothing; at λ = 1 twice the agents take half the time.

The main finding is about **speed, not final quality**. Larger teams reach a score much sooner for somewhat more tokens, and the report says smaller teams can eventually match them.

## Key points

- **Internal use (observational).** About 43,000 agents ran at any one time on the most-used platform in October, against about 5,300 employees. 72% of agents worked in teams of 10 or more, up from 1% in March. Work that would take a person a week or more rose from about 4% to 70% of output tokens. Claude Sonnet 5.5 made these time estimates, so the measure is a model judging model work.
- **Caveats from the authors.** They warn that message and code volume "almost certainly overstates" productivity. In one case a team asked another agent for permission 61,435 times in a day. About a third of output tokens in October went to agents checking their own or each other's work.

**Controlled tests:**

| Test | Model | Team sizes | Result |
|---|---|---|---|
| 14 internal tests (proofs, visual/audio, ML, optimization, software) | Claude Fable 5.2 | 10, 30, 100 for 180, 60, 18 h | λ from 0.38 (a software task) to 0.91 (a visual/audio task) |
| Speed up a training step, 3 h | Claude Mythos 5 | 1, 5, 10, 20, 30 | 20 agents about 1.9×, 5 agents about 1.5×; λ about 0.5 |
| Similar step, model varied | Opus 4.8 / 5 / 5.5 | 4 | 1.08× / 1.4× / 2.2× |
| Antibody design, 18 h, score *predicted* by models | internal research model | 10, 30, 100 | 100 agents match 10 in half the time; λ about 0.3 |
| Microscope control, 30 min | [[claude-opus-5-5\|Claude Opus 5.5]] | 1 to 32 | λ about 0.6; 8 → 32 agents on one microscope adds only about 20% |
| Open-ended science project | not stated | 2 to 42 | λ close to 1, counting results posted, not their quality |

- **100 vs. 10 agents, average of the 14 tests.** The larger team reaches 50% of its final score about 4× faster with 2.5× the output tokens, and 95% about 10× faster with 1.14× the tokens. The authors suggest a setup period that extra agents barely shorten.
- **A better model can beat a bigger team.** On the training step, one Opus 5.5 agent reached about 1.9×; four Opus 5 agents reached about 1.4×.

> [!note] Newsletter vs paper
> The secondary figures (0.38–0.91, 1.14×, 10×, 43,000 vs. 5,300) match the report. The headlines overreach. "Swarm scaling laws" is a power-law fit over three team sizes per task. "Scale research" is shown mainly on internal tests: the drug-design score is a model prediction with no lab results, and the report says it is hard to prove how much agents caused Anthropic's own speed-up.

**Limitations.** **No single-agent arm in the 14 tests.** They compare 10, 30 and 100 agents, so they cannot say whether a team beats one agent. The 1.14× figure counts output tokens only. Input tokens, which grow with messaging and context re-reading, and dollar cost are not given. λ depends on the task and the score threshold chosen. Usage trends mix better models, better software and larger teams, as the report acknowledges.

## When do more agents help?

- [[science-of-autonomous-research-mars-jiang-2026]] (Meta) reaches the same conclusion independently, with the same power-law form: teams buy latency, not compute savings.
- [[what-do-additional-agents-buy-luyten-2026]] is compatible: on new models extra agents buy time rather than accuracy. It adds the single-agent baseline missing here.
- [[agensh-1-5-multi-agent-cost-performance-song-2026]] agrees on speed but claims teams are also cheaper at a given score. Here, averaged over the 14 tests, larger teams use more output tokens for the same score.
- [[more-agents-more-echo-huang-2026]] shows where adding agents makes the answer worse: group votes when most agents share the same misleading facts.
- [[single-agent-vs-multi-agent-tran-2026]] covers the short-reasoning case, where splitting one budget brings no gain.

> [!warning] Contradiction
> [[parallel-agent-teams-test-time-compute-wang-2026]] finds that a single team's score *drops* from 64 to 100 agents on all four tasks tested (Qwen3.8-27B, 12 h), because large teams converge on one solution. Here 100-agent teams beat 30 at equal time on antibody design and finish level at equal agent-hours on the 14 tests. Model, task and coordination method all differ, so the cause is open.

## Concepts & entities

- [[multi-agent]] · [[subagents]] — team size as the variable.
- [[scaling-laws]] — the λ fit, on far less evidence than model scaling laws; [[test-time-compute]] — trading tokens for time.
- [[automated-ai-research]] · [[recursive-self-improvement]] — feedback loops in AI R&D; [[ai-for-science]] — antibody and microscope tests.
- [[anthropic]] · [[claude]] · [[claude-opus-5-5]]

## References

- [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents) (The Anthropic Institute, 2026)
