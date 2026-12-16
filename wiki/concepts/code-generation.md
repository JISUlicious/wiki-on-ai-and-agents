---
title: Code Generation
type: concept
created: 2026-06-19
updated: 2026-12-16
sources:
  - agentcoder-huang-2023.md
  - coding-agents-over-edit-delta-residue-goel-2026.md
  - autosim-programmatic-discovery-physical-dynamics-wilson-2026.md
status: draft
importance: high
tags:
  - 2026
---

# Code Generation

Code generation is the task of producing source code from natural-language specifications or partial context. It ranges from completing single functions to resolving whole repository-level issues, and is commonly evaluated on benchmarks such as HumanEval and [[swe-bench]]. Agentic systems increasingly treat code generation as an iterative loop within a [[code-as-harness]] environment.

## References

- [[agentcoder-huang-2023]]
- [[coding-agents-over-edit-delta-residue-goel-2026]] — Delta Residue Attribution: most extra agent-patch lines are tests/docs; ~11% of agent code units are unneeded, and 89% of those change behaviour
- [[autosim-programmatic-discovery-physical-dynamics-wilson-2026]] — AutoSim (Sakana): coding agents search for complete executable simulation programs that reproduce physical measurements
