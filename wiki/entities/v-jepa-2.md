---
title: V-JEPA 2
type: entity
created: 2026-12-06
updated: 2026-12-06
sources:
  - v-jepa-2-assran-2025.md
status: complete
importance: high
tags:
  - model
family: jepa
developer: [[fair]]
predecessor: [[v-jepa]]
successors:
  - [[v-jepa-2-1]]
parameters: ViT-L 300M, ViT-H 600M, ViT-g 1B; V-JEPA 2-AC predictor about 300M
release_date: 2025-06-11
---

# V-JEPA 2

**V-JEPA 2** is [[meta|Meta]] [[fair|FAIR]]'s scaled video [[jepa|JEPA]]. It is the first in the line used as a [[world-model]] for robot control ([[v-jepa-2-assran-2025]]).

## Variants

- **V-JEPA 2 encoders**: ViT-L, ViT-H and ViT-g.
  - Pretrained on VideoMix22M, which holds more than 1M hours of video plus 1M images.
  - Trained for 252K iterations, with a progressive-resolution cooldown that raises inputs to 64 frames at 384 px.
  - Results: SSv2 77.3 and a 6-task frozen average of 88.2.
- **V-JEPA 2-AC**: a block-causal predictor of about 300M parameters on top of the frozen ViT-g.
  - Trained on under 62 hours of unlabeled Droid robot video.
  - Plans toward goal images with CEM and MPC, at 16 s per action.
  - Zero-shot pick-and-place on Franka arms: 65–80% success, against 10–15% for Octo.
- **Multimodal LLM**: V-JEPA 2 ViT-g paired with Llama 3.1 8B.
  - It beats PLM 8B on five of seven video QA benchmarks.

## Lineage

V-JEPA 2 keeps [[v-jepa]]'s objective: an L1 latent loss, an EMA target and multi-block masking.

| Choice | V-JEPA | V-JEPA 2 |
|---|---|---|
| Position embeddings | Absolute | 3D-RoPE |
| EMA and weight decay | Scheduled | Fixed |
| Learning-rate schedule | Cosine | Warmup–constant–decay |
| Data | VideoMix2M | VideoMix22M |
| Largest model | ViT-H, 600M | ViT-g, 1B |
| Training length | 90K iterations | 252K iterations |

Successors:

- [[v-jepa-2-1]] adds dense losses for spatially precise features.
- [[levjepa]] replaces the EMA teacher with [[sigreg|SIGReg]]. Its authors report matching V-JEPA 2 at several times less compute.

See [[jepa-model-lineage]].

## Limitations

The authors report that results depend on camera placement. Long-horizon tasks need image sub-goals, and goals can only be images.

## References

- [[v-jepa-2-assran-2025]]
