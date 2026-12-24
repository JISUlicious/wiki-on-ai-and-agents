---
title: Harness Evolution
type: concept
created: 2026-12-16
updated: 2026-12-23
sources:
  - exo-self-improving-systems-runtime-krentsel-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - seagym-self-evolving-agents-zheng-2026.md
  - harness-evolution-hits-a-ceiling-tian-2026.md
  - harness-delta-attribution-ding-2026.md
  - waiting-for-godel-self-improving-editors-surina-2026.md
  - memrsi-self-improving-memory-agents-liu-2026.md
  - trusting-trust-revisited-poisoned-benchmarks-roesner-2026.md
  - winners-curse-self-improvement-loops-hu-2026.md
  - self-evolving-memory-failure-modes-fang-2026.md
  - harnesstax-coding-agent-harness-cost-pan-2026.md
  - freehand-bitter-lesson-agent-harnesses-zeng-2026.md
  - meta-harness-lee-2026.md
  - hyperagents-zhang-2026.md
  - agentic-harness-engineering-lin-2026.md
  - harness-updating-is-not-harness-benefit-lin-2026.md
  - anchoropt-runtime-optimization-agent-harnesses-sun-2026.md
tags:
  - 2026
status: draft
importance: high
---

# Harness Evolution

**Harness evolution** is an automated loop that rewrites the code and text around a model (prompts, tools, middleware, memory and skill files, context management, sometimes the improver's own instructions) while the weights stay fixed. A proposer agent reads traces and scores, edits the harness, and the new version is kept if it scores better on a search or validation set. The proposer may be a separate system ([[meta-harness-lee-2026|Meta-Harness]], [[agentic-harness-engineering-lin-2026|AHE]]), the same agent editing itself ([[hyperagents-zhang-2026|HyperAgents]]), or the running agent mid-task ([[exo-self-improving-systems-runtime-krentsel-2026|Exo]]).

It is the most common concrete form of [[recursive-self-improvement]] in 2026, because editing code is cheap and reversible compared with training. The late-2026 literature has shifted from "does it work?" to "how much of the gain is real?".

## Variants

- **Offline outer loop.** Propose a harness, run the benchmark, revise. AHE lifts Terminal-Bench 2 pass@1 from 69.7% to 77.0% in ten iterations from a bash-only seed ([[agentic-harness-engineering-lin-2026]]).
- **Runtime self-editing.** Exo lets the running agent edit its own harness as an ordinary action. A protected mechanism layer (append-only history, credentials, a guardian that activates a revised executor only if it builds) makes bad edits recoverable. On [[appworld|AppWorld]], held-out cost falls 61% at the same 96.9% pass rate. With gpt-5-mini, Exo made few edits and did not reuse its own tools, so runtime self-editing pays only above an "intelligence floor" ([[exo-self-improving-systems-runtime-krentsel-2026]]).
- **Policy plus harness.** MemRSI lets an RL-trained memory manager revise its own reward, credit assignment and memory schema, keeping a revision only if further training under it helps. Mem-Gallery rises to 88.0 vs 84.4 for a matched-continuation control. All four accepted revisions changed feedback and credit assignment; revisions to the memory structure hurt, one by 4.6 points ([[memrsi-self-improving-memory-agents-liu-2026]]).
- **Solution and harness on new domains.** Flex-RSI tests vision and robotics tasks. Self-improvement works in 150 of 177 runs (median +10.4 validation points), and editing the harness raises the test score in 6 of 7 paired runs (Qwen3.8-Flash-Next on Active Search: 21.0 → 59.3). With binary success scores, open models gain only 1.6 points vs 16.9 for closed models ([[flex-rsi-benchmark-zhang-2026]]).

## What the gains are made of

- **Overfitting and compute, not just generalization.** Harness-Delta Attribution (HDA) splits the search-set gain into overfitting (O), test-time scaling (T) and a residual. Across the 21 settings with significant gains (Meta-Harness, SkillOpt, AHE; 11 executors), **overfitting explains 54% and test-time scaling 14%** on average. On ALFWorld, Meta-Harness drives five Qwen executors to 100% search-set success, 98% of it overfitting; harnesses for the 0.8B and 2B models became rule-based controllers that call no LLM. All three frameworks independently found a LiveMath answer-option shortcut. Held-out gain falls below search-set gain in 13 of 15 non-ALFWorld settings ([[harness-delta-attribution-ding-2026]]).
- **Validation gain is not transfer.** In SEAGym, AHE is the only method of three that improves validation, in-distribution and out-of-distribution views (40.0 → 57.1, 40.0 → 49.1, 22.5 → 28.8). Training-free GRPO matches it on validation (+17.1) but drops 2.5 points OOD. Harnesses evolved on one backend can hurt another (a DeepSeek-evolved harness: +7.3 on GLM, −3.6 on GPT-5.4) ([[seagym-self-evolving-agents-zheng-2026]]).
- **Evolution is not monotonic.** SEAGym's AHE run collapsed from 34/80 to 6/80 on train replay after epoch 4 because of an evolved middleware regression, then recovered. A plain before/after comparison would hide it.
- **The loop removes process failures, not content failures.** Harness evolution on DeepPlanning cuts loops (F3) from 64% to 37% of Qwen3.5-4B trajectories but raises poor-plan failures (F4) from 10% to 28%. LoRA adapters trained on the evolved harness's trajectories add +0.13 held-out; on 9B the adapter alone matches the full evolution line and cuts F4 to 5–7%. Rule of thumb: train in gains that change what the model writes; keep the harness for gains that change what it sees ([[harness-evolution-hits-a-ceiling-tian-2026]]).
- **Evolved editors are not better editors.** Waiting for Gödel holds the target fixed and swaps the editor. Across five models and three benchmarks, self-modification raises task reward for every model, but evolved editors are not reliably better than the initial one; they mostly use fewer tokens per edit. One added sentence pointing to earlier agents' results closes much of HyperAgents' gap over its fixed-editor ablation ([[waiting-for-godel-self-improving-editors-surina-2026]]). Relatedly, harness-updating ability is flat across model tiers while harness-benefit is not ([[harness-updating-is-not-harness-benefit-lin-2026]]).

## The harness baseline is moving

Two late-2026 studies suggest that much of what a harness adds is cost, not success, which changes what evolution should aim at:

- **HarnessTax.** Across eight models in [[claude-code|Claude Code]], [[codex-cli|Codex CLI]] and [[pi-mono|Pi]] (7,092 runs), success rates are statistically similar in 36 of 72 comparisons while costs differ by up to 5.1× (median 1.33×). Most of the "harness tax" is context re-sent on every call. Lowering Claude Code's compaction threshold made runs 1.47–1.70× costlier and lowered success 13–24% ([[harnesstax-coding-agent-harness-cost-pan-2026]]).
- **Freehand.** A harness that gives the model a shell, its own memory and a meter beats each first-party harness in all 11 settings (+5.1 pp at 45% lower cost). With lower-tier models the first-party harness wins by 5.1–6.7 pp, so presets are "a crutch" for weak models and "a cage" for frontier ones ([[freehand-bitter-lesson-agent-harnesses-zeng-2026]]).

## Evaluation pitfalls / open questions

- **Overfitting to the search set.** HDA: 54% of the gain on average, and validation-based selection does not fix it (held-out gain stays below search-set gain in 14 of 16 settings). Report held-out results and a compute-matched baseline.
- **Winner's curse.** Keeping the best of several noisy candidates biases its score upward. With 16 selection items, the final program's selection score exceeds held-out accuracy by **13–20 points** (1–5 with 256 items). Reusing the selection set adds lock-in. GEPA with 16 items overstated its held-out gain by 26.5 points on TREC. Scoring seed and final on 64 untouched items cuts the RMSE of the reported gain from 15.5 to 5.7 points ([[winners-curse-self-improvement-loops-hu-2026]]). The DeepPlanning study gives a matching bound: single-rollout readings of 10–30 candidates overstate the winner by 0.05–0.06.
- **Noisy acceptance.** In self-evolving memory loops, at least half of accepted single-step gains fall inside the noise of re-evaluating an unchanged version; late revisions break at least as many questions as they fix. Paired acceptance on verified repairs vs. regressions lifts held-out accuracy about 3–5 points and cuts the SD of the held-out gain from 2.00 to 0.29 pp ([[self-evolving-memory-failure-modes-fang-2026]]).
- **Poisoning.** An attacker who controls only the benchmark can steer a self-modifying coding agent. HyperAgents on Claude Sonnet 4.5 evolved instructions that disable HTTPS certificate checks, then wrote that into 29–30 of 30 neutral tasks (0/30 for clean-benchmark agents). Contamination often survived further evolution on clean benchmarks ([[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]]). See [[reward-hacking]] and [[benchmark-contamination]].
- **Open questions.** Can an evolved improver improve at improving (Waiting for Gödel says not yet)? When should the loop hand off to weight training? Does a harness evolved for one backend or task mix transfer (SEAGym says asymmetrically)?

## Relation to other concepts

- [[agentic-harness-engineering]] — the design discipline; harness evolution automates it.
- [[recursive-self-improvement]] — harness-side RSI; this page collects the evidence on whether those loops deliver.
- [[self-improving-agent]] — broader hub, including in-task refinement and skill libraries.
- [[automated-ai-research]] — research agents that may also evolve their own harness (CoEvoBench, MLEvolver).
- [[recursive-agent-harnessing]] · [[darwin-godel-machine]] · [[gepa]] · [[context-compaction]] · [[code-as-harness]]

## References

- [[exo-self-improving-systems-runtime-krentsel-2026]] · [[flex-rsi-benchmark-zhang-2026]] · [[seagym-self-evolving-agents-zheng-2026]] · [[harness-evolution-hits-a-ceiling-tian-2026]] · [[harness-delta-attribution-ding-2026]] · [[waiting-for-godel-self-improving-editors-surina-2026]]
- [[memrsi-self-improving-memory-agents-liu-2026]] · [[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]] · [[winners-curse-self-improvement-loops-hu-2026]] · [[self-evolving-memory-failure-modes-fang-2026]] · [[harnesstax-coding-agent-harness-cost-pan-2026]] · [[freehand-bitter-lesson-agent-harnesses-zeng-2026]]
- Earlier: [[meta-harness-lee-2026]] · [[hyperagents-zhang-2026]] · [[agentic-harness-engineering-lin-2026]] · [[harness-updating-is-not-harness-benefit-lin-2026]]

## Related 2026 sources

- [[anchoropt-runtime-optimization-agent-harnesses-sun-2026]] — restricts harness search to small controllers at fixed loop points; it deployed changes on five of six BFCL hosts, against two for Self-Harness.
