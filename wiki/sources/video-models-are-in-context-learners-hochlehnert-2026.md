---
title: "Video Models Are In-Context Learners"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - video-models-are-in-context-learners-hochlehnert-2026.md
arxiv_id: "2611.40122"
year: 2026
authors:
  - Andreas Hochlehnert
  - Thaddäus Wiedemer
  - Paul Hayes
  - Thomas Kipf
  - Been Kim
  - Robert Geirhos
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Video Models Are In-Context Learners

**Andreas Hochlehnert, Thaddäus Wiedemer, Robert Geirhos** (joint leads) et al. ([[deepmind|Google DeepMind]]) — [arXiv:2611.40122](https://arxiv.org/abs/2611.40122), cs.CV, 29 Nov 2026.

## Summary

The paper argues that generative video models are following the GPT-1 → GPT-2 → GPT-3 arc (fine-tuning → zero-shot → few-shot) and have now reached the "GPT-3 moment". Off-the-shelf **Gemini Omni 1.1** and **Seedance 2.5**, with no weight updates, adapters or architecture changes, use input–output examples placed in their multimodal context (as reference images/videos) to lower error on vision and visual-reasoning tasks. ICL here follows Lampinen et al.: adaptation to properties within a context that yields lower loss. The text prompt describing the task is identical across shot counts, so any gain at k ≥ 1 is attributable to the examples.

## Key points

- **Controlled task.** "Chromatic scramble v1" (swap, invert and cyclically shift RGB channels) is built from scratch to rule out training-data familiarity. Zero-shot Omni 1.1 does no better than leaving the input unchanged; a power-law fit over shots gives **−5.9% error per doubling of shots** (R² = 0.86, p < 0.001).
- **Prompt formats.** Tested over 30+ spatiotemporal layouts (examples as separate files, spatial grid, temporal sequence) and four interaction modes (edit, inpaint, extend, generate). One shot lowers error in **31 of 32** image-to-image configurations; separate files usually work best, packing several examples into one grid works worst.
- **Vision tasks.** Surface normals, depth, human pose and one-shot video object segmentation: examples substantially cut error for both models on three of four (smaller effect on depth). When examples mainly fix output conventions (colormaps, skeleton topology), one shot gives most of the gain.
- **Reasoning tasks.** Mazes, physical simulation (VPCT), VBVR-Pro (50 rule-based tasks) and 1D cellular automata: gains are less consistent. VBVR-Pro improves only slightly; several tasks show U-shaped curves with best error at 2–3 shots, where the model starts mixing elements from different examples.
- **Model comparison.** Omni 1.1 is the stronger in-context learner overall; Seedance 2.5 often starts near the no-op baseline at zero shots.
- **Super-additivity with best-of-N.** Oracle best-of-N sampling lowers error with more attempts, and the slope gets steeper with more shots: in-context examples make inference-time sampling more effective.
- **Caveat.** Video ICL does not yet match bespoke models trained or fine-tuned for these tasks.

## Concepts & entities

- [[in-context-learning]], [[few-shot-learning]], [[zero-shot-learning]] — the capability under test, now in pixel space.
- [[test-time-compute]] — best-of-N sampling combined with ICL.
- [[emergent-abilities]] — framing of ICL as a developmental stage shared across modalities.
- [[world-model]] — video generators as general visual models.
- [[gpt-1]], [[gpt-2]], [[gpt-3]] — the NLP arc the paper maps onto vision.
- [[deepmind]] — affiliation.

## References

- [arXiv:2611.40122](https://arxiv.org/abs/2611.40122) · project page: video-in-context-learning.github.io
- Brown et al., *Language Models are Few-Shot Learners* (GPT-3, 2020); Wiedemer et al. on video models as zero-shot learners and reasoners; Lampinen et al. on defining ICL.
