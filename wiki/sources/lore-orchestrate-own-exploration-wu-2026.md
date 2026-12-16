---
title: "Training Language Models to Orchestrate Their Own Exploration"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - lore-orchestrate-own-exploration-wu-2026.md
arxiv_id: "2612.13552"
year: 2026
authors:
  - Ian Wu
  - Yuxiao Qu
  - Amrith Setlur
  - Shilun Li
  - Xuandi Ren
  - Satyaki Chakraborty
  - et al. (incl. Venkatesan Guruswami, Aviral Kumar)
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Training Language Models to Orchestrate Their Own Exploration (LOrE)

**Ian Wu, Yuxiao Qu, Amrith Setlur, … Aviral Kumar** ([[cmu]], [[uc-berkeley]], [[amazon]] AGI SF Lab) — [arXiv:2612.13552](https://arxiv.org/abs/2612.13552), cs.LG, 8 Dec 2026. Code: github.com/IanYHWu/LOrE.

## Summary

Long chains of thought stop exploring. On research-level theoretical CS problems, the share of a [[qwen|Qwen3.5-9B]] CoT spent on *new* high-level directions falls from 58% in the first octile to under 5% in the last; the rest goes to continuing and verifying approaches already chosen, even on problems the model ultimately fails. The authors call this **exploration contraction**. Harnesses that add compute across calls (RC compaction, RSA aggregation) slow it but do not stop it.

An orchestrator that explicitly picks complementary directions and delegates each to a parallel executor should help, but untrained open-weight models are bad at the role. They solve the problem themselves instead of delegating, propose redundant directions (about 47% redundant for Qwen3.5-9B), and stop early (Inkling-2-Small terminates early on 86% of failed trajectories). Scaling from 9B to 122B does not fix this.

**LOrE** (Learning to Orchestrate Exploration) trains the orchestrator in two stages: (1) **midtraining** on ~1.8B tokens of synthetic orchestration rollouts built from FineProofs Olympiad proofs and TCS problems, with separate orchestration, execution and final-answer examples; (2) **multi-turn RL** (CISPO, ~200 steps, T = 8 turns, K = 5 directions per turn) with a frozen midtrained copy as executor.

## Key points

- **Results (Table 3).** Qwen3.5-9B CoT → LOrE-RL-9B: TCSBench 11.1 → 34.2, ArxivMath 20.8 → 40.6, IMO-Proof Bench 25.8 → 62.2, HLE-Diamond 4.6 → 13.3. Qwen3.6-27B CoT → LOrE-RL-27B: 21.3 → 56.7, 34.7 → 64.6, 44.8 → 82.5, 11.5 → 26.5. Out-of-domain FrontierScience Olympiad also improves (68.3 → 74.0 at 27B).
- **Test-time scaling.** Gains keep growing past 1M generated tokens; averaged gain over standard RL + CoT reaches roughly 20–30 points.
- **Exploration bonus.** An LLM judge scores each proposed direction for progress and redundancy; each good, nonredundant direction adds 0.05 reward (cap 0.25 per turn), only for the first 100 steps. Removing the bonus or keeping it throughout both hurt.
- **Context buffer.** Rollouts restart from stored partial explorations (depth up to 2) so RL can train deep orchestration without regenerating early turns.
- **Both stages are needed (Tables 4–5).** RL without midtraining ("Direct LOrE") reaches only 13.4 on TCSBench; PARL-style spawning RL gets 19.0; a trained RC (compaction) baseline gets 29.9; LOrE-RL-9B gets 34.2. Distilling DeepSeek CoTs at the same token budget does not match orchestration midtraining.
- **Orchestrator transfers.** LOrE-RL-27B orchestrating DeepSeek-V4-Flash executors scores 68.2 on TCSBench vs. 61.3 when DeepSeek-V4-Flash orchestrates itself.
- **Diversity is causal.** Replacing distinct directions with duplicates lowers scores; key contributing directions often appear at turn seven or later.
- **New benchmark.** TCSBench: 120 proof problems from 60 TCS papers published in 2026, with reference solutions and rubrics.

## Concepts & entities

- [[test-time-compute]] · [[inference-time-compute]] · [[chain-of-thought]] — exploration contraction is a limit of scaling a single CoT.
- [[learned-orchestration]] · [[multi-agent]] · [[subagents]] — orchestrator/executor split, trained rather than prompted.
- [[agentic-rl]] · [[reinforcement-learning]] · [[outcome-based-reward]] — multi-turn RL with an exploration bonus.
- [[llm-as-a-judge]] — scores direction progress/redundancy and grades rubric problems.
- [[context-compaction]] — RC, the compaction baseline.
- [[qwen]] — base models; [[cmu]], [[uc-berkeley]], [[amazon]] — affiliations.

## References

- [arXiv:2612.13552](https://arxiv.org/abs/2612.13552); project site cmu-aire.github.io/LOrE
- Baselines: RC (reasoning with compaction), RSA (recursive self-aggregation), PARL (parallel-agent RL), CISPO.
- Cai et al. (2026) "idea basins" in autoresearch agents — concurrent related observation.
