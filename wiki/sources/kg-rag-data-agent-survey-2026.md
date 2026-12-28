---
title: "KG + RAG Data Collection and Analysis Agents: Cases and Papers (Survey, 2026-12)"
type: source
created: 2026-12-08
updated: 2026-12-09
sources:
  - kg-rag-data-agent-survey-2026.md
venue: Internal research note (compiled in this wiki's session for the pd-skills session)
year: 2026
introduces:
  - "three-axis domain layering (ontology level × facet × storage layer)"
tags:
  - 2026
  - survey
status: complete
importance: medium
---

# KG + RAG Data Collection and Analysis Agents: Cases and Papers (Survey, 2026-12)

A literature survey compiled on **2026-12-08** for a design session ("pd-skills"). The written survey is in Korean; this page summarizes it in English. It covers an agentic workflow that collects and analyzes data, using a [[knowledge-graph]] for relations and explanation and [[retrieval-augmented-generation|RAG]] for evidence retrieval. The example domain is manufacturing → MLCC product family → process, material and equipment technology.

**Method.** The survey combined three sources: a grep of this wiki, arXiv API searches, and opening the official product docs.

**Verification status.**
- **Confirmed:** 50 items in total.
  - 34 arXiv papers. Title, authors and date were checked against the arXiv API by the compiling agent, re-checked in this session, and checked again independently by the requesting session, all on 2026-12-08.
  - 13 product cases.
  - 3 standards.
- **Unverified:** [[edgextract-markdown-to-knowledge-graph-mansuy-2026|edgextract]]. Its upstream repo was not opened, so do not cite it until it has been checked.

**Derived artifact.** The requesting session drew an architecture whiteboard from this survey: <https://claude.ai/artifact/SWEQcFquHAw1v4XMTDmaMv>. A static HTML snapshot of it (2026-12-09) is kept at `scripts/kg-rag-data-agent-workflow.html`; edit the whiteboard, not the snapshot.
- **Top row:** the knowledge-building path (collect → extract → KG build).
- **Middle:** the RAG evidence layer and the KG, joined by provenance links and exposed through an [[mcp|MCP]] server.
- **Bottom row:** the knowledge-use path (retrieve and reason → analyze and verify → feedback).
- **Data scope:** it adopted the layering proposal below.
- **Worked example (reference, added 2026-12-08):** a defect root-cause analysis walkthrough under the main loop. It has six analysis stages, with lanes for the expert, the knowledge layer and the data sources. Below them are the points where manufacturing DX/AX projects tend to fail, plus an abbreviation glossary.
- **Sparse-KG memos (added 2026-12-09):** notes under stage ④ and ⑥ on how the loop runs before the KG is broad enough to trust. The KG only orders the search and the data decides. Each hypothesis shows where its edge came from: structural (MES, routing) > documented (FMEA) > LLM-extracted (8D reports) > LLM prior. A missing edge means "not covered", not "no relation", and a broken path falls back to RAG. Feedback records rejected causes as well as confirmed ones. *KG recall*, the share of confirmed root causes the KG had already listed as candidates, sets how much weight KG hypotheses get.

## Where the knowledge layer sits in agent harnesses

| Case | Where KG, RAG or memory attaches |
|---|---|
| [[claude-code]] | Instruction and memory files, [[mcp]] servers, [[subagents]] and [[agent-skills\|skills]] |
| Claude Agent SDK + Memory tool | Client-side `/memories` file operations, a working-memory tier ([[agent-harness-code-study-2026-11]]) |
| Anthropic multi-agent research system | Lead agent saves its plan to memory. Parallel subagents search. A CitationAgent attributes sources. |
| OpenAI Agents SDK | `FileSearchTool` (vector-store RAG), `HostedMCPTool`, agents callable as tools |
| [[openai-codex]] | `AGENTS.md` and `[mcp_servers]`. A background memory-consolidation subagent ([[main-components-of-top-agent-harnesses]]) |
| OpenAI deep research | Guide advises sending public web search and private MCP lookups as separate requests |
| [[openhands]] | `AGENTS.md` and on-demand `SKILL.md` skills |
| [[manus]] | Filesystem as external memory. `todo.md` rewritten to restate the goal |
| Glean | Enterprise graph plus permission-aware search, exposed through a per-tenant remote MCP server |
| [[zep]] / Graphiti | Temporal KG with incremental updates. Changed facts are invalidated, not deleted. Ships a reference MCP server. |
| [[mem0]] | Extract → consolidate (ADD/UPDATE/DELETE/NOOP) → retrieve. The OSS graph has no typed relations. |
| [[letta]] | Always-visible memory blocks that the agent edits |
| [[graphrag]] / LightRAG | KG-RAG baselines |

**Common pattern** (the survey's inference):
- The knowledge layer attaches as a **tool or MCP server**, and the agent loop itself does not change.
- Memory splits into three tiers: always-loaded instruction files, on-demand memory files, and an external KG or vector store. Compare [[tiered-memory]].
- Domain procedures and tacit knowledge are increasingly packaged as skills ([[agent-skills-cross-vendor]]).

## Papers, by theme

### GraphRAG, KG-RAG hybrids and agentic RAG

- **Baselines:** [[graphrag-edge-2024|GraphRAG]], LightRAG, [[hipporag2-jimenez-gutierrez-2025|HippoRAG 2]].
- **Hierarchical and agentic retrieval:** VDGR-RAG (2608.07994), ACE-GraphRAG (2608.01269), ArcRAG (2611.06481), Typed-Centrality Grounding (2611.09414), [[oa-rag-ontology-agentic-rag-yang-2026|OA-RAG]] (2610.36335).
- **Entity- and passage-graph designs:** [[corpusmap-follow-the-entities-jeong-2026|CorpusMap]], [[wfm-wiki-foundation-model-agentic-reasoning-dong-2026|WFM]], [[agentir-reasoning-aware-retrieval-chen-2026|AgentIR]].
- **Deep research over KGs:** DeepEvidence (2601.11560), Prospector (2610.37121).
- **Surveys:** [[rethinking-knowledge-retrieval-rag-survey-sunil-2026]], [[graph-engineering-llm-agents-system-intelligence-feng-2026]].

### Automatic KG construction, incremental update and governance

- **Incremental and temporal KGs:** [[zep]] (2501.13956), [[mem0-chhikara-2025|Mem0]], MedKGent (2508.12393), Helicase (2605.26835).
- **Governance and ontology evolution:** [[magg-governed-knowledge-graph-bykampadi-2026|MAGG]] (2608.28642), [[evoontology-self-evolving-ontology-layer-data-agents-chong-2026|EvoOntology]] (2609.15779).
- **Caution:** [[selective-forgetting-graph-based-memory-rusu-2026|Selective Forgetting]] (2608.28978) reports a negative result. On LongMemEval, graph retrieval scored below flat vector retrieval (token F1 0.417 vs 0.468). The authors attribute this to extraction destroying the original wording, so keep the raw-evidence path.

### Tacit knowledge and siloed enterprise documents

- PRAXIS (2608.19784) gets tacit rules by **simulating the dev workflow** and attaches them to a code dependency graph.
- KUPAS MASTER (2609.37673) uses a six-part case schema: context, cue, judgment, action, boundary, outcome.
- CLM (2609.04377) is a conceptual enterprise framework.
- Tacit Data Work (2612.09122) is a workshop proposal.

### Manufacturing and process relations and causality

No LLM or KG paper on MLCC specifically was found on arXiv. The closest analogues:

- [[cmc-multi-layer-knowledge-graph-amirmoshiri-2026|CMC multi-layer KG]] (2609.11493). This is the closest match: a lexical evidence layer plus an ontology-aligned domain graph, with a router agent choosing between them.
- Semantic Graph Unification across 11 manufacturing systems (2608.24918).
- ISA-95 Neo4j KG for intent-driven manufacturing (2602.12419).
- OGPAL FMEA-graph fault-cause ranking (2510.15428). nDCG@20 was 0.719, against 0.450 for a RAG baseline.
- KG-based ML interpretability in manufacturing (2604.16280).
- [[aria-causal-aware-materials-discovery-cao-2026|ARIA]] (2606.22375). Process → structure → property causal chains.

### Standards

- BFO (ISO/IEC 21838-2)
- Industrial Ontologies Foundry (IOF) suite
- ISA-95 / IEC 62264

## Layering proposal

This proposal is the survey's own inference.

The requested split (domain → specific domain → technology domain) mixes **abstraction level** with **viewpoint**. The survey proposes three axes instead:

1. **Ontology level** ([[ontology]]): BFO (top) → IOF Core + ISA-95 (manufacturing-wide) → domain (e.g. electronic components) → application (MLCC lines and recipes).
2. **Facet:** product, process, material, equipment, quality, and people (who holds the tacit knowledge). The "technology domain" belongs here, so a process technology shared by several product families is stored once.
3. **Storage layer:** a RAG evidence layer (Document → Section → Chunk) and a KG layer, joined by provenance links.

Key relation schemas: PSP causal chains (ARIA), FMEA cause → mode → effect chains (OGPAL), dependency, and provenance.

## Derived pipeline

This pipeline is also the survey's inference.

**Collect → clean / extract → KG build / update → retrieve / reason → analyze / verify → feedback.**

1. **Collect.** An orchestrator sends per-source collector subagents to documents, MES/QMS records, literature and expert interviews.
2. **Clean / extract.** Documents are parsed and chunked. An ontology-guided extractor pulls entities and relations, and an entity resolver merges duplicates.
3. **KG build / update.** A KG constructor works with domain-owner review, temporal validity and uncertainty notes, in the manner of MAGG and Zep.
4. **Retrieve / reason.** An MCP server exposes graph browsing, graph paths and RAG search. A layer router and a causal reasoner sit in front of it.
5. **Analyze / verify.** An analysis agent runs, an explainer and citation agent attaches evidence grades (OA-RAG), and a verifier checks the result.
6. **Feedback.** An ontology-evolution agent clusters failures and applies gated patches (EvoOntology).

**Design cautions:**
- Keep raw evidence next to the graph.
- Gate new facts through expert approval.
- Invalidate changed facts instead of overwriting them.
- Grade causal claims by how complete their evidence is.
- Expose the knowledge layer over MCP so it outlives any one harness.

The source file contains a full mermaid diagram and an "A → B" flow list.

## References

- Raw survey: `sources/kg-rag-data-agent-survey-2026.md`
- [[cmc-multi-layer-knowledge-graph-amirmoshiri-2026]]
- [[magg-governed-knowledge-graph-bykampadi-2026]]
- [[aria-causal-aware-materials-discovery-cao-2026]]
- [[oa-rag-ontology-agentic-rag-yang-2026]]
