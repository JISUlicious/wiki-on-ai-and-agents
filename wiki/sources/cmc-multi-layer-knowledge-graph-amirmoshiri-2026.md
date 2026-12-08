---
title: "From Document Silos to Process Intelligence: A Multi-Layer Knowledge Graph for CMC Process Development"
type: source
created: 2026-12-08
updated: 2026-12-08
sources:
  - cmc-multi-layer-knowledge-graph-amirmoshiri-2026.md
arxiv_id: "2609.11493"
authors:
  - Reza Amirmoshiri
  - Faryad Sahneh
  - Yasser Jangjou
year: 2026
introduces:
  - "dual-layer (lexical + domain) knowledge graph for process documents"
tags:
  - 2026
  - paper
status: draft
importance: medium
---

# From Document Silos to Process Intelligence: A Multi-Layer Knowledge Graph for CMC Process Development

**Reza Amirmoshiri, Faryad Sahneh, Yasser Jangjou.** [arXiv:2609.11493](https://arxiv.org/abs/2609.11493), cs.AI / cs.MA, v1 10 Sep 2026 (v2 23 Sep 2026). Ingested from the **abstract only**.

## Summary

Pharmaceutical CMC (Chemistry, Manufacturing and Controls) process knowledge is scattered across functions and formats, which makes technology transfer and regulatory filing expensive. The authors build an agentic platform that turns these documents into a **two-layer [[knowledge-graph]]**:

- **Base (lexical) layer.** A Document → Section → Chunk graph built by lossless ingestion of digital, scanned, handwritten and multilingual documents. This is the evidence layer that [[retrieval-augmented-generation|RAG]] retrieves from.
- **Intelligence layer.** Entities aligned to an [[ontology]] and cross-document concept links, anchored to their provenance in the base layer.

LLM agents work across both layers, and a **router agent** picks the layer according to question type.

## Key points

- **Evaluation data.** 505 questions curated from 38 development reports of a Sanofi small-molecule program.
- **Three-tier evaluation protocol for RAG on private data.**
  - Tier-1 (multiple choice): 95% accuracy.
  - Tier-2 (LLM-judge pass rate): 85%.
- **What the stricter tier showed.** Tier-2 degrades on comparative and corpus-wide questions. That failure pattern is invisible in Tier-1, so multiple-choice accuracy alone overstates readiness.
- **Scope of the evaluation.** The abstract reports evaluation of the **lexical layer**. Graph-layer results are not stated there.

## Why it matters here

The [[kg-rag-data-agent-survey-2026|KG + RAG data-agent survey]] rates this the closest published analogue to a manufacturing knowledge agent. It shares three features with that design: siloed process documents, a separate evidence layer and KG layer joined by provenance, and routing between the two.

## Related

- [[graphrag]], [[hipporag-2]]: other designs that mix passages and graph nodes.
- [[knowledge-graph-extraction]]
- [[magg-governed-knowledge-graph-bykampadi-2026]]: governance for the same kind of graph.

## References

- [[kg-rag-data-agent-survey-2026]]
