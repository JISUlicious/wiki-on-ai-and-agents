---
title: "Neural Deformable Optimizer"
type: source
created: 2026-12-30
updated: 2026-12-30
sources:
  - neural-deformable-optimizer-zhou-2026.md
arxiv_id: "2612.31513"
authors:
  - Jingyu Zhou
  - Chenyang Zhou
  - Junjie Cao
  - Miles Macklin
  - Anka He Chen
introduces:
  - [[learned-optimizer]]
year: 2026
status: complete
importance: medium
tags:
  - 2026
  - paper
---

# Neural Deformable Optimizer

**Jingyu Zhou\*, Chenyang Zhou\*, Junjie Cao†** (Dalian University of Technology), **Miles Macklin, Anka He Chen†** ([[nvidia|NVIDIA]]); \*equal contribution, †corresponding — [arXiv:2612.31513](https://arxiv.org/abs/2612.31513), cs.GR, v1 18 Nov 2026, v2 22 Dec 2026 (read here).

## Summary

NeDO is a small graph neural network (113,574 parameters) that works as an **iterative solver** for cloth and other deformable bodies. Most learned cloth simulators predict the next frame in one pass. NeDO instead predicts one *update step* of an optimization, and is called again on the result. It is a [[learned-optimizer]]: the objective is the standard one (the incremental potential of implicit Euler), and only the update rule is learned.

Two things follow. More iterations buy more accuracy, so the compute budget is set at run time. And a geometric filter (Divide and Truncate, DAT) can be applied after every step, which keeps the cloth penetration-free without freezing it.

The network sees only the current gradient, plus a short history of gradients and updates. It is never told mass, material or position. New forces therefore enter through the gradient, with no retraining.

## How it works

- **Input:** the gradient at each vertex, and the gradients and applied updates of the last three iterations, normalized by RMS and by the previous step scale.
- **Network:** a shared MLP, one round of mean aggregation over mesh neighbors, then two heads. One gives a direction per vertex; the other gives a single global step scale, carried across iterations.
- **Training:** no teacher solver and no simulation data. The loss is the potential after one update. The data are 56 motion clips (about 4 minutes) and 15 single-layer garments; training takes 98 minutes on one RTX 4090, using Muon ([[soap-muon-and-beyond-khona-2026|Muon at LLM scale]]).
- **One training run** serves every experiment in the paper.

## Key results

**Two-layer outfit, 45.4K triangles** (Table 1; average intersecting triangle pairs per frame, effective FPS against a 60 FPS target):

| Method | Cloth self | Between layers | Cloth–body | FPS |
|---|---|---|---|---|
| ContourCraft (1/30 s, original) | 0.78 | 0.12 | 4.54 | 11.6 |
| SENC (1/30 s, original) | 1218 | 309 | 47.9 | 12.6 |
| VBD, 20 iterations | 0 | 0 | 2.28 | 4.67 |
| GIPC | 0 | 0 | 0 | 0.28 |
| **NeDO, 5 iterations** | 0 | 0 | 0 | **65.0** |
| **NeDO, 20 iterations** | 0 | 0 | 0 | 28.4 |

- **Convergence.** Per iteration it is comparable to Newton-CG. An iteration takes 0.37 ms against 2.43 ms for VBD. At equal wall-clock time the residual is two orders of magnitude below VBD, three below L-BFGS and four below Newton-CG.
- **Robustness.** On a 501K-vertex hanging beam with 10 iterations, VBD's beam is about 160% too long and NeDO's about 12%. With a 100× stiffness ratio, the error after 15 iterations is 1.0 mm against 110 mm.
- **Transfer without retraining:** multi-layer garments, stitching, plasticity, tetrahedral solids, a Franka arm folding cloth, and proof-of-concept tearing and shattering.

## Why it works (the authors' analysis)

They measured what the trained network does, and found the three parts of preconditioned conjugate gradient, none of them programmed:
- **Preconditioner:** step length scales roughly inversely with local curvature, although the network never receives a Hessian.
- **Momentum:** on quadratics with condition numbers 10² to 10⁴ it leaves the same energy as CG within a factor of 1.5.
- **Line search:** the global scale lands near the best step (median ratio 0.97 on a sheet, 0.71 on a garment with body contact). Adding an explicit line search made the final residual about 3× worse.

**Ablations.** Iteration, the current gradient, at least one step of history and the carried-over global scale are essential. Message passing is not: removing it is only 22% worse. Extra inputs such as contact forces or material parameters help little or hurt.

## Caveats

- **Five iterations are not always enough.** On the breakdancing sequence NeDO diverges at 5 iterations (NaN after 11.63 s) and needs 20, at 21.6 FPS. The real-time figure belongs to the calmer scene.
- **The one-shot baselines are not uniformly bad.** The abstract speaks of hundreds to thousands of intersections per frame, but the original ContourCraft is nearly intersection-free on the two-layer outfit (table above).
- **The network is not the bottleneck.** Collision detection takes 53.5% of the time and DAT 11.4%, in a 10-iteration profile.
- **Truncation can override the animation.** When it blocks the prescribed body motion, the body departs from its animation for that step.
- **Truncation is absent from training.** The authors name training with it as the next step.
- All results are the authors' own. No code link was found in the paper.

## Concepts & entities

- [[learned-optimizer]] — the general idea; this paper is the wiki's first direct source on it.
- [[world-model]] — a contrast: world models learn the dynamics, while NeDO keeps the physics and learns only how to solve it.
- [[embodied-agent]] — cloth handling by robots is one stated application.
- [[meta-learning]] — the "learning to learn" line behind learned update rules.
- [[nvidia]] — affiliation of two authors; the solver also runs on NVIDIA Warp.

## References

- [arXiv:2612.31513](https://arxiv.org/abs/2612.31513)
- _Original source: `sources/neural-deformable-optimizer-zhou-2026.pdf`_
