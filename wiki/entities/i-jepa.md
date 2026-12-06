---
title: I-JEPA
type: entity
created: 2026-12-06
updated: 2026-12-06
sources:
  - i-jepa-assran-2023.md
  - v-jepa-bardes-2024.md
  - lejepa-balestriero-2025.md
status: complete
importance: high
tags:
  - model
family: jepa
developer: [[fair]]
successors:
  - [[v-jepa]]
  - [[lejepa]]
parameters: ViT-B/16 to ViT-G/16 (ViT-H about 630M)
release_date: 2023-01-19
---

# I-JEPA

**I-JEPA (Image-based Joint-Embedding Predictive Architecture)** was [[meta|Meta]] [[fair|FAIR]]'s first large-scale [[jepa|JEPA]]. It was trained on ImageNet ([[i-jepa-assran-2023]]).

## Design

- A context encoder sees one large image block, covering 85–100% of the image.
- A narrow ViT predictor fills in positional mask tokens to predict the **EMA target encoder's representations** of four target blocks, each covering 15–20% of the image.
- The loss is L2 in latent space.
- There are no augmentations, negatives or pixel targets.

## Results

- 81.1 ImageNet linear probe with ViT-H/16 at 448 px.
- Under 1,200 GPU-hours for ViT-H/14.
- It matches iBOT without view augmentations.
- It beats invariance methods on low-level tasks such as depth.
- It trails them on fine-grained transfer such as iNat.

## Lineage

I-JEPA is the first JEPA after [[yann-lecun|LeCun]]'s 2022 proposal. It inherits the EMA teacher from BYOL and DINO, and the idea of a target encoder from data2vec.

[[v-jepa]] carried the recipe over to video:

| Choice | I-JEPA | V-JEPA |
|---|---|---|
| Loss | L2 | L1 |
| Masking | 2D blocks | 3D tubes |
| Evaluation | Linear probe | Attentive probe |

[[lejepa]] later removed the EMA teacher and predictor it relies on, and used I-JEPA as its main baseline. See [[jepa-model-lineage]].

## References

- [[i-jepa-assran-2023]]
