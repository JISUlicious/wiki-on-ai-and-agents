---
title: "Test-Time Compute Scales Better with Parallel Agent Teams"
type: source
created: 2026-12-16
updated: 2026-12-23
sources:
  - parallel-agent-teams-test-time-compute-wang-2026.md
arxiv_id: "2611.09798"
year: 2026
authors:
  - Junlin Wang
  - Haozhe Chen
  - Ang Li
  - Rahul Chalamala
  - Zhuang Liu
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Test-Time Compute Scales Better with Parallel Agent Teams

**Junlin Wang, Haozhe Chen** (equal contribution), **Ang Li, Rahul Chalamala, Zhuang Liu** (Duke, Modal Labs, [[princeton-university]], NYU) — [arXiv:2611.09798](https://arxiv.org/abs/2611.09798), cs.AI, 6 Nov 2026. Code: github.com/modal-projects/parallel-agent-teams-scaling.

## Summary

On long-horizon tasks with a verifier (only the best submission counts), there are two usual ways to spend a budget of B agents: **best-of-N over independent agents**, which saturates fast, and **one big collaborating team**, which is a single sample and stops improving. The paper samples **many small teams in parallel** and keeps the best team's result. Each team is "flat": about ten agents, each with its own sandbox, sharing a forum where anyone can post notes; no roles or manager.

Setup: 12 tasks from six benchmarks (EdgeBench, MLS-Bench, ExploitBench, KernelBench, KernelBench-Verified, TopOpt) across nine domains, from GPU kernels to Lean formalization and browser exploits. Each agent works 12 hours in the Codex harness ([[codex-cli]]). Main model: [[qwen|Qwen3.8-27B]]; repeated with DeepSeek V4.1 Flash.

## Key points

- **vs. parallel agents.** At 100 agents, ten teams of ten beat best-of-100 agents on 10 of 12 tasks. Averaged over tasks, teams score 10% higher at a budget of 10 agents and 27% higher at 100. Largest gain on Carleson Formalization: 54.8 vs. 19.0.
- **vs. one big team.** Ten teams of ten beat one team of 100 by 8–30% on all four tasks tested. A single team's score *drops* from 64 to 100 agents on all four; large teams converge on one solution.
- **Saturation.** Best-of-N over agents reaches 60–94% of its 100-agent gain by 20 agents. From 10 to 20 agents, each added agent adds 1.27% to teams vs. 0.64% to independent agents.
- **Cost vs. frontier model.** A Qwen3.8-27B team of ten costs about one or two GPT-5.6-sol agents. At equal spend, teams beat five GPT-5.6-sol agents on 4 of 8 tasks. The frontier model has a high mean but low variance, so sampling it more adds little.
- **Statistical model.** If a sample's score is N(μ, σ²) and each sample costs c agents, expected best ≈ μ + σ·√(2 ln(B/c)). A higher mean counts fully at every budget, while a 10× cost loses only about σ·ln c / √(2 ln B). At B = 200, a mean gain of 0.88σ pays for 10× cost. Measured team means exceed agent means by 0.5σ–4.4σ; the model predicts the sign of the gain on 9 of 12 tasks (it fails where scores are far from normal).
- **Longer sessions lose.** One 12-hour agent (52.7) barely beats a 6-hour one (52.0) on Graph Node Classification; a team of two 6-hour agents adds 5.4 points at the same cost.
- **A manager hurts.** Replacing the forum with an orchestrator that assigns work and collects reports lowers scores by 14–37% vs. flat teams. Workers wait on the orchestrator and cannot share findings directly.
- **What teams share.** Posts mostly report attempts and scores, tagged WIN/FAIL. Habits spread without roles; agents copy a peer's new best within minutes. This copying helps small teams and causes convergence in large ones.

> [!note] Contrast with LOrE
> [[lore-orchestrate-own-exploration-wu-2026]] finds that a *trained* orchestrator improves exploration, while this paper finds that an *untrained* manager makes teams worse than a flat forum. The two differ in task type (proof search vs. verifier-scored optimization) and in whether the orchestrator is trained.

> [!warning] Contradiction
> [[evidence-from-scaling-agents-anthropic-2026]] reports no drop at 100 agents: its 100-agent teams finish level with smaller ones at equal agent-hours. Model, tasks and coordination method all differ, so the cause is open.

## Concepts & entities

- [[test-time-compute]] · [[inference-time-compute]] · [[verifier]] — best-of-N with a scorer.
- [[multi-agent]] · [[multi-agent-memory]] — flat teams sharing a forum.
- [[learned-orchestration]] · [[subagents]] — the manager/orchestrator variant that underperforms.
- [[scaling-laws]] — the mean/variance/cost model of best-of-N scaling.
- [[qwen]] · [[deepseek]] · [[codex-cli]] · [[princeton-university]].

## References

- [arXiv:2611.09798](https://arxiv.org/abs/2611.09798)
- Brown et al. (2024) *Large Language Monkeys*; Snell et al. (2024) on test-time compute; Qian et al. (2025) on scaling multi-agent teams.
