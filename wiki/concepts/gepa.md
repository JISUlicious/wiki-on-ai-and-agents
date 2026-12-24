---
title: GEPA (Genetic-Pareto prompt optimizer)
type: concept
created: 2026-10-08
updated: 2026-12-23
sources:
  - gepa-agrawal-2025.md
  - adk-optimize-docs-2026.md
  - reapo-react-agents-prompt-optimization-dumitrescu-2026.md
  - exo-self-improving-systems-runtime-krentsel-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - spotify-conversational-rec-self-improvement-palumbo-2026.md
  - winners-curse-self-improvement-loops-hu-2026.md
  - self-evolving-memory-failure-modes-fang-2026.md
  - ps-harness-coding-agents-prompt-scientists-badhe-2026.md
  - anchoropt-runtime-optimization-agent-harnesses-sun-2026.md
status: complete
importance: high
---

# GEPA (Genetic-Pareto)

A **reflective, evolutionary prompt optimizer** for LLM systems and agents. It comes from [[gepa-agrawal-2025|Agrawal et al.]] (UC Berkeley, Stanford, Databricks, MIT and others): [arXiv:2507.19457](https://arxiv.org/abs/2507.19457), July 2025, ICLR 2026 Oral. The open-source package is `gepa`.

**One-line idea:** instead of compressing each rollout to a scalar reward for a policy gradient, have an LLM **read the trajectory and the evaluator's feedback in natural language**, then rewrite the prompt. A **Pareto front** over individual training instances keeps the search diverse.

## The loop

1. Pick a candidate from the Pareto set: the candidates that are best on at least one instance, sampled by how many instances they lead.
2. Run it on a small minibatch and collect the execution traces plus `feedback_text` from an extended metric μ_f (compiler errors, per-hop judgments, human explanations).
3. A reflection LM diagnoses the failures and rewrites **one module's** instruction.
4. Keep the child if it improves the minibatch. Score it on the Pareto set and add it to the pool.
5. Optionally **Merge**: crossover between lineages with complementary modules.

## What it showed

- On Qwen3 8B, GEPA beat GRPO (24K rollouts) on **5 of 6** tasks using **up to 35× fewer rollouts**. GRPO won on AIME-2025 (38 vs 32).
- It beat MIPROv2, TextGrad and Trace on both models tested.
- Instruction-only optimization beat joint instruction-plus-example optimization.
- Evolved prompts were shorter (up to 9.2×) and transferred across models.
- Pareto selection beat greedy (+12.4 vs +6.1 aggregate) and beam search.
- It also works as inference-time search for code (NPU and CUDA kernels) and for **adversarial** prompts (AIME pass@1 fell from 76% to 10% with GPT-5 Mini).

## Why it matters

- **Learning in language vs learning in weights.** GEPA is the clearest result in the wiki that, for adapting a system to a task, an LLM editing text from rich feedback can rival RL with verifiable rewards ([[grpo]], [[deepseek-r1]]) at a fraction of the samples. It does this without touching weights, so it also works on closed models.
- **The feedback text is the key ingredient.** It is the [[verifier]] thesis seen from the optimizer's side: the quality and specificity of the evaluation signal sets the ceiling.
- **A general engine.** Later systems reuse GEPA-style search to evolve contexts ([[agentic-context-engineering|ACE]] uses it as a baseline), skills ([[skill-optimization]]) and harnesses ([[agentic-harness-engineering]], [[meta-harness-lee-2026]]).

## Adoption

| When | Marker |
|---|---|
| 2025 | Integrated into [[dspy\|DSPy]] and llama-prompt-ops (per the paper) |
| 2026-03-12 | [[google-adk\|Google ADK]] 1.27.0: `adk optimize` CLI with GEPARootAgentPromptOptimizer (root instructions), experimental ([[adk-optimize-docs-2026]]) |
| 2026-06-18 | Google ADK 2.3.0: GEPARootAgentOptimizer (root plus skill instructions), Python API only |
| 2026 | MLflow GenAI judge alignment offers GEPA via DSPy ([[mlflow-genai-evaluation-docs]]) |

## Critiques and open issues

- **Brevity bias.** ACE argues that GEPA-style optimizers collapse prompts toward short, generic instructions and lose domain detail. GEPA's own paper counts shortness as an advantage. Both views are recorded, not reconciled.
- **Budget accounting.** Most rollouts go to validation-set scoring; train rollouts alone are 79–737. The headline "35× fewer" compares total rollouts with GRPO's training rollouts.
- **Merge is unreliable:** it helps on some tasks and hurts on others (IFBench, Qwen).
- **Dual use:** the same search finds adversarial instructions that sharply degrade reasoning.

## Related

[[prompt-optimization]] · [[dspy]] · [[agentic-context-engineering]] · [[skill-optimization]] · [[self-improving-agent]] · [[reflexion]] · [[grpo]] · [[verifier]] · [[google-adk]]

## References

- [[gepa-agrawal-2025]]
- [[adk-optimize-docs-2026]]
- [[reapo-react-agents-prompt-optimization-dumitrescu-2026]] — ReAPO: a single ReAct agent over an MCP toolset, refining one greedy prompt lineage, as a prompt optimizer vs. GEPA / MIPROv2
- [[exo-self-improving-systems-runtime-krentsel-2026]] — Exo: the agent edits its own harness at runtime as an ordinary action; 12–53% lower model cost on an open-world game vs. Codex and Pi
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: 24 vision/robotics tasks where agents improve both solution and own harness; self-improvement works in 85% of runs, Opus 5.5 leads (91.6)
- [[spotify-conversational-rec-self-improvement-palumbo-2026]] — Spotify: synthetic multi-turn dialog plans + LLM-judge self-improvement loops to bootstrap a conversational recommendation agent before launch
- [[winners-curse-self-improvement-loops-hu-2026]] — Winner's curse in keep-if-better loops: with 16 selection items, selection scores exceed held-out accuracy by 13–20 points
- [[self-evolving-memory-failure-modes-fang-2026]] — Why self-evolving memory loops plateau: per-question tests of whether evaluation finds failures, edits repair them and repairs persist

## Related 2026 sources

- [[ps-harness-coding-agents-prompt-scientists-badhe-2026]] — under tight budgets GEPA overspends in 15 of 17 settings and averages 268-word prompts, yet has a slightly higher mean score than PS-Harness (83.2 vs 82.5).
- [[anchoropt-runtime-optimization-agent-harnesses-sun-2026]] — on BFCL with MiniMax, GEPA alone (58.7%) beats AnchorOpt's learned controllers (46.7%); combining them helps on two other hosts, one gain not significant and one from a single run.
