---
title: "Self-Improvement Memory Enables Continual Recursive Self-Improvement"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - self-improvement-memory-continual-rsi-yu-2026.md
arxiv_id: "2611.18856"
year: 2026
authors:
  - Xin Yu
  - Fei Xia
  - Jiaqi Pan
  - Youbao Tang
  - Chengzhi Liu
  - Adams Yu
  - Sicong Jiang
  - Yanfei Chen
  - Lingzhou Xue
  - Ting Yu
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Self-Improvement Memory Enables Continual Recursive Self-Improvement

**Xin Yu et al.** ([[google|Google]] Cloud AI, [[deepmind|Google DeepMind]], Google Cloud AI Research, Penn State) — [arXiv:2611.18856](https://arxiv.org/abs/2611.18856), cs.LG, 13 Nov 2026.

## Summary

Harness optimization ([[recursive-self-improvement]] over agent harnesses) is usually run with a fixed policy model and benchmark. This paper studies **Continual RSI (CRSI)**: keep optimizing an evolved harness after the benchmark changes (cross-dataset, policy fixed) or the policy model changes (cross-model, benchmark and split fixed). The harness alone does not say why earlier edits were made or how they did, so the target run may repeat or undo them blindly.

**Self-Improvement Memory (SIM)** is memory for the harness *optimizer*, not the task policy. Entries are grouped by recurring harness problem (root cause, e.g. premature completion). Each attempt stores the edit and rationale, predicted and observed task outcomes (predictions logged before evaluation), and provenance (domain, benchmark, policy, round). The proposer gets the full SIM in its system prompt and the selector reads it too, with no retrieval or truncation. Only the selected edit is recorded each round, including regressions. The loop follows [[meta-harness-lee-2026|Meta-Harness]]: N=10 rounds, k=5 candidates per round.

## Key points

- **Conditions.** Cold Start (seed, no SIM), Harness Transfer (evolved harness, no SIM), Problem-Only Memory (root causes only), Full SIM. All share target policy, tasks, and budgets.
- **Domains.** Coding: [[terminal-bench|Terminal-Bench]] 2.1 → TB4 (seeds: minimal AHE and Terminus-2). Text classification: 3-dataset → 8-dataset suite. Workspace: Harvey LAB → JobBench/GDPval/APEX-Agents. Engineering: EngDesign → Frontier-Eng. The workspace and engineering setups reuse [[rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026|RRSI]]'s environments.
- **Cross-dataset (Gemini 3.8 Flash policy).** Full SIM finishes highest in all 6 settings: +2.43 to +4.35 over Harness Transfer and +0.20 to +6.06 over Problem-Only Memory. Problem-Only Memory is mixed (−1.82 to +2.40 vs. Harness Transfer).
- **Source gains don't guarantee a good start.** The FewShotAll evolved harness starts at 72.92 on the target vs. the seed's 75.72. Harness-only continuation reaches 74.12, below Cold Start (75.92); Full SIM reaches 77.92.
- **Cross-model (Claude Opus 5.5 → Gemini 3.8 Flash).** The Opus-evolved harness starts below Gemini's seed in every domain (by 0.60 to 5.48). Full SIM beats harness-only continuation by 3.60–11.33. Workspace: both start at 68.41; Full SIM reaches 84.75 vs. 73.42.
- **Generation chain (TB2.1).** Carrying harness + SIM across Gemini generations beats fresh RSI on 3.5 Flash (+3.5) and 3.8 Flash (+1.6) but trails on Gemini 4 Argon (94.8 vs. 95.6).
- **Ten paired coding runs (Terminus-2, TB2.1 → TB4).** SIM wins 9/10. Mean 21.70 vs. 19.33 from a 18.36 start; +2.36 points (95% CI [1.05, 3.68], paired t(9)=4.06, p=0.003).
- **One harness for many models.** Unified synthesis with feedback from Grok, Opus, and Gemini reaches 75.24 held-out, about the same as per-model harnesses (75.20) and above the shared seed (73.28).
- **Mechanism.** With SIM, the proposer keeps an inherited completion gate and adds target checks (feasibility vs. optimality). Without SIM, the run tightens the gate, repairs deadlocks twice, and credits the gate to itself.
- **Limits.** Repeated runs only in coding; other domains use one run per condition. Only compatible harness interfaces are tested. The workspace judge is an LLM ([[llm-as-a-judge]]).

## Concepts & entities

- [[recursive-self-improvement]] — harness RSI, extended to continual settings.
- [[agentic-harness-engineering]] — the harness is the object being optimized.
- [[memory-evolution]] — SIM is an evolving optimizer-side memory.
- [[continual-learning]] — continuation across benchmark and model changes.
- [[meta-harness-lee-2026]] — base proposer/selector loop; text-classification seeds.
- [[agentic-harness-engineering-lin-2026]] — AHE seed harness for coding.
- [[rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026]] — source of workspace/engineering environments.
- [[are-self-evolving-agents-continual-learners-chen-2026]] — related retention/interference work cited.
- [[terminal-bench]], [[react]], [[mcp]] — coding benchmark; seed agent over an MCP tool gateway.
- [[claude-opus-5-5]] — source policy in cross-model transfer.
- [[google]], [[deepmind]] — author affiliations.

## References

- [arXiv:2611.18856](https://arxiv.org/abs/2611.18856)
- Lee et al. 2026, Meta-Harness; Lin et al. 2026, AHE; Xia et al. 2026, RRSI.
- Luo et al. 2026, HarnessBank — groups candidate harnesses by problem (closest memory design).
