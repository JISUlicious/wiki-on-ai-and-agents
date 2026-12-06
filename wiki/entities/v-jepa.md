---
title: V-JEPA
type: entity
created: 2026-12-06
updated: 2026-12-06
sources:
  - v-jepa-bardes-2024.md
  - v-jepa-2-assran-2025.md
status: complete
importance: high
tags:
  - model
family: jepa
developer: [[fair]]
predecessor: [[i-jepa]]
successors:
  - [[v-jepa-2]]
parameters: ViT-L/16 (200M as stated), ViT-H/16 (630M)
release_date: 2024-04-15
---

# V-JEPA

**V-JEPA** is [[fair|FAIR]]'s video [[jepa|JEPA]] ([[v-jepa-bardes-2024]]). It predicts the EMA target encoder's features of masked 3D spatio-temporal tubes, covering about 90% of each clip, with an L1 loss. It was trained only on VideoMix2M (about 2M videos), seeing 270M samples.

## Results (frozen encoder, attentive probe, ViT-H/16 at 384 px)

- K400 81.9
- SSv2 72.2
- ImageNet 77.4

It beats image models such as DINOv2 by more than 21 points on SSv2, which tests motion. It trails them on appearance tasks.

## Lineage

From [[i-jepa]], V-JEPA changes:

- the loss, from L2 to L1;
- the masking, from 2D blocks to 3D multi-block tubes (one short-range and one long-range mask per clip);
- the evaluation, from a linear probe to an **attentive probe**, which adds about 16 points.

[[v-jepa-2]] kept the objective and scaled the data (VideoMix22M), the model (ViT-g) and the schedule. It also added action-conditioned planning. See [[jepa-model-lineage]].

## References

- [[v-jepa-bardes-2024]]
