---
title: Skill Library
type: concept
created: 2026-05-16
updated: 2026-12-16
sources:
  - voyager-wang-2023.md
  - exo-self-improving-systems-runtime-krentsel-2026.md
  - demystifying-autoresearch-harness-mlevolver-tam-2026.md
  - who-verifies-the-verifier-co-evolving-graders-zhang-2026.md
status: draft
importance: medium
tags:
  - 2023
---

# Skill Library

A **skill library** is a growing collection of executable code skills that an agent has learned and can retrieve by natural-language description. Introduced by [[voyager]] ([[voyager-wang-2023|Wang et al. 2023]]) for open-ended Minecraft play, each skill is a self-contained code function indexed by the embedding of its NL description. When the agent encounters a new task it retrieves the top-k most relevant skills and writes new code that *composes* them — by never overwriting prior skills, the system avoids the catastrophic forgetting that plagues weight-update approaches.

The skill library is the [[procedural-memory|procedural-memory]] ancestor of the modern `SKILL.md` packaging convention: a discoverable, descriptor-keyed bundle of executable behavior that an LLM can load on demand.


> [!note] Skill creation has to be required
> Voyager's library grows because its curriculum *requires* a new verified skill at each step. When creation is left to the agent's own initiative, it does not happen: [[what-is-missing-from-ai-post-training-ai-lim-2026|Lim et al. 2026]] gave an agent a `create-skill` meta-skill and explicit instructions, and it read skills 18–60 times per run but **created zero** in every run. At the other extreme, uncurated accumulation fragments instead of compounding ([[continualskillbench-guan-2026|ContinualSkillBench]], [[catastrophic-remembering]]). A skill library works when the loop mandates and gates creation.

## Where it appears

- [[voyager]] — Minecraft lifelong-learning agent; canonical implementation.
- [[procedural-memory]] — the cognitive category the skill library realizes.
- [[mirix]] — procedural-memory role generalizes the skill-library pattern across domains.

## References

- [[voyager-wang-2023]]

## Related 2026 sources

- [[continualskillbench-guan-2026]] — never-overwriting has its own cost: selection and maintenance burden scaling with a fragmented library. GPT-4o accumulated 384 skills at quality 5.68 vs GPT-5.3-Codex's 205 at 7.94
- [[catastrophic-remembering]] — the general form of that cost, measured across six papers
- [[lessons-from-building-claude-code-how-we-use-skills-shihipar-2026]] — Anthropic's internal skill practice: categories, gotchas sections, trigger-style descriptions, on-demand hooks
- [[exo-self-improving-systems-runtime-krentsel-2026]] — Exo: the agent edits its own harness at runtime as an ordinary action; 12–53% lower model cost on an open-world game vs. Codex and Pi
- [[demystifying-autoresearch-harness-mlevolver-tam-2026]] — Autoresearch harness ablation: per-attempt context folding beats recency truncation; skill-library deletion adds most (+4.1%)
- [[who-verifies-the-verifier-co-evolving-graders-zhang-2026]] — Co-evolved inspectable verifiers from typed drawback detectors; a vacuous always-pass verifier trains skills just as well, so task score cannot certify a verifier
