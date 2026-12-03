---
title: Memory Consolidation
type: concept
created: 2026-06-19
updated: 2026-12-03
sources:
  - sleep-time-compute-lin-2025.md
  - anthropic-knowledge-wiki-quickstart-2026.md
status: draft
importance: medium
tags:
  - 2026
---

# Memory Consolidation

Memory consolidation is the process of reprocessing and compacting accumulated memories during idle time into a more durable, retrievable form. By summarizing, deduplicating, and reorganizing raw experience offline, an agent keeps its memory store compact and useful. It is closely tied to [[memory-management]], [[offline-consolidation]], and [[sleep-time-compute]].

## References

- [[sleep-time-compute-lin-2025]]

## Analyzer-then-organizer consolidation (2026)

- Anthropic's Managed Agents cookbooks consolidate memory in two passes. **Analyzers** run in parallel, one per input (a transcript or a document batch); they verify claims against the input, enrich, and only add or link. One **organizer** then runs alone: it merges duplicates, renames files, leaves `MOVED TO` stubs, marks `CONFLICT`s with both sources, and writes `_index.md` and `SKILL.md`.
- The same prompts run in the knowledge-wiki build ([[knowledge-wiki-quickstart-anthropic-2026]]) and in the "Dreaming with a dynamic workflow" cookbook, which consolidates agents' session transcripts.
