---
title: "Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture (I-JEPA)"
type: source
created: 2026-12-06
updated: 2026-12-06
sources:
  - i-jepa-assran-2023.md
status: complete
importance: high
arxiv_id: "2301.08243"
venue: CVPR 2023
year: 2023
authors:
  - [[mahmoud-assran]]
  - Quentin Duval
  - Ishan Misra
  - Piotr Bojanowski
  - Pascal Vincent
  - Michael Rabbat
  - [[yann-lecun]]
  - Nicolas Ballas
first_author: [[mahmoud-assran]]
introduces:
  - [[i-jepa]]
tags:
  - 2023
  - paper
---

# I-JEPA (Assran et al., 2023)

**Source**: `sources/i-jepa-assran-2023.md`. [arXiv:2301.08243](https://arxiv.org/abs/2301.08243), v3 dated 2023-04-13. The venue is CVPR 2023, taken from how [[v-jepa-bardes-2024|V-JEPA]] cites it; the paper text does not state one.
**Authors**: [[mahmoud-assran|Mahmoud Assran]], Quentin Duval, Ishan Misra, Piotr Bojanowski, Pascal Vincent, Michael Rabbat, [[yann-lecun|Yann LeCun]] and Nicolas Ballas. Affiliations are Meta AI ([[fair]]), McGill, Mila and NYU.

## Summary

I-JEPA is the first large-scale implementation of [[jepa|LeCun's JEPA proposal]], and the model is [[i-jepa]]. The paper starts from two families of self-supervised learning:

- **Invariance methods** such as DINO, iBOT and SimCLR learn semantic features but rely on hand-crafted augmentations of each view.
- **Masked reconstruction** methods such as MAE and BEiT use no such priors, but their features are low-level and weak under linear probing.

I-JEPA keeps the low-prior setup of masked reconstruction but changes the target. From one large context block of an image, it predicts the **representations** of four target blocks, not their pixels.

It uses three ViTs:

- a context encoder,
- an EMA target encoder,
- a narrow predictor that takes positional mask tokens.

The loss is the L2 distance in latent space. The method uses a single view per image, no augmentations, no negatives and no `[cls]` token.

## Key points

- **Masking recipe.** Four target blocks, each covering 15–20% of the image, are cut from the *target encoder's output*. The context block covers 85–100% of the image, minus the target blocks. Most of the method's quality comes from this recipe:
  - Multi-block masking scores 54.2 on IN-1%, against 20.2 for a single block and 17.6 for random masking.
  - Masking the target encoder's output instead of its input scores 67.3 vs 56.1.
  - Representation targets beat pixel targets 66.9 vs 40.7.
- **Collapse avoidance** is heuristic. It relies on an EMA target encoder (momentum 0.996→1.0) and an asymmetric predictor, with no theory to support it.
- **ImageNet linear probe**:

  | Model | Top-1 |
  |---|---|
  | I-JEPA ViT-B/16 | 72.9 |
  | I-JEPA ViT-L/16 | 77.5 |
  | I-JEPA ViT-H/14 | 79.3 |
  | I-JEPA ViT-H/16 at 448 px | **81.1** |
  | MAE ViT-H/14 | 77.2 |
  | data2vec ViT-L | 77.3 |
  | iBOT ViT-L (uses view augmentations) | 81.0 |

  I-JEPA ViT-H/16 at 448 px also scores 77.3 on ImageNet-1%.
- **Efficiency.** ViT-H/14 trains in under 1,200 GPU-hours (16 A100s for under 72 hours). The authors call this more than 10× more efficient than MAE at ViT-H/14 and more than 2.5× faster than iBOT at ViT-S/16. Each iteration is about 7% slower than MAE, but training converges in about 5× fewer iterations.
- **Transfer**:
  - It beats DINO on CIFAR-100 (87.5) and Places205 (58.4).
  - It still trails view-invariance methods on iNat18 (47.6 vs 57.3 for iBOT).
  - On low-level tasks it beats invariance methods on Clevr depth (72.4 vs 53.4 for DINO). MAE stays best on Clevr counting.
- **Scaling.** ImageNet-22K and ViT-G/16 help semantic tasks. The larger patches hurt local tasks.
- **Caveats.** The comparisons mix epochs (I-JEPA at 300 vs MAE at 1,600) and architectures. On IN-1%, each method is allowed to pick fine-tuning or linear probing, whichever scores higher.

## Entities mentioned

- [[i-jepa]]: the model.
- [[fair]] / [[meta]]: the lab.
- [[yann-lecun]] and [[mahmoud-assran]]: authors.
- [[vit]]: the backbone.

## Concepts discussed

- [[jepa]]: the architecture this paper instantiates for images.
- [[masked-language-modeling]]: the masked-prediction family. Here the targets are latent, not tokens.

## Notable quotes

> "Predicting in representation space significantly reduces the total computation needed" (§1)

## References

_Original source: `sources/i-jepa-assran-2023.md`_
