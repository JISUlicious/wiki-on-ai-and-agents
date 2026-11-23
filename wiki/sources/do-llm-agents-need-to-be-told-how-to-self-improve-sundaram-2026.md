---
title: "Do LLM Agents Still Need to Be Told How to Self-Improve?"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - do-llm-agents-need-to-be-told-how-to-self-improve-sundaram-2026.md
arxiv_id: "2611.23219"
year: 2026
authors:
  - Shobhita Sundaram
  - Cansu Sancaktar
  - Phillip Isola
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Do LLM Agents Still Need to Be Told How to Self-Improve?

**Shobhita Sundaram, Phillip Isola** ([[mit|MIT]] CSAIL), **Cansu Sancaktar** (University of Tübingen) — [arXiv:2611.23219](https://arxiv.org/abs/2611.23219), cs.LG, 17 Nov 2026.

## Summary

The paper asks whether capable models still need humans to specify *how* to self-improve. A frozen LLM **teacher** gets a general goal: improve a **player** (another instance of the same model) at unseen games by writing text artifacts (prompt, skill files). It gets a budget and four tools: Read, Write, Bash, and Gameplay. There is no prescribed loop, no real games, and no validation scores. The Gameplay tool runs a teacher-written PuzzleScript game in a fresh player session and returns score and transcript. Uncompilable or unwinnable games are rejected.

The teacher runs in a stripped-down [[claude-code|Claude Code]] or [[pi-mono|Pi]] session: no default system prompt, memory, web search, or subagents. Budget: 20 context updates and 150 gameplays. Three teacher sessions per model; low reasoning effort; 20k tokens per turn.

## Key points

- **Newer models self-improve; older ones don't.** On PuzzleScript-t20, gains over the default-context player are +20% for Claude Opus-5, +10% for [[gpt-6-astra|GPT 6-Astra]], and +6% for GLM 5.3. Claude Opus-4.6, GPT 5.6-Sol, and GLM-4.7 show little or no gain.
- **Matches a prescribed optimizer.** At matched rollout budgets, Opus-5's self-organized learning on self-generated games reaches about the same PS-t20 score as [[gepa|GEPA]] hill-climbing on 20 real in-distribution games.
- **Recognizable strategies.** Effective teachers run A/B tests (same game with and without artifacts) and generate fewer trivial games. Some write BFS solvers and random level generators to filter for difficulty, and design adversarial games to stress-test their advice. An LLM judge (GPT 6-Astra) scores sessions on Zimmerman's 13 self-regulated-learning subprocesses; better self-learners score higher.
- **Learnability-seeking.** Most generated games are easy and quickly dropped. Replays concentrate on games with low-to-medium observed win rates (20–60% for Opus-5 and GLM 5.3), an inverted U like UED / asymmetric self-play learnability objectives.
- **Transfer (Opus-5, PS-t20-trained context).** PS-t20 +20%, PS-t30 +9%, ARC-AGI-3 Level 1 +21%, MazeBench SPL +0.15 (3D navigation in isometric ASCII).
- **Toolset ablation.** Read-Write alone beats baseline but recovers under 50% of the Gameplay gain on most benchmarks. Adding Bash helps more; one Bash-only teacher wrote its own game simulators unprompted. Python games recover nearly all PuzzleScript gains in 3 of 4 cases.
- **Information vs. overfitting.** Richer descriptions of the eval games or matching the t20 turn/token budget raise in-distribution scores but cut transfer (ARC-AGI-3 plateaus; PS-t30 falls).
- **Cross-model artifacts.** Opus-5 player: 25.4% → 47.5% with GPT 6-Astra's artifacts. GPT 6-Astra: 67.1% → 72.1% with Opus-5's.
- **Safety note.** Leaving out an explicit self-improvement loop does not prevent self-improvement.

## Concepts & entities

- [[recursive-self-improvement]], [[self-improving-agent]] — self-constructed improvement procedures.
- [[skill-optimization]], [[agent-skills]] — teacher-written skill files as the learned artifact.
- [[gepa]] — prescribed prompt-optimization comparator.
- [[arc-agi-3-arc-prize-foundation-2026]] — ARC-AGI-3, a transfer benchmark.
- [[harness-engineering-self-improvement-weng-2026]], [[meta-harness-lee-2026]], [[darwin-godel-machine]], [[agentic-context-engineering]] — related context/harness optimization the paper contrasts.
- [[claude-code]], [[pi-mono]] — teacher harnesses.
- [[gpt-6-astra]], [[z-ai]] (GLM), [[anthropic]], [[openai]] — model families tested.
- [[mit]] — affiliation.

## References

- [arXiv:2611.23219](https://arxiv.org/abs/2611.23219) · project page: https://ssundaram21.github.io/self-org/
- Zimmerman 2000/2002, self-regulated learning; Sukhbaatar et al. 2018, asymmetric self-play.
- Concurrent: Wu et al. 2026, ASPIRE; Xue and Yang 2026, Open-Ended Optimization.
