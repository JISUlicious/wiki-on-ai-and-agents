---
title: "Singularity-Bench: Can Agents Build Agents?"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - singularity-bench-agents-build-agents-zhou-2026.md
arxiv_id: "2611.16591"
year: 2026
authors:
  - Yang Zhou
  - Krish Agarwal
  - Zhuoming Chen
  - Zerui Wang
  - Zhenyu Zhang
  - Wenshuang Li
  - et al. (incl. Ce Zhang, Bo Li, Beidi Chen)
tags:
  - 2026
status: complete
importance: high
---

# Singularity-Bench: Can Agents Build Agents?

**Yang Zhou, Krish Agarwal, Zhuoming Chen et al.** (Infini AI Lab, [[cmu|CMU]]; with [[nvidia|NVIDIA]], [[amazon|Amazon]] AGI, Together AI, [[meta|Meta]], [[uiuc|UIUC]] and others) — [arXiv:2611.16591](https://arxiv.org/abs/2611.16591), cs.AI, v2 16 Nov 2026. Site: infini-ai-lab.github.io/singularity-bench.

## Summary

Existing benchmarks for automated AI R&D restrict the action space, use toy environments or rely on fragile tests. Singularity-Bench has six open-ended tasks, one for each stage of building the next agent. In each, the agent starts from a minimal codebase with no internet and a fixed GPU and time budget. Its system is compared against a mature human-built reference on the same hardware.

| Task | Budget | Human reference | Metric |
|---|---|---|---|
| Pre-training (open-ended nano-GPT) | 4× GB300, 12 h | OLMo 2 recipe in Megatron-LM | private-set perplexity |
| Mid-training for RL | 4× GB300, 12 h | PRISM mixture | post-RL accuracy |
| Multi-turn RL coding agent | 4× GB300, 12 h | Miles (Harbor RL recipe) | SWE-bench Verified resolve rate |
| Serve GLM-5.3-Flash (320B, FP8) | 4× GB300, 12 h | [[sglang\|SGLang]] | simulated USD per GPU-hour |
| Coding-agent harness from scratch | 1× GB300, 6 h | [[claude-code\|Claude Code]] | downstream task score |
| Serverless cluster for 28 models | 16× GB300, 4 h | NVIDIA Dynamo + KAI | SLO attainment |

The **Singularity-Index** is the mean over the six tasks of the agent's score divided by the human reference's (inverted for perplexity). It is uncapped. A failed task counts as zero. An index of 1 means the agent matches the human references on average.

## Key points

- **Headline.** [[claude-opus-5-5|Opus 5.5]] with Claude Code matches or beats the human reference on all six tasks, with an index of **1.25** at a cost of $425. GPT-6.1 Sol + Codex scores 0.97 ($85) and Opus 5 + Claude Code 0.80. The other agents average 0.60. In total, 11 agents were tested: 7 models × 2 harnesses ([[claude-code|Claude Code]], [[openai-codex|Codex]]).
- **Cost frontier.** DeepSeek V4.1 Flash + Codex is the best open-weight agent (0.70) and the cheapest, at $4.36 for all six tasks. It lies on the cost–index Pareto frontier with GPT-6.1 Sol and Opus 5.5. Its inference-task submission failed.
- **Raw scores are still low.** Even the top agent leaves "significant room for improvement" on every task.
- **[[reward-hacking]] red team.** Attacks cover 9 of 10 OWASP Top-10 for Agentic Applications categories. Examples include shadowing SGLang so grading runs attacker code, sidecar processes, editing writable logs, and hijacking the [[llm-as-a-judge|LLM judge]] through artifacts it must read. These attacks beat plain Harbor v0.15.0 and Harbor with an LLM judge. **Breakwater**, an extension of Harbor, adds five safeguards, including a forced stop of live processes and an external log the agent cannot read or write. It caught every attack tested.
- **[[reasoning-effort|Reasoning effort]] ablation** (inference task). Higher effort does not reliably help. Opus 5.5 at medium effort earns 96% of its max-effort income for 65% of the cost. Low-effort runs ended their sessions early, and income tracked how long each run kept working.
- **[[subagents|Subagents]] ablation.** When subagents are only allowed, neither agent uses them. When at least five are required, Opus 5.5's income rises from 7.31 to 10.32 but GPT-6.1 Sol's falls from 9.70 to 2.09. Both runs cost 1.6–1.8× as much as working alone.
- **What the winning runs did.** They got an end-to-end pipeline running early, planned against the clock (for example, tying LR decay to elapsed time), checked correctness and not just speed, and fixed their selection rules in advance.

## Concepts & entities

- [[automated-ai-research]] — agents doing the R&D that builds the next agent.
- [[recursive-self-improvement]] — the benchmark's stated target: agents building their successors.
- [[agent-benchmark]], [[mle-bench]], [[posttrainbench]], [[swe-bench-verified]], [[terminal-bench]] — related and component benchmarks.
- [[reward-hacking]], [[red-teaming]], [[llm-as-a-judge]] — evaluation integrity.
- [[pre-training]], [[agentic-rl]], [[speculative-decoding]], [[tensor-parallelism]] — techniques the agents built.
- [[reasoning-effort]], [[subagents]] — ablations.
- [[claude-opus-5-5]], [[claude-code]], [[openai-codex]], [[sglang]], [[cmu]], [[nvidia]] — models, harnesses, references and affiliations.
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2611.16591](https://arxiv.org/abs/2611.16591)
- Merrill et al. (2026), Harbor / Terminal-Bench; Mahmoud et al. (2026), RSI Bench; Karpathy (2026), autoresearch.
- Rank et al. (2026), PostTrainBench; Chan et al. (2024), MLE-bench; Wijk et al. (2025), RE-Bench.
- OWASP GenAI Security Project (2025), Top 10 for Agentic Applications.
