---
title: "Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - mini-frontier-lab-zhu-2026.md
arxiv_id: "2612.17333"
year: 2026
authors:
  - Jiacheng Zhu
  - Yuxiang Wei
  - Fred Zhang
  - Kilian Lieret
  - John Yang
  - Yichuan Wang
  - et al.
tags:
  - 2026
status: complete
importance: high
---

# Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?

**Jiacheng Zhu** et al., incl. [[tri-dao|Tri Dao]], [[luke-zettlemoyer|Luke Zettlemoyer]], Joseph E. Gonzalez, Matei Zaharia ([[fair|Meta FAIR]], Meta TBD, [[stanford-university|Stanford]], [[uc-berkeley|UC Berkeley]], [[princeton-university|Princeton]], [[university-of-washington|UW]]) — [arXiv:2612.17333](https://arxiv.org/abs/2612.17333), cs.AI, 10 Dec 2026. Code: facebookresearch/mini-frontier-lab.

## Summary

A benchmark for [[recursive-self-improvement]] that tries to match how frontier labs actually develop LLMs. The authors note that among 687 tasks in 17 prior RSI/ML-research benchmarks, most give the agent one GPU or none, and only 8 involve models of 9B+ parameters. Mini-Frontier-Lab (MFL) has **29 open-ended LLM R&D tasks** across pre-training, mid-training, RL, agents and alignment, each on **one node of 8 H100s/H200s for 3–14 hours**, offline, using real stacks (verl, slime, [[vllm]], [[sglang]]) and dense and [[mixture-of-experts|MoE]] checkpoints of 9–36B parameters (served helper models up to 763B).

Each task has a starting state, a held-out metric, constraints, and a hidden grader. The score is progress from the unmodified baseline (0) to a **Frontier bar** (1): the best result found by agents given extra time and expert hints, recorded as a "golden recipe". The bar can rise when a better recipe is found (e.g., a lossless speculative-RL task went from 0.98× to 2.18× speedup over 161 agent hours of pushforward runs). Tasks are built by an agent pipeline that read 3,115 sources (PRs, reports, papers) and catalogued 171 ideas.

**Chain-of-environments:** one task's deliverable becomes the next task's input. The **full-loop** chains 5 tasks (pre-training → mid-training → SFT → RL → RLHF) to build a chat model from random weights in 54 agent hours on 8×H200.

## Key points

- **Very hard.** Across 8 frontier agents (Fable 5.2 and Opus 5.5 in [[claude-code|Claude Code]]; gpt-6-2-astra, gpt-6-astra, GPT-6.1 Sol in Codex; Gemini 4 Carbon and Gemini 3.8 Flash in Antigravity; Grok 4.7), the best Frontier rate (pass@1) is **3.4%** (Fable 5.2). Mean Frontier score: gpt-6-2-astra 0.437, Fable 5.2 0.404, Opus 5.5 0.400, then gpt-6-astra 0.356, Gemini 4 Carbon 0.352, GPT-6.1 Sol 0.314 (top six within ~±0.11 noise); Gemini 3.8 Flash 0.128, Grok 4.7 0.119. The best closes less than half the baseline-to-Frontier gap.
- **Resource use varies.** Median trial: 11.1 agent hours for gpt-6-2-astra, 8.7–10.0 for five agents, ~3 for Grok 4.7 and Gemini 3.8 Flash.
- **Unmoved tasks.** No agent moved a cross-tokenizer distillation task off baseline; a looped-transformer task split sharply between agents.
- **Full-loop.** Five of seven agents built a working 0.97–2.14B chat model from scratch. On the mini-AA index, gpt-6-2-astra's checkpoint leads (37.4), then Fable 5.2 (33.7) and Gemini 4 Carbon (32.9); all score 0 on the agentic component.
- **Behavior.** After reading a result, agents run another round of the same approach about **five times as often** as they pivot to a new idea, usually with little gain.
- **Conclusion.** A meaningful gap remains between current capability and the autonomy needed for full RSI.

## Concepts & entities

- [[automated-ai-research]] — benchmarks agents doing frontier-lab LLM R&D end to end.
- [[recursive-self-improvement]], [[agent-benchmark]], [[posttrainbench]], [[mle-bench]] — benchmark family; MFL claims the closest match to frontier-scale compute.
- [[pre-training]], [[supervised-fine-tuning]], [[agentic-rl]], [[rlhf]] — stages in the full-loop chain.
- [[speculative-decoding]], [[looped-transformer]], [[mixture-of-experts]] — example task topics.
- [[vllm]], [[sglang]], [[claude-code]], [[claude-opus-5-5]], [[gpt-6-astra]] — stacks, harness, evaluated models.
- [[fair]], [[meta]], [[tri-dao]], [[luke-zettlemoyer]] — affiliations and authors.
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2612.17333](https://arxiv.org/abs/2612.17333)
- RE-Bench, PostTrainBench, MLS-Bench, Terminal-Bench (as compared in the paper).
