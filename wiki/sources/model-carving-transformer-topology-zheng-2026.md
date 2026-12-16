---
title: "Model Carving: Training Transformers That Optimize Their Own Topology"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - model-carving-transformer-topology-zheng-2026.md
arxiv_id: "2611.27962"
year: 2026
authors:
  - Kaden Zheng
  - Pratyusha Sharma
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Model Carving: Training Transformers That Optimize Their Own Topology

**Kaden Zheng** (Harvard), **Pratyusha Sharma** (NYU) — [arXiv:2611.27962](https://arxiv.org/abs/2611.27962), cs.LG, 20 Nov 2026. Project page: kadenzheng.com/model-carving.

## Summary

A standard [[transformer-architecture|Transformer]] repeats the same attention + MLP sublayers in the same order at every layer. Model Carving learns the architecture and the weights in one training run. It starts from an overparameterized Transformer: every sublayer present, plus extra [[residual-connection|residual connections]] between each pair of layers with learned coefficients. Each sublayer writes to the [[residual-stream]] through a learned scalar gate. Each surviving sublayer carries a **pressure**: an online estimate of the loss its compute would buy if spent as extra training tokens instead, forecast from the run's own learning curve. If a sublayer contributes less than its pressure, its gate goes to zero and the sublayer is removed from the graph. The freed FLOPs then pay for more tokens within a fixed training budget.

Unlike neural architecture search, there is no second optimization over a controller, population or architecture parameters. Gates and weights share one objective, one dataset and one run.

## Key points

- **Scale.** Standard Transformers 140M–2.7B and [[looped-transformer|looped Transformers]] 140M–1.3B, pre-trained from scratch.
- **Compute efficiency.** At equal training compute, carved models reach a validation loss that dense full-depth models need up to 1.7× the compute to reach. The advantage grows with scale and carries over to few-shot evaluation, generation, and instruction-tuned chat.
- **Beats compression.** Carved models beat size-matched models from pruning or [[knowledge-distillation|distillation]] on the quality–efficiency frontier, robust to weight quantization. The authors' recommendation for [[edge-inference]]: carve during training rather than compress a large model afterwards.
- **Inference.** 8–34% fewer FLOPs per token; 5–31% less [[kv-cache]] per token (largest saving at 2.7B); decode up to 1.45× faster at equal batch and 1.61× at each model's largest batch; 1.3–1.4× faster single-request on an RTX PRO 6000.
- **Where it carves.** Removals concentrate in an early segment ending around a third of the depth (e.g. attention of layers 2–11). This is the opposite of the layer-pruning finding that deep layers are easiest to drop. Removal patterns transfer across scales (AUC ≥ 0.97 standard, 0.76–0.88 looped).
- **Looped models.** The same weight-tied sublayer can run in one loop and be removed in another, giving each iteration its own depth profile.
- **Minimal circuits.** Modular addition keeps 2 of 24 sublayer applications, both attention (99% test accuracy); ListOps removes 17–20 of 24; S5 composition removes 13 of 24 at full accuracy.
- **Limits.** Largest runs are 2.7B / 1.3B. Pressure is switched off during LR cooldown, so carved models gain 10–16% less from cooldown. Most pruning happens in the first 20% of training and depends on gate initialization and a fixed margin.

## Concepts & entities

- [[transformer-architecture]], [[residual-stream]], [[residual-connection]] — the gated substrate.
- [[looped-transformer]], [[parameter-sharing]] — weight-tied variant.
- [[layer-skipping]], [[adaptive-computation-time]], [[mixture-of-experts]] — related ways to vary compute per layer (inference-time, not training-time topology).
- [[knowledge-distillation]], [[quantization]], [[edge-inference]] — the compression baselines and deployment target.
- [[scaling-laws]] — pressure is derived from the run's own loss-vs-tokens curve.

## References

- [arXiv:2611.27962](https://arxiv.org/abs/2611.27962)
- Liu et al. (2019a), DARTS; Zoph & Le (2017), NAS; Press et al. (2020), sublayer reordering.
- Gromov et al. (2025), Men et al. (2024), layer pruning; Han et al. (2015), pruning; Hinton et al. (2015), distillation.
