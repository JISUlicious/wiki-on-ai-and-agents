---
title: "OA-RAG: Ontology-based Agentic RAG for Faithful LLM Reasoning"
type: source
created: 2026-12-08
updated: 2026-12-08
sources:
  - oa-rag-ontology-agentic-rag-yang-2026.md
arxiv_id: "2610.36335"
authors:
  - Hui Yang
  - Jiaoyan Chen
  - Yongsheng Gao
year: 2026
introduces:
  - "OA-RAG"
tags:
  - 2026
  - paper
status: draft
importance: medium
---

# OA-RAG: Ontology-based Agentic RAG for Faithful LLM Reasoning

**Hui Yang, Jiaoyan Chen, Yongsheng Gao.** [arXiv:2610.36335](https://arxiv.org/abs/2610.36335), cs.AI, 26 Oct 2026. Ingested from the **abstract only**.

## Summary

Plain [[retrieval-augmented-generation|RAG]] adds external text but ignores logical relationships and leans on the LLM's own reasoning, which can hurt faithfulness. OA-RAG is an agent that combines **formal reasoning with LLM reasoning**. It draws on both the logical structure and the informal annotations of a domain [[ontology]].

For every answer it reports two things:

- the **ontology observations** it used as evidence;
- a model-assessed **grounding level**: *entailed*, *supported*, *related* or *unrelated*.

## Key points

- **Evaluation.** Benchmarks built from three large ontologies, plus six real-world medical QA tasks.
- **Results.** Best overall among the ontology-fine-tuned and popular RAG methods compared. Strongest on reasoning-intensive tasks.
- **Grounding levels track reliability.** Stronger grounding generally goes with higher accuracy.
- **Ontologies as a knowledge source.** OA-RAG is competitive with domain-specific RAG systems that use textbooks, and sometimes beats them.
- **No numbers in the abstract.**

## Why it matters here

The grounding level is a simple label for evidence strength that can be attached to every answer. The [[kg-rag-data-agent-survey-2026|KG + RAG data-agent survey]] uses it in its "analyze / verify" stage, so each conclusion carries a statement of how well it is grounded.

## Related

- [[aria-causal-aware-materials-discovery-cao-2026]]: grades claims by how complete the causal evidence is.
- [[self-rag]], [[corrective-rag]]: other agentic RAG designs.

## References

- [[kg-rag-data-agent-survey-2026]]
