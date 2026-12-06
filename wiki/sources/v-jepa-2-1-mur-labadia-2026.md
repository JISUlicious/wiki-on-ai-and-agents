---
title: "V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning"
type: source
created: 2026-12-06
updated: 2026-12-06
sources:
  - v-jepa-2-1-mur-labadia-2026.md
status: complete
importance: medium
arxiv_id: "2603.14482"
year: 2026
authors:
  - Lorenzo Mur-Labadia
  - Matthew Muckley
  - Amir Bar
  - [[mahmoud-assran]]
  - Koustuv Sinha
  - Michael Rabbat
  - [[yann-lecun]]
  - Nicolas Ballas
  - Adrien Bardes
introduces:
  - [[v-jepa-2-1]]
tags:
  - 2026
  - paper
---

# V-JEPA 2.1 (Mur-Labadia et al., 2026)

**Source**: `sources/v-jepa-2-1-mur-labadia-2026.md`. [arXiv:2603.14482](https://arxiv.org/abs/2603.14482); v1 is from March 2026 and v3 is dated 2026-06-11. Code and models are at `github.com/facebookresearch/vjepa2`.
**Authors**: Lorenzo Mur-Labadia (Meta and Universidad de Zaragoza), Matthew Muckley, Amir Bar, [[mahmoud-assran|Mido Assran]], Koustuv Sinha, Mike Rabbat, [[yann-lecun|Yann LeCun]], Nicolas Ballas and Adrien Bardes. All are at [[fair|FAIR]] at Meta.

## Summary

[[v-jepa-2|V-JEPA 2]]'s patch features are noisy and poorly localised. The authors trace this to the loss being applied **only to masked tokens**, so the visible context tokens behave like global register tokens. With a linear probe, V-JEPA 2 ViT-g reaches only 24.4 mIoU on ADE20K and 0.642 RMSE on NYUv2 depth.

V-JEPA 2.1 keeps every heuristic of V-JEPA 2 (EMA target, stop-gradient, predictor, multi-block masks) and **adds** dense supervision:

1. **Context loss.** The L1 loss is also applied to the predictor's outputs for visible tokens. It is distance-weighted, with weight λ/√(distance to the mask), and warmed up over epochs 50–100. Applied naively, it lets the model copy features and hurts global tasks.
2. **Deep self-supervision.** Both losses are applied at four encoder depths.
3. **Separate tokenizers.** Images get a 2D patch tokenizer and videos a 3D one, plus a modality token. V-JEPA 2 instead turned each image into a 16-frame static video.
4. **VisionMix163M.** The image data is LVD-142M, and curated YT-1B is weighted up to 0.72 of the video mix.
5. **Bigger model.** The encoder grows to ViT-G (2B) with a high-resolution cooldown, and the predictor has 24 blocks.

The ViT-G model is distilled into ViT-L and ViT-B.

## Key points

- **Dense tasks (linear probe on frozen features, ViT-G)**:

  | Task | V-JEPA 2.1 | V-JEPA 2 ViT-g | DINOv3 7B |
  |---|---|---|---|
  | NYUv2 depth RMSE (lower is better) | **0.307** | 0.642 | 0.309 |
  | ADE20K mIoU | 47.9 | 24.4 | 55.9 |
  | Cityscapes mIoU | 73.5 | 45.9 | 81.1 |
  | DAVIS (video object segmentation) | 69.0 | — | — |

  - The NYUv2 result is a new linear-probe state of the art.
  - The model still trails DINOv3 and AM-RADIO on cluttered-scene segmentation.
- **Global tasks**:
  - SSv2 is **77.7**, which the authors claim is the state of the art.
  - The **1B ViT-g version is slightly below V-JEPA 2 ViT-g** on every global benchmark and on EK100. The global gains come from the 2B scale-up.
- **Prediction**:
  - On Ego4D short-term anticipation, mAP is 7.71 against 5.67 for STAformer.
  - On EK100 anticipation, action recall@5 is 40.8 against 39.7 for V-JEPA 2.
- **Robotics** (Franka arm, 10 tasks per skill):
  - Grasp success rises from 60% to 80%.
  - Ten of those points need a longer-horizon planner (horizon 8, 14 s per action); the encoder alone adds 10.
- **Navigation**:
  - A world model in the style of NWM, trained on V-JEPA 2.1 features, plans **10× faster** than NWM (10.6 s vs 103.2 s) with similar error.
- **The ablation ladder (ViT-L) shows the trade-off**:
  - The context loss alone lifts ADE20K from 22.2 to 33.8 but drops SSv2 from 72.8 to 62.5.
  - Deep supervision recovers SSv2 to 72.1.
- **Caveats**:
  - The paper reports no compute or GPU-hours.
  - All authors are from the V-JEPA team.
  - The ablations follow one cumulative path, so each step's effect cannot be isolated.

## Entities mentioned

- [[v-jepa-2-1]], [[v-jepa-2]]: this model and its predecessor.
- [[fair]]: the lab.
- [[dinov2]]: LVD-142M data and a baseline.

## Concepts discussed

- [[jepa]]: why masked-only losses give poor dense features.
- [[world-model]]: robot planning and navigation.

## Notable quotes

> Dense features "do not emerge reliably when the prediction loss is applied only to masked regions" (§1)

## References

_Original source: `sources/v-jepa-2-1-mur-labadia-2026.md`_
