---
title: LeVJEPA
type: entity
created: 2026-12-06
updated: 2026-12-06
sources:
  - levjepa-kuhn-2026.md
status: complete
importance: medium
tags:
  - model
family: jepa
predecessor: [[lejepa]]
parameters: ViT-S/B/L (largest ViT-L, about 304M by standard sizes; not stated)
release_date: 2026-08-27
---

# LeVJEPA

**LeVJEPA** is a video [[jepa|JEPA]] trained with [[lejepa|LeJEPA]]'s objective: an invariance term plus [[sigreg|SIGReg]], with λ = 0.02 fixed ([[levjepa-kuhn-2026]]). It comes from DKFZ, Brown, Mila, NYU and AMI Labs.

## Design

- There is no EMA teacher, stop-gradient or predictor.
- 95% of tokens are dropped at random in every view.
- Attention is block-causal: bidirectional within a frame, causal across frames.
- Only the CLS token is supervised.

## Results

- Epoch-matched, on the authors' small-scale setup (20% of K710), it matches retrained [[v-jepa-2]] at **5.6–20.8× fewer pretraining FLOPs**.
- FLOP-matched at ViT-B, it beats V-JEPA 2 on ImageNet (61.0 vs 51.6) but trails it on SSv2 (40.4 vs 42.5).

## Scalability

- The saving falls as the model grows: about 20.8× at ViT-S, 7.6× at ViT-B and 5.6× at ViT-L.
- Nothing above ViT-L was trained, and no scaling law was fitted.
- More data helped without retuning: ViT-L reached 69.5 on ImageNet and 55.0 on SSv2.
- Absolute accuracy is still far below published V-JEPA 2 ViT-g (85.1 / 77.3).

Details are in the [[levjepa-kuhn-2026#Scalability|source's Scalability section]].

## Lineage

[[lejepa]] (images) branches into [[levljepa]] (image–text) and **LeVJEPA** (video). From [[v-jepa-2]] it takes the backbone and probe protocol but removes the asymmetry heuristics. See [[jepa-model-lineage]].

## References

- [[levjepa-kuhn-2026]]
