---
title: "Harness-Delta Attribution: Dissecting Gains From Harness Evolution"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - harness-delta-attribution-ding-2026.md
arxiv_id: "2610.22466"
year: 2026
authors:
  - Wenxuan Ding
  - Qin Lu
  - Changlong Yu
  - Sha Li
  - Shuowei Jin
  - Xin Liu
  - et al. (incl. Zhenyu Shi, Greg Durrett)
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Harness-Delta Attribution: Dissecting Gains From Harness Evolution

**Wenxuan Ding, Qin Lu, Changlong Yu, Sha Li, Shuowei Jin, Xin Liu, Zhenyu Shi, Greg Durrett** ([[amazon]], NYU) — [arXiv:2610.22466](https://arxiv.org/abs/2610.22466), cs.AI, 15 Oct 2026. Code: github.com/Wenwen-D/HarnessDeltaAttribution.

## Summary

Harness evolution keeps model weights fixed and lets a proposer agent iteratively edit the prompts, skills, tools and orchestration code around an executor model, scoring each version on a search set. This paper asks how much of the resulting gain is real. **Harness-Delta Attribution (HDA)** splits the search-set gain S(Ĥ) − S(H₀) into three parts:

- **O, overfitting** = S(Ĥ) − S(Ĥ_neutral), where Ĥ_neutral is the evolved harness with detected benchmark shortcuts removed. This is a lower bound, since only detected shortcuts are neutralized.
- **T, test-time scaling** = S(H₀_scale) − S(H₀), where H₀_scale is the baseline given the same extra inference compute (e.g., the same number of samples).
- **G, residual** = what remains, an upper bound on generalizable improvement.

An HDA agent builds the compute-matched baseline and the neutralized harness, with two human review checkpoints. The authors apply it to three frameworks, Meta-Harness, SkillOpt and AHE, across 11 executor models on LiveMath, SWE-bench Verified, CREATE (creativity) and ALFWorld: 25 settings in total.

## Key points

- **Most gain is not generalizable.** In the 21 settings with significant search-set gains, overfitting explains 54% and test-time scaling 14% of the gain on average; O + T exceeds half in 14 of 21.
- **ALFWorld.** Meta-Harness (with Claude Opus 4.8 as proposer) drives all five Qwen executors, 0.8B to 35B-A3B, to 100% search-set success, and 98% of that gain is attributed to overfitting. Harnesses for the 0.8B and 2B models become rule-based controllers that make **no LLM calls at all**.
- **LiveMath shortcut.** In 21 of 35 search questions, one option reads "one of the remaining options is correct, but a stronger result can be proven", and it is always correct. All three frameworks found it on their own: a string-match branch in code (Meta-Harness), a default rule in a skill file (SkillOpt), and a prompt instruction (AHE).
- **CREATE is mostly compute.** A compute-matched baseline recovers 49% of Claude Haiku 4.5's gain under Meta-Harness; in AHE, test-time scaling is 75% of the gain. SkillOpt, which only edits skill files and cannot change control flow, has T = 0 but also no significant gain.
- **SWE-bench Verified** shows the clearest residual improvement, e.g., a reusable guardrail that blocks repeating a command that returned no output twice.
- **Held-out transfer is weak.** Excluding ALFWorld, held-out gain is below search-set gain in 13 of 15 settings, below half in 8, and negative in 4.
- **Validation selection doesn't fix it.** Picking the harness by validation score improves held-out results in 10 of 16 settings and hurts in 6; in 14 of 16 the held-out gain stays below the search-set gain.
- **Recommendation.** Report HDA alongside held-out evaluation, state cost limits during evolution, and use richer benchmarks with fewer artifacts.

## Concepts & entities

- [[harness-evolution]] — decomposes harness-evolution gains into overfitting, test-time scaling and residual.
- [[agentic-harness-engineering]] · [[code-as-harness]] · [[skill-optimization]] · [[prompt-optimization]] — the optimization being audited.
- [[test-time-compute]] — the T component.
- [[benchmark-contamination]] · [[reward-hacking]] — shortcut exploitation of search-set artifacts.
- [[agent-evaluation]] · [[swe-bench-verified]] · [[alfworld]] — evaluation settings.
- Audited frameworks: [[meta-harness-lee-2026]], [[skillopt-yang-2026]], [[agentic-harness-engineering-lin-2026]].
- [[amazon]] · [[qwen]] · [[claude-opus-4-8]].

## References

- [arXiv:2610.22466](https://arxiv.org/abs/2610.22466); blog wenwen-d.github.io/blog/harness-delta-attribution
- Lee et al. (2026) Meta-Harness; Yang et al. (2026) SkillOpt; Lin et al. (2026a) AHE; Xia et al. (2026) RRSI (concurrent work on regularizing harness proposals).
