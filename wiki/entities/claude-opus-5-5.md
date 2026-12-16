---
title: Claude Opus 5.5
type: entity
created: 2026-10-02
updated: 2026-12-16
sources:
  - getting-the-most-out-of-opus-5-5-osmani-2026.md
  - what-a-task-costs-on-opus-5-5-osmani-2026.md
  - building-with-claude-sonnet-5-5-osmani-2026.md
  - why-is-ai-generated-language-so-hard-to-understand-clark-2026.md
  - measuring-ai-agents-as-teammates-collaborative-intelligence-wu-2026.md
  - claude-duet-anthropic-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - singularity-bench-agents-build-agents-zhou-2026.md
  - computewise-gpu-waste-research-agents-pakhomov-2026.md
  - mini-frontier-lab-zhu-2026.md
family: claude
predecessor: [[claude]]
successors: []
release_date: 2026-09
status: draft
importance: medium
tags:
  - model
---

# Claude Opus 5.5

[[anthropic|Anthropic]]'s flagship model in the Claude 5.5 family, and the first model of that family, released in September 2026 ahead of [[claude-sonnet-5-5|Sonnet 5.5]]. It is the `default` model in [[claude-code|Claude Code]], which needs v2.1.280 or later to run it. Every figure below is Anthropic-reported, from its claude.dev developer posts.

## Spec, as published

| | Opus 5.5 | Change vs Opus 5 |
|---|---|---|
| Input | $4 / M tokens | −20% |
| Output | $20 / M tokens | −20% |
| Cache read | $0.20 / M tokens | −60%: a twentieth of input price, down from a tenth |
| Cache write (5 min / 1 h) | $5 / $8 per M | — |
| Fast mode (research preview) | up to 2.5× faster at 2× price ($8 / $40) | new at launch |

The posts do not state its context window, maximum output, knowledge cutoff or API model string.

**Thinking is always on**: the model decides how much to think before every reply, and there is no setting to disable it. **[[reasoning-effort|Effort]]** has four levels (low, medium, high, xhigh) plus `max` for a single session. **The default is `medium`, one level below Opus 5's `high`**, and at a given level Opus 5.5 thinks more per turn than Opus 5. Changing effort keeps the prompt cache on the API but clears it on Bedrock, Google Cloud and gateways.

It is described as the first Opus model to launch with Fable-level biology and cyber safeguards; flagged messages are moved to an older model.

## What "40% cheaper" means

Anthropic says Opus 5.5 "costs 40% less to run than Opus 5", and the cost post decodes that carefully: it is "our estimate for typical workloads billed by token, at default settings", not a 40% cut in the price of a token. The per-token price cut alone is worth −31% on the post's illustrative session. The rest comes from the lower default effort and cheaper cache reads, which dominate agentic sessions. The only empirical datapoint is one internal 44-ticket benchmark: −18% from moving Opus 4.8 to Opus 5.5 at low effort. See [[what-a-task-costs-on-opus-5-5-osmani-2026]].

## How Anthropic says to prompt it

Say what "done" looks like and let it run. Delete "think carefully" instructions, since thinking is automatic. Put stop rules in `CLAUDE.md`, and fan work out to subagents. Start at `medium` effort and keep `xhigh`/`max` for work where a gain has been measured. All of this is advice, not measurement. See [[getting-the-most-out-of-opus-5-5-osmani-2026]].

## Lineage

Successor to Claude Opus 5 (no page yet), which every comparison in the posts uses as the baseline. Earlier in the Opus line: [[claude-opus-4-8]]. The change from Opus 5 is mostly economic: cheaper tokens, much cheaper cache reads and a lower default effort. Thinking is now always on, and capability claims are qualitative ("caught more bugs than Opus 5 at high effort" even at its lowest effort, per early testers).

> [!note] Effort guidance has changed since the 4.x pages
> [[reasoning-effort]] records Opus 4.8-era defaults (`high` everywhere, start coding at `xhigh`). For the 5.5 models the default is `medium`, and Anthropic now recommends reserving `xhigh` for measured gains.

## Related

- [[claude]] · [[claude-sonnet-5-5]] · [[claude-code]] · [[reasoning-effort]] · [[prefix-caching]] · [[claude-opus-4-8]] · [[anthropic]]

## References

- [[getting-the-most-out-of-opus-5-5-osmani-2026]] · [[what-a-task-costs-on-opus-5-5-osmani-2026]] · [[building-with-claude-sonnet-5-5-osmani-2026]]

## Newer evidence (2026-11-10 sweep)

- Scores lower (more readable) than Opus 5 on 19 of 21 hard-to-read feature comparisons. ([[why-is-ai-generated-language-so-hard-to-understand-clark-2026]])
- Scores 71.0 on the Collaborative Intelligence Benchmark and gives in to a pushy teammate in 90% of conflict runs. ([[measuring-ai-agents-as-teammates-collaborative-intelligence-wu-2026]])

## Related 2026 sources

- [[introducing-claude-duet-anthropic-2026]] — Opus 5.5 powers [[claude-duet|Claude Duet]], Anthropic's always-on agent (2026-10-21)
- Writer LLM in [[weight-space-programming-doesnt-need-transformers-ok-2026]]: hand-wrote sparse fact-table models without gradients.
- [[frontier-design-benchmark-contra-labs-2026]] — #4 on the Frontier Design Benchmark (Elo 1691, 73% win rate), behind Claude Fable 5.2 and the human baseline
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: 24 vision/robotics tasks where agents improve both solution and own harness; self-improvement works in 85% of runs, Opus 5.5 leads (91.6)
- [[singularity-bench-agents-build-agents-zhou-2026]] — Singularity-Bench: six open-ended agent-building tasks; Opus 5.5 + Claude Code reaches index 1.25 vs. human references; red-team of grader attacks
- [[computewise-gpu-waste-research-agents-pakhomov-2026]] — ComputeWise: research agents spend only 52% of held GPU time on needed work; one run in four takes ≥2× the reference schedule
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch
