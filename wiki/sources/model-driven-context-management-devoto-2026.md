---
title: "Letting Models Manage Their Own Context: Where We Stand"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - model-driven-context-management-devoto-2026.md
arxiv_id: "2611.34147"
year: 2026
venue: NVIDIA Technical Report
authors:
  - Alessio Devoto
  - Avinash Vem
  - Tara Safavi
  - Sanjay Kariyappa
  - Yu-Hsuan Tseng
  - Paul Furgale
  - Ricardo Silveira Cabral
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Letting Models Manage Their Own Context: Where We Stand

**Alessio Devoto, Avinash Vem, Tara Safavi, Sanjay Kariyappa, Yu-Hsuan Tseng, Paul Furgale, Ricardo Silveira Cabral** ([[nvidia]]) — [arXiv:2611.34147](https://arxiv.org/abs/2611.34147), cs.AI, 25 Nov 2026. NVIDIA technical report, about 13 pages.

## Summary

Most agent harnesses manage context for the model: when the window fills, the harness triggers [[context-compaction]] and summarizes old history. This report tests the alternative, **model-driven context management**, where the model decides when and what to compact through an API. The testbed is NOOA, NVIDIA's open-source agent harness ([[nvidia-oo-agents-furgale-2026]]). Its context API has a `collapse(start, end, summary_text)` call that replaces a range of events with a summary. The originals are archived, not deleted, and can be fetched back by tag.

The baseline (harness-driven) summarizes history at 80% of the budget and keeps the initial instructions plus the 10 most recent events. The model-driven agent gets the API, a live usage indicator, an instruction to consider compacting only at 85% usage, and a context-pressure warning near the limit. Budgets sweep from 8K to 512K tokens to simulate longer tasks. Benchmarks: OfficeQA Pro v2 (90 questions over a large corpus of U.S. federal budget documents) and MLE-bench Lite (22 Kaggle competitions). Models: GPT-6.1 Sol, Kimi K3, DeepSeek V4 Pro and [[claude-opus-5-5]].

The conclusion: model-driven management can move the accuracy/efficiency frontier, but the gain depends heavily on the model, and serving engines need to support cheap context edits.

## Key points

- **Accuracy at tight budgets.** GPT-6.1 Sol nearly triples its OfficeQA score at 32K (**21% → 56%**). Gains are largest at small budgets and shrink as the budget grows. On MLE-bench Lite the effect is small and limited to the tightest budgets, probably because those tasks need less context.
- **API use varies.** Share of tasks with at least one compaction: DeepSeek 53%, Kimi 45%, GPT 42%, **Opus 4%**. Median shrink per compaction: GPT 3.7×, Kimi 2.1×, DeepSeek 1.8×, Opus 1.5×. GPT re-reads archived content after 19% of its compactions (Kimi 7%, DeepSeek 3%).
- **Behavior under pressure (64K).** Opus mostly answers and wraps up when warned. GPT reads the API docs before compacting in 69% of episodes; DeepSeek inspects its history first in 46%; Kimi compacts straight away in 49%. Opus trails the harness baseline until budgets are large.
- **"Context anxiety".** Without the 85% timing instruction, some models compact far too early: Kimi's median first compaction drops from about 84% to 29% of the budget at 128K, DeepSeek's from 83% to 40% at 256K, and Opus compacts at 16% at 128K. At ≥128K this costs Kimi and DeepSeek about 8 points vs. the harness baseline. The authors link this to training that penalizes long rollouts (Kimi K3 is trained with such RL penalties).
- **Fewer tokens.** Kimi at 32K uses 41% fewer cumulative input tokens (36M vs. 62M) and scores slightly higher (43% vs. 41%). At 64K it uses about 11% fewer tokens and scores 57% vs. 52%.
- **KV cache cost of edits.** A context edit invalidates the [[kv-cache]] after the edit point, so standard [[prefix-caching]] recomputes even unchanged text. A suffix-KV-reuse prototype in [[sglang]] with Qwen3.6-27B at 32K cuts prefill tokens per request by **15.1%** on OfficeQA Pro, 5.6% on MLE-bench Lite and 4.3% on DeepSWE, with no measurable change in reward. Suffix reuse is an approximation to full recomputation.
- **Conjecture, not finding.** GPT's stronger use may come from training for context management (Codex has an experimental mode with history, notes and a `new_context` tool). The authors say they cannot verify this.
- **Limitations:** small benchmarks (90 and 22 tasks), simulated rather than real long horizons, four closed models with unknown training, one open model and one engine for KV reuse.
- **Outlook:** a co-design frontier: train models to manage their own context, and build engines that make context edits cheap.

## Concepts & entities

- [[context-compaction]], [[context-engineering]], [[context-rot]] — the problem and the two strategies.
- [[agentic-context-engineering]], [[agentic-harness-engineering]] — handing harness control to the model.
- [[memgpt]], [[virtual-context]], [[memory-management]] — earlier model-controlled memory work cited as related.
- [[kv-cache]], [[prefix-caching]], [[kv-cache-eviction]] — serving-side cost of context edits.
- [[mle-bench]] — MLE-bench Lite is one of the two benchmarks.
- [[nvidia]], [[sglang]], [[openai-codex]], [[claude-opus-5-5]], [[moonshot-ai]], [[deepseek]], [[qwen]] — authors, engine and models.
- [[nvidia-oo-agents-furgale-2026]] — the NOOA harness paper.

## References

- [arXiv:2611.34147](https://arxiv.org/abs/2611.34147)
- Furgale et al. (2026), NOOA harness; Cabral and Furgale (2026).
- Kariyappa and Suh (2026), SideQuest; Shao et al. (2026), Context Language Models; Fu et al. (2026), Cache Engineering for Agents.
- Packer et al. (2023), MemGPT; Chroma Research (2025), context rot.
