---
title: "LeVJEPA: Efficient & Scalable Video Pretraining without the Heuristics"
type: source
created: 2026-12-06
updated: 2026-12-06
sources:
  - levjepa-kuhn-2026.md
status: complete
importance: high
arxiv_id: "2608.27395"
year: 2026
authors:
  - Lukas Kuhn
  - Lucas Maes
  - Giuseppe Serra
  - Quentin Le Lidec
  - [[yann-lecun]]
  - [[randall-balestriero]]
  - Florian Buettner
introduces:
  - [[levjepa]]
tags:
  - 2026
  - paper
---

# LeVJEPA (Kuhn et al., 2026)

**Source**: `sources/levjepa-kuhn-2026.md`. [arXiv:2608.27395](https://arxiv.org/abs/2608.27395), v1 dated 2026-08-27. Code and models are at levjepa.github.io.
**Authors**: Lukas Kuhn, Lucas Maes, Giuseppe Serra, Quentin Le Lidec, [[yann-lecun|Yann LeCun]], [[randall-balestriero|Randall Balestriero]] and Florian Buettner. Balestriero and Buettner are equal advisors. Affiliations are DKFZ, Mila/Université de Montréal, Brown, NYU and **AMI Labs** (Le Lidec, LeCun and Balestriero).

## Summary

LeVJEPA is the first video encoder trained with [[lejepa|LeJEPA]]'s collapse-free objective, and the model is [[levjepa]].

- **Loss.** L = L_inv + λ·SIGReg, with λ = 0.02 **fixed and never tuned**.
  - Each 16-frame clip gives one global view (224²) and four local views (96²).
  - Each local view's CLS embedding regresses the global view's CLS embedding.
  - Gradients flow through **both** branches.
  - Only the CLS token is supervised; patch tokens get no loss.
- **What it removes** compared with [[v-jepa-2|V-JEPA 2]]:
  - the EMA target encoder (a Polyak copy is kept only as the evaluation checkpoint),
  - stop-gradient,
  - the predictor and mask tokens,
  - multi-block tube masking,
  - 2-frame tubelets, replaced by per-frame tokens,
  - bidirectional attention.
- **What it adds:**
  - **Uniform random token dropping of 95%** in every view.
  - **Block-causal attention**: bidirectional within a frame, causal across frames.
  - A 2-layer projector, discarded after training.

## Key points

- **Controlled comparison.** All baselines (V-JEPA 2, VideoMAEv2, DINOv2) are **retrained by the authors** on the same 20% subsample of K710. They use official code, 240 epochs and effective batch 3,072. All probes are frozen.
- **Epoch-matched results.** LeVJEPA matches V-JEPA 2 at ViT-S, B and L using **5.6–20.8× fewer total pretraining FLOPs**. ViT-B is within 1 point on ImageNet, and ViT-L is +1.9 points above it.
- **FLOP-matched ViT-B.** At equal FLOPs LeVJEPA trains 1,085 epochs with 10 local views:

  | Model | ImageNet | SSv2 | K400 (linear) |
  |---|---|---|---|
  | **LeVJEPA** | **61.0** | 40.4 | **44.6** |
  | V-JEPA 2 | 51.6 | 42.5 | 40.7 |
  | VideoMAEv2 | 53.4 | **43.6** | 37.4 |

  LeVJEPA **loses on SSv2**, which tests motion.
- **Against DINOv2 trained on the same frames at matched FLOPs.** ImageNet 50.7 vs 53.8, but SSv2 30.4 vs 16.9, nearly 2×.
- **Ablations:**
  - **Token dropping improves accuracy.** ImageNet goes 33.9 → 47.6 as dropping rises from 0% to 95%.
  - **Uniform dropping beats tube dropping**, 50.7 vs 39.6. This reverses VideoMAE's finding, because nothing has to be imputed.
  - Per-frame tokens beat 2-frame tubelets.
  - Block-causal attention costs nothing: 51.2 vs 50.7 bidirectional.
  - Local views saturate around V = 10.
- **Emergent dense structure.** PCA of patch tokens separates objects from background, comparable to [[v-jepa-2-1|V-JEPA 2.1]], without any dense loss. The paper gives **no quantitative dense evaluation**.

## Scalability

Each point is marked as the authors' claim or the wiki's inference.

- **Model sizes (authors).**
  - ViT-S, B and L appear in the controlled sweep, ViT-Tiny in a consumer-GPU demo, and ViT-L again in the data-scaling run.
  - Nothing larger than ViT-L was trained.
  - The paper states no parameter counts. By the standard sizes these are about 22M, 86M and 304M (wiki inference), 3–7× smaller than V-JEPA 2 ViT-g (1B) and V-JEPA 2.1 ViT-G (2B).
- **How the compute saving is measured (authors).**
  - It is the ratio of **total pretraining FLOPs** under an epoch-matched protocol: the same data, 240 epochs and batch 3,072.
  - Sources of the saving: only 5% of tokens per view, no target-encoder pass over the full clip, and no predictor.
  - The only explicit pair is ViT-B: **4.8 vs 36.4 ExaFLOPs**.
  - The paper gives no GPU-hours for cluster runs and does not say how FLOPs were counted.
- **The saving shrinks with model size (wiki inference from the paper's numbers).**

  | Size | Saving vs V-JEPA 2 |
  |---|---|
  | ViT-S | 20.8× |
  | ViT-B | about 7.6× |
  | ViT-L | 5.6× |

  - A likely reason is that V-JEPA 2's fixed-size predictor and target pass become a smaller share of cost as the encoder grows. Extrapolated, the advantage would fall further at ViT-H or ViT-g.
  - The ratios are not iso-accuracy: LeVJEPA is slightly below V-JEPA 2 at S and B and above it at L.
- **Data scaling (authors).**
  - ViT-L moves from about 60.0 ImageNet on 20% K710 at 240 epochs to **69.5 ImageNet and 55.0 SSv2** at 100 epochs on K710 + SSv2 + Walking Tours + PE Video.
  - The objective and λ were unchanged.
  - This is a single point that changes data composition as well as size, since adding SSv2 helps the SSv2 probe directly.
- **Schedule and views.**
  - FLOP-matched ViT-B (1,085 epochs, V = 10) gains about 10 points on ImageNet and on SSv2 over the 240-epoch, V = 4 run (authors).
  - Ten local views alone give about +2.6, so most of the gain plausibly comes from the longer schedule. The paper does not separate the two (wiki inference).
- **Not varied (authors).** Frames are always 16 for pretraining and 8 for evaluation. Resolution stays at 224²/96² with no high-resolution cooldown. Batch size is fixed at 3,072. There is **no fitted scaling law**; the only curve is accuracy against ExaFLOPs for three sizes.
- **Memory (authors).** On one 16 GB RTX 5080, LeVJEPA trains at batch 128 in under 8 GB, while V-JEPA with the same encoder fills the card at batch 28. ViT-Tiny trained there for 12 h lifts ImageNet from 8.9% to 25.2%. The paper does not separate the effects of removing the EMA teacher, the predictor and most tokens.
- **Stability (authors).**
  - λ = 0.02 works from ViT-Tiny to ViT-L and across datasets.
  - The paper reports no loss curves, spikes, seed variance or λ sweep for video.
  - The only λ-sensitivity evidence comes from the companion [[levljepa-kuhn-2026|LeVLJEPA]] paper (image–text): stable for λ in 0.005–0.04, collapsed at 0.001.
  - The authors list how SIGReg behaves at very large batch and model sizes as not yet characterised.
- **Absolute scale gap (wiki inference).**

  | Model | ImageNet | SSv2 |
  |---|---|---|
  | LeVJEPA, best run | 69.5 | 55.0 |
  | V-JEPA 2 ViT-g, published | 85.1 | 77.3 |

  The authors call internet-scale comparison an open question, and the paper says its data is "orders of magnitude below" V-JEPA 2's.
- **Untested (wiki inference):** models above ViT-L, data at V-JEPA 2 scale, batch scaling, frame and resolution scaling, iso-accuracy compute ratios, quantitative dense tasks, and use of the causal encoder for planning.

## Caveats

- The baselines are the authors' own small-scale reproductions, using hyperparameters designed for much larger data.
- In the FLOP-matched run, LeVJEPA gets V = 10 while the baselines keep their defaults.
- The K400 evaluation uses a weaker linear probe.
- The same group wrote LeJEPA, SIGReg, LeVLJEPA and LeWorldModel. This is the group's first paper with an AMI Labs affiliation.

## Entities mentioned

- [[levjepa]], [[v-jepa-2]], [[v-jepa-2-1]], [[lejepa]], [[dinov2]]
- [[yann-lecun]], [[randall-balestriero]]

## Concepts discussed

- [[sigreg]], [[jepa]], [[world-model]]: the causal encoder is pitched as a base for world models.

## Notable quotes

> "a single encoder, a single loss, and one fixed hyperparameter suffice" (§6)

## References

_Original source: `sources/levjepa-kuhn-2026.md`_
