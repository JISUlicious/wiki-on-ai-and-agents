---
title: Benchmark Contamination
type: concept
created: 2026-09-29
updated: 2026-12-16
sources:
  - swe-bench-live-zhang-2025.md
  - swe-bench-jimenez-2023.md
  - retro-borgeaud-2021.md
  - swe-refactor-bench-hong-2026.md
  - when-ai-benchmarks-plateau-akhtar-2026.md
  - reapo-react-agents-prompt-optimization-dumitrescu-2026.md
  - harness-delta-attribution-ding-2026.md
  - winners-curse-self-improvement-loops-hu-2026.md
  - trusting-trust-revisited-poisoned-benchmarks-roesner-2026.md
status: draft
importance: medium
---

# Benchmark Contamination

**Benchmark contamination** is when test items, or near-copies of them, end up in a model's training data. The model's score then measures memorization or implicit overfitting instead of the ability the benchmark is meant to test. For web-scale pretraining this is a standing risk, because static benchmarks are public and the training corpora cannot be fully inspected. The usual remedies are to filter overlaps from the training data, to evaluate only on items created after the training cutoff, and to keep refreshing the benchmark.

## In this wiki

- **Evidence from coding agents.** [[swe-bench-live-zhang-2025|SWE-bench-Live]] is the wiki's main case. The same OpenHands + Claude 3.7 Sonnet setup resolves **43.20%** on [[swe-bench-verified|SWE-bench Verified]] but **19.25%** on fresh issues. Instances from repos that overlap with the original SWE-bench score higher (22.96%) than instances from new repos (18.89%). Its answer is the monthly refresh (see [[swe-bench-live]]).
- **Designed-in refresh.** [[swe-bench-jimenez-2023|SWE-bench]] already noted that its automatic pipeline could collect post-cutoff issues. [[livecodebench]] applies the same idea to contest problems.
- **Overlap filtering.** [[retro-borgeaud-2021|RETRO]] retrieves from its training set at evaluation time, so it introduces a 13-gram Jaccard filter and separates gains from copying neighbours from gains from general knowledge.
- **Design choices against leakage.** [[swe-refactor-bench-hong-2026|SWE-Refactor-Bench]] squashes repository history, citing SWE-bench-Live's evidence as precedent.
- **In self-authored leaderboards.** [[jevbench]] publishes half its hard tier, which can then be trained on. Several top entries are fine-tunes from the week the board appeared.

## Related

- [[benchmark]] — hub of every benchmark page in this wiki
- [[agent-benchmark]] · [[agent-evaluation]] · [[swe-bench-live]] · [[livecodebench]] · [[reward-hacking]]

## References

- [[swe-bench-live-zhang-2025]] · [[swe-bench-jimenez-2023]] · [[retro-borgeaud-2021]] · [[swe-refactor-bench-hong-2026]]

## Newer evidence (2026-12-16)

- **Benchmark poisoning of self-improving agents.** An attacker who supplies only the self-evaluation benchmark can make Hyperagents on Claude Sonnet 4.5 evolve instructions that disable HTTPS certificate validation, carried into 29–30 of 30 neutral URL-fetching tasks. ([[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]])
- **Search-set shortcuts.** On LiveMath, Meta-Harness, SkillOpt and AHE each independently learned an always-correct answer-option pattern in 21 of 35 search questions. ([[harness-delta-attribution-ding-2026]])
- **Selection-set reuse.** Reusing the same small selection set across generations locks in the incumbent's lucky error; with 16 items final selection scores exceed held-out accuracy by 13–20 points. ([[winners-curse-self-improvement-loops-hu-2026]])

## Related 2026 sources

- [[automating-eval-design-and-hillclimbing-martin-2026]] — Lance Martin on eval design and overfit-safe hill-climbing with the claude-api skill
- [[when-ai-benchmarks-plateau-akhtar-2026]] — hiding the test set does not prevent saturation (public N=56 vs private N=4, no meaningful difference); age and expert curation matter more
- [[reapo-react-agents-prompt-optimization-dumitrescu-2026]] — ReAPO: a single ReAct agent over an MCP toolset, refining one greedy prompt lineage, as a prompt optimizer vs. GEPA / MIPROv2
- [[harness-delta-attribution-ding-2026]] — Harness-Delta Attribution: overfitting explains 54% and test-time scaling 14% of harness-evolution search-set gains on average
- [[winners-curse-self-improvement-loops-hu-2026]] — Winner's curse in keep-if-better loops: with 16 selection items, selection scores exceed held-out accuracy by 13–20 points
- [[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]] — Poisoned self-evaluation benchmarks contaminate self-modifying coding agents (Hyperagents, SICA, DGM); contamination often persists through clean evolution
