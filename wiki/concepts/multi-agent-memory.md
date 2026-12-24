---
title: Multi-Agent Memory
type: concept
created: 2026-05-16
updated: 2026-12-23
sources:
  - mirix-wang-2025.md
  - anthropic-knowledge-wiki-quickstart-2026.md
  - recursive-collective-intelligence-he-2026.md
  - parallel-agent-teams-test-time-compute-wang-2026.md
  - more-agents-more-echo-huang-2026.md
status: draft
importance: medium
tags:
  - 2025
---

Multi-agent memory is an architectural pattern in which several sub-agents each specialize in a different *type* of memory (and a different set of operations on it), coordinated by a meta-controller that routes incoming information and queries to the appropriate specialist. Instead of one monolithic memory store, the system maintains parallel, semantically distinct stores managed by dedicated agents. The most explicit instance is [[mirix]] (Wang & Chen 2025), which decomposes memory into six types — Core, Episodic, Semantic, Procedural, Resource, and Knowledge Vault — each managed by its own agent under a meta-controller. The design borrows from cognitive-science models that distinguish episodic/semantic/procedural memory in humans.

## Where it appears

- [[mirix]] — Direct introduction; six memory types, one agent per type, coordinated by a meta-controller.
- [[memory-management]] — Multi-agent memory is one architectural style in the broader memory design space.
- [[llm-agent]] — The host substrate for multi-agent memory systems.

## References

- [[mirix-wang-2025]] — MIRIX: Multi-Agent Memory System for LLM-Based Agents (Wang & Chen 2025).

## Related 2026 sources

- [[knowledge-wiki-quickstart-anthropic-2026]] — dozens of agents write one shared memory store at the same time: read-back after every write, glob before creating, single-writer per-document files, and one organizer that runs alone at the end; about 5% of lines are still lost on the busiest page
- [[agora-git-shared-memory-collective-autoresearch-zhang-2026]] — Agora (NVIDIA): a Git DAG as shared memory for 13 autoresearch agents; 98% of the gain came in the first 6 hours
- [[recursive-collective-intelligence-he-2026]] — Equal-budget ladder for multi-agent teams: interaction rarely beats independent agents on shared information, but evidence forwarding wins on split information
- [[parallel-agent-teams-test-time-compute-wang-2026]] — Many small flat agent teams in parallel beat best-of-N agents (+27% at 100 agents) and one big team (8–30%)
- [[more-agents-more-echo-huang-2026]] — agents broadcast hashes of the facts they hold, so each fact is relayed once; exact copies only, reworded facts need a text list.
