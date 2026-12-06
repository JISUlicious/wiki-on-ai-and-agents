---
title: "V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning"
type: source
created: 2026-12-06
updated: 2026-12-06
sources:
  - v-jepa-2-assran-2025.md
status: complete
importance: high
arxiv_id: "2506.09985"
year: 2025
authors:
  - [[mahmoud-assran]]
  - Adrien Bardes
  - David Fan
  - Quentin Garrido
  - "... (29 authors; 20 core team)"
  - [[yann-lecun]]
  - Michael Rabbat
  - Nicolas Ballas
first_author: [[mahmoud-assran]]
introduces:
  - [[v-jepa-2]]
tags:
  - 2025
  - paper
---

# V-JEPA 2 (Assran et al., 2025)

**Source**: `sources/v-jepa-2-assran-2025.md`. [arXiv:2506.09985](https://arxiv.org/abs/2506.09985), submitted 2025-06-11. It is a preprint with no venue stated. Code is at `github.com/facebookresearch/vjepa2`.
**Authors**: 29 people, 20 of them listed as the core team, from [[fair|FAIR]] at [[meta|Meta]] and Mila. The list runs from [[mahmoud-assran|Mahmoud Assran]] to Nicolas Ballas and includes [[yann-lecun|Yann LeCun]]. Ballas and Michael Rabbat are the corresponding authors.

## Summary

V-JEPA 2 scales [[v-jepa-bardes-2024|V-JEPA]]'s latent mask-denoising objective, which keeps the L1 loss, the EMA target and multi-block masking. It then uses the result three ways:

- **Understanding.** A frozen encoder with probes, and video question answering through an LLM.
- **Prediction.** Action anticipation.
- **Planning.** **V-JEPA 2-AC** is an action-conditioned predictor trained on top of the frozen encoder. It drives real robot arms **zero-shot** by planning toward goal images in latent space.

This is the first paper in the line that tests a JEPA as a [[world-model]] for control. The models are recorded under [[v-jepa-2]].

## Key points

- **Four scaling ingredients**, each adding to a 6-task average over a V-JEPA ViT-L baseline of 84.2. Together they give **+4.0**, reaching 88.2:

  | Ingredient | Change | Gain |
  |---|---|---|
  | Data | VideoMix2M → VideoMix22M | +1.0 |
  | Model | ViT-L 300M → ViT-g 1B | +1.5 |
  | Longer training | 90K → 252K iterations | +0.8 |
  | Resolution and frames | 256 px → 384 px, 16 → 64 frames | +0.7 |

  The paper also gives the model-size gain as +1.7 in one caption.
- **VideoMix22M** has about 22M samples, adding up to more than 1M hours of video plus 1M images. Its sources are SSv2, Kinetics, HowTo100M, a **curated** YT-Temporal-1B and ImageNet.
  - YT-1B is curated by retrieving DINOv2 clusters that match the target datasets. Curation adds 1.4 over uncurated data.
  - Training on uncurated data stalls after long schedules.
- **Recipe changes from V-JEPA**:
  - 3D-RoPE replaces absolute position embeddings, which stabilises the largest models.
  - EMA (0.99925) and weight decay are fixed, not scheduled.
  - The learning rate follows warmup–constant–decay.
  - **Progressive resolution**: train at 16 frames and 256 px, then raise to 64 frames and up to 384 px only in the final cooldown. This cuts GPU time by about 8.4×; full-resolution ViT-g training would take about 60 GPU-years.
- **Understanding results (frozen encoder, 4-layer attentive probe, ViT-g at 384 px)**:
  - SSv2 **77.3**, Diving-48 90.2 and a 6-task average of **88.2**, the best average among the encoders compared (DINOv2, SigLIP2, PE-core, InternVideo2).
  - On appearance tasks (K400, COIN, ImageNet) it is competitive but not the best.
- **Action anticipation.** On Epic-Kitchens-100, action recall@5 is **39.7**, against 27.6 for PlausiVL (+44% relative). It improves steadily with model size.
- **Video QA** pairs a ViT-g encoder with Llama 3.1 8B and was trained on 88.5M pairs:
  - PerceptionTest 84.0, MVP 44.5, TempCompass 76.9, TemporalBench 36.7, TOMATO 40.3.
  - It beats PLM 8B on those five but loses on TVBench and MVBench.
  - The authors present it as the first strong multimodal LLM whose video encoder had no language supervision. PerceptionTest was evaluated after fine-tuning on its training set, while the other benchmarks are zero-shot.
- **V-JEPA 2-AC**:
  - **Model.** A predictor of about 300M parameters with block-causal attention over the frozen ViT-g features. It is trained on **under 62 hours** of unlabeled Droid robot video (about 23k trajectories, including failures, with no rewards or task labels), using teacher-forcing plus a two-step rollout L1 loss.
  - **Planning.** The planner minimises the L1 distance between predicted and goal-image embeddings with the cross-entropy method and receding-horizon MPC, at horizon 1. It takes **16 s per action**, against 4 minutes for Cosmos on one RTX 4090.
  - **Zero-shot Franka arms in two labs that are not in Droid** (success rates; pick-and-place uses image sub-goals):

    | Task | V-JEPA 2-AC | Octo (fine-tuned with behaviour cloning on Droid) |
    |---|---|---|
    | Reach | 100% | 100% |
    | Grasp, cup | 65% | 15% |
    | Pick-and-place, cup | **80%** | 15% |
    | Pick-and-place, box | 65% | 10% |

  - In Lab 2, Cosmos scored 0% on both pick-and-place objects.
- **Limitations (stated by the authors)**:
  - Success is sensitive to camera position, because the action frame is inferred from uncalibrated monocular video; the camera was hand-placed.
  - Long-horizon planning still needs image sub-goals.
  - Goals can only be images, not language.
  - At about 1B parameters the model is modest; pretraining beyond 64 frames brought no gain.
  - All comparisons are system-level, since the baselines were trained on different data.

## Entities mentioned

- [[v-jepa-2]]: the model, including V-JEPA 2-AC. Its predecessor is [[v-jepa]].
- [[fair]], [[meta]]: the lab.
- [[yann-lecun]], [[mahmoud-assran]]: authors.
- [[dinov2]], [[llama-3]]: a baseline and the language model used for video QA.

## Concepts discussed

- [[world-model]]: an action-conditioned latent predictor used for planning.
- [[planning]]: CEM and MPC over latent energy.
- [[jepa]]: scaled to 1B parameters and 1M+ hours of video.

## Notable quotes

> "a video encoder trained without language supervision can outperform encoders trained with language supervision" (§7.2)

## References

_Original source: `sources/v-jepa-2-assran-2025.md`_
