---
title: "Intelligence as a Resource"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - intelligence-as-a-resource-krier-2026.md
arxiv_id: "2612.04545"
year: 2026
authors:
  - Sébastien Krier
tags:
  - 2026
  - position
status: complete
importance: medium
---

# Intelligence as a Resource

**Sébastien Krier** ([[deepmind|Google DeepMind]]; written in a personal capacity) — [arXiv:2612.04545](https://arxiv.org/abs/2612.04545), cs.AI, v2 4 Dec 2026. Position essay; no experiments.

## Summary

The essay argues that much AI-safety, economics and governance thinking still rests on two inherited metaphors: AI as an alien creature (the "shoggoth") and AI as a single unified rational agent (the singleton, the expected-utility maximizer). Both import assumptions that distort threat models and push policy toward centralization: a compute cartel, a single licensing authority, a nationalized AGI project.

As an alternative, Krier revives K. Eric Drexler's **Comprehensive AI Services (CAIS)** (*Reframing Superintelligence*, 2019) and Miller and Drexler's **Agoric Open Systems** (1988). In this "agoric" view, intelligence is a *resource* that people harness to provide task-bounded *services*. Advanced AI is an ecosystem of modular components coordinated through interfaces, markets and institutions, not a species to coexist or compete with. Safety then becomes mostly a matter of system-level engineering and institutional design.

## Key points

- **CAIS precepts restated.** Agents are stable, task-bounded artifacts, not persistent goal-driven minds. Superintelligence is a property of the ecosystem: the "C" in CAIS plays the role of the "G" in AGI, echoing the author's co-authored *Patchwork AGI*. Recursive improvement is a wider technological process, not one model rewriting itself. Opaque weights do not rule out system-level control.
- **Against the creature frame.** Today's systems do not learn continuously in an open world, face no survival pressure, and run on demand. Memory and long horizons are engineering choices: memory can be inspected, edited, partitioned, rolled back or flushed. Enterprise demand for audit trails and clean state recovery pushes toward control, so these are not just a "safety tax".
- **Against the inevitable singleton.** Division of labour (pin factories, bureaucracies, "mosaic" accounts of the mind) and differentiation between labs and their clients favour multiplicity over convergence.
- **Against rational-agent assumptions.** The von Neumann–Morgenstern agent is a map, not the territory. Models have no sticky preferences and no "skin in the game". The author describes "techno-domestication, not Darwinism" and recasts "AI drives" as principal–agent problems handled by harnesses.
- **RSI without a self.** Under the heading "Anattā", recursive self-improvement is reframed as open loops of automated R&D that climb a ladder of abstraction, not a single "self" bootstrapping (no "FOOM").
- **Safety as iterative systems engineering.** The essay rejects "no second tries" and treats alignment as an ongoing engineering problem. Its toolkit: separation of concerns, encapsulation, modularity, monitor and auditor agents, circuit-breakers on unauthorized tool calls, and the control agenda. It cites Leveson's view that safety is a property of the whole system.
- **Governance prescription.** Centralized command should be argued for at a specific layer of the stack, not taken as the default. Platforms could refuse to deal with unverified, uninsured or unbounded agents, for example by requiring cryptographic attestation. The essay stresses that this is not a case for maximal decentralization.
- **Caveat kept.** The main risks are accidents, misuse and institutional failures. Model-level alignment research (personas, training-data quirks, [[reward-hacking]]) still matters and complements system-level control.

## Concepts & entities

- [[ai-safety]] — the essay's main target: reframing threat models.
- [[recursive-self-improvement]] — recast as an ecosystem process, not self-modification.
- [[multi-agent]] — multi-agent segmentation and agoric coordination as safety levers.
- [[agentic-harness-engineering]] — harnesses enforce abstraction boundaries around services.
- [[institutional-alignment]] — governance through rules, interfaces and checks.
- [[reward-hacking]] — cited as ongoing model-level alignment work.
- [[deepmind]] — author affiliation.

## References

- [arXiv:2612.04545](https://arxiv.org/abs/2612.04545)
- Drexler, *Reframing Superintelligence: Comprehensive AI Services as General Intelligence*, FHI Technical Report (2019).
- Miller and Drexler, *Markets and Computation: Agoric Open Systems* (1988).
- Tomašev et al., *Patchwork AGI* (2026); Narayanan and Kapoor, *AI as Normal Technology* (2025); Leveson, *Engineering a Safer World* (2012).
