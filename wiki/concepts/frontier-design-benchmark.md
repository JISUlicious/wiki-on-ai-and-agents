---
title: Frontier Design Benchmark
type: concept
created: 2026-11-19
updated: 2026-11-19
sources:
  - frontier-design-benchmark-contra-labs-2026.md
tags: []
status: draft
importance: medium
---

# Frontier Design Benchmark

A design-quality benchmark from [[contra-labs|Contra Labs]] with BenchFlow, launched 2026-11-18. Models build a working website for a real client brief. Professional designers compare two outputs blind, and the votes become Elo ratings ([[frontier-design-benchmark-contra-labs-2026]]).

## How it works

- **Tasks:** 33 briefs taken from real jobs on Contra's freelance marketplace, chosen after analyzing 4,600 design jobs.
- **Judging:** blind pairwise votes (A, B or tie) by professional designers; 4,311 votes as of November 2026.
- **Rubric:** 35 design principles for critique, such as font count and spacing consistency, that agree with designer votes at r = 0.94.
- **Human baseline:** a "Human golden" entry of human-picked designs is rated alongside the models.

## How it relates to other evaluations

- **[[chatbot-arena]]:** the same pairwise-Elo method, but with expert judges and a fixed brief set in place of crowd voters and open prompts.
- **[[benchmark]] hub:** a human-preference benchmark for front-end and visual design, a capability the wiki's code and agent benchmarks don't measure.

## Notable result

The #1 entry is [[gestalt-stealth-model|Gestalt]], an undisclosed stealth model (Elo 1931, 90% win rate). It is the only entry above the human baseline.

## References

- [[frontier-design-benchmark-contra-labs-2026]]
