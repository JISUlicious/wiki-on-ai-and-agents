---
title: "LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics"
type: source
created: 2026-12-06
updated: 2026-12-06
sources:
  - lejepa-balestriero-2025.md
status: complete
importance: high
arxiv_id: "2511.08544"
year: 2025
authors:
  - [[randall-balestriero]]
  - [[yann-lecun]]
first_author: [[randall-balestriero]]
introduces:
  - [[lejepa]]
  - [[sigreg]]
tags:
  - 2025
  - paper
---

# LeJEPA (Balestriero & LeCun, 2025)

**Source**: `sources/lejepa-balestriero-2025.md`. [arXiv:2511.08544](https://arxiv.org/abs/2511.08544), v3 dated 2025-11-14. It is a preprint, and code is linked from the abstract.
**Authors**: [[randall-balestriero|Randall Balestriero]] (Brown University and Meta-FAIR) and [[yann-lecun|Yann LeCun]] (NYU and Meta-FAIR), credited as equal contributors. "LeJEPA" stands for Latent-Euclidean JEPA.

## Summary

The paper argues that the anti-collapse machinery of [[jepa|JEPAs]] and other self-supervised methods is a "game of Whac-A-Mole". It lists stop-gradient, EMA teachers, predictors, negatives, whitening, schedulers and register tokens, and aims to replace all of them with one regularizer grounded in theory.

- **Theory.** At a fixed total variance, an **isotropic Gaussian** embedding distribution minimises the worst-case downstream risk of the probe.
  - For linear probes, isotropy minimises both bias and variance (Lemmas 1–2).
  - For k-NN and kernel probes, the Gaussian uniquely minimises the integrated squared bias, because it minimises Fisher information under a variance constraint (Theorem 1).
- **[[sigreg|SIGReg]]** (Sketched Isotropic Gaussian Regularization) enforces this distribution:
  1. Project the embeddings onto random 1-D directions, resampled every step.
  2. Score each projection with the Epps–Pulley characteristic-function test against N(0,1).
  3. Average the scores over directions.
- **Why this test.** Epps–Pulley has bounded gradients and curvature (Theorem 4), costs O(N) and works with distributed training via `all_reduce`. Moment-matching tests have no unique solution, which allows shortcuts, and CDF tests need sorting.
- **How many directions.** Theorem 5 says O(K) directions suffice for K embedding dimensions. Because the directions are resampled, even 16 per step work.

The full **[[lejepa]]** loss is `(1−λ)·prediction + λ·SIGReg`, where every view predicts the mean of the global-view embeddings. It uses **one hyperparameter**, λ = 0.05 by default. The authors claim about 50 lines of code.

## Key points

- **Removed heuristics.** No EMA teacher, no stop-gradient, no predictor network and no register tokens. The views are DINO-style multi-crops: 2 global and 6 local.
- **ImageNet-1k frozen linear probe after 100 epochs:**

  | Backbone | Top-1 | Where reported |
  |---|---|---|
  | ViT-L | 77.1 | §6.4 |
  | ConvNeXtV2-H | 78.5 | §6.4 |
  | ViT-H/14 | 79 | Abstract only; no table |

  There is no head-to-head ImageNet comparison with DINOv2 or DINOv3.
- **Stability across architectures**:
  - About 50 timm models under 20M parameters, from 8 families, all score 91.5–95% on ImageNet-10.
  - The paper says LeJEPA trains on more than 60 architectures in total.
  - A 1.8B ViT-g trains with a smooth loss, though only loss is reported for it, not accuracy.
  - No configuration collapsed.
- **Training loss as a model-selection signal.** Loss tracks downstream accuracy with Spearman ρ ≈ 0.85. Scaling the loss by λ^0.4 raises this to about 0.99, so models can be selected without labels.
- **In-domain pretraining.** On Galaxy10, a LeJEPA ResNet-34 trained from scratch beats transfer from DINOv2 and DINOv3 ViT-S. Full fine-tuning scores 83.28 vs 81.60, and frozen features 78.17 vs 71.38.
  - On natural-image small datasets, I-JEPA transfer still wins: Flowers 85.76 vs 82.19, and CIFAR-100 86.93 vs about 70.
- **Against [[i-jepa]] on transfer.** The paper claims LeJEPA "consistently outperforms" I-JEPA. The numbers are mixed: I-JEPA with STOP has the better 1-shot, 10-shot and all-shot averages (80.70 vs 79.48 all-shot). The "3× less training" claim compares epochs only, 100 vs 300.
- **Relation to VICReg.** If the 1-D test checks only the mean and standard deviation, SIGReg reduces to VICReg-style variance–covariance regularization. The authors frame SIGReg as the version that matches the whole distribution.
- **Limitations.**
  - The minibatch gradient has an O(1/N) bias, found negligible in practice.
  - SWA still helps ViTs slightly.
  - Experiments are image-only.
  - The optimality theory covers frozen-probe risk under a fixed-variance constraint, not fine-tuning.

## Entities mentioned

- [[lejepa]]: the method and its released models.
- [[randall-balestriero]], [[yann-lecun]]: authors.
- [[i-jepa]], [[dinov2]]: baselines.
- [[fair]]: affiliation.

## Concepts discussed

- [[sigreg]]: the regularizer this paper introduces.
- [[jepa]]: given a theoretical anti-collapse term.
- [[platonic-representation-hypothesis]]: the authors' 2026 follow-up ([[platonic-representation-hypothesis-jepas-balestriero-2026]]) uses SIGReg-trained JEPAs.

## Notable quotes

> "today's JEPA training is brittle" (§1)

## References

_Original source: `sources/lejepa-balestriero-2025.md`_
