---
title: Amazon
type: entity
created: 2026-09-29
updated: 2026-12-16
sources:
  - sage-skill-library-wang-2025.md
  - gated-sparse-attention-shen-2026.md
  - lore-orchestrate-own-exploration-wu-2026.md
  - harness-delta-attribution-ding-2026.md
  - who-verifies-the-verifier-co-evolving-graders-zhang-2026.md
status: draft
importance: low
tags:
  - org
---

# Amazon

Technology company whose cloud division, AWS, is the part that appears in this wiki. So far it shows up as an industrial affiliation on two papers, not as a model provider.

## In this wiki

- **[[sage-skill-library-wang-2025|SAGE]]** (2025) — **AWS Agentic AI** is the industrial home: most co-authors are there, and the first author interned there. SAGE folds skill generation into [[grpo|GRPO]] training so a [[self-improving-agent]] builds a [[skill-library]] across chains of tasks. It is evaluated on [[appworld|AppWorld]] with a [[qwen-2-5|Qwen2.5]]-32B base warm-started on [[claude-3-5-sonnet|Claude 3.5 Sonnet]] trajectories. Code is published under the `amazon-science` GitHub organization.
- **[[gated-sparse-attention-shen-2026|Gated Sparse Attention]]** (2026) — the paper has no affiliation line, so the only signal is the email domains. Alfred Shen has an `amazon.com` address and Aaron Shen a [[uc-berkeley]] one. The paper adds dual gating and adaptive sparsity to DeepSeek's lightning indexer ([[sparse-attention]]).

> [!note] Thin coverage
> Neither paper is an Amazon lab release. Add model-level work (e.g. Nova) or AWS inference infrastructure here if later sources cover them.

## Related

- [[skill-library]] · [[self-improving-agent]] · [[sparse-attention]] · [[uc-berkeley]] · [[deepseek]]

## References

- [[sage-skill-library-wang-2025]] · [[gated-sparse-attention-shen-2026]]
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE: trained orchestrator delegating complementary directions to parallel executors counters exploration contraction (TCSBench 11.1 → 34.2 at 9B)
- [[harness-delta-attribution-ding-2026]] — Harness-Delta Attribution: overfitting explains 54% and test-time scaling 14% of harness-evolution search-set gains on average
- [[who-verifies-the-verifier-co-evolving-graders-zhang-2026]] — Co-evolved inspectable verifiers from typed drawback detectors; a vacuous always-pass verifier trains skills just as well, so task score cannot certify a verifier
