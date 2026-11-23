---
title: "EfficientSkill: Learning Skills for Token-Efficient Multi-Turn Agents"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - efficientskill-token-efficient-agents-shah-2026.md
arxiv_id: "2611.19823"
year: 2026
authors:
  - Deep Shah
  - Sanket Badhe
  - Nehal Kathrotia
  - Priyanka Tiwari
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# EfficientSkill: Learning Skills for Token-Efficient Multi-Turn Agents

**Deep Shah, Sanket Badhe, Nehal Kathrotia** ([[google|Google]]), **Priyanka Tiwari** ([[purdue-university|Purdue University]]) — [arXiv:2611.19823](https://arxiv.org/abs/2611.19823), cs.CL, 15 Nov 2026.

## Summary

Reflective [[skill-optimization|skill optimizers]] such as EvoSkill and [[gepa|GEPA]] revise agent instructions from failed rollouts and optimize for accuracy only. Over many rounds they pile up edge-case rules, so prompts bloat, output tokens grow, and agents fall into hesitant re-inspection loops. In multi-turn APIs the whole history is resent every turn, so input cost grows quadratically with turns.

EfficientSkill is a two-phase method. A skill is a pair (I, T): Markdown instructions ([[skill-md-format|SKILL.md]]) plus workspace utilities (`tools.py`) whose bodies cost no prompt tokens, only call signatures. **Phase 1** (Repair) starts from a minimal seed and fixes failures with no token penalty, reaching an anchor skill with validation accuracy A\*. **Phase 2** (Prune) warm-starts from that anchor and minimizes episodic output tokens: it tightens prose, bounds turns, and moves reusable code into `tools.py`. A candidate is accepted only if accuracy ≥ 0.90·A\* and output tokens drop ≥5% (δ = 0.05).

## Key points

- **Setup.** MATH-500, [[alfworld|ALFWorld]], SpreadsheetBench; 20/10/70 train/val/test splits, N_test = 280. Target agents: [[claude-opus-5-5|Claude Opus 5.5]], Gemini 3.8 Flash, Grok 4.1 Fast, [[gemma|Gemma 4]] 26B. Meta-optimizer: Claude Opus 5.5. Baseline: unconstrained EvoSkill on the same Phase 1 schedule.
- **Output compression.** Fewer output tokens on 11 of 12 model–benchmark pairs, 38–80% on 9 of 12. Examples: Opus on MATH-500 426 → 102 (−76%); Gemini on ALFWorld 5,704 → 1,155 (−79.7%). The exception is Gemma on ALFWorld (+4.4%; it emits no reasoning tokens), though fewer turns still cut its cost by 36.7%.
- **Pruning as regularization.** Four-model mean test accuracy rises on every benchmark: MATH-500 81.1 → 82.8, ALFWorld 87.9 → 89.0, SpreadsheetBench 62.9 → 70.4. On SpreadsheetBench, Gemini 58.2 → 72.5 (+14.3) and Grok 57.5 → 75.0 (+17.5).
- **Why the gains.** EvoSkill grew SpreadsheetBench prompts to 908–1,521 words with an empty `tools.py`. Under EvoSkill, 26.1% of Gemini's turns ran no code; EfficientSkill cut that to 14.1% and 20-turn timeouts by 60% (45 → 18). Grok's premature Turn-1 exits fell 18.2% → 3.2%.
- **Warm start matters.** Pruning directly from the seed stalls and reverts: 3.6% (SpreadsheetBench/Gemini) and 43.2% (ALFWorld/Gemma) vs 72.5% and 81.1% when warm-started.
- **Serving cost.** SKILL.md shrinks 20–59% in words; billed input tokens drop 8–66%; serving cost falls on all 12 pairs (25–67% on 10 of 12 uncached). With full-prefix [[kv-cache|KV caching]], cost still falls 31–75% on 10 of 12, since output tokens and new observations are not cached.
- **Limits.** The gate uses output tokens, not dollar cost. Opus meta-optimizer calls add about $1.80–$9.36 per run, which dominates cost on cheap runs. A 5,000-token output cap truncated some `tools.py` drafts.

## Concepts & entities

- [[agent-skills]] — the skill-package form (instructions + scripts) being optimized.
- [[skill-optimization]] — reflective skill evolution; EfficientSkill adds a token objective.
- [[skill-md-format]] — instructions live in SKILL.md.
- [[gepa]] — accuracy-only reflective optimizer cited as related work.
- [[context-engineering]] — fewer turns and shorter prompts shrink replayed history.
- [[kv-cache]] — savings hold under provider prefix caching.
- [[alfworld]] — one of three benchmarks.
- [[claude-opus-5-5]], [[gemma]] — evaluated agents; Opus also the meta-optimizer.
- [[google]], [[purdue-university]] — author affiliations.

## References

- [arXiv:2611.19823](https://arxiv.org/abs/2611.19823)
- Alzubi et al. 2026 (EvoSkill) — the accuracy-only baseline.
- Gao et al. 2026 (SkillReducer) — post-hoc static compression (−27% input tokens) that does not cut output.
