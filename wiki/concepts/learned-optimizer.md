---
title: Learned Optimizer
type: concept
created: 2026-12-30
updated: 2026-12-30
sources:
  - neural-deformable-optimizer-zhou-2026.md
status: draft
importance: medium
---

# Learned Optimizer

A **learned optimizer** keeps the loop of an iterative solver but replaces its hand-written update rule with a trained network. At each step the network reads signals such as the gradient and recent history, and outputs the next update. The objective being minimized stays the same.

## Two ways to put learning into a solver

| | One-shot surrogate | Learned optimizer |
|---|---|---|
| Predicts | the answer | the next step toward it |
| More compute at run time | no gain | lower residual |
| Checking progress | no residual to watch | same residual as a classical solver |
| Safeguards between steps | only afterwards | after every step |

The table follows the argument in [[neural-deformable-optimizer-zhou-2026]].

## What the wiki's source shows

[[neural-deformable-optimizer-zhou-2026|NeDO]] (2026) applies the idea to cloth and deformable bodies with about 110K parameters:
- **Training needs no teacher:** the loss is the objective itself after one update.
- **Reading only gradients helps transfer.** Energies and mesh types not seen in training work without retraining, because they reach the network only through the gradient.
- **It rediscovers known methods.** The trained network behaves like preconditioned conjugate gradient, with a learned preconditioner, momentum and step size.
- **History is essential.** With no past gradients or updates, the solver diverges.

Whether this carries over to other problems, such as training neural networks, is not tested there.

## Earlier work

Known to this wiki only through NeDO's related-work section:
- Andrychowicz et al. (2016), "Learning to learn by gradient descent by gradient descent": learning the update rule itself;
- Metamizer and FNOPT: learned updates for physical systems on regular grids, without a penetration-free guarantee.

## Not to be confused with

- **Hand-designed optimizers** for training networks, such as Muon and SOAP ([[soap-muon-and-beyond-khona-2026]]).
- **[[prompt-optimization]]** and **[[skill-optimization]]**, where the thing optimized is text.
- **[[gradient-descent-as-icl]]**, the view that a transformer runs gradient descent implicitly in context.

## Related

[[meta-learning]] · [[world-model]] · [[backpropagation]] · [[gradient-descent-as-icl]]

## References

- [[neural-deformable-optimizer-zhou-2026]]
