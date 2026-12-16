---
title: LLM Wiki
type: concept
created: 2026-11-01
updated: 2026-12-16
sources:
  - llm-wiki-karpathy-2026.md
  - anthropic-knowledge-wiki-quickstart-2026.md
  - last-mile-of-retrieval-survey-zhao-2026.md
status: complete
importance: high
builds-on:
  - [[retrieval-augmented-generation]]
---

# LLM Wiki

An **LLM wiki** is a persistent, interlinked Markdown knowledge base that an LLM writes and maintains from raw sources. Questions are answered from what has already been compiled, not by retrieving raw chunks again for every question as [[retrieval-augmented-generation|RAG]] does. [[andrej-karpathy|Andrej Karpathy]] named the pattern in an April 2026 gist ([[llm-wiki-karpathy-2026]]). This wiki is an instance of it.

## The pattern (Karpathy)

- **Three layers.** Raw sources are immutable. The wiki is written entirely by the LLM. A **schema** (`CLAUDE.md` or `AGENTS.md`) holds the conventions, and the human and the LLM refine it together.
- **Three operations.**
  - **Ingest**: read a source, discuss it, write a summary, update entity and concept pages, the index and the log.
  - **Query**: answer from the wiki, and file valuable answers back as pages.
  - **Lint**: run health checks.
- `index.md` is the catalog and `log.md` is the timeline. At moderate scale they are enough to work without embeddings.
- The human curates sources and asks the questions; the LLM does the bookkeeping. "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

## Why it works

The cross-document work is done once, at write time. That work includes linking aliases, noting contradictions, and recording that a figure has been superseded. A retrieval system has to repeat it on every question, and a single retrieved passage may not contain it at all.

## Variants

| Variant | Reader | Build | Notes |
|---|---|---|---|
| Karpathy gist / this wiki | Human in Obsidian, plus the LLM | Incremental, one source at a time with discussion | Page types: entity, concept, source, comparison, query |
| [[knowledge-wiki-quickstart-anthropic-2026\|Anthropic knowledge-wiki quickstart]] | Agents, read-only, paying for every line read | One unattended [[dynamic-workflows\|dynamic workflow]] run on [[claude-managed-agents\|Managed Agents]] | Provenance and `as-of` on every fact, `CONFLICT` marks, a "Current picture" section atop large pages; measured cheaper per answer than searching the raw documents |
| [[wikiskill-compiling-agent-experience-tang-2026\|WikiSkill]], [[wfm-wiki-foundation-model-agentic-reasoning-dong-2026\|WFM]] | Agents | Compiled from experience or a corpus | Related research uses of the wiki idea |

The detailed comparison is in [[knowledge-wiki-quickstart-vs-llm-wiki]].

## Relation to other concepts

- [[retrieval-augmented-generation]]: the per-question alternative.
- [[memory-consolidation]]: the quickstart's analyzer-then-organizer passes are consolidation applied to a document corpus.
- [[zettelkasten-memory]], [[graph-memory]]: linked-note memory structures for agents.
- [[agent-skills]]: the quickstart's organizer writes a `SKILL.md` that tells agents how to read the store.

## References

- [[llm-wiki-karpathy-2026]]
- [[knowledge-wiki-quickstart-anthropic-2026]]
- [[knowledge-wiki-quickstart-vs-llm-wiki]]
- [[last-mile-of-retrieval-survey-zhao-2026]] — Survey ordering retrieval systems by how much of the post-search 'last mile' (reading, link-following, query refinement) the LLM takes over
