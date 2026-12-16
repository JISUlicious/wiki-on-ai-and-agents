---
title: "Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - are-they-really-multi-agent-langgraph-mastouri-2026.md
arxiv_id: "2612.05071"
year: 2026
venue: "AAAI 2027 (copyright notice in the preprint)"
authors:
  - Meriem Mastouri
  - Emna Ksontini
  - Amine Barrak
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems

**Meriem Mastouri, Emna Ksontini** (University of North Carolina Wilmington) and **Amine Barrak** (Oakland University) — [arXiv:2612.05071](https://arxiv.org/abs/2612.05071), cs.SE, 3 Dec 2026. Empirical software-engineering study.

## Summary

An empirical study of **443 open-source [[langgraph]] systems** on GitHub that ship a deployment artifact (Dockerfile, Compose, Kubernetes/Helm or a platform descriptor; ≥6 stars). The authors hand-code each system's architecture from source and compare it with what the README claims and with how it is containerised.

The key definition separates agents from workflows by *who decides the next step*: an **agent** is a distinct LLM-driven unit whose output selects the next action, as opposed to a generator whose output a developer-written rule evaluates (a score > 0.7 threshold is a workflow; the LLM returning `next="accept"` is an agent). This follows [[anthropic]]'s workflow/agent distinction. A ReAct loop counts as one agent, and so does a producer with its critic. Architecture is coded twice: over the **outer graph** (what visualisers and static tools see) and over the **execution closure** (every subgraph, in-node agent and tool-wrapped agent that runs in one invocation).

## Key points

- **Most "agentic" systems are not multi-agent.** 34.3% are fixed workflows and 33.0% single-agent (67.3% together). Only 21.0% are fixed-roster multi-agent (median 4 agents, max 12; a third have exactly 2) and 11.7% build their roster at run time.
- **Hub shapes dominate.** Of 93 multi-agent systems, 42 are hierarchical and 21 supervisor-shaped; 17.2% use handoffs; only one is a true swarm. Topology (pipeline, loop, hub, hierarchy) predicts conversation and human-interrupt behaviour better than agent count (Cramér's V .38 vs. .28 and .35 vs. .26).
- **Hidden agents.** The outer graph shows 32 multi-agent systems; the closure shows 93. Two-thirds (62/93) are invisible from the outer graph: subagents behind a task tool (24), agents built inside a node (18), compiled agent graphs as nodes (12), separately invoked graphs (10), agents behind an ordinary tool (7). Tools that read only the top-level graph would report a workflow.
- **Claims overstate.** 208 READMEs claim multi-agent. Of systems making architectural claims, 40.7% overstate agent multiplicity. A multi-agent claim is right only 49.0% of the time and describes a fixed workflow almost as often as a real multi-agent system (71 vs. 75). The finding holds across seven robustness variants and does not vary with stars. Multi-agent claims rose from 31.4% (repos created by 2024) to 55.1% (2026) while the measured multi-agent share stayed flat (40.0% → 34.8%).
- **Protocols.** 42.0% integrate [[mcp]]; only 3.6% use an agent-to-agent protocol ([[a2a]]).
- **Deployment looks like an ordinary web app.** The whole graph runs in one container in 88.9% of systems; only **3 systems** give an agent role its own container. 68.6% use Compose, 72.0% serve via their own FastAPI server, 5.6% use LangGraph's Agent Server; 70.7% run as root, 63.0% ship no observability, 15.1% set resource limits.
- **Unsandboxed code execution.** Multi-agent and runtime-roster systems run model-generated code far more often than workflows (45% and 50% vs. 6%). Of 111 systems that do, only 27 use a sandboxed service and 6 an external execution API; 78 run it in the agent's container or process, and 75.6% of those run as root.
- **Method notes:** two annotators, Cohen's κ .74–.85 on class; a static extractor recovered only 43% of classes (κ = .24), which is why coding was manual.

## Concepts & entities

- [[multi-agent]], [[llm-agent]], [[agentic-workflow-patterns]] — the workflow vs. agent vs. multi-agent distinction measured here.
- [[subagents]] — the most common way agents hide behind a tool.
- [[react]], [[reflection-mechanism]] — single-agent loop and generator–critic shapes.
- [[mcp]], [[a2a]] — tool protocol vs. agent-to-agent protocol adoption.
- [[code-interpreter]] — running model-generated code, mostly without isolation.
- [[langgraph]], [[langchain]], [[anthropic]], [[mem0]] (long-term store used by 20 of 23 systems with one).

## References

- [arXiv:2612.05071](https://arxiv.org/abs/2612.05071)
- Anthropic, *Building effective agents* (2024) — workflow/agent definition.
- Cemri et al., multi-agent failure taxonomy (2025); Mei et al., agent operating systems (2025); Guo et al., multi-agent survey (2024).
