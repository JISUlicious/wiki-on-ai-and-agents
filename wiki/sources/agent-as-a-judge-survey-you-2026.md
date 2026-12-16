---
title: "A Survey on Agent-as-a-Judge"
type: source
created: 2026-11-17
updated: 2026-12-16
sources:
  - agent-as-a-judge-survey-you-2026.md
  - agent-as-a-judge-survey-v2-you-2026.md
arxiv_id: "2601.05111"
venue: arXiv preprint (cs.CL)
authors:
  - Runyang You
  - Hongru Cai
  - Caiqi Zhang
  - Qiancheng Xu
  - Meng Liu
  - Tiezheng Yu
  - Yongqi Li
  - Wenjie Li
year: 2026
status: complete
importance: medium
tags:
  - 2026
  - paper
---

# A Survey on Agent-as-a-Judge

**Source:** Runyang You, Hongru Cai, Caiqi Zhang, Qiancheng Xu, Meng Liu, Tiezheng Yu, Yongqi Li, Wenjie Li (The Hong Kong Polytechnic University; University of Cambridge; Shandong Jianzhu University; Huawei Technologies) — [arXiv:2601.05111](https://arxiv.org/abs/2601.05111), cs.CL, v1 8 Jan 2026. Listed on arXiv as "Agent-as-a-Judge"; the PDF title is "A Survey on Agent-as-a-Judge". This is a survey, not the 2024 paper that coined the term ([[agent-as-a-judge-zhuge-2024]]).

**Revised version (arXiv:2611.18067, Nov 2026).** The same authors posted a substantially rewritten survey under a new arXiv ID: [arXiv:2611.18067](https://arxiv.org/abs/2611.18067). See [[#Revised version]] below; the Summary and Key points that follow describe v1 (2601.05111).

## Summary (v1)

The survey describes the move from [[llm-as-a-judge]] to [[agent-as-a-judge]]: judges that plan, call tools, keep memory and work in teams, rather than giving one verdict in a single pass. It names three weaknesses of plain LLM judges that drive the shift: parametric bias (for example favouring verbose answers or their own style), no way to check claims against the world ("hallucinated correctness"), and overload when many rubric dimensions must be scored in one step.

It sorts the field into three stages of autonomy. **Procedural** judges follow fixed workflows or fixed debates. **Reactive** judges route work and call tools or sub-agents based on intermediate results. **Self-evolving** judges write their own rubrics on the fly and update memory. It then organises methods into five groups and surveys applications in general and professional domains. The project page keeps a curated paper list.

## Key points (v1)

- **Three shifts.** Robustness moves from one model to decentralized agents; verification moves from intuition to execution; granularity moves from one global score to fine-grained, per-component feedback.
- **Five method groups.**
  - Multi-agent collaboration: consensus debate (ChatEval) or task decomposition (CAFES, HiMATE, AGENT-X).
  - Planning: workflow orchestration and rubric discovery (EvalAgents, ARJudge, OnlineRubrics).
  - Tool integration: evidence collection (Agent-as-a-Judge, CodeVisionary) or correctness checks (HERMES with theorem provers, VerifiAgent, Agentic Reward Modeling).
  - Memory and personalization: intermediate state, user personas (RLPA, SynthesizeMe).
  - Optimization: prompting, SFT, or RL that teaches the judge when to call tools (TIR-Judge, ARM-Thinker).
- **Applications.** General: math and code, fact-checking, conversation, multimodal. Professional: medicine, law, finance, education.
- **Challenges.** Cost (RL training for judges is expensive), latency (sequential tool calls), safety (judges can be hit by prompt injection or tool misuse, and RL can amplify judge errors) and privacy (persistent memory of user data).
- **Directions.** Personalization through active memory management, rubric generation that adapts to the task, interactive evaluation that probes failure boundaries with humans in the loop, and a move from prompt engineering to trained judges.
- The survey is short (about 10 pages of text, 61 references) and reports no new experiments.

## Revised version

[arXiv:2611.18067](https://arxiv.org/abs/2611.18067) (posted 13 Nov 2026) replaces the short v1 with a much longer survey: roughly 30 pages and about 132 references, up from about 10 pages and 61.

- **Motivation reframed as evidence gaps.** A fixed-context [[llm-as-a-judge]] can only use the evaluand and materials it is handed. A reliable verdict sometimes needs evidence that is not there: environment state missing from a static execution log, or a disputed factual claim that needs outside checking. Agentic judges are defined by going after that missing evidence before deciding.
- **Formal definition.** An agentic judge is a policy loop: from a state encoding the evaluand, it takes evaluation actions (retrieve a document, probe a workspace, delegate a sub-check, exchange critiques, read stored artifacts), receives observations, updates its state, and emits a verdict when evaluation ends. Control comes in three modes that can coexist in one system: **prescribed** execution, **input-conditioned** planning before execution, and **observation-driven** revision during execution. An appendix turns this into an inclusion rule: a paper counts only if an explicit check obtains evidence or tests a claim and its result is used in the verdict; replicated overall scoring (e.g., persona variants) does not qualify.
- **Taxonomy now has four mechanisms**: multi-agent collaboration, tool integration, memory (a write–manage–read loop over evaluation state) and planning. These replace v1's three autonomy stages (procedural / reactive / self-evolving) and five method groups.
- **Meta-evaluation (Table 3).** On shared reward-model benchmarks there is no uniform agentic advantage. TIR-Judge-8B is the best agentic entry and the best overall on RewardBench (89.1) and RM-Bench (83.7); the other agentic judges (Agentic Reward Model, Multi-Agent Verification, VerifiAgent, Themis) mostly fall below non-agentic reasoning reward models (RRM, RM-R1, Think-RM). On JudgeBench, RM-R1 (67.7) and RRM (67.0) edge out TIR-Judge (66.7). The authors note these pairwise benchmarks only partly capture active evidence-seeking and call for dedicated agentic benchmarks.
- **Challenges** are regrouped as efficiency (extra actions compound cost and latency), process reliability (errors in planning, retrieval or deliberation can leave a well-supported-looking verdict), safety and control (bounded tool permissions, stopping rules, escalation), and privacy and governance of persistent evaluation memory.

## Concepts & entities

- [[agent-as-a-judge]] · [[llm-as-a-judge]] — the paradigm and its predecessor.
- [[multi-agent]] · [[planning]] · [[tool-use]] · [[verifier]] — the capabilities it classifies by.
- [[agent-evaluation]] · [[reward-modeling]] · [[prompt-injection]] — uses and risks.
- [[agent-as-a-judge-zhuge-2024]] · [[judging-llm-as-a-judge-zheng-2023]] — the original papers it builds on.

## References

- [arXiv:2601.05111](https://arxiv.org/abs/2601.05111) (v1)
- [arXiv:2611.18067](https://arxiv.org/abs/2611.18067) (revised version)
- Project page: <https://github.com/ModalityDance/Awesome-Agent-as-a-Judge>
