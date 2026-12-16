---
title: "Bootstrapping Conversational Recommendation Agents At Spotify: Synthetic Data Generation and Self-Improvement Loops"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - spotify-conversational-rec-self-improvement-palumbo-2026.md
arxiv_id: "2609.30297"
year: 2026
venue: RecSys 2026
authors:
  - Enrico Palumbo
  - Alexandre Tamborrino
  - Victor Ode
  - Ben Lacker
  - Adrià Casas Escoda
  - Jeremy Hopple
  - et al. (incl. Mounia Lalmas, Christine Doig Cardet)
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Bootstrapping Conversational Recommendation Agents At Spotify

**Enrico Palumbo, Alexandre Tamborrino, … Christine Doig Cardet** (Spotify; 18 authors) — [arXiv:2609.30297](https://arxiv.org/abs/2609.30297), cs.CL, 16 Sep 2026. RecSys '26 (Minneapolis), industry paper.

## Summary

Spotify built a multi-turn conversational music recommendation agent that plans and calls existing search and recommendation services as tools. Before launch there was no multi-turn traffic to evaluate or tune on. The paper describes two pieces used to get it to production:

1. **Synthetic multi-turn data.** A taxonomy of five capabilities, each with a rubric: Content Refinement, Instruction Retention, Anaphora Resolution, Intent Shift, Separate Input. A DialogPlanLLM expands real and synthetic single-turn seed prompts into a turn-by-turn **dialog plan** for one capability. A UserLLM then *realizes* the plan against the live agent, adapting user turns when the agent's real response diverges from the plan. An LLM judge scores only the final turn, GREEN or RED, against the capability rubric. Train/val/test splits are assigned at the seed level to avoid leakage.
2. **Self-improvement loop.** A coding agent with write access to the system prompt, few-shot examples and tool descriptions, and read access to full traces. For each query it samples k plans at temperature 0.7–1.0. If all pass, nothing happens. If results are mixed (pass@k > 0 but passᵏ low, a *reliability failure*), variance is attributed to a root cause: planning_tools, planning_args, action, tool_failure, tool_variance or judge_variance. Only the first three trigger **contrastive optimization**, which compares successful and failing plans and writes a prompt rule that favors the successful pattern. If everything fails (pass@k = 0, a *capability gap*), the coding agent does **iterative refinement**. Edits are made per mini-batch of 8 queries to discourage per-query overfitting, re-checked at temperature 0, and the run ends with a pull request for human review.

## Key points

- **Data quality (100 conversations, 5 annotators).** 98% exercise the target capability, 93% are realistic, 94% of UserLLM adaptations are reasonable, and the judge agrees with humans on 97%. Annotators never overruled a RED verdict. About 150 golden examples are kept to monitor judge drift, and the judge uses a different model from the agent.
- **Capabilities.** Intent Shift is easiest. Relative pass@1 is −9.2 pp for Anaphora Resolution, −13.6 Separate Input, −18.2 Content Refinement and −28.8 Instruction Retention (keeping early constraints across turns).
- **Length.** pass@1 is stable from 2 to 4 turns and falls from 5 turns on (−11.9 pp at 7 turns vs. 2 turns).
- **pass@k vs. passᵏ gap** is large, about 32 points at k = 5, which motivates splitting reliability failures from capability gaps.
- **Loop result.** On ~1,000 examples, one run gave **+8% relative pass@1** over a heavily hand-tuned prompt (p = 0.01, sign test). Example fixes: genre disambiguation by context ("hardcore" next to "alt rock" means punk), mapping "my year in music" to a full calendar-year history query, re-planning when tools return singles for a "latest album" request.
- **Why not ACE-style reflection.** The authors say variance-based root-cause analysis avoids spurious edits caused by infrastructure failures, tool nondeterminism or judge noise. A coding agent also handles long traces better and can edit tool descriptions, not only prompts.
- **Online A/B test.** Two weeks, ~15M users: **+14% listening, +5% weekly active users, −5% skip rate** vs. the prior session-refinement-only experience. The agent was then rolled out.

## Concepts & entities

- [[generative-recommendation]] — the agentic, tool-calling variant (LLM plans over production retrieval/ranking services).
- [[llm-as-a-judge]] · [[agent-evaluation]] — rubric-based, final-turn judging.
- [[self-improving-agent]] · [[agentic-harness-engineering]] · [[prompt-optimization]] — coding-agent loop over prompts and tool descriptions.
- [[gepa]] · [[agentic-context-engineering]] — related optimizers cited (GEPA, ACE); [[meta-harness-lee-2026]].
- [[tau-bench]] · [[mt-bench]] — prior multi-turn agent/dialog evaluations.
- [[tool-use]] · [[context-compaction]] — tool planning errors; compaction proposed for >4-turn degradation.

## References

- [arXiv:2609.30297](https://arxiv.org/abs/2609.30297); DOI 10.1145/3773078.3831910
- MT-Bench-101, MultiChallenge, τ-bench; TextGrad, GEPA, ACE, Meta-Harness, optimize_anything; Laban et al. on LLMs getting "lost" in multi-turn conversation.
