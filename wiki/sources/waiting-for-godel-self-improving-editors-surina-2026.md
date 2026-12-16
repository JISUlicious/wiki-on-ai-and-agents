---
title: "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - waiting-for-godel-self-improving-editors-surina-2026.md
arxiv_id: "2612.06167"
year: 2026
authors:
  - Anja Surina
  - Thomas Foster
  - Louis Kirsch
  - Edward Hughes
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Waiting for Gödel: Do Self-Improving Agents Improve at Improving?

**Anja Surina, Thomas Foster, Louis Kirsch, Edward Hughes** (Inherent Laboratories; Surina also EPFL) — [arXiv:2612.06167](https://arxiv.org/abs/2612.06167), cs.AI, 3 Dec 2026.

## Summary

[[recursive-self-improvement|Recursive self-improvement]] (RSI) means that improvements also make a system better at producing further improvements. The paper argues that looking for accelerating benchmark scores is the wrong test. Each self-edit changes both the agent doing the next edit (the **editor**) and the agent being edited (the **target**). Shrinking headroom can hide a better improver, and easier targets or a rescaled metric can produce acceleration without one.

The proposed measurement holds the target fixed and swaps the editor. **Editor advantage** is the difference in post-edit reward when two editors edit the same target under the same budget and the same evaluation history. Applied to harness self-modification (weights frozen) across five models and three benchmarks, the result is mostly negative: self-modification raises task reward for every model, but evolved editors are not reliably better editors than the initial one. They mainly use fewer tokens per edit.

## Key points

- **Notation.** g(B; A) = r(B^[A]) − r(B) is the gain when editor A edits target B. The trajectory test asks whether g(A_{n+1}; A_{n+1}) > g(A_n; A_n), which confounds editor and target. A monotone rescaling of reward can turn acceleration into deceleration.
- **Agent generation selects for editing ability.** Parent selection is weighted by both task reward and editor advantage (the child edits a fresh copy of its parent; e = r(parent edited by child) − r(child)). Archive design adapted from Hyperagents (DGM-H).
- **Multi-target editor swap.** The evolved editor A_k (highest mean descendant reward) and the initial A_0 each edit m = 3 shared targets spanning the run's reward range, 3 independent edits per target.
- **Setup.** Benchmarks: Polyglot (Aider), [[terminal-bench|Terminal-Bench]] 2.0, ARC-AGI-3 (ARC-Interactive corpus), each split train/validation; editors see full train trajectories but only mean validation reward. Models: Kimi-K3, Kimi-K3.1-Pro, GLM-5.3-Flash (each as both meta and task agent), plus [[claude-sonnet-5-5|Claude Sonnet 5.5]] and [[claude-opus-5-5|Claude Opus 5.5]] as meta agent only, with GLM-5.3-Flash as task agent.
- **All models improve on validation.** Stronger models start and end higher. With the task model fixed to GLM-5.3-Flash, Opus 5.5 reaches the highest final reward, then Sonnet 5.5, then GLM-5.3-Flash as editor.
- **Editing ability barely moves.** Mean editor advantage is positive in most configurations but not uniformly distinguishable from zero. Both editors tend to lift low-reward targets and can degrade strong ones.
- **Efficiency, not quality.** Evolved repos add log analysers, editing guidelines, lineage reconstruction, regression checks, patch validation and separate reviewers. They mostly cut generated tokens per edit, without consistently raising the gain per edit.
- **Hyperagents ablation revisited.** Rerunning Hyperagents vs. its fixed-editor ablation (paper review + robotics reward design) reproduces the large gap with the original prompt. Adding one sentence giving the path to previous agents' evaluation results narrows it substantially; also stating the self-improvement objective closes it.
- **Interpretation.** Stronger base models change *which* interventions an editor picks; evolved harnesses mostly codify routines a capable initial agent already performs. Proposed next steps: curricula at the capability edge, and letting agents modify weights (model-directed training, [[weight-space-programming]]).

## Concepts & entities

- [[harness-evolution]] — tests whether evolved harness editors are better editors.
- [[recursive-self-improvement]], [[self-improving-agent]] — the phenomenon being measured.
- [[godel-machine]], [[darwin-godel-machine]] — lineage of self-modifying agents; Hyperagents extends DGM.
- [[agentic-harness-engineering]], [[recursive-agent-harnessing]] — harness-level self-modification; [[harness2]] cited as related work.
- [[terminal-bench]], [[aider]] (Polyglot) — benchmarks.
- [[claude-opus-5-5]], [[claude-sonnet-5-5]], [[anthropic]] — editor models.
- [[weight-space-programming]] — proposed extension beyond harness edits.
- [[jurgen-schmidhuber]] — Gödel machine and the 1987 meta-learning framing.

## References

- [arXiv:2612.06167](https://arxiv.org/abs/2612.06167)
- Zhang et al. (2026c), *Hyperagents*; Zhang et al. (2026b), *Darwin Gödel Machine*; Wang et al. (2026), *Huxley–Gödel Machine*.
- Zelikman et al. (2024), STOP; Fernando et al. (2024), Promptbreeder; Schmidhuber (2003), Gödel machines.
