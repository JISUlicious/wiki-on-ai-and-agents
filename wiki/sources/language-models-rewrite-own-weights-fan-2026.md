---
title: "Language Models Can Rewrite Their Own Weights"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - language-models-rewrite-own-weights-fan-2026.md
arxiv_id: "2611.21885"
year: 2026
authors:
  - Jiajun Fan
  - Neil He
  - Changyi Yang
  - Andy Mao
  - Xi Zhu
  - Chaoran Cheng
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Language Models Can Rewrite Their Own Weights

**Jiajun Fan** and 10 co-authors, led by **Ge Liu** ([[uiuc]]), with authors from [[cmu]], Rutgers, [[princeton-university]], [[stanford-university]] and Yale — [arXiv:2611.21885](https://arxiv.org/abs/2611.21885), cs.AI, v3 2 Dec 2026 (v1 dated 19 Nov 2026).

## Summary

The paper calls its method **self-rewriting**: a language model edits its own weights by reasoning, with no gradients, no optimizer and no stronger model in the loop. It extends [[weight-space-programming-takehi-2026]], where a frontier model edited a much smaller model's weights and named self-editing as future work.

In a session, the model (Qwen3.5-27B with thinking on) gets its own weights, its graded answers on practice problems, and a sandbox. It has 200 Python code runs that can load a weight matrix as numbers and write new values, and 20 forward passes that can either read its own hidden states on texts it picks or run a paired test of base vs. edited model on the same problems and seeds. It diagnoses a failure, edits the weights behind it, tests, and decides whether to submit. The edit stays in the weights, so unlike [[test-time-compute]] it costs nothing per answer, and unlike training it uses only forward passes. The largest gains came from sessions of a few hours on one GPU.

## Key points

- **Self-improvement.** The 27B model's own edit raises accuracy from **57.2% to 63.8%** (+6.6 points) on 490 held-out math problems (eight answers each), in a paired test fixed in advance. A second session's edit reaches 61.3%. Both are significant (p < 10⁻⁵).
- **Failure it fixed: thinking loops.** The base model often repeats one sentence until it hits the 16,384-token limit. The model compared hidden states of answers that ran out vs. finished, found an "excessive generation" direction (e.g. at layer 56) and removed it from output projections, which is a form of direction ablation. The share of answers cut at the limit fell from 33.6% to 26.1%.
- **Second protocol.** The framework checks each edit once on reserved practice problems the session cannot see; the model then submits or withdraws. Over eight consecutive sessions the in-use model's accuracy only rose. Five of the eight sessions withdrew and left the model unchanged.
- **Self-repair.** Eight rows of one MLP output matrix (layer 30 of 64) in a copy are overwritten with noise, and the model is told only that "some values are corrupted". The 27B model finds the corrupted matrix and clips it, without reading its own undamaged weights. Math accuracy goes from 0.0% to 33.0% on 200 held-out problems (base 58.5%).
- **Transfer to images.** The repair was found on text alone, yet it restores the copy on six image benchmarks from 7.3% to 70.2% (83% of the base model's 84.3%), and on ScreenSpot-v2 from 0% to 89% (base 93%).
- **Emerges with scale.** Same task and tools for Qwen3.5 2B, 4B, 9B, 27B. The 2B model says it is "a text model without actual neural network weights" and makes no edit. The 4B and 9B models add random noise and break themselves. Only the 27B model reads its hidden states, edits where it measured a difference, and keeps what its tests support.
- **Data hygiene.** Practice set: 3,000 DeepScaleR problems with overlaps to MATH-500, AIME 2024/25, HMMT Feb 2025, AMC 2023, OlympiadBench and GPQA-Diamond removed; 1,000 more held out from every session.
- **Positioning.** Compared with prompt/agent-code rewriting, training on own outputs, inference-time self-refinement, model editing, researcher-chosen direction ablation and stronger-model weight editing, self-rewriting is the only route that changes weights, needs no training, is chosen by the model, looks inside itself and adds no per-input cost. Unlike the [[godel-machine]], which rewrites itself after a proof, the model uses paired empirical tests.
- **Claims to read with care.** The framing ("Welcome to the Era of Self-Rewriting", training/inference split as "a limit of our tools") is strong. The evidence is one model family, math reasoning, mostly one failure type (loops), and two significant edits out of the sessions run.

## Concepts & entities

- [[weight-space-programming]] — the line of work this extends; see [[weight-space-programming-takehi-2026]], [[interpretable-weight-space-programming-mehta-2026]].
- [[recursive-self-improvement]], [[self-improving-agent]] — the paper presents self-rewriting as a step toward RSI.
- [[godel-machine]] — proof-based self-rewriting, contrasted with test-based edits.
- [[steering-vectors]], [[representation-engineering]], [[activation-engineering]] — many of the 27B edits are direction removals of this kind, but written into weights.
- [[emergent-abilities]] — the ability appears only at 27B in this family.
- [[test-time-compute]] — contrasted: gains are paid once, not per answer.
- [[gated-deltanet]] — Qwen3.5 layers mix Gated DeltaNet linear attention with full attention.
- [[qwen]] — model family used; [[uiuc]], [[cmu]], [[princeton-university]], [[stanford-university]] — affiliations.

## References

- [arXiv:2611.21885](https://arxiv.org/abs/2611.21885)
- Takehi, Teoh, Zhang, Khattab, *Sparks of Weight-Space Programming* (2026) — [[weight-space-programming-takehi-2026]].
- Qwen Team, *Qwen3.5: Towards Native Multimodal Agents* (Feb 2026).
- Schmidhuber, Gödel machines.
