---
title: Ontology
type: concept
created: 2026-12-08
updated: 2026-12-08
sources:
  - kg-rag-data-agent-survey-2026.md
  - oa-rag-ontology-agentic-rag-yang-2026.md
  - cmc-multi-layer-knowledge-graph-amirmoshiri-2026.md
status: draft
importance: medium
---

# Ontology

An ontology is a formal specification of the types of things in a domain and the relations allowed between them. A [[knowledge-graph]] stores **instances**. The ontology is the **schema and logic** those instances follow: classes, relation types, constraints, and often textual annotations. In LLM-agent systems, ontologies show up in three roles.

## Roles in agent systems

- **Extraction schema.** The ontology tells an LLM extractor which entity and relation types to pull out of documents. Examples are [[knowledge-graph-extraction]] and the ontology-aligned intelligence layer in [[cmc-multi-layer-knowledge-graph-amirmoshiri-2026]]. [[magg-governed-knowledge-graph-bykampadi-2026|MAGG]] goes the other way and induces types from the documents when no fixed schema exists.
- **Reasoning substrate.** [[oa-rag-ontology-agentic-rag-yang-2026|OA-RAG]] combines formal reasoning over an ontology's logic with LLM reasoning. Each answer carries a grounding level: entailed, supported, related or unrelated.
- **Agent-facing tool layer.** [[evoontology-self-evolving-ontology-layer-data-agents-chong-2026|EvoOntology]] serves an ontology to data agents as an [[mcp|MCP]] server and evolves it from failure traces behind a validation gate.

## Layering

Ontologies are usually stacked by level of abstraction:

- **Top level:** BFO, ISO/IEC 21838-2.
- **Mid level:** for manufacturing, the Industrial Ontologies Foundry (IOF) Core, alongside the ISA-95 vocabulary.
- **Domain:** ontologies for a field of practice.
- **Application:** ontologies for one product line or site.

The [[kg-rag-data-agent-survey-2026|KG + RAG data-agent survey]] argues that "technology" areas such as process, material and equipment are better treated as **facets that cut across** these levels, not as another level. This is the survey's inference.

## Related

- [[knowledge-graph]], [[graphrag]], [[graph-memory]]

## References

- [[kg-rag-data-agent-survey-2026]]
- [[oa-rag-ontology-agentic-rag-yang-2026]]
- [[cmc-multi-layer-knowledge-graph-amirmoshiri-2026]]
- [[evoontology-self-evolving-ontology-layer-data-agents-chong-2026]]
