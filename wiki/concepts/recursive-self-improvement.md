---
title: Recursive Self-Improvement
type: concept
created: 2026-10-29
updated: 2026-12-23
sources:
  - last-ai-built-by-humans-recursive-self-improvement-duan-2026.md
  - harness-engineering-self-improvement-weng-2026.md
  - meta-n-recursive-self-improvement-emergent-depth-kim-2026.md
  - rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026.md
  - frontis-ma1-ai4ai-recursive-self-improvement-yang-2026.md
  - arex-recursive-self-improving-research-baai-2026.md
  - harness2-recursive-agent-harnessing-xu-2026.md
  - recursive-self-improvement-multi-agent-self-supervision-lee-2026.md
  - terminal-rsi-recursive-self-improving-terminal-agents-yang-2026.md
  - discoveryrsi-recursively-learning-discover-hypotheses-zhong-2026.md
  - cache-engineering-for-agents-fu-2026.md
  - autoenvscaling-data-flywheel-terminal-agents-yu-2026.md
  - training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026.md
  - recursa-recursively-self-improving-foundation-model-systems-zhu-2026.md
  - harnessmm-recursive-self-improvement-harness-token-efficiency-jiang-2026.md
  - posttrainbench-rank-2026.md
  - no-second-run-cai-2026.md
  - intelligence-as-a-resource-krier-2026.md
  - recursive-collective-intelligence-he-2026.md
  - autosim-programmatic-discovery-physical-dynamics-wilson-2026.md
  - exo-self-improving-systems-runtime-krentsel-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - memrsi-self-improving-memory-agents-liu-2026.md
  - harness-evolution-hits-a-ceiling-tian-2026.md
  - singularity-bench-agents-build-agents-zhou-2026.md
  - science-of-autonomous-research-mars-jiang-2026.md
  - language-models-rewrite-own-weights-fan-2026.md
  - winners-curse-self-improvement-loops-hu-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
  - computewise-gpu-waste-research-agents-pakhomov-2026.md
  - mini-frontier-lab-zhu-2026.md
  - waiting-for-godel-self-improving-editors-surina-2026.md
  - trusting-trust-revisited-poisoned-benchmarks-roesner-2026.md
  - momainf-sandbox-infrastructure-embodied-agents-xu-2026.md
status: draft
importance: high
tags:
  - 2026
---

# Recursive Self-Improvement

**Recursive self-improvement (RSI)** is the idea that an AI system turns its own experience into persistent changes to itself, and that those changes also improve how *later* improvements are made. [[lilian-weng|Weng]] traces the idea to I. J. Good (1965) and Yudkowsky (2008), and argues the practical near-term route is a model improving the harness around it rather than rewriting its weights ([[harness-engineering-self-improvement-weng-2026]]). By late 2026 "RSI" is a paper-title label applied to very different loops, so the useful question is always *what is updated, and what stays fixed*.

**How this differs from [[self-improving-agent]].** That page is the hub for any agent that gets better without a human in the loop, including in-task refinement ([[reflexion]]) and skill libraries ([[voyager]]). This page covers the narrower recursive claim: the improvement must persist, and ideally the *improver* itself must change.

## A working definition and scale

The survey [[last-ai-built-by-humans-recursive-self-improvement-duan-2026]] gives the most usable definition. RSI changes weights, harness or improvement policy, and the change must be able to affect how later improvements are *generated, evaluated, selected and consolidated*. It grades systems by how much responsibility has moved from humans to the AI:

| Level | What the AI newly controls |
|---|---|
| B0 | In-task revision only; nothing persists (*not RSI*) |
| L1–L2 | Executing a human-specified update → choosing *how* to improve |
| L3–L4 | Choosing what experience to acquire → revising state from deployment |
| L5 | Revising the mechanism that governs later improvement (structural vs *effective* L5) |

The survey calls effective L5 (better successors under matched budgets and independent assessment) "a substantive empirical gap", and stresses that a higher level does not imply a better improvement process. [[meta-n-recursive-self-improvement-emergent-depth-kim-2026|Meta^n]] makes a compatible point with **realized meta-depth**: hand-crafted search loops (AlphaEvolve, [[adas|ADAS]], [[gepa|GEPA]]) have depth 1, and self-referential agents ([[darwin-godel-machine|DGM]], [[hyperagents-zhang-2026|HyperAgents]]) cap near 2.5 because each freezes some driver.

## What gets updated: three families

- **Harness-side RSI.** The object improved is the scaffold, prompts or workflow. Examples: [[harness2-recursive-agent-harnessing-xu-2026|Harness²]] (see [[recursive-agent-harnessing]]); [[rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026|RRSI]], which regularizes the search and posts the smallest evolve-set gain but the best out-of-distribution result (OOD avg 43.6 vs 39.7 for H₀); Meta^n, which freezes one meta-operation Ω and lets the *input* recurse. [[cache-engineering-for-agents-fu-2026]] also runs an RSI loop over KV-cache policies (a further 7.1% cost cut below the hand-designed policy, one model, one benchmark).
- **Weight-side RSI.** The model trains on its own improved outputs. [[recursive-self-improvement-multi-agent-self-supervision-lee-2026|MASS]] distils self-optimized multi-agent workflows into the shared model (synthetic-task win rate 69.9% for L(2), but regressions on Terminal-Bench 2.0 and SWE-bench Verified). [[terminal-rsi-recursive-self-improving-terminal-agents-yang-2026|Terminal-RSI]] alternates SFT on verified rewrites with critic-inheriting PPO (Terminal-Bench macro mean 20.68 → 50.58%); the source notes this is staged self-distillation plus RL, not the agent modifying its own learning procedure. [[frontis-ma1-ai4ai-recursive-self-improvement-yang-2026|Frontis-MA1]] trains the variation engine of its own evolutionary search (+21.22 pp MLE-Bench Lite medal average from post-training alone).
- **Mixed loops.** [[discoveryrsi-recursively-learning-discover-hypotheses-zhong-2026|DiscoveryRSI]] combines credit-weighted SFT with harness replay (LLM-judged quality 4.86 → 5.18 → 5.39 over two rounds). [[autoenvscaling-data-flywheel-terminal-agents-yu-2026|AutoEnvScaling]] has one model propose environments and solve them (see [[rl-environment-synthesis]]).

[[arex-recursive-self-improving-research-baai-2026|AREX]] uses the word for something narrower: recursive refinement of an answer *within a single query episode*. On the survey's scale that is closer to B0.

## Recurring caveats

- **Second rounds add less.** DiscoveryRSI +0.32 then +0.21; Terminal-RSI's second cycle is described by its authors as "a plateau"; MASS ran only two cycles.
- **No matched-compute baselines.** MASS, Terminal-RSI and RRSI all lack a non-recursive arm at equal compute (per their source pages).
- **Frontier bootstrapping.** AutoEnvScaling's "self-improvement" starts from a checkpoint distilled from Claude Opus 5 trajectories.
- **Evaluator coupling.** When the improver and the judge share a model or family, gains may be judge-fitting. RQGM co-evolves the evaluator for this reason ([[red-queen-godel-machine-iacob-2026]]); [[emergent-cheating-and-whistleblowing-paglieri-2026]] warns that loops building on shared artifacts inherit pollution.

## Related

- See also [[harness-evolution]] (harness-side RSI loops and how much of their gain survives attribution) and [[automated-ai-research]] (benchmarks for agents doing AI R&D, such as Mini-Frontier-Lab, CoEvoBench and ComputeWise).
- [[self-improving-agent]] · [[recursive-agent-harnessing]] · [[darwin-godel-machine]] · [[agentic-harness-engineering]] · [[agentic-rl]] · [[rl-environment-synthesis]]
- [[weight-space-programming]] — a proposed route in which a model edits its own or a successor's weights directly instead of writing training code; speculative in [[weight-space-programming-takehi-2026]], with no experiment
- [[agent-plasticity-measuring-self-improvement-singh-2026]] · [[on-the-fragility-of-self-improving-agents-ye-2026]] · [[from-agi-to-asi-genewein-2026]] (RSI as one of four AGI→ASI pathways)
- [[llm-agent]]

## Newer evidence (2026-11-10 sweep)

- RSI-Dojo trains post-training ability into weights: Qwen3.6-35B-A3B goes from 13.08 to 29.95 on [[posttrainbench|PostTrainBench]]. ([[training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026]])
- Recursa improves a frozen-weight system's skill repository through parallel child learners with validated merges (Harvey LAB 30% → 55%). ([[recursa-recursively-self-improving-foundation-model-systems-zhu-2026]])
- HarnessMM reuses already-settled decisions at tool boundaries, cutting tokens 29.5% (Codex) to 87.9% (DeepSeek Harness). ([[harnessmm-recursive-self-improvement-harness-token-efficiency-jiang-2026]])

## Newer evidence (2026-12-16)

- **Testing the "improver improves" clause directly.** Holding the target fixed and swapping the editor, self-modification raises task reward for every model tested, but evolved editors are not reliably better editors. ([[waiting-for-godel-self-improving-editors-surina-2026]])
- **Benchmarks.** On Flex-RSI's vision and robotics tasks, solution-plus-harness self-improvement works in 150 of 177 runs (median +10.4 validation points), mostly by round 3–4 ([[flex-rsi-benchmark-zhang-2026]]). On Mini-Frontier-Lab's 29 LLM R&D tasks the best agent reaches the Frontier bar in only 3.4% of trials ([[mini-frontier-lab-zhu-2026]]); Singularity-Bench reports Opus 5.5 + Claude Code matching or beating human references on all six agent-building tasks (index 1.25) ([[singularity-bench-agents-build-agents-zhou-2026]]).
- **New failure modes of the loop.** A poisoned self-evaluation benchmark can make self-modifying agents (Hyperagents, SICA, DGM) write vulnerable code, and contamination often survives further clean evolution ([[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]]). Keep-if-better acceptance on 16 selection items overstates final scores by 13–20 points against held-out accuracy ([[winners-curse-self-improvement-loops-hu-2026]]).

## Related 2026 sources

- [[posttrainbench-rank-2026]] — PostTrainBench: best agent post-trains base LLMs to 23.2% vs 51.1% for official instruct models in 10 H100-hours
- [[no-second-run-cai-2026]] — No Second Run: RSI applied to a whole frontier pre-training run by splitting it into debugging, headroom and experience-to-metric loops; 22-benchmark mean at 1T tokens 47.78 → 56.83
- [[autorl-multi-agent-autonomous-rl-tang-2026]] — agents supervise and patch a live RL run; they tuned and repaired recipes, but none of their 3 learning-rule redesigns was deployed
- [[self-improvement-memory-continual-rsi-yu-2026]] — continual RSI: carries the optimizer's memory of past edits across benchmark and model changes
- [[guard-regret-guided-recursive-self-improvement-zhang-2026]] — stabilizes grader-free harness RSI against over-triggering, forgetting and memory pollution
- [[safe-personal-rsi-personal-agent-updates-pei-2026]] — the safety side of RSI: when to reject or repair a self-update
- [[do-llm-agents-need-to-be-told-how-to-self-improve-sundaram-2026]] — capable models build their own self-improvement procedure without a prescribed loop
- [[intelligence-as-a-resource-krier-2026]] — Krier essay: revives Drexler's CAIS / agoric open systems; intelligence as a resource delivered as task-bounded services, not a singleton agent
- [[recursive-collective-intelligence-he-2026]] — Equal-budget ladder for multi-agent teams: interaction rarely beats independent agents on shared information, but evidence forwarding wins on split information
- [[autosim-programmatic-discovery-physical-dynamics-wilson-2026]] — AutoSim (Sakana): coding agents search for complete executable simulation programs that reproduce physical measurements
- [[exo-self-improving-systems-runtime-krentsel-2026]] — Exo: the agent edits its own harness at runtime as an ordinary action; 12–53% lower model cost on an open-world game vs. Codex and Pi
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: 24 vision/robotics tasks where agents improve both solution and own harness; self-improvement works in 85% of runs, Opus 5.5 leads (91.6)
- [[memrsi-self-improving-memory-agents-liu-2026]] — MemRSI: RL-trained memory manager that revises its own harness (schema, reward, optimization); +8.6 points over the strongest baseline
- [[harness-evolution-hits-a-ceiling-tian-2026]] — Harness evolution plateaus on content failures (F4) that the proposer cannot see; failure analysis decides when weight training should begin
- [[singularity-bench-agents-build-agents-zhou-2026]] — Singularity-Bench: six open-ended agent-building tasks; Opus 5.5 + Claude Code reaches index 1.25 vs. human references; red-team of grader attacks
- [[science-of-autonomous-research-mars-jiang-2026]] — MARS framework (Meta): continual learning, idea diversity and multiagent speedup measured against matched-compute IID baselines; gains are non-monotonic in compute
- [[language-models-rewrite-own-weights-fan-2026]] — Self-rewriting: Qwen3.5-27B diagnoses failures and edits its own weight matrices by reasoning, with no gradients or optimizer
- [[winners-curse-self-improvement-loops-hu-2026]] — Winner's curse in keep-if-better loops: with 16 selection items, selection scores exceed held-out accuracy by 13–20 points
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: LLM researcher co-evolves a target agent's weights and harness in 24 h on 4 GPUs; harness edits help coding, training does not
- [[computewise-gpu-waste-research-agents-pakhomov-2026]] — ComputeWise: research agents spend only 52% of held GPU time on needed work; one run in four takes ≥2× the reference schedule
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch
- [[waiting-for-godel-self-improving-editors-surina-2026]] — Editor-advantage test (target fixed, editor swapped): self-modification raises task reward, but evolved editors are not reliably better editors
- [[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]] — Poisoned self-evaluation benchmarks contaminate self-modifying coding agents (Hyperagents, SICA, DGM); contamination often persists through clean evolution
- [[momainf-sandbox-infrastructure-embodied-agents-xu-2026]] — proposes freezing the policy, finding capability gaps and generating scenes for them; not yet run.
