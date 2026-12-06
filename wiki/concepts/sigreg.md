---
title: SIGReg (Sketched Isotropic Gaussian Regularization)
type: concept
created: 2026-12-06
updated: 2026-12-06
sources:
  - lejepa-balestriero-2025.md
status: complete
importance: medium
builds-on:
  - [[jepa]]
---

# SIGReg (Sketched Isotropic Gaussian Regularization)

**SIGReg** is the anti-collapse regularizer introduced in [[lejepa-balestriero-2025|LeJEPA]]. It pushes a batch of embeddings toward the standard isotropic Gaussian N(0, I).

## Why that target

At a fixed total variance, the isotropic Gaussian minimises the worst-case downstream risk across unknown tasks:

- For linear probes, it minimises both bias and variance.
- For k-NN and kernel probes, it minimises bias, because it has the least Fisher information at that variance.

## How it works

1. **Slice.** Project the embeddings onto random unit directions. By the Cramér–Wold theorem, matching every 1-D projection matches the full distribution. The directions are resampled every step, so a few per step suffice; O(K) directions are enough in K dimensions.
2. **Test each slice.** Score each projection with the **Epps–Pulley** statistic, which compares the empirical characteristic function to the Gaussian's.
3. **Average.** Average the statistic over directions. The average gives denser gradients than the maximum.

Properties claimed in the paper:

- The loss, gradient and curvature are bounded.
- Time and memory are O(N) in the batch size.
- It works with distributed training through a simple `all_reduce`.
- It takes about 0.5 ms for N = 512 on a V100.

## Design choices the paper rejects

- **Moment tests** (Jarque–Bera style) have no unique solution, which leaves room for shortcut solutions, and their gradients explode as more moments are added.
- **CDF tests** need sorting, which is not differentiable and breaks distributed training.
- **Mean-and-standard-deviation only.** Testing just these recovers VICReg-style variance–covariance regularization, which allows shortcuts.

## Used by

- [[lejepa]]: images.
- [[levjepa]]: video, replacing [[v-jepa-2]]'s EMA teacher.
- [[levljepa]]: vision–language without negatives.
- The 2026 [[platonic-representation-hypothesis-jepas-balestriero-2026|platonic-representation paper]] trains its text JEPAs with it.

## Related

- [[jepa]] · [[jepa-model-lineage]]

## References

- [[lejepa-balestriero-2025]]
