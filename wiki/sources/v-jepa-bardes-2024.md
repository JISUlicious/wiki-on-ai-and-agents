---
title: "Revisiting Feature Prediction for Learning Visual Representations from Video (V-JEPA)"
type: source
created: 2026-12-06
updated: 2026-12-06
sources:
  - v-jepa-bardes-2024.md
status: complete
importance: high
arxiv_id: "2404.08471"
year: 2024
authors:
  - Adrien Bardes
  - Quentin Garrido
  - Jean Ponce
  - Xinlei Chen
  - Michael Rabbat
  - [[yann-lecun]]
  - [[mahmoud-assran]]
  - Nicolas Ballas
introduces:
  - [[v-jepa]]
tags:
  - 2024
  - paper
---

# V-JEPA (Bardes et al., 2024)

**Source**: `sources/v-jepa-bardes-2024.md`. [arXiv:2404.08471](https://arxiv.org/abs/2404.08471), dated 2024-04-15. The text states no venue, and a TMLR publication is unverified here. Code is at `github.com/facebookresearch/jepa`.
**Authors**: Adrien Bardes, Quentin Garrido, Jean Ponce, Xinlei Chen, Michael Rabbat, [[yann-lecun|Yann LeCun]], [[mahmoud-assran|Mahmoud Assran]] and Nicolas Ballas, with the last two as joint last authors. Affiliations are [[fair|FAIR]] at [[meta|Meta]], Inria, ENS/PSL, Université Gustave Eiffel and NYU.

## Summary

The paper asks whether **feature prediction alone** is enough to learn video representations without supervision. It answers with [[v-jepa]], which carries the [[i-jepa-assran-2023|I-JEPA]] objective over to video.

- **Objective.** A predictor regresses the EMA target encoder's features of masked spatio-temporal regions. The loss is L1, chosen over L2 because the authors found it "more stable", and the targets pass through a stop-gradient.
- **Masking.** Masks are 3D multi-block tubes that cover about 90% of each clip. Each clip gets two masks:
  - a short-range mask, the union of eight blocks each covering 15% of the frame;
  - a long-range mask, the union of two blocks each covering 70%.
- **No other teachers.** Training uses no pretrained image encoder, text, negatives, labels or pixel reconstruction.
- **Collapse.** A BYOL-style argument motivates why collapse does not happen: under L1, the optimal predictor is the conditional median.

## Key points

- **Data and scale.** VideoMix2M has about 2M videos from HowTo100M, Kinetics-710 and SSv2. Training runs 90K iterations and sees 270M samples, at ViT-L/16 (200M parameters as stated) and ViT-H/16 (630M).
- **Headline numbers (frozen encoder, ViT-H/16 at 384 px):**
  - K400 81.9
  - SSv2 72.2
  - ImageNet 77.4, or 77.9 with a two-layer probe
- **Against image models.** V-JEPA beats DINOv2, OpenCLIP and I-JEPA by more than 21 points on SSv2, which needs motion understanding. Image models still win on appearance tasks: DINOv2 scores 86.2 on ImageNet and 83.4 on K400.
- **Against pixel prediction at ViT-L (Table 5).** V-JEPA beats VideoMAE, OmniMAE and Hiera on every frozen task except ImageNet. It sees 270M samples, against 410M–2,400M for those methods. The authors claim about a 2× wall-clock speedup.
- **Ablation: features vs pixels** under one recipe: K400 73.7 vs 68.6, SSv2 66.2 vs 66.0.
- **Low-shot.** With 5% of the labels, the gap to the baselines widens:

  | Model | K400 | SSv2 |
  |---|---|---|
  | V-JEPA | 68.2 | 54.0 |
  | VideoMAE | 62.3 | 41.4 |

- **The attentive probe matters a lot.** It adds about 16–17 points over average pooling: K400 56.7→73.7. This is because the objective does not make features linearly separable. The attentive-probe protocol introduced here became the default for later JEPA video papers.
- **Fine-tuning** is competitive but not the best: MVD scores 87.2 on K400 and 77.3 on SSv2, against V-JEPA's 86.6 and 77.0.
- **Limitations.**
  - Video datasets lack the visual diversity of image corpora, which explains the ImageNet gap.
  - K400 and SSv2 training sets are inside the pretraining data; only the validation-set overlap was removed.
  - Representation learning is the only evaluation. There is no planning or world-model test.

## Entities mentioned

- [[v-jepa]]: the model. Its predecessor is [[i-jepa]] and its successor is [[v-jepa-2]].
- [[fair]], [[meta]]: the lab.
- [[yann-lecun]], [[mahmoud-assran]]: authors.
- [[dinov2]], [[clip]]: image baselines.

## Concepts discussed

- [[jepa]]: extended to video.
- [[world-model]]: the paper motivates prediction in latent space but does not test planning.

## Notable quotes

> "we modify it to use an ℓ1 regression, which we found to be more stable" (§3.1)

## References

_Original source: `sources/v-jepa-bardes-2024.md`_
