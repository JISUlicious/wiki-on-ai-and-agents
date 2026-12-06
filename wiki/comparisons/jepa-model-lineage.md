---
title: JEPA model lineage — I-JEPA to LeVJEPA
type: comparison
created: 2026-12-06
updated: 2026-12-06
sources:
  - i-jepa-assran-2023.md
  - v-jepa-bardes-2024.md
  - v-jepa-2-assran-2025.md
  - lejepa-balestriero-2025.md
  - v-jepa-2-1-mur-labadia-2026.md
  - levljepa-kuhn-2026.md
  - levjepa-kuhn-2026.md
status: complete
importance: high
tags:
  - 2026
---

# JEPA model lineage: I-JEPA to LeVJEPA

After [[yann-lecun|LeCun]]'s 2022 proposal, the [[jepa|JEPA]] family split into two branches.

- **FAIR's V-JEPA line** scales the original recipe: an EMA teacher, stop-gradient, a predictor and masked latent prediction. It adds data, model size and, in 2.1, dense losses.
- **The "Le-" line** from [[randall-balestriero|Balestriero]] and LeCun replaces those heuristics with one theory-backed regularizer, [[sigreg|SIGReg]]. It then carries that to video and to vision–language. Its later papers add DKFZ and AMI Labs authors.

```mermaid
flowchart LR
  P[LeCun 2022<br/>JEPA proposal] --> I[I-JEPA 2023<br/>images]
  I --> V[V-JEPA 2024<br/>video]
  V --> V2[V-JEPA 2 2025<br/>1B, 1M+ h, robot planning]
  V2 --> V21[V-JEPA 2.1 2026<br/>dense losses, 2B]
  I -. baseline .-> L[LeJEPA 2025<br/>SIGReg, no heuristics]
  L --> LVL[LeVLJEPA 2026<br/>image-text, no negatives]
  L --> LV[LeVJEPA 2026<br/>video, 95% token drop]
  V2 -. backbone and baseline .-> LV
```

## Side by side

| | [[i-jepa]] | [[v-jepa]] | [[v-jepa-2]] | [[v-jepa-2-1]] | [[lejepa]] | [[levljepa]] | [[levjepa]] |
|---|---|---|---|---|---|---|---|
| Year | 2023 | 2024 | 2025 | 2026 | 2025 | 2026 | 2026 |
| Group | FAIR | FAIR | FAIR + Mila | FAIR | Brown/FAIR/NYU | DKFZ/Brown | DKFZ/Brown/Mila/NYU/AMI |
| Modality | Image | Video | Video (+ actions) | Video + image | Image | Image + text | Video |
| Target | Latent blocks | Latent 3D tubes | Latent 3D tubes | Masked + context tokens, 4 levels | Mean of global views | Other modality's embedding | Global view's CLS |
| Loss | L2 | L1 | L1 | L1 (dense, weighted) | L2 + SIGReg | L2 + SIGReg | L2 + SIGReg |
| EMA teacher | Yes | Yes | Yes (fixed 0.99925) | Yes | **No** | **No** | **No** |
| Stop-grad | Implicit | Yes | Yes | Yes | **No** | Yes | **No** |
| Predictor | Narrow ViT | 12-block ViT | 12-block ViT | 24-block ViT | **None** | 2 MLPs | **None** |
| Anti-collapse | Heuristic | Heuristic + median argument | Heuristic | Heuristic | Isotropic Gaussian (proved) | SIGReg + asymmetry | SIGReg |
| Largest model | ViT-G/16 | ViT-H (630M) | ViT-g (1B) | ViT-G (2B) | ViT-g 1.8B (loss only) | ViT-B/16 | ViT-L |
| Data | IN-1k / 22k | VideoMix2M | VideoMix22M (1M+ h) | VisionMix163M | IN-1k and small sets | Datacomp-L (about 92M) | 20% K710; one mixed run |
| Headline | IN 81.1 linear | SSv2 72.2 | SSv2 77.3; robot P&P 65–80% | NYU depth 0.307; SSv2 77.7 | IN 77.1–79 | Best frozen VLM backbone | Matches V-JEPA 2 at 5.6–20.8× fewer FLOPs |
| Scalability evidence | IN-22k and ViT-G help semantic tasks | Fewer samples than baselines (270M) | +4.0 from data, model, schedule, resolution; progressive resolution 8.4× cheaper | 2B needed for global gains; no compute reported | Stable across 60+ architectures, λ fixed | Flat across batch sizes (claimed) | Saving shrinks 20.8× → 5.6× from S to L; nothing above ViT-L |

## Patterns across the line

- **The anti-collapse question drives the split.** I-JEPA and V-JEPA justify the EMA teacher empirically, and V-JEPA adds a heuristic median argument. LeJEPA proves which embedding distribution to aim for and enforces it directly.
  - Inside the Le- line, LeVJEPA drops stop-gradient entirely.
  - LeVLJEPA has to keep stop-gradient and predictors, because a symmetric image–text loss collapses.
- **Dense features are the weak point of masked-only latent prediction.**
  - V-JEPA 2.1 fixes it by *adding* supervision: a context loss and deep supervision.
  - LeVJEPA reports that patch structure emerges with CLS-only training. This is shown only qualitatively.
- **Evaluation protocol matters as much as the model.**
  - V-JEPA's attentive probe adds about 16 points over average pooling.
  - LeVLJEPA finds zero-shot accuracy inversely related to quality as a VLM backbone.
- **World models.**
  - Only V-JEPA 2-AC and V-JEPA 2.1 are tested on robots and navigation.
  - LeVJEPA builds causality into the encoder but has not been tested on planning.
- **The scale gap between the branches is large.**
  - LeVJEPA's efficiency results were measured at 20% K710 up to ViT-L, against retrained baselines.
  - V-JEPA 2's published numbers come from 1M+ hours at 1B parameters.
  - At its best, LeVJEPA reaches 69.5 on ImageNet and 55.0 on SSv2, against 85.1 and 77.3 for V-JEPA 2 ViT-g.

## Not in the wiki yet

- LeCun's 2022 position paper, "A Path Towards Autonomous Machine Intelligence". It is on OpenReview, which can't be fetched from this environment.
- LeWorldModel (Maes et al., 2026, arXiv 2603.19312), cited by both Le- papers.
- VL-JEPA (Chen et al., 2025), MC-JEPA and H-JEPA.
- LocaLeJEPA and λ-JEPA (2026 follow-ups found in search).

## References

- [[i-jepa-assran-2023]] · [[v-jepa-bardes-2024]] · [[v-jepa-2-assran-2025]] · [[v-jepa-2-1-mur-labadia-2026]]
- [[lejepa-balestriero-2025]] · [[levljepa-kuhn-2026]] · [[levjepa-kuhn-2026]]
