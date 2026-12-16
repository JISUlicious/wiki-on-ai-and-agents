---
title: GPT-6 Astra
type: entity
created: 2026-11-03
updated: 2026-12-16
sources:
  - weight-space-programming-takehi-2026.md
  - priced-guidance-future-research-ideas-wen-2026.md
  - introducing-dots-openai-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - formalgen-agentic-formalization-physical-mechanisms-marom-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
  - computewise-gpu-waste-research-agents-pakhomov-2026.md
  - mini-frontier-lab-zhu-2026.md
  - shellbench-models-or-harness-koc-2026.md
family: gpt
status: draft
importance: medium
tags:
  - model
---

# GPT-6 Astra

A 2026 frontier model from [[openai|OpenAI]] in the GPT-6 generation. The wiki has no source page for its launch, so its release date, size and architecture are not recorded here.

## Lineage

It belongs to the [[gpt-family|GPT family]] after the GPT-5.x models; the wiki's sources mention GPT-5.6 Sol as an earlier OpenAI model, and a model ID `gpt-6-luna` also appears. What it inherited and changed is not documented in the wiki's sources, so no predecessor is set.

## In this wiki

- **Weight-Space Programming.** In [[weight-space-programming-takehi-2026]] it reads and writes neural-network weights directly, with no training. It named the games four policies play from their weights, fixed a stuck control policy, wrote MinAtar and Go players from zero weights, and removed a looping direction from Qwen3.5-0.8B (MATH-500 7.9% → 48.1%). It failed to identify a sycophantic Gemma model from weights alone. See [[weight-space-programming]].
- **Research-idea generation.** One of the generators compared in [[priced-guidance-future-research-ideas-wen-2026]].
- **ARC-AGI-3.** Its launch comparison reported GPT-5.6 Sol at 7.8% on ARC-AGI-3 and Astra itself at 99.9%, as recorded in [[harness-vs-model-attribution]]. Both are vendor-reported.

## Successor: GPT-6.2 Astra and Sol (November 2026)

The NLP Newsletter's AI Agents Weekly (2026-11-21) reports that OpenAI released **GPT-6.2 Astra**, a frontier model for the hardest projects, and **GPT-6.2 Sol**, an efficient everyday model. The wiki has no launch source page for either, and all figures below are vendor-reported as relayed by the newsletter.
- **Agentic work:** on Agents' Last Exam, Astra scores 5.2 points above GPT-6 Astra at under a third of the cost. On GDPval v2 it gains 6.2 points with 22% fewer output tokens.
- **Coding:** on Cognition's FrontierCode 2.0, Sol lands within 0.5 points of Astra at about a fifth of the cost.
- **Pricing:** Astra costs $8 input, $0.40 cached and $40 output per million tokens, 20% below GPT-6 Astra. Sol keeps GPT-6.1 Sol's $2 / $0.10 / $10.
- **Safety:** both meet the Critical cybersecurity threshold of OpenAI's Preparedness Framework. Astra is the first externally released OpenAI model to meet the High threshold for AI self-improvement; see [[recursive-self-improvement]].

On the [[frontier-design-benchmark]] (November 2026), GPT-6 Astra ranks #8 and GPT-6.1 Sol #5.

## References

- [[weight-space-programming-takehi-2026]]
- [[priced-guidance-future-research-ideas-wen-2026]]
- [[harness-vs-model-attribution]]

## Related 2026 sources

- [[introducing-dots-openai-2026]] — GPT-6 Astra powers [[openai-dots|dots]] at launch (2026-09-29); GPT-6.1 Terra was added 2026-11-03 and one dot can mix models
- Writer LLM in [[weight-space-programming-doesnt-need-transformers-ok-2026]]: like the other writers, chose sparse fact tables over Transformers.
- [[frontier-design-benchmark-contra-labs-2026]] — #8 on the Frontier Design Benchmark (Elo 1638, 66%); GPT-6.1 Sol ranks #5 (1668)
- [[do-llm-agents-need-to-be-told-how-to-self-improve-sundaram-2026]] — self-improves +10% on PuzzleScript games; its artifacts lift an Opus-5 player 25.4% → 47.5%
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: 24 vision/robotics tasks where agents improve both solution and own harness; self-improvement works in 85% of runs, Opus 5.5 leads (91.6)
- [[formalgen-agentic-formalization-physical-mechanisms-marom-2026]] — FormalGen (MIT): multi-agent pipeline formalizes physical mechanisms as category-theoretic models checked in Lean for materials design
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: LLM researcher co-evolves a target agent's weights and harness in 24 h on 4 GPUs; harness edits help coding, training does not
- [[computewise-gpu-waste-research-agents-pakhomov-2026]] — ComputeWise: research agents spend only 52% of held GPU time on needed work; one run in four takes ≥2× the reference schedule
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch
- [[shellbench-models-or-harness-koc-2026]] — ShellBench: 100 everyday tasks, 84,600 attempts across 19 models and five harnesses; the model matters far more than the harness except among top models
