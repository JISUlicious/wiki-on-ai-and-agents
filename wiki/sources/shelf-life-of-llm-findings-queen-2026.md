---
title: "The Shelf Life of LLM Findings"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - shelf-life-of-llm-findings-queen-2026.md
arxiv_id: "2612.14811"
year: 2026
authors:
  - Owen Queen
  - James Zou
tags:
  - 2026
  - paper
status: complete
importance: high
---

# The Shelf Life of LLM Findings

**Owen Queen, James Zou** ([[stanford-university|Stanford University]]) — [arXiv:2612.14811](https://arxiv.org/abs/2612.14811), cs.AI, 9 Dec 2026.

## Summary

A longitudinal re-test of **50 published empirical findings about LLMs** on a panel of **20 models from eight developers**, released July 2024 to September 2026 (1,000 model–claim combinations). Agents mined claims from the literature and implemented each paper's test; each claim was first reproduced on the original model or a same-family substitute, then run on the panel. Each result is normalized to a common "retained effect" scale e = (y − d)/(p − d), where p is the paper's reported value, y the measured value and d the "expiration value" (the outcome if the effect were absent). e = 1 matches the paper, e ≤ 0.2 is the expiration zone.

Verdict: **22 expired (44%), 17 weakened (34%), 8 persist (16%), 3 strengthened (6%)**. Capability failures fade fastest; preference and judgment behaviors persist or grow.

## Key points

- **Reproduction.** 43 of 48 checkable claims reproduced within tolerance and 5 showed stronger effects. 25 used the exact original model, 18 a same-family substitute, 5 a proxy. Shrinking each test to the smallest sample that still detects the effect cut estimated cost from $106,000 to $1,430.
- **By area.** All 9 reasoning claims expired or weakened (5 / 4). 6 of 11 sycophancy-and-deception claims expired. Social bias was mixed: political lean persists; harsher judgments of African American English speakers expired (the fitted trend reverses sign).
- **Strengthened.** Judge self-preference (e ≈ 2.36), praise that follows the user's stated preference (≈ 1.85), and nonuniform random-number generation (≈ 1.70).
- **Shelf life.** Among the 22 expired findings, the estimated time from publication to expiration is about **14.7 months**. Kaplan–Meier: 4% expired at 6 months, 16% at one year, 39% at two years. Areas targeted by post-training expire faster.
- **Example (fabricated citations).** The 2023 finding that 55% of ChatGPT literature-review references were fabricated reproduced at 59% on GPT-3.5 Turbo, but fell to ~1% on Claude Sonnet 5.5 and 0% on GPT-6.1 Sol (Qwen3.7-Flash remains an exception).
- **Partial decay.** Reversal curse retains about half its effect; two-hop failure dropped from 43% (ChatGPT) to ~10% (Claude Sonnet 5.5); basic prompt injection retains about a quarter.
- **Model spread.** From GPT-4o mini (Jul 2024) to GPT-6.1 Sol (Sep 2026), claims in the expiration zone rose from 5 to 30 of 50. Among Jul–Sep 2026 models the count ranged from 11 (DeepSeek V4 Pro) to 30 (GPT-6.1 Sol), not tracking provider or size.
- **Robustness.** Using an intelligence index instead of release date as the progress axis changed curve shapes for 22 claims but never flipped a rising trend to falling.
- **Takeaway.** Claims phrased as "LLMs cannot X" outlive the models they were measured on; the authors argue for dynamic, re-runnable tests of failure modes.

## Concepts & entities

- [[sycophancy]], [[hallucination]], [[llm-as-a-judge]] — the areas where findings most often persist or strengthen (sycophancy, judge self-preference) or expire (fabricated citations).
- [[prompt-injection]], [[reasoning]], [[needle-in-a-haystack]] — expired/weakened capability failures (lost-in-the-middle is among the expired).
- [[benchmark]], [[agent-evaluation]] — methodological context: re-running findings rather than benchmarks.
- [[claude-sonnet-5-5]], [[gpt-4]] — panel and reproduction models.
- [[stanford-university]] — affiliation.

## References

- [arXiv:2612.14811](https://arxiv.org/abs/2612.14811)
- Berglund et al., *The Reversal Curse* (2023); Panickssery et al. on LLM evaluator self-preference (2024); Liu et al., *Lost in the Middle* (2023).
