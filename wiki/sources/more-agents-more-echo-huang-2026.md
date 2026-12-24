---
title: "More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - more-agents-more-echo-huang-2026.md
arxiv_id: "2612.24280"
year: 2026
authors:
  - Enhao Huang
  - Nanjun Zhou
  - Yiming Li
  - Mengze Hong
  - Benying Tan
  - Zhan Qin
  - Kui Ren
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# More Agents, More Echo

**Enhao Huang, Nanjun Zhou** (equal contribution), **Yiming Li, Mengze Hong, Benying Tan, Zhan Qin, Kui Ren** ([[zhejiang-university|Zhejiang University]], NTU Singapore, Hong Kong PolyU, Guilin University of Electronic Technology) — [arXiv:2612.24280](https://arxiv.org/abs/2612.24280), cs.CL, 15 Dec 2026. Code: github.com/EonHao/AgentEcho.

## Summary

In a **hidden profile**, every agent holds the same shared facts, which point to a wrong answer, while the facts that identify the right answer are each held by one agent. Groups of LLM agents, like groups of people, tend to follow the shared facts. The paper names the cause **echo**: messages repeat what recipients already know, so a shared fact gains weight with every agent that holds it, while a hidden fact is said at most once.

The fix is a **back-channel**. Before the discussion, each agent broadcasts an 8-byte hash of every fact it holds. Agents then relay only facts that some recipient lacks. It needs no training and no extra model call.

## Key points

- **Setup.** HiddenBench: 65 decision tasks, 3–4 agents, five discussion rounds, then a vote. Models: Ministral 3 3B, Gemma 4 E4B, GPT-6 Luna, Qwen3.6-Plus. Ten baselines.
- **Main results (3–4 agents; accuracy, thousand tokens per decision):**

| Model | Default | Reveal-All (disclose everything first) | Back-channel |
|---|---|---|---|
| Ministral 3 3B | 33.5% / 38.0 | 65.9% / 36.3 | **73.9%** / 28.5 |
| Gemma 4 E4B | 30.0% / 26.7 | 78.5% / 30.9 | **93.8%** / 22.7 |
| GPT-6 Luna | 34.7% / 34.6 | 96.0% / 35.6 | **96.8%** / 28.6 |
| Qwen3.6-Plus | 20.7% / 72.6 | 91.9% / 59.4 | **96.6%** / 51.9 |

- **On frontier models, most of the gain is disclosure.** Making every agent state all its facts in round one already reaches 96.0% with GPT-6 Luna. The back-channel's extra accuracy there is 0.8 points, plus a token saving.
- **Scaling (Gemma only).** From 4 to 17 agents, Default falls from 30.0% to 10.2%, below the agents' own votes before discussion. The back-channel stays between 91.3% and 94.9%. At 17 agents it uses 217k tokens per decision vs. 398k for Reveal-All.
- **Echo measured.** With Gemma, 87% of what agents convey is already known to the recipient at 4 agents, and 98% at 17.
- **Causal test.** Seven scripted agents repeating shared facts cut Gemma's accuracy by 11.8 points; repeating a hidden fact raised it by 27.4; same-length filler had no effect. On Ministral, filler also hurt (10.0–12.5 points), so message volume matters for the smaller model.
- **Knowing who holds what matters.** Telling agents only that information is uneven leaves accuracy 20–62 points below the back-channel. Simply not repeating the transcript gives Gemma 85.9%, about half the gain over Reveal-All.
- **Other settings.** It improves all 18 orchestrator–worker comparisons on the two open models, by up to 36.9 points. On a hidden-profile version of BrowseComp-Plus, Gemma reaches 89.0% vs. 41.4% (Default) and 79.1% (Reveal-All).

> [!note] Newsletter vs paper
> The numbers match, but two conditions are missing. The drop to 10.2% comes from adding agents that hold **only the shared, misleading facts**; it is not a general effect of using 17 agents. And 93.8% and 96.6% are results with 3–4 agents.

**Limitations.** Tasks are built so that shared facts mislead. The paper does not measure how often this happens in deployed systems. Hashes match only exact copies. With every shared fact reworded, Gemma reaches 71.2%, close to Reveal-All. A short text list of holdings recovers the gain, tested in a two-agent relay. Agents are assumed cooperative and truthful, and facts must be separable units. English decision tasks only. The scaling curve is one small open model.

## When do more agents help?

- [[recursive-collective-intelligence-he-2026]] uses the same benchmark and agrees: protocols that forward evidence beat the best of an equal budget of independent agents (pass@n), and debate does not. This paper supplies a mechanism (repetition counted as evidence) and a cheap protocol.
- [[single-agent-vs-multi-agent-tran-2026]] predicts information loss when context is split. Here the loss is in *weighting* too: even when every hidden fact is mentioned, Default Gemma groups answer correctly only 44–51% of the time.
- [[what-do-additional-agents-buy-luyten-2026]] tests tasks where one agent can reach all the evidence, and finds little reason to add agents. Hidden profiles are the opposite case: knowledge is already split, by permissions or context limits. This paper does not show that a team beats one agent given all the facts.
- [[evidence-from-scaling-agents-anthropic-2026]] and [[agensh-1-5-multi-agent-cost-performance-song-2026]] report gains from larger teams on divisible work with checkable results, where a vote does not decide the outcome.
- [[nine-judges-two-effective-votes-kohli-2026]] is the same problem in judging: correlated sources counted as independent votes.

## Concepts & entities

- [[multi-agent]] · [[multi-agent-memory]] — group protocols; [[subagents]] — the orchestrator–worker setting; [[kv-cache]] — latent messages are filtered too.
- [[gemma]] · [[qwen]] · [[zhejiang-university]]

## References

- [arXiv:2612.24280](https://arxiv.org/abs/2612.24280)
- Li et al., *HiddenBench* (2026); Stasser and Titus (1985), hidden profiles; Dong et al. (2009), source dependence in truth discovery.
