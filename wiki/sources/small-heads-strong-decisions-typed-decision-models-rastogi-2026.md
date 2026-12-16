---
title: "Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - small-heads-strong-decisions-typed-decision-models-rastogi-2026.md
arxiv_id: "2611.15592"
year: 2026
authors:
  - Ritvik Rastogi
  - Elvis Saravia
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models

**Ritvik Rastogi, Elvis Saravia** (DAIR.AI) — [arXiv:2611.15592](https://arxiv.org/abs/2611.15592), cs.AI, v5 1 Dec 2026. Code: github.com/Ritvik19/DecideAnything.

## Summary

[[typesafe-ai|TypeSafe]]'s [[jev|Jev]] (Sept 2026) defined the [[system-one-model|System One]] category: text or JSON state in, calibrated distributions over typed questions out (noul = yes/no, choice, score). Jev is closed, and the open followers ([[nimble|Nimble]], vLLM Semantic Router's Decision 1.0–3.0, Cloudflare's Clef) each combine a different readout head, backbone, data mix and recipe. So it was unclear which choice matters.

The paper re-implements four published readouts plus a new minimal one and trains all five under one protocol: same backbone, the same 15 public English sources, the same recipe with a per-head learning-rate sweep, same seed. The conclusion is to spend effort on the backbone and keep the head minimal.

## Key points

- **Taxonomy (two axes).** Prompt regime: one prompt per question (Nimble, Decision 1.0–3.0) vs. all questions jointly (Clef). Readout: LM letter readout using the LM-head rows of the answer letters (Nimble, 0 new params), learned letter readout (Decision 3.0, 0.26M), bilinear-MLP over option endpoints (Decision 1.0/2.0, 1.05M), joint schema head (Clef, 27.3M).
- **Cosine head (new).** Cosine similarity between the pooled question and each pooled option, scaled by a learned temperature; 0.53M params at hidden size 1024.
- **Head complexity doesn't matter.** On Qwen3-0.6B all five readouts reach 81.3–82.0% in-domain. The cosine head matches the 27M joint schema head in-domain at half its inference time.
- **One prompt per row is enough.** Joint prompting matches per-question prompting in accuracy, with 1.6× faster inference and 2.5× faster training on one H100. But under causal attention answers depend on question order: 25.8 on the order test of coherence JevBench, and shuffling order in training does not fix it. Proposed fix: a block-isolated mask where questions see the state but not each other.
- **Backbone dominates.** Qwen3-0.6B → Qwen3-4B adds 4 points in-domain and 11 held-out. Base, instruct and thinking checkpoints of the same model tie. Embedding/reranking-tuned checkpoints (including Qwen3-Embedding, trained with the same cosine objective) add nothing in-domain and trail by up to 2.1 points held-out. Gemma 4 and Ministral 3 families also tested.
- **27B model (decide-anything-27b).** Full fine-tune, cosine head, 1.54M training questions: 90.0% on DecideBench, 75.7% on the JevBench hard tier, 65.39 on the Decision Index, 81.5 on coherence JevBench.

## Concepts & entities

- [[system-one-model]], [[jev]], [[typesafe-ai]] — the category and its originator.
- [[nimble]], [[bespoke-labs]] — one of the re-implemented readouts.
- [[jevbench]] — evaluation leaderboard (hard tier and coherence variant).
- [[qwen]], [[gemma]] — backbones studied.
- [[lora]], [[fine-tuning]] — controlled-study adapters vs. 27B full fine-tune.
- [[calibration]] — typed decisions return calibrated probabilities.

## References

- [arXiv:2611.15592](https://arxiv.org/abs/2611.15592)
- Almeida, *Introducing System One models & Jev*, TypeSafe blog (Sept 2026).
- Liu et al., *Decision 1.0: Towards open decision foundation models*, vLLM Semantic Router (2026); Cloudflare, *Clef* (Oct 2026).
