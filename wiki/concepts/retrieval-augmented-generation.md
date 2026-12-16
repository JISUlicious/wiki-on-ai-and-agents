---
title: Retrieval-Augmented Generation (RAG)
type: concept
created: 2026-05-13
updated: 2026-12-16
sources:
  - rag-lewis-2020.md
  - retriever-free-retrieval-decision-models-wan-2026.md
  - is-complex-agentic-memory-always-needed-naive-rag-bao-2026.md
  - anthropic-knowledge-wiki-quickstart-2026.md
  - nemotron-3-5-embed-rerank-babakhin-2026.md
  - last-mile-of-retrieval-survey-zhao-2026.md
status: complete
importance: high
---

# Retrieval-Augmented Generation (RAG)

Retrieval-Augmented Generation (RAG) is the general paradigm of conditioning a generative language model on **external, retrievable text** drawn from a corpus at inference time, rather than relying solely on the parametric knowledge encoded in the model's weights.

The term was coined by [[rag-lewis-2020|Lewis et al. (2020)]] for their specific system (see [[rag]]), but the concept has since become a dominant pattern for grounding LLM outputs in up-to-date, source-attributable knowledge — used by virtually every production LLM application that touches user data or current events.

## Why retrieve

- **Inspectability and citation**: the retrieved passages can be shown to the user, giving the model's answer a provenance.
- **Updatable knowledge**: replacing or extending the index updates what the model "knows" without retraining.
- **Mitigates [[hallucination|hallucination]]**: grounding generation in retrieved evidence reduces (though does not eliminate) confabulation.
- **Compresses context cost**: a small LLM + a large retrievable corpus can match a much larger parametric-only model on many knowledge-intensive tasks.
- **Privacy / per-customer knowledge**: organization-specific or user-specific data can be retrieved without baking into model weights.

## Typical architecture

```
query  ─┐
        ├─► Retriever (e.g. DPR, BM25, ColBERT, hybrid)  ─► top-K passages
        │
        └────────────────────────────────────────────────┐
                                                         ▼
                                              Prompt assembly
                                              (query + retrieved context)
                                                         │
                                                         ▼
                                              Generator (LLM)
                                                         │
                                                         ▼
                                                      answer
```

Common variations:

- **Retriever choices**: [[dense-retrieval|dense]] ([[dpr|DPR]]-style, sentence transformers), sparse ([[bm25]]), hybrid, or generative (DSI).
- **Reranker**: an optional cross-encoder rerank between retriever and generator.
- **Marginalization vs. concatenation**: original RAG marginalizes documents probabilistically (RAG-Sequence, RAG-Token); modern production RAG mostly concatenates top-K into the prompt and lets the LLM attend.
- **Caching**: prefix-cache the static parts of the prompt; only the retrieved context changes per query.
- **Retrieval at training time**: e.g. [[retro|RETRO]] — retrieve during pre-training, not just at inference.

## Related but distinct

- **In-context learning** ([[in-context-learning]]): user puts examples in the prompt manually. RAG is the automated, retrieval-driven version.
- **[[tool-use|Tool use]]** (e.g. [[react|ReAct]]): the model itself emits retrieval queries as part of reasoning. RAG is a special case where retrieval is unconditional and fixed.
- **Fine-tuning on the corpus**: bakes knowledge into weights; complementary to retrieval, not a substitute.
- **[[memory-management|Memory management]]**: RAG covers only the *retrieve* step of a fuller lifecycle (write/store/retrieve/compact/consolidate/evict/curate). Modern agent memory systems — [[memgpt]], [[mem0]], [[a-mem]], [[mirix]] — extend beyond RAG by managing how memories are written, edited, forgotten, and consolidated over time. RAG remains the underlying retrieval primitive, but it is not the whole problem.

## References

- [[rag-lewis-2020]]
- [[memory-management]] — RAG as one operation in a broader memory lifecycle

## Related 2026 sources

- [[knowledge-wiki-quickstart-anthropic-2026]] — compiled-wiki alternative to per-question search: agents read a pre-built Markdown wiki instead of the raw documents; Anthropic reports Haiku from the wiki ≈ Sonnet on raw documents at about 1/15 the cost per answer, break-even about 240 questions
Surfaced via newsletter ingests; see [[index]] for full grouping.

- [[agentir-reasoning-aware-retrieval-chen-2026]] — AgentIR Reasoning Aware Retrieval for Deep Research Agents
- [[diagnosing-retrieval-vs-utilization-bottlenecks-su-2026]] — Diagnosing Retrieval vs. Utilization Bottlenecks in [[llm-agent|LLM Agent]]
- [[karl-knowledge-agents-databricks-2026]] — KARL Knowledge Agents via [[reinforcement-learning|Reinforcement Learning]]
- [[when-to-retrieve-during-reasoning-guo-2026]] — When to Retrieve During Reasoning Adaptive Retrieval for
- [[prompt-compression]] — task-agnostic compression is query-independent, so a compressed document needn't be recompressed per query
- [[stair-structure-aware-retriever-kumar-2026]] — retrieval by table of contents: Recall@1 82.6 vs 76.9 for DSI on 18 books, with output constrained to valid section titles
- [[residual-vector-reconstruction-long-context-recall-ryu-2026]] — retrieval where the stored item is a feed-forward residual vector that regenerates a sentence, not the text itself. Beats top-3 chunk retrieval at long lengths on narrative recall, but loses 1 of 8 vs 7 of 8 when questions share few words with the facts. It is never compared with storing the same extracted sentences as text
- [[rethinking-knowledge-retrieval-rag-survey-sunil-2026]]: broad RAG survey (efficiency, defensive, interactive, reasoning axes); literature stops around mid-2025
- [[nemotron-3-5-embed-rerank-babakhin-2026]] — Nemotron 3.5 Embed/Rerank (NVIDIA): open 8B/1B multimodal, multilingual embedders and reranker on Ministral 3 with bidirectional attention
- [[last-mile-of-retrieval-survey-zhao-2026]] — Survey ordering retrieval systems by how much of the post-search 'last mile' (reading, link-following, query refinement) the LLM takes over

## Lineage sources

- [[realm-guu-2020]] — REALM (Feb 2020): retrieval learned during pre-training; precedes DPR and RAG
- [[lost-in-the-middle-liu-2023]] — more retrieved documents help little once relevant ones land mid-context

## Newer evidence (2026-11-10 sweep)

- DecisionRAG: retrieval by navigating a hierarchy with a decision model, with no first-stage retriever. ([[retriever-free-retrieval-decision-models-wan-2026]])
- RAW-RAG: dense retrieval plus a reranker over raw chat history ranks first in 6 of 7 settings against agentic memory systems. ([[is-complex-agentic-memory-always-needed-naive-rag-bao-2026]])
