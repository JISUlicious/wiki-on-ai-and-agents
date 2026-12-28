---
title: LLM Agent
type: concept
created: 2026-05-13
updated: 2026-12-28
sources:
  - react-yao-2022.md
  - autosim-programmatic-discovery-physical-dynamics-wilson-2026.md
  - are-they-really-multi-agent-langgraph-mastouri-2026.md
  - timetravelcontainer-live-forking-sandbox-guo-2026.md
  - formalgen-agentic-formalization-physical-mechanisms-marom-2026.md
status: complete
importance: high
---

# LLM Agent

An **LLM agent** is a system in which a large language model is placed inside a perception-action loop, given a goal, and allowed to take actions against some environment until the goal is achieved (or it gives up). The defining characteristics:

- **Goal-directed**: the system pursues an objective specified by the user.
- **Iterative**: it operates over many LLM calls / actions, not a single prompt-response.
- **Tool-augmented**: it can take actions via [[tool-use|external tools]] (search, code, APIs, file system, browser, robot).
- **Self-directed**: it decides what to do next based on its own reasoning, not a hardcoded plan.

When the environment is a codebase, the system is a [[coding-agent]].

## Canonical loop

The dominant pattern is **[[react|ReAct]]**-style:

```
while not done:
    thought = LLM.generate(history + scratchpad)
    action  = parse_action(thought)
    obs     = environment.execute(action)
    history.append(thought, action, obs)
```

Many variants exist:

- **Planner + executor** (BabyAGI, AutoGPT): an explicit planning LLM produces a task list, which an executor LLM works through.
- **Multi-agent** (CAMEL, AutoGen, MetaGPT): multiple LLM instances with different roles converse.
- **Tree search over actions** (Tree-of-Thoughts, Yao et al. 2023; LATS): explicit search over the action space.
- **Self-reflection** ([[reflexion|Reflexion]]): the agent evaluates and revises its own past trajectories.

## Memory

Beyond the immediate context window, agents manage memory across an explicit lifecycle — see [[memory-management]] for the full vocabulary (write/store/retrieve/compact/consolidate/evict/curate) and canonical works. Common substrates:

- **Scratchpad**: in-context working memory, lost between sessions.
- **Vector store** (semantic memory): retrieve relevant past observations via embedding similarity.
- **Structured memory** (key-value stores, databases): explicit reads/writes — see [[memgpt]], [[mem0]].
- **[[graph-memory|Graph memory]]**: relational stores with PPR-style retrieval — see [[hipporag-2]], [[a-mem]].
- **[[procedural-memory|Procedural memory]]**: skill libraries the agent grows over time — see [[voyager]].
- **Multi-typed memory**: Core / Episodic / Semantic / Procedural / Resource / Vault — see [[mirix]].
- **Parametric/online**: weights updated at test time as memory — see [[titans]].
- **KV-cache-internal**: episodic structure inside the context cache — see [[em-llm]].
- **Long-context**: 1M+ token windows reduce the need for external memory for short-to-medium tasks (but the lifecycle questions remain).

## Production state (as of 2026)

Mainstream production agent stacks combine:

- A strong instruction-tuned model (Claude, GPT-4, Gemini).
- Structured tool-use APIs (OpenAI [[function-calling|function calling]], Anthropic tool use, **MCP** servers).
- A scaffolding/orchestration framework (LangGraph, Anthropic's Computer Use, OpenAI's Assistants API).
- Domain-specific tools and memory.

Agentic capability is one of the most active commercial frontiers — coding agents (Cursor, [[claude-code|Claude Code]], Devin), browser/computer-use agents, and customer-service/automation agents are the visible examples.

## Open problems

- **Reliability over long horizons**: agents drift, get stuck, or make catastrophic errors over long task sequences.
- **Cost**: agentic workflows can consume thousands of LLM tokens per user request.
- **Evaluation**: hard to benchmark; "did the agent succeed" is task-specific and often subjective.
- **Safety**: an autonomous LLM with arbitrary actuation is a non-trivial security surface (cf. [[prompt-injection|prompt injection]], sandbox escape).

See [[agentic-ai-and-the-next-intelligence-explosion]] for a recent essay-length argument about where this is going.

## References

- [[react-yao-2022]]

## Related 2026 sources

Surfaced via newsletter ingests; see [[index]].

- [[how-ai-agents-reshape-knowledge-work-yang-2026]] — economics of agents vs assistants (Perplexity data)
- [[hitchhikers-guide-to-agentic-ai-roitman-2026]] — survey/guide: foundations → systems of agentic AI
- [[proactive-thought-partners-writing-zhang-2026]] — what an agent that speaks up unasked should look like, from a one-week study with 16 writers: 58% of 1,100 suggestions were ignored, and participants valued support that arrives unasked, small tags that fade away, and questions over instructions
- [[autosim-programmatic-discovery-physical-dynamics-wilson-2026]] — AutoSim (Sakana): coding agents search for complete executable simulation programs that reproduce physical measurements
- [[are-they-really-multi-agent-langgraph-mastouri-2026]] — Empirical study of 443 deployed LangGraph systems: architecture vs. README claims vs. containerisation; separates agents from workflows by who picks the next step
- [[timetravelcontainer-live-forking-sandbox-guo-2026]] — TimeTravelContainer: gVisor-based rootless runtime that live-forks a running agent sandbox with copy-on-write for tree search and rollback
- [[formalgen-agentic-formalization-physical-mechanisms-marom-2026]] — FormalGen (MIT): multi-agent pipeline formalizes physical mechanisms as category-theoretic models checked in Lean for materials design

## Lineage sources

- [[llm-powered-autonomous-agents-weng-2023]] — the canonical 2023 survey: planning, memory, tool use
- [[building-effective-agents-anthropic-2024]] — workflows vs agents; five patterns (Dec 2024)
- [[agentic-workflow-patterns]] — the pattern vocabulary
- [[intelligent-agent]] — the classical (Russell & Norvig) agent definition, types and PEAS
- [[babyagi]] — early task-driven agent (Mar 2023)
- [[harness-engineering-self-improvement-weng-2026]] — from 'LLM + memory + tools + planning' (2023) to harnesses (2026)
- [[langchain-history-2024-2025]] — LangGraph: agents need cycles (Jan 2024)
