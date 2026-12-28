---
title: JEPA (Joint-Embedding Predictive Architecture)
type: concept
created: 2026-11-03
updated: 2026-12-28
sources:
  - platonic-representation-hypothesis-jepas-balestriero-2026.md
  - learn-from-your-own-latents-korchinski-2026.md
  - lingbot-touch-heterogeneous-tactile-representation-han-2026.md
  - i-jepa-assran-2023.md
  - v-jepa-bardes-2024.md
  - v-jepa-2-assran-2025.md
  - lejepa-balestriero-2025.md
  - v-jepa-2-1-mur-labadia-2026.md
  - levljepa-kuhn-2026.md
  - levjepa-kuhn-2026.md
status: complete
importance: medium
---

# JEPA (Joint-Embedding Predictive Architecture)

A **Joint-Embedding Predictive Architecture** is a self-supervised learning setup in which a model predicts the *embedding* of one part of its input from the embedding of another, rather than reconstructing pixels or predicting tokens. [[yann-lecun|Yann LeCun]] proposed it in "A Path Towards Autonomous Machine Intelligence" (2022) as the basis for [[world-model|world models]] that predict in an abstract space and can ignore unpredictable detail.

## How it works

- **Two views.** Two related inputs, called a *positive pair*, are encoded. Examples: two crops of an image, a masked and an unmasked region, two frames of a video, or two captions of one picture.
- **A prediction term.** One embedding is predicted from the other, either directly or through a learned predictor that may be conditioned on an action.
- **An anti-collapse term.** Without it, mapping every input to the same vector would minimize the prediction loss. Methods differ here: VICReg and Barlow Twins regularize the covariance, contrastive methods push negatives apart, and LeJEPA's **SIGReg** (Balestriero and LeCun, 2025) pushes embeddings toward an isotropic Gaussian.

Named members of the family include [[i-jepa|I-JEPA]] (images), [[v-jepa|V-JEPA]], [[v-jepa-2|V-JEPA 2]] and [[v-jepa-2-1|V-JEPA 2.1]] (video), [[lejepa|LeJEPA]], [[levjepa|LeVJEPA]] (video) and [[levljepa|LeVLJEPA]] (image–text). See [[jepa-model-lineage]].

## What the wiki's sources say

- **Data efficiency.** [[learn-from-your-own-latents-korchinski-2026]] proves, on a probabilistic grammar, that predicting one's own latents (JEPA or data2vec style) can need exponentially fewer samples than predicting tokens.
- **Shared representations across modalities.** [[platonic-representation-hypothesis-jepas-balestriero-2026]] proves that JEPAs trained separately on different modalities learn the same embedding up to one rotation when their positives relate the same world states (see [[platonic-representation-hypothesis]]).
  - The choice of positives decides this. "Good views" are two observations of one scene; "bad views" are two corruptions of one observation.
  - The paper argues that next-token prediction has the form of a bad-view JEPA.
  - A 109M text JEPA trained with good views aligns with vision models better than language models up to 72B parameters.
  - Caveat: the analysis uses an identity predictor, so it does not cover the action-conditioned JEPAs used as world models.

Both results come from the JEPA side of a debate with next-token prediction, and the 2026 paper's authors are affiliated with a JEPA-focused company (AMI Labs). Neither has yet been independently replicated in this wiki's sources.

## Related

- [[world-model]] · [[latent-reasoning]] · [[platonic-representation-hypothesis]]
- [[dinov2]]: self-distillation on crops of one image, which the 2026 paper classes as bad views.
- [[clip]]: contrastive image–text training, the paired-data alternative.
- [[jepa-for-generative-ai]]: filed answer on JEPA vs transformers and on using a JEPA encoder with an LLM.

## References

- [[platonic-representation-hypothesis-jepas-balestriero-2026]]
- [[learn-from-your-own-latents-korchinski-2026]]

## Related 2026 sources

- [[lingbot-touch-heterogeneous-tactile-representation-han-2026]] — Tactile-JEPA (Robbyant): latent masked prediction on 5K hours of touch beats VAE/MAE reconstruction (0.90 vs 3.03/3.07 mm contact error at 1K h), and the VAE gets worse with more data

## Model lineage (2023–2026)

Two branches grew out of LeCun's proposal. They are compared in [[jepa-model-lineage]].

- **FAIR's V-JEPA line keeps the EMA teacher, stop-gradient and predictor, and scales up.**
  - [[i-jepa]] (2023): latent block prediction on images; 81.1 ImageNet linear probe.
  - [[v-jepa]] (2024): 3D tube masking on video, with an L1 loss and an attentive probe.
  - [[v-jepa-2]] (2025): 1B parameters and over 1M hours of video. V-JEPA 2-AC plans robot arms zero-shot from under 62 hours of robot video.
  - [[v-jepa-2-1]] (2026): adds dense context losses and deep supervision to fix noisy patch features; 2B parameters.
- **Balestriero and LeCun's "Le-" line replaces the heuristics with theory.**
  - [[lejepa]] (2025) proves that an isotropic Gaussian embedding is optimal for downstream probes and enforces it with [[sigreg|SIGReg]]. It uses one hyperparameter and no EMA teacher or predictor.
  - [[levljepa]] (2026) applies this to image–text pretraining without negatives.
  - [[levjepa]] (2026) applies it to video with 95% token dropping and causal attention. Its authors report matching a retrained V-JEPA 2 at 5.6–20.8× fewer FLOPs, measured up to ViT-L only.
- **The strongest JEPA evidence for world models is still V-JEPA 2-AC and V-JEPA 2.1.** Both branches publish from the same circle of authors (FAIR, LeCun, Balestriero and later AMI Labs), so independent replication remains thin.
