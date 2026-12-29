---
title: Agentic Harness Engineering
type: concept
created: 2026-06-09
updated: 2026-12-29
sources:
  - agentic-harness-engineering-lin-2026.md
  - code-as-agent-harness-ning-2026.md
  - meta-harness-lee-2026.md
  - autoharness-lou-2026.md
  - scaling-laws-agent-harnesses-effective-feedback-compute-zhang-2026.md
  - harness-1-state-externalizing-search-agents-jiang-2026.md
  - harness-updating-is-not-harness-benefit-lin-2026.md
  - natural-language-agent-harnesses-pan-2026.md
  - agent-harness-survey-meng-2026.md
  - externalization-in-llm-agents-zhou-2026.md
  - self-harness-harnesses-that-improve-themselves-zhang-2026.md
  - adapting-the-interface-not-the-model-xu-2026.md
  - retrospective-harness-optimization-pan-2026.md
  - evolving-excellence-automated-optimization-brookes-2025.md
  - rethinking-verification-in-agent-harnesses-zhang-2026.md
  - harnessmm-recursive-self-improvement-harness-token-efficiency-jiang-2026.md
  - work-agents-systems-capabilities-and-optimization-xu-2026.md
  - cost-efficient-agent-harnesses-park-2026.md
  - longcapharness-zhang-2026.md
  - intelligence-as-a-resource-krier-2026.md
  - harnesstax-coding-agent-harness-cost-pan-2026.md
  - freehand-bitter-lesson-agent-harnesses-zeng-2026.md
  - coding-agents-over-edit-delta-residue-goel-2026.md
  - seagym-self-evolving-agents-zheng-2026.md
  - exo-self-improving-systems-runtime-krentsel-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - memrsi-self-improving-memory-agents-liu-2026.md
  - harness-evolution-hits-a-ceiling-tian-2026.md
  - harness-delta-attribution-ding-2026.md
  - science-of-autonomous-research-mars-jiang-2026.md
  - demystifying-autoresearch-harness-mlevolver-tam-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
  - computewise-gpu-waste-research-agents-pakhomov-2026.md
  - waiting-for-godel-self-improving-editors-surina-2026.md
  - harnesses-compositional-generalizers-zhang-2026.md
  - shellbench-models-or-harness-koc-2026.md
  - ps-harness-coding-agents-prompt-scientists-badhe-2026.md
  - activation-contexts-harness-model-co-design-ngom-2026.md
builds-on:
  - [[code-as-harness]]
  - [[self-improving-agent]]
status: complete
importance: high
tags:
  - 2026
---

# Agentic Harness Engineering

**Agentic harness engineering (AHE)** is the practice — increasingly *automated* — of treating an [[llm-agent|LLM agent]]'s **harness as an object of optimization**: building, tuning, evolving, and scaling the model-external scaffold (system prompts, tools, middleware, skills, sub-agents, [[long-term-memory|long-term memory]], permissions, and the orchestration loop) rather than the base model. Its premise, now repeated across the 2026 literature, is that as base models saturate, the **reliability bottleneck shifts from the model to the harness** — and the manual loop of inspecting trajectories and hand-tuning scaffolds cannot keep pace with model releases, so the harness itself becomes something an agent (or a search procedure) optimizes against measured feedback.

## Relation to `code-as-harness` (and why this is a separate concept)

| | [[code-as-harness]] | **Agentic harness engineering** |
|---|---|---|
| Question | *What is the harness made of?* | *How do you automatically make the harness better?* |
| Claim | Executable code is the harness substrate | The harness is the object of optimization |
| Anchor | [[code-as-agent-harness-ning-2026]] survey | [[agentic-harness-engineering-lin-2026]] + the optimization cluster |

`code-as-harness` is the *substrate* thesis; AHE is the *meta-process* applied to that substrate. AHE is also the harness-level sibling of [[skill-optimization]] (which optimizes a single skill artifact), a concrete arm of [[self-improving-agent]] (the infrastructure self-improves even when weights are frozen), and the standing-harness counterpart to [[dynamic-workflows]] (which *generates* a disposable harness per task instead of *evolving* a persistent one).

## What gets engineered

The harness decomposes into editable components — in the [[agentic-harness-engineering-lin-2026|AHE]] formulation: system prompt, tool descriptions, tool implementations, middleware, skills, sub-agent configs, and long-term memory. A recurring empirical finding is that **factual structure (tools, middleware, memory) transfers across tasks and models, whereas prose-level strategy (the system prompt) does not** — a system-prompt-only swap was the lone regression in AHE's ablation.

## Approaches (a 2026 taxonomy)

- **Telemetry-driven / self-directed evolution** — an evolver loop reads rollout evidence and edits harness files, each edit a falsifiable, revertable change. Canonical: [[agentic-harness-engineering-lin-2026]] (observability is the bottleneck, not agent capability; +7.3pp on Terminal-Bench 2 from a bash-only seed, transfers frozen to SWE-bench). Close sibling: [[self-harness-harnesses-that-improve-themselves-zhang-2026|Self-Harness]] (Shanghai AI Lab) has a *fixed* LLM autonomously improve its own harness via a three-stage loop — Weakness Mining → Harness Proposal → Proposal Validation — yielding model-specific configs (e.g. 40.5→61.9% held-out on Terminal-Bench-2.0 across MiniMax-M2.5 / Qwen3.5 / GLM-5).
- **Program search / evolutionary optimization** — search over *complete* harness programs using prior candidates, scores, and traces ([[meta-harness-lee-2026|Meta-Harness]]); or evolve agent configurations with genetic operators ([[evolving-excellence-automated-optimization-brookes-2025|Artemis]], TurinTech — no-code, discovers configurable components automatically).
- **Self-synthesis** — the agent writes its own harness from scratch: [[autoharness-lou-2026|AutoHarness]] (Thompson-sampling tree search over harness code).
- **Runtime adaptation** — adapt the *interface*, not the model, at run time: [[adapting-the-interface-not-the-model-xu-2026|LIFE-HARNESS]] adjusts the harness on the fly for deterministic agents with the base model frozen.
- **Retrospective optimization** — improve the harness from the agent's *own* past rollouts: [[retrospective-harness-optimization-pan-2026|RHO]] uses self-preference over trajectory rollouts as the optimization signal.
- **[[scaling-laws|Scaling laws]]** — characterizing what converts compute into success: [[scaling-laws-agent-harnesses-effective-feedback-compute-zhang-2026|Effective Feedback Compute]] (feedback *quality*, not raw token/tool budget, predicts success at R²≈0.99).
- **State externalization** — moving recoverable bookkeeping out of the policy into an environment-side working memory so RL optimizes only genuine decisions: [[harness-1-state-externalizing-search-agents-jiang-2026|Harness-1]].
- **Decomposing the ability** — [[harness-updating-is-not-harness-benefit-lin-2026]] shows "self-evolution" is two abilities: *updating* the harness (flat across model tiers) vs. *benefiting* from it (non-monotonic, peaking mid-tier) — so put a cheap model on the evolver and spend capability budget on the solver.
- **Natural-language harnesses** — specifying the scaffold in natural language rather than code: [[natural-language-agent-harnesses-pan-2026]].

## Lineage

AHE is the empirical, harness-level descendant of the [[godel-machine|Gödel-machine]] / [[darwin-godel-machine|Darwin Gödel Machine]] vision: DGM evolves the *agent*; AHE freezes the base model and evolves only the *scaffold* — a more tractable and (results suggest) more transferable target. It is adjacent to [[agentic-context-engineering]] (prompt/playbook-only evolution, which AHE's ablations beat by also evolving tools/middleware/memory). In the [[agent-three-layer-model]], AHE operates on L2 (the harness) while holding L1 (the model) fixed.

## Open problems

- **Regression blindness** — self-attribution loops reliably spot what they *fixed* but not what they silently *broke* (AHE's stated limit); regression foresight is the clearest next direction.
- **Non-additivity** — harness components interact, so stacking individually-good edits caps the aggregate gain.
- **Overfitting the budget** — timeout/step budgets fitted during evolution create a generalization hazard.

## Related

- See also [[harness-evolution]] (the automated propose–evaluate–keep loop over harnesses, and its attribution and ceiling results) and [[automated-ai-research]] (agents running AI R&D, the setting where many harness-evolution loops now run).
- [[code-as-harness]] · [[self-improving-agent]] · [[skill-optimization]] · [[dynamic-workflows]] · [[darwin-godel-machine]] · [[agentic-context-engineering]] · [[agent-three-layer-model]]


> [!warning] Contradiction — does harness evolution actually help?
> **This page's claim** (Lin et al., [[agentic-harness-engineering-lin-2026]]): automatic harness evolution improves agent performance.
> **Counter-claim** ([[rethinking-evaluation-harness-evolution-wang-2026]], AI2/UW 2026): harness evolution *is itself a search procedure* and must be compared against test-time-scaling baselines at **matched feedback and inference budgets**. Instantiating it as **AHE with the explore agent disabled** on Terminal-Bench 2.1, evolved harnesses score **67.4** — *below* the static initial harness at **68.2** — while plain parallel sampling reaches **72.3**. Damage is worst on the strongest model (GPT-5.4: 75.3 → 69.7), and gains transfer to held-out tasks at only +0.6. Diagnosis: edits "memorize fixes rather than distilling strategies".
> **Unresolved.** The authors themselves caveat (§5.2) that the negative result may be Terminal-Bench-specific — scores are already high and the benchmark may simply not be harness-sensitive. Both results stand; the open question is whether reported harness-evolution gains survive a matched-budget search baseline.
>
> **Update 2026-09-30.** Eight new harness and self-improvement papers, and only one — [[self-organizing-agent-teams-learn-to-reason-together-pappu-2026|SAT]] — runs a compute-matched control; it wins on math (+8.0) but not on knowledge tasks. [[self-improvement-via-fast-tree-search-fu-2026|SIFT]]'s search without its judge gained nothing on Terminal-Bench 2.1, which fits the matched-budget objection. [[rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026|RRSI]] bears on the *transfer* half: run by a third party from a shared baseline, AHE's evolved harness ended **below** that baseline out of distribution (39.2 vs 39.7), while RRSI's regularized search reached 43.6. That is direct evidence against the claim above that AHE's harness transfers. The matched-compute question stays open.

## References

**Surveys & reviews:**
- [[code-as-agent-harness-ning-2026]] — the code-as-harness survey; §3.5 is the harness-evolution chapter.
- [[agent-harness-survey-meng-2026]] — dedicated *Agent Harness* survey (Meng et al.; ingested abstract-only — the preprints.org PDF is CDN-blocked in this sandbox).
- [[externalization-in-llm-agents-zhou-2026]] — unified review of memory / skills / protocols / harness engineering (Zhou et al.).

**Methods:**
- [[agentic-harness-engineering-lin-2026]] — names + operationalizes AHE (the namesake; telemetry-driven evolution).
- [[self-harness-harnesses-that-improve-themselves-zhang-2026]] — Self-Harness: a fixed LLM self-improves its harness (Weakness Mining → Proposal → Validation).
- [[meta-harness-lee-2026]] (program search) · [[evolving-excellence-automated-optimization-brookes-2025]] (Artemis, evolutionary) · [[autoharness-lou-2026]] (self-synthesis) · [[adapting-the-interface-not-the-model-xu-2026]] (LIFE-HARNESS, runtime adaptation) · [[retrospective-harness-optimization-pan-2026]] (RHO, retrospective) · [[scaling-laws-agent-harnesses-effective-feedback-compute-zhang-2026]] (EFC scaling) · [[harness-1-state-externalizing-search-agents-jiang-2026]] (state externalization) · [[harness-updating-is-not-harness-benefit-lin-2026]] (updating vs. benefit) · [[natural-language-agent-harnesses-pan-2026]] (NL harnesses)

**Evaluation & attribution:**
- [[stop-comparing-llm-agents-without-disclosing-the-harness-zhang-2026]] — why agent scores are meaningless without the harness; quantifies scaffold-only variance.
- [[terminal-bench-benchmarking-agents-cli-merrill-2026]] — the (harness × model) benchmark this field is measured on. See [[harness-vs-model-attribution]].

**External (not yet ingested):**
- `awesome-harness-engineering` — https://github.com/ai-boost/awesome-harness-engineering

## Related 2026 sources

Surfaced via newsletter ingests; see [[index]].

- [[harness-handbook-wang-2026]] — behavior localization as the harness bottleneck; L1–L3 behavior-centric handbook
- [[nvidia-oo-agents-furgale-2026]] — an agent *is* a Python object; a 6-agent ARC-AGI-3 system compressed to one agent + a 50-line skill (6.4× harness effect)
- [[harness-r1-learning-to-edit-runtime-harnesses-shao-2026]] — a 9B *harness engineer* trained with GRPO edits a frozen target's runtime; 44.3 → 53.6, and +8.9 pp transfer from 10 failures to 1,270 held-out tasks where a 397B prompted editor scores **−4.3**. Its lifecycle ablation independently reproduces AHE's shape: the value is in pre-action (−3.9) and post-feedback (−3.3) hooks, not context construction (−0.9)
- [[model-or-harness-interaction-centric-taxonomy-raj-2026]] — the missing vocabulary: every failure written as an edge between two components plus a fault side, so the same symptom maps to different repairs. 41 role-specific modes, judge κ = 0.76
- [[evo-bench-can-language-models-improve-agent-harness-huang-2026]] — can a model improve its own harness? Up to +16.6 — but overwhelmingly a Search effect (+32.8), with Office flat and every configuration run once against a 2.2-point revision spread
- [[harness-if-instruction-following-across-instruction-surfaces-huang-2026]] — instruction following across the five configurable surfaces, with an Against-Prior metric that strips out compliance-by-coincidence
- [[same-task-different-work-weinberger-2026]] — harness choice costs **5–30× per success** at equal success rate, driven by a 12–15× static prefix; prompt effects do **not** transfer across harnesses
- [[llms-know-when-they-know-cao-2026]] — a harness whose stages are metacognitive rather than tool-oriented — monitoring signals gate retry and aggregation
- [[harness-of-harness-multi-day-autonomous-development-yan-2026]] — wraps a **fixed** harness-model pair in a Planner → Developer → QA loop, passing an adjudicated **evidence bundle** — (claim, cited execution record, status) triples split into verified and gap — rather than a transcript. FrontierSWE Dominance 27.33% → 76.00% over nine loops. It *does* carry a budget-controlled arm, unusually: HoH@2 beats three-pass Vanilla on fewer tokens (5.67M vs 6.33M) — but only on one model pair and one benchmark, and with no parallel-sampling control
- [[coral-llm-native-harness-production-recommender-azhar-2026]] — Meta, running against a live recommender: **the human is not an approval gate.** Each cycle's configuration applies *directly*; safety comes from a closed action space and a constrained optimizer that returns the projection onto the feasible set, binding **only** when a proposal would overspend. Engagement up at no extra serving cost on one platform; round-two savings up 44% with engagement unchanged on the other
- [[runtime-independent-persistent-agents-zhao-2026]] — splits an agent into persistent (identity, memory, versioned body) and replaceable (reasoner, harness, device), with a six-phase quiesce–checkpoint–validate–bind–rehydrate–resume handoff. The authors are careful that this shows **mechanical substitutability, not behavioral invariance** — and note harness replacement is currently contract-level only, with Codex the sole bundled live runtime
- [[ai-native-sdlc]] — the process-level framing: what the harness layer means for team structure, review capacity and role definition
- [[co-evolving-harnesses-and-models-on-policy-correction-yu-2026]] — harness evolution lifts Qwen3-Coder-30B-A3B from 29.2% to 78.0%, and changes which fine-tuning recipe helps or hurts
- [[lego-rl-harness-native-reinforcement-learning-coding-agents-du-2026]] — RL through unmodified real harnesses — OpenHands SDK, [[claude-code|Claude Code]], OpenCode — via a proxy at the model API; +5.8 to +9.4 on [[swe-bench-verified|SWE-bench Verified]]
- [[frognano-training-a-4b-coding-agent-via-online-task-synthesis-kim-2026]] — swapping only the harness lifts the untrained 4B base from 8.3% to 37.2% while a strong model scores the same under both
- [[rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026]] — RRSI (Google): regularized harness evolution; smallest in-sample gain, best out-of-distribution (43.6 vs 39.7 baseline)
- [[sol-pi-scaling-auto-research-loops-efficient-agent-harness-liu-2026]] — SoL-Pi (NVIDIA): auto-research for token efficiency; −49% tokens at 94% of the Pi harness's score
- [[harness-zero-harness-distillation-agent-as-harness-ye-2026]] — Harness-Zero: distill an optimized harness into weights; a 9B model goes 23.3→44.3 without the harness
- [[graph-engineering-llm-agents-system-intelligence-feng-2026]]: survey placing harness engineering on a ladder (prompt, context, harness, loop, then "graph engineering" over tasks, agents and state)
- [[harness-as-a-language-minimalist-agent-framework-li-2026]] — JAZ (MIT): one `invoke` primitive, history as a REPL variable; prompt-only beats Letta on far recall (69.9 vs 61.8) and ACE on AppWorld (74.2 vs 69.9)
- [[harness-learning-generalizable-test-time-adaptation-zhang-2026]] — RL-trained 4B proposer edits harness code; 0.32→0.62 on unseen Reasoning Gym families, transfers HotpotQA→MuSiQue/2Wiki
- [[hermes-harness-engineering-dev-primitives-jin-2026]] — HERMES: a resident LLM per repo component; +12.4 pp over matched SWE harnesses, Codex 6.5→31.0 on SWE Refactor Bench
- [[object-oriented-harness-li-2026]] — OO-Harness: evolve a subclass hierarchy plus router instead of one global harness; beats Meta-Harness and AHE, near-tied with AAH
- [[reharness-recurrent-harness-agentic-continual-learning-xiao-2026]] — ReHarness: backward revision of retrieved reflections under a strict stream; 0.240 normalized gain vs 0.168 for raw context
- [[longharness-stateful-evidence-management-huang-2026]] — LongHarness: evidence–conclusion coevolution over 100M-token corpora; +12.0 over Claude Code (V1), +18.9 over Codex (V2), single runs
- [[veriharness-scaling-agentic-verification-zhang-2026]] — VeriHarness: same-model verifier harness (disagreement resolver + consensus challenger); +6.2/+6.4 over a single rollout from a 10-rollout pool
- [[jevagentharness-decision-models-share-control-zhu-2026]] — JevAgentHarness: delegate multiple-choice harness decisions to a System One model behind fitted thresholds; −14.2% cost with no task lost
- [[cost-efficient-agent-harnesses-park-2026]] — Agency (Berkeley): ptrace-based interposition under unmodified Claude Code/Codex; five cost techniques cut cost to 0.77× baseline at 0.97× accuracy
- [[longcapharness-zhang-2026]] — LongCapHarness: a GPT-5.6-Sol harnessing agent builds reusable capability harnesses for small executors; ~$541 development vs. ~$3,696 to train NExtLong
- [[intelligence-as-a-resource-krier-2026]] — Krier essay: revives Drexler's CAIS / agoric open systems; intelligence as a resource delivered as task-bounded services, not a singleton agent
- [[harnesstax-coding-agent-harness-cost-pan-2026]] — HarnessTax: 8 models × Claude Code / Codex CLI / Pi; harness barely moves success but changes cost up to 5.1×, mostly from re-sent context
- [[freehand-bitter-lesson-agent-harnesses-zeng-2026]] — Freehand: shell + self-managed memory + a meter beats first-party harnesses in all 11 settings (+5.1 pp at 45% lower cost)
- [[coding-agents-over-edit-delta-residue-goel-2026]] — Delta Residue Attribution: most extra agent-patch lines are tests/docs; ~11% of agent code units are unneeded, and 89% of those change behaviour
- [[seagym-self-evolving-agents-zheng-2026]] — SEAGym: RL-style evaluation environment for harness-updating agents; AHE alone improves validation, ID and OOD (40.0 → 57.1 val)
- [[exo-self-improving-systems-runtime-krentsel-2026]] — Exo: the agent edits its own harness at runtime as an ordinary action; 12–53% lower model cost on an open-world game vs. Codex and Pi
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: 24 vision/robotics tasks where agents improve both solution and own harness; self-improvement works in 85% of runs, Opus 5.5 leads (91.6)
- [[memrsi-self-improving-memory-agents-liu-2026]] — MemRSI: RL-trained memory manager that revises its own harness (schema, reward, optimization); +8.6 points over the strongest baseline
- [[harness-evolution-hits-a-ceiling-tian-2026]] — Harness evolution plateaus on content failures (F4) that the proposer cannot see; failure analysis decides when weight training should begin
- [[harness-delta-attribution-ding-2026]] — Harness-Delta Attribution: overfitting explains 54% and test-time scaling 14% of harness-evolution search-set gains on average
- [[science-of-autonomous-research-mars-jiang-2026]] — MARS framework (Meta): continual learning, idea diversity and multiagent speedup measured against matched-compute IID baselines; gains are non-monotonic in compute
- [[demystifying-autoresearch-harness-mlevolver-tam-2026]] — Autoresearch harness ablation: per-attempt context folding beats recency truncation; skill-library deletion adds most (+4.1%)
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: LLM researcher co-evolves a target agent's weights and harness in 24 h on 4 GPUs; harness edits help coding, training does not
- [[computewise-gpu-waste-research-agents-pakhomov-2026]] — ComputeWise: research agents spend only 52% of held GPU time on needed work; one run in four takes ≥2× the reference schedule
- [[waiting-for-godel-self-improving-editors-surina-2026]] — Editor-advantage test (target fixed, editor swapped): self-modification raises task reward, but evolved editors are not reliably better editors
- [[harnesses-compositional-generalizers-zhang-2026]] — Neurosymbolic RLM harnesses keep each LM call locally in-distribution and learn decompositions that transfer across length and domain
- [[shellbench-models-or-harness-koc-2026]] — ShellBench: 100 everyday tasks, 84,600 attempts across 19 models and five harnesses; the model matters far more than the harness except among top models
- [[ps-harness-coding-agents-prompt-scientists-badhe-2026]] — budget, length and validation limits enforced by the environment stop a coding agent from copying training PII into prompts (PUPA zero-leakage at budget 250: 98% vs 78% unconstrained).
- [[activation-contexts-harness-model-co-design-ngom-2026]] — gives the harness a second channel into a frozen model: trained vectors instead of text tokens.
- [[harness-design-long-running-apps-rajasekaran-2026]] — planner, builder and evaluator agents turn one sentence into an app; same prompt, $9 single agent vs $200 harness

## Lineage sources

- [[harness-engineering-self-improvement-weng-2026]] — Lilian Weng's survey (2026-07-04): harness definition, design patterns, harness optimization as the path to RSI
- [[gepa]] — prompt-level evolutionary search, later reused for harnesses
- [[claude-code-mods-docs-2026]] — a product harness exposing its system prompt, compaction and per-request model and effort as hook points
- [[harness2-recursive-agent-harnessing-xu-2026]] — Harness² (Google Research): online [[recursive-agent-harnessing]] with no ground truth. Propose–Probe–Compose edits eight file components, and a library of evidence-backed lessons guides later tasks. Up to +11.5 on WorkBuddy, +11.8 pts on LAB.

## Newer evidence (2026-11-10 sweep)

- A separate low-cost critic beats completion-time self-checking: +5.9 to +9.5 points on Terminal-Bench at 1.13–1.25× cost. ([[rethinking-verification-in-agent-harnesses-zhang-2026]])
- Guarded decision reuse, and the "Substitution Paradox": a selector saves compute only if it removes more reasoning than it adds. ([[harnessmm-recursive-self-improvement-harness-token-efficiency-jiang-2026]])
- Survey framing of a work agent as model + harness + workspace + verified outcome; adds harness tax and agentic ROI. ([[work-agents-systems-capabilities-and-optimization-xu-2026]])

## Newer evidence (2026-12-16)

- **How much evolved-harness gain is real?** Harness-Delta Attribution splits search-set gains into overfitting, test-time scaling and the remainder: across 21 settings with significant gains, overfitting explains 54% and test-time scaling 14% on average, and Meta-Harness's 100% ALFWorld search-set success is 98% overfitting. ([[harness-delta-attribution-ding-2026]])
- **The loop stalls on what the proposer cannot see.** Harness evolution lifts held-out scores 0.16 → 0.30 (Qwen3.5-4B) and 0.32 → 0.44 (9B), carried by capability-granting parts (state ledger, lessons file, invented tools), but leaves content failures in place; enforcement parts are within noise. ([[harness-evolution-hits-a-ceiling-tian-2026]]) Moving the optimizer into the running agent is one alternative ([[exo-self-improving-systems-runtime-krentsel-2026]]).
- **Harness tax.** For a fixed model, success rates are statistically similar in 36 of 72 harness comparisons while cost differs by up to 5.1× ([[harnesstax-coding-agent-harness-cost-pan-2026]]); a minimal shell-plus-memory harness beats first-party harnesses in all 11 settings by +5.1 pp at 45% lower cost ([[freehand-bitter-lesson-agent-harnesses-zeng-2026]]); across 19 models the model matters far more than the harness, and about equally only among top models ([[shellbench-models-or-harness-koc-2026]]).
