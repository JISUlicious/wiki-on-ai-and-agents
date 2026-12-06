---
title: LeVLJEPA
type: entity
created: 2026-12-06
updated: 2026-12-06
sources:
  - levljepa-kuhn-2026.md
status: draft
importance: medium
tags:
  - model
family: jepa
predecessor: [[lejepa]]
parameters: ViT-B/16 image encoder + GPT-2 text encoder
release_date: 2026-07-01
---

# LeVLJEPA

**LeVLJEPA** pretrains vision and language encoders without negatives ([[levljepa-kuhn-2026]]).

## Design

- Cross-modal prediction with stop-gradient targets and MLP predictors.
- [[sigreg|SIGReg]] on each modality.

## Results against [[clip|CLIP]] and SigLIP

- Zero-shot accuracy is worse: ImageNet 42.45 vs 50.78.
- Linear-probe accuracy is about the same.
- It is better for dense features and as a frozen VLM backbone, with VQAv2 +2.6 to +4.8.
- Only ViT-B/16 was tested.

## Lineage

[[lejepa]] → **LeVLJEPA**. Unlike [[levjepa]], it still needs stop-gradient and predictors, because a symmetric cross-modal loss collapses. See [[jepa-model-lineage]].

## References

- [[levljepa-kuhn-2026]]
