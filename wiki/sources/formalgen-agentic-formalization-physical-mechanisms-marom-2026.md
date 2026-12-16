---
title: "FormalGen: Agentic Formalization and Verification of Physical Mechanisms for Compositional Design"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - formalgen-agentic-formalization-physical-mechanisms-marom-2026.md
arxiv_id: "2611.41809"
year: 2026
authors:
  - Lee Marom
  - Markus J. Buehler
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# FormalGen: Agentic Formalization and Verification of Physical Mechanisms for Compositional Design

**Lee Marom, Markus J. Buehler** ([[mit|MIT]], Civil & Environmental Engineering / Mechanical Engineering) — [arXiv:2611.41809](https://arxiv.org/abs/2611.41809), cs.AI, 30 Nov 2026.

## Summary

FormalGen is a multi-agent framework that tries to carry the shift toward formal, machine-checked reasoning (as in recent Lean-verified mathematics) into physics-driven materials design. Agents read published papers, write each physical mechanism as a category-theoretic model (interfaces as typed objects with admissible domains, laws as morphisms, a mechanism as a string diagram), mutate these models with genetic operators, and use Lean to check that each law's output lies in the next law's admissible domain and that the claimed response follows. Only designs that pass source review and a Lean certificate go on to finite-element simulation.

The pipeline has four stages around a verification step: **corpus** (retrieve papers from two indexed collections), **compose** (reconstruction, source-review and composition agents build the diagram; a repair agent fixes failing proofs from Lean diagnostics without changing the theorem statement), **discover** (addition, substitution and crossover mutations), and **test** (FEM simulation; results can be fed back to the corpus). A supervisory agent monitors each run. All agent roles used [[gpt-6-astra]].

## Key points

- **Domain-checked composition.** A law f: (X, D_X) → (Y, D_Y) must satisfy f(D_X) ⊆ D_Y. Chaining domain proofs gives a guarantee for the composite, so a verified group of laws can be reused as one component wherever its assumptions hold.
- **Corpora.** 1,362 papers on biological/bioinspired structures plus 863 on stimulus-responsive materials and mechanics (2,225 total). 32 mechanisms were formalized and verified, including sunflower phototropism, bamboo graded-wall mechanics, Bouligand crack twisting, gecko adhesion, a hydrogel bilayer and an LCE rotor.
- **Worked discovery.** Agents coupled sunflower phototropism to bamboo wall mechanics via bending-induced fiber reorientation; no report of this coupling was found in the corpus. The composed model predicted a **2.46×** increase in flexural rigidity; FEM gave **2.45×** between the two prescribed fiber orientations.
- **Candidate ranking.** Ranking candidate connections by interface and domain compatibility found 100 verified connections after examining **97% fewer** candidates on average than ranking by graph connectivity alone (the knowledge-graph-style baseline).
- **Proof reuse.** Growing the registry from 8 to 32 mechanisms raised individual law proofs 4×, but two-mechanism chains certified by reusing those proofs 27×. The authors present this as the basis for cumulative discovery.
- **Limits.** Verification checks internal consistency against stated assumptions and source equations, not physical truth; FEM and eventual experiments remain the external check. The worked example is one mutation.

## Concepts & entities

- [[ai-for-science]] — agentic scientific discovery with formal verification.
- [[multi-agent]], [[llm-agent]] — role-specialized agents (reconstruction, review, composition, repair, supervision).
- [[verifier]] — Lean kernel as the hard acceptance check.
- [[knowledge-graph]] — the connectivity-ranking baseline FormalGen improves on.
- [[gpt-6-astra]] — model used for all agent roles.
- [[mit]] — affiliation.

## References

- [arXiv:2611.41809](https://arxiv.org/abs/2611.41809)
- Ni & Buehler, *MechAgents* (multi-agent LLMs for mechanics problems).
- Lean theorem prover; string-diagram / applied category theory literature cited in the paper.
