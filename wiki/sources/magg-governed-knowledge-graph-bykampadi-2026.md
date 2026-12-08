---
title: "From Extraction to Governed Memory: Multi-Agent Knowledge Graph Construction with Domain-Expert Review"
type: source
created: 2026-12-08
updated: 2026-12-08
sources:
  - magg-governed-knowledge-graph-bykampadi-2026.md
arxiv_id: "2608.28642"
authors:
  - Pranav Bykampadi
  - Neel Mokaria
  - Vishesh Narayan
  - Faizan Wajid
  - Ashok Agrawala
year: 2026
introduces:
  - "MAGG (Governed Knowledge Graphs)"
tags:
  - 2026
  - paper
status: draft
importance: medium
---

# From Extraction to Governed Memory: Multi-Agent Knowledge Graph Construction with Domain-Expert Review (MAGG)

**Pranav Bykampadi, Neel Mokaria, Vishesh Narayan, Faizan Wajid, Ashok Agrawala.** [arXiv:2608.28642](https://arxiv.org/abs/2608.28642), cs.AI, 12 Aug 2026. 23 pages (10 of main text). Ingested from the **abstract only**.

## Summary

Agent [[knowledge-graph|knowledge graphs]] are often flat stores of extracted triples. They record nothing about who owns a fact, why it was admitted, or how it should be used. MAGG argues that **governance is part of graph construction** and builds "Governed Knowledge Graphs" in four steps:

1. A domain classifier induces entity and relation types from the documents themselves, so no fixed schema is needed.
2. Each candidate triple is **assigned to a domain owner** and reviewed against its supporting evidence.
3. A governance decision admits the triple, which is stored with **audit metadata**.
4. The same ownership structure is reused at question-answering time, where queries go to **domain-specific graph experts** instead of undifferentiated retrieval.

## Key points

- **Extraction (SciERC).** Compared with flat insertion, strict triple F1 is +47% and mapped triple F1 is +51%.
- **Source support (blind review of 120 triples).** Triples that only the governed path admitted were more often supported by their source than triples only flat insertion admitted. Triples revised during review were supported 100% of the time.
- **Question answering (MuSiQue).** MAGG beats Microsoft [[graphrag|GraphRAG]] by +9.0 exact match and +11.2 token-F1.

## Why it matters here

MAGG is the clearest published pattern for a **human-in-the-loop approval gate** on a knowledge graph. Domain owners review facts before they enter the graph, which suits capturing tacit expert knowledge. The [[kg-rag-data-agent-survey-2026|KG + RAG data-agent survey]] uses it for its "KG build / update" and "feedback" stages.

## Related

- [[knowledge-graph-extraction]]
- [[memory-construction]]
- [[cmc-multi-layer-knowledge-graph-amirmoshiri-2026]]

## References

- [[kg-rag-data-agent-survey-2026]]
