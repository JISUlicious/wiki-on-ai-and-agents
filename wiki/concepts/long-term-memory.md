---
title: Long-Term Memory
type: concept
created: 2026-06-19
updated: 2026-12-23
sources:
  - a-mem-xu-2025.md
  - is-complex-agentic-memory-always-needed-naive-rag-bao-2026.md
  - lifeval-personalized-agentic-consumer-tasks-yang-2026.md
  - llm-agents-organize-own-memory-fu-2026.md
  - memrsi-self-improving-memory-agents-liu-2026.md
  - self-evolving-memory-failure-modes-fang-2026.md
  - memctrl-user-control-agent-memory-tong-2026.md
status: draft
importance: high
tags:
  - 2026
---

# Long-Term Memory

Long-term memory refers to information an agent persists across sessions, as opposed to short-term context held only within a single conversation window. It is the substrate that [[memory-management]] curates — deciding what to store, retrieve, update, or forget over time. Robust long-term memory is a prerequisite for agents that accumulate knowledge and improve with experience.

## References

- [[a-mem-xu-2025]]

## Related 2026 sources

- [[memorytax-bitter-lesson-agent-memory-peng-2026]] — on one LoCoMo conversation, Mem0 helps only GPT-4o-mini; with Opus 5.5 a coding agent grepping the raw record tops the cost–accuracy frontier
- [[corpusmap-follow-the-entities-jeong-2026]] — entity pages linked to every source beat raw-corpus search and an LLM Wiki layer (which fell below raw search for 3 of 4 models)
- [[jev-mem-system-one-agentic-memory-jiang-2026]] · [[memt-1-0-memory-native-evolution-li-2026]] · [[in-parameter-memory-survey-huang-2026]] — non-LLM memory control; native in-model memory (Metis successor); survey of parametric memory
- [[wfm-wiki-foundation-model-agentic-reasoning-dong-2026]] — Tencent Youtu's graph retriever for LLM-wiki-style memory; not budget-matched, and some cells self-described as unmeasured
- [[llm-agents-organize-own-memory-fu-2026]] — SoMem: agent-edited Topic documents linked to immutable Source records, runtime-derived Graph/Timeline/Recent views; LoCoMo 88.96 vs 86.30 best baseline, removing Source costs 8.6 points
- [[memrsi-self-improving-memory-agents-liu-2026]] — MemRSI: RL-trained memory manager that revises its own harness (schema, reward, optimization); +8.6 points over the strongest baseline
- [[self-evolving-memory-failure-modes-fang-2026]] — Why self-evolving memory loops plateau: per-question tests of whether evaluation finds failures, edits repair them and repairs persist
- [[memctrl-user-control-agent-memory-tong-2026]] — systems that retain more allowed information generally control restricted information less; the same backend with the full conversation in context does far better (J 0.78–0.90 on recall).

## Lineage sources

- [[llm-powered-autonomous-agents-weng-2023]] — long-term memory as an external vector store (2023)

## Newer evidence (2026-11-10 sweep)

- Naive RAG over raw history beats agentic memory systems in 6 of 7 settings and ingests 5–30× faster. ([[is-complex-agentic-memory-always-needed-naive-rag-bao-2026]])
- LifeVal: facts in past ChatGPT conversations are used far less than the same facts given as explicit context (33% vs 56% win rate). ([[lifeval-personalized-agentic-consumer-tasks-yang-2026]])
