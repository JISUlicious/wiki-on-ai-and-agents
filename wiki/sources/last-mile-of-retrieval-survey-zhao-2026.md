---
title: "The Last Mile of Retrieval: A Survey of Evolving Retrieval Roles in the LLM Era"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - last-mile-of-retrieval-survey-zhao-2026.md
authors:
  - Xinping Zhao
  - Jiaxin Xu
  - Xin Zhang
  - Xianhao Xiong
  - Mengjia Zhou
  - Jiachen Wang
  - et al. (incl. Meishan Zhang, Baotian Hu)
year: 2026
venue: "alphaXiv (2611.retrieval-roles-llm-era)"
tags:
  - 2026
  - survey
status: complete
importance: medium
---

# The Last Mile of Retrieval: A Survey of Evolving Retrieval Roles in the LLM Era

**Xinping Zhao, … Meishan Zhang, Baotian Hu** (Harbin Institute of Technology (Shenzhen), Shenzhen Loop Area Institute, Soochow University). Code/list: github.com/HITsz-TMG/last-mile-of-retrieval.

> [!note] No arXiv ID
> This survey is **alphaXiv-only and has no arXiv ID**. It was read from the full PDF at https://www.alphaxiv.org/abs/2611.retrieval-roles-llm-era.pdf.

## Summary

The "last mile" is the work left after a search engine returns results: reading, following links, refining queries, checking that the evidence is enough. The survey organizes the literature by **how much of that last mile the LLM takes over**, in four roles:

| Role | Answer generation | Retrieval agency | Corpus interaction | Example |
|---|---|---|---|---|
| Output | – | – | – | Web search, rerankers (BM25, DPR, RankGPT) |
| Context | ✓ | – | – | Retrieve-once RAG, FiD, REPLUG, RETRO |
| Tool | ✓ | ✓ | – | ReAct, Search-R1, CoRAG — model decides when to call search |
| Test-time compute (TTC) | ✓ | ✓ | ✓ | Model composes grep/read/filter/join over the corpus in a workspace |

The new category is **retrieval as TTC**. Five lines of work: direct corpus interaction (DCI, GrepSeek, "Is Grep All You Need?"), programmatic context processing (Recursive Language Models, coding agents, PSA program cells), retrieval-guided interaction (DR-DCI, RISE, RARG), structured corpus navigation (Corpus2Skill, Knowledge-as-Skill, AtlasNav, ByteRover), and interactive code search (CodeGrep, FuseSearch, RepoSearch-R1, LocAgent).

## Key points

- **Empirical insights (App. E), collected from prior papers:**
  - *Workspace:* broader access does not reliably help. Raising RISE's BM25 top-K from 1,000 to 10,000 raised gold-doc coverage but GPT-5.4-mini accuracy fell 77% → 75%. On 830 BrowseComp-Plus queries, retrieval-bounded DR-DCI beat raw DCI: 71.2% vs. 62.9% accuracy, 146 s vs. 3,139 s per query, $34.91 vs. $88.13 total.
  - *Organization:* with inline result delivery, grep beat vector search in all 10 model–harness pairs on LongMemEval-S; with file-based (programmatic) delivery, vector search led in 5 of 10.
  - *Budget:* raising Corpus2Skill's turn cap from 5 to 20 barely changed mean turns (2.35 → 2.38) or Token F1 (0.455 → 0.456), though hallucination dropped 6.5% → 4.5%.
  - *Component optimization:* LocAgent raised localization Acc@5 by 15 points but downstream repair Pass@1 by only 1.6.
- **"The end of specialized retrievers?"** Generation is framed as "underfitted retrieval" and retrieval as "overfitted generation"; TTC may let generation approach retrieval's source fidelity. Indexes still amortize corpus processing, so the authors expect retrievers to persist in a narrower role (e.g., simple sparse retrieval feeding an agent workspace, with chunking skipped).
- **Benchmarks by role:** BEIR/BRIGHT (output), HotpotQA/ALCE (context), BrowseComp/WideSearch (tool), LongBench v2 CodeQA and LongMemEval-V2 (TTC).
- **Open directions:** agent-friendly retrieval environments, long-horizon retrieval harnesses, budget allocation in recursive TTC, self-improving retrieval agents, retriever–LLM co-evolution, scaling laws for retrieval as TTC.
- An appendix tracks IR term frequency over time; "retrieval-augmented generation" mentions went from 0.7% of IR papers in 2023 to 17.0% in 2025. This is a side analysis, not the paper's focus.

## Concepts & entities

- [[retrieval-augmented-generation]] · [[agentic-search]] · [[test-time-compute]] — the context → tool → TTC progression.
- [[bm25]] · [[dense-retrieval]] · [[hyde]] · [[vector-database]] — retrieval as output.
- [[react]] · [[search-r1]] · [[tool-use]] · [[programmatic-tool-calling]] — retrieval as tool.
- [[context-engineering]] · [[llm-wiki]] — structured corpus navigation (Knowledge-as-Skill uses per-directory indexes and YAML frontmatter, close to this wiki's design).
- [[longmemeval]] · [[locomo]] — TTC evaluation settings.
- [[dpr]] · [[retro]] · [[realm]] · [[rag]] — cited anchors.

## References

- alphaXiv: https://www.alphaxiv.org/abs/2611.retrieval-roles-llm-era.pdf (no arXiv ID)
- Key TTC works: DCI (Li et al. 2026b), RLMs (Zhang et al. 2026a), PSA (Qian et al. 2026), DR-DCI (Lu et al. 2026), Corpus2Skill (Sun et al. 2026a), "Is Grep All You Need?" (Sen et al. 2026).
