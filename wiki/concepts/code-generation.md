---
title: Code Generation
type: concept
created: 2026-06-19
updated: 2026-12-29
sources:
  - do-users-write-more-insecure-code-ai-assistants-perry-2023.md
  - agentcoder-huang-2023.md
  - coding-agents-over-edit-delta-residue-goel-2026.md
  - autosim-programmatic-discovery-physical-dynamics-wilson-2026.md
status: draft
importance: high
tags:
  - 2026
---

# Code Generation

Code generation is the task of producing source code from natural-language specifications or partial context. It ranges from completing single functions to resolving whole repository-level issues, and is commonly evaluated on benchmarks such as HumanEval and [[swe-bench]]. Agentic systems increasingly treat code generation as an iterative loop within a [[code-as-harness]] environment; see [[coding-agent]].

## References

- [[do-users-write-more-insecure-code-ai-assistants-perry-2023]] — Perry et al. (CCS 2023): Codex-assisted users wrote less secure code on 4 of 5 tasks yet believed it more secure; see [[ai-coding-perception-gap]]
- [[early-2025-ai-experienced-os-developer-productivity-becker-2025]] — METR RCT: experienced OSS developers 19% slower with Cursor + Claude 3.5/3.7, while believing they were 20% faster
- [[dont-trust-dont-verify-developer-security-attention-khalid-2026]] — 100 developers could not tell secure from insecure AI suggestions (37.7% vs 35.0%), though confidence tracked actual security

- [[agentcoder-huang-2023]]
- [[coding-agents-over-edit-delta-residue-goel-2026]] — Delta Residue Attribution: most extra agent-patch lines are tests/docs; ~11% of agent code units are unneeded, and 89% of those change behaviour
- [[autosim-programmatic-discovery-physical-dynamics-wilson-2026]] — AutoSim (Sakana): coding agents search for complete executable simulation programs that reproduce physical measurements
- [[asuka-bench-underspecified-intent-wang-2026]] — vague web-app requests over three feedback rounds: best setup 56.6% → 90.1%
