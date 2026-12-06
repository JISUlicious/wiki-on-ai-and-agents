---
title: LeJEPA
type: entity
created: 2026-12-06
updated: 2026-12-06
sources:
  - lejepa-balestriero-2025.md
status: complete
importance: high
tags:
  - model
family: jepa
developer: [[randall-balestriero]]
predecessor: [[i-jepa]]
successors:
  - [[levjepa]]
  - [[levljepa]]
parameters: tested up to ViT-g 1.8B (loss only); ImageNet results to ViT-H/14
release_date: 2025-11-11
---

# LeJEPA

**LeJEPA (Latent-Euclidean JEPA)** is a [[jepa|JEPA]] training recipe from [[randall-balestriero|Balestriero]] and [[yann-lecun|LeCun]], released with models ([[lejepa-balestriero-2025]]). It replaces every anti-collapse heuristic with one theory-backed term, [[sigreg|SIGReg]]. SIGReg pushes the embeddings toward an isotropic Gaussian, which the paper proves minimises the worst-case risk of a downstream probe.

## Design

- The loss is `(1−λ)·prediction + λ·SIGReg`, with a single hyperparameter λ = 0.05.
- Each view predicts the mean of the global-view embeddings.
- There is no EMA teacher, stop-gradient, predictor network or register tokens.
- The authors claim about 50 lines of code.

## Results

- ImageNet linear probe: 77.1 with ViT-L and 78.5 with ConvNeXtV2-H, after 100 epochs. The abstract claims 79 for ViT-H/14 but gives no table for it.
- It trains stably across more than 60 architectures.
- Training loss predicts downstream accuracy (ρ ≈ 0.85, rising to about 0.99 when scaled), which allows model selection without labels.
- In-domain pretraining on Galaxy10 beats DINOv2 and DINOv3 transfer.

## Lineage

LeJEPA comes from the same group as [[i-jepa]] (FAIR and LeCun) but drops I-JEPA's EMA teacher and predictor. Its successors apply SIGReg to new settings:

- [[levjepa]]: video.
- [[levljepa]]: vision–language.

It also underlies the 2026 [[platonic-representation-hypothesis-jepas-balestriero-2026|platonic-representation paper]]. See [[jepa-model-lineage]].

## References

- [[lejepa-balestriero-2025]]
