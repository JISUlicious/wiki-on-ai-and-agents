---
title: "Programmatic Discovery of Physical Dynamics (AutoSim)"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - autosim-programmatic-discovery-physical-dynamics-wilson-2026.md
arxiv_id: "2612.11280"
year: 2026
authors:
  - Dennis G. Wilson
  - Robert Tjarko Lange
  - Aravinth Kulanthaivelu
  - Stefania Druga
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Programmatic Discovery of Physical Dynamics (AutoSim)

**Dennis G. Wilson, Robert Tjarko Lange, Aravinth Kulanthaivelu, Stefania Druga** ([[sakana-ai]]; Wilson also ISAE-Supaero) — [arXiv:2612.11280](https://arxiv.org/abs/2612.11280), cs.AI, v2 9 Dec 2026.

## Summary

The paper proposes **programmatic regression**: instead of fitting a neural surrogate or a closed-form equation to physical data, search for a *complete executable simulation program* (equations, state representation, boundary conditions, numerical scheme, library calls) whose rollouts match the measurements. The system that does this, **AutoSim**, runs coding agents in a loop that writes, executes and revises simulation programs (Julia by default) against data.

Each iteration makes three separate agent calls: a **selection** call reviews the program tree and accumulated analyses and picks a parent; a **modification** call edits it into a new program, which an external evaluator runs; an **evaluation** call reads the metrics and writes an analysis. Every program, its parent, its metrics and the agent's analysis are stored in an SQLite **knowledge base**, with metrics and agent text kept in separate fields so the explanation can be checked against the evaluator. Unlike AlphaEvolve or ShinkaEvolve, which keep and pick programs by score, AutoSim keeps a minimal-criterion archive of every valid program and lets the agent choose which to revise. The authors argue this matters because a new state representation or scheme often gets worse before it gets better.

## Key points

- **Benchmark:** 20 datasets in three settings. RQ1: 12 established simulations (9 from The Well, 3 from RealPDEBench), with descriptions and, where available, generator source. RQ2: 3 new simulations with withheld, altered equations. RQ3: 5 observational datasets (3 RealPDEBench fluid recordings, the ScalarFlow smoke plume, microscope video of self-propelled oil droplets).
- **Baselines:** program search (ShinkaEvolve), symbolic regression (PySR, SymTorch) and neural operators (DISCO, FNO, U-Net, ConvNeXt U-Net). Scored by vRMSE at several rollout horizons and by how long correlation stays ≥ 0.8.
- **Results:** lowest median terminal-horizon vRMSE among learned methods on 9 of 20 datasets overall; on all 12 established simulations its terminal error beats each of the four neural methods, and it is best outright on 7 of 12. On the withheld-equation systems it is best on 1 and second on 2. On observational data it is competitive with deep learning, and its programs add fitted corrections that standard solvers lack (for example slowing the flow next to a cylinder).
- **Readability check:** a domain expert audited three generated solvers and found recognisable physics and numerics (cell-wise acoustic exchange with reflecting vs. open boundaries; flux-based Euler with discontinuity handling; incompressible flow coupled to tracer advection-diffusion).
- **Cost:** median search took 10 hours on 8 CPU cores and about 90M provider-counted tokens (10M uncached). Baseline neural training was 0.48–10 GPU-hours per job; DISCO also needed 306 GPU-hours of shared pretraining.
- **Models:** main runs use Sakana's Fugu-ultra through Codex at maximum reasoning effort. Swapping in Fugu, GPT-5.6-sol (via Codex) or [[claude-opus-4-8]] (via [[claude-code]]) all produce working searches; GPT-5.6-sol has the best average rank, but a Friedman test does not separate the four (p = 0.075).
- **Ablations (7 datasets):** removing interactive tools gives similar error but costs 2–12× more time per iteration; removing the program archive (greedy search) gives the worst median error on 4 datasets.
- **Interviews:** 13 scientists in 9 sessions said trust needs physical-plausibility checks, version tracking and testing on independent data; this shaped an interactive viewer that maps equations to code.
- **Limits:** gains are strongest where reference code exists; on non-canonical equations the agents drift toward familiar formulations. Observational evaluation shares trajectories between search and scoring windows, which is weaker independence than a real deployment would need.

## Concepts & entities

- [[automated-ai-research]] — coding agents running an automated discovery loop.
- [[ai-for-science]] — automated model discovery from physical measurements.
- [[code-generation]], [[llm-agent]] — coding agents as the search operator.
- [[quality-diversity]] — the minimal-criterion archive draws on open-ended and QD search to avoid deception.
- [[recursive-self-improvement]] — related LLM-in-the-loop program evolution (AlphaEvolve, ShinkaEvolve), contrasted here.
- [[reasoning-effort]] — main runs use maximum reasoning effort.
- [[sakana-ai]], [[claude-code]], [[claude-opus-4-8]].

## References

- [arXiv:2612.11280](https://arxiv.org/abs/2612.11280)
- Novikov et al., *AlphaEvolve* (2025); Lange et al., *ShinkaEvolve* (2026); Romera-Paredes et al., *FunSearch* (2024).
- Shojaee et al., *LLM-SR* (2025); Holt et al., *HDTwinGen* (2024); Cranmer, *PySR* (2023).
- Ohana et al., *The Well* (2024); Hu et al., *RealPDEBench* (2026).
- Tang et al., *Sakana Fugu technical report*, arXiv:2606.21228 (2026).
