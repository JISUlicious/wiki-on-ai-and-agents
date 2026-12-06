---
title: V-JEPA 2.1
type: entity
created: 2026-12-06
updated: 2026-12-06
sources:
  - v-jepa-2-1-mur-labadia-2026.md
  - levjepa-kuhn-2026.md
status: complete
importance: medium
tags:
  - model
family: jepa
developer: [[fair]]
predecessor: [[v-jepa-2]]
parameters: ViT-g 1B, ViT-G 2B; distilled ViT-L 300M and ViT-B 80M
release_date: 2026-03
---

# V-JEPA 2.1

**V-JEPA 2.1** is [[fair|FAIR]]'s follow-up to [[v-jepa-2]] for dense, spatially precise video features ([[v-jepa-2-1-mur-labadia-2026]]).

## What changes from V-JEPA 2

It keeps V-JEPA 2's EMA, stop-gradient and predictor recipe and adds:

- a distance-weighted context loss on visible tokens,
- 4-level deep self-supervision,
- separate image and video tokenizers,
- VisionMix163M data,
- a 2B ViT-G encoder.

## Results

- Linear-probe NYUv2 depth: 0.307, the state of the art.
- ADE20K: 47.9, against 24.4 for V-JEPA 2.
- SSv2: 77.7.
- Ego4D short-term anticipation: 7.71 mAP.
- Robot grasping: up to 80% success.
- An NWM-style navigation planner built on it runs 10× faster than NWM.

The 1B version does not beat V-JEPA 2 on global tasks. The gains there come from the 2B model.

## Lineage

[[v-jepa-2]] → **V-JEPA 2.1**.

[[levjepa]] takes the opposite approach to V-JEPA 2's weak dense features: it removes machinery rather than adding it. It reports similar patch structure qualitatively. See [[jepa-model-lineage]].

## References

- [[v-jepa-2-1-mur-labadia-2026]]
