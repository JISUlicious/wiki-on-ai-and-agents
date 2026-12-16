---
title: Knowledge Graph
type: concept
created: 2026-05-16
updated: 2026-12-16
sources:
  - kg-rag-data-agent-survey-2026.md
  - hipporag2-jimenez-gutierrez-2025.md
  - mem0-chhikara-2025.md
  - formalgen-agentic-formalization-physical-mechanisms-marom-2026.md
status: draft
importance: medium
tags:
  - 2025
---

# Knowledge Graph

A structured representation of knowledge as `(entity, relation, entity)` triples, optionally with attributes on nodes and edges. Knowledge graphs are a long-running thread in AI: the Semantic Web, Cyc, Freebase, and Wikidata all predate the modern LLM era by decades. In the LLM-agent setting they re-emerge as a substrate for **memory** — bridging symbolic AI's relational expressiveness with neural retrieval over LLM-extracted triples.

## Where it appears

- [[hipporag-2]] constructs a KG from documents at ingest time using LLM-based open IE, then retrieves with Personalized PageRank — an explicit nod to the hippocampal indexing theory.
- [[mem0]]'s **Mem0^g** variant materializes per-user facts as a directed labeled graph in **Neo4j**, with the LLM proposing triples online.
- See also [[graph-memory]] for the broader category of graph-structured agent memory (of which KGs are the most symbolic form).

## References

- [[hipporag2-jimenez-gutierrez-2025]]
- [[mem0-chhikara-2025]]

## Related 2026 sources

- [[evoontology-self-evolving-ontology-layer-data-agents-chong-2026]] — EvoOntology: a gated, self-evolving ontology served over MCP to data agents; +17.8 on DDR-Bench, gate is the key ablation
- [[edgextract-markdown-to-knowledge-graph-mansuy-2026]] — edgextract: markdown to a knowledge graph via closed yes/no decisions on a local decision model; uncertain links go to review
- [[knowledge-graph-extraction]] — Knowledge graph extraction: trained, generative and closed-decision approaches, and what extraction loses
- [[kg-rag-data-agent-survey-2026]] — Survey of KG + RAG data-collection agents: where the knowledge layer sits in harnesses, 34 verified papers, a three-axis layering proposal
- [[magg-governed-knowledge-graph-bykampadi-2026]] — MAGG: candidate triples reviewed by domain owners and stored with audit metadata; +9.0 EM over GraphRAG on MuSiQue
- [[cmc-multi-layer-knowledge-graph-amirmoshiri-2026]] — CMC process development: a lexical evidence layer plus an ontology-aligned domain graph, with a router agent
- [[aria-causal-aware-materials-discovery-cao-2026]] — ARIA: a Process→Structure→Property KG with a cascade graded by evidence completeness
- [[ontology]] — the schema layer a knowledge graph instantiates
- [[formalgen-agentic-formalization-physical-mechanisms-marom-2026]] — FormalGen (MIT): multi-agent pipeline formalizes physical mechanisms as category-theoretic models checked in Lean for materials design
