---
title: "Building Effective AI Agents: Architecture Patterns and Implementation Frameworks (Anthropic guide)"
type: source
created: 2026-11-24
updated: 2026-11-24
sources:
  - building-effective-ai-agents-guide-anthropic-2025.md
authors:
  - "[[anthropic]]"
builds-on:
  - "[[building-effective-agents-anthropic-2024]]"
year: 2025
venue: claude.com Resources guide (enterprise, 30-page PDF)
url: https://claude.com/resources/guides/building-effective-ai-agents
tags:
  - 2025
  - guide
status: complete
importance: medium
---

# Building Effective AI Agents: Architecture Patterns and Implementation Frameworks

**Publisher:** [[anthropic|Anthropic]]; no individual authors named. **Web:** [claude.com/resources/guides/building-effective-ai-agents](https://claude.com/resources/guides/building-effective-ai-agents), also served under a Korean-locale URL with the same English text. **PDF:** 30 pages, created 2025-12-03. The web version shows no date.

> [!note] Not the 2024 blog post
> This is a separate, enterprise-oriented guide that builds on [[building-effective-agents-anthropic-2024|Building effective agents]] (Schluntz & Zhang, Dec 2024). It cites that post by name for "start simple". It reorganizes the pattern vocabulary around single- vs multi-agent architectures and adds [[agent-skills|Agent Skills]], [[mcp|MCP]] and context management.

## Summary

The guide has five chapters: an executive summary, use cases, architecture patterns (the bulk, pp. 10–25), a look forward and next steps. Its thesis: "Generative AI answers questions. AI agents solve problems." Match architectural complexity to business value, start with a single agent, make it observable, and add agents only when measurement justifies it.

**Definition.** An agent assesses a task, chooses tools, tries approaches, evaluates results and adjusts. In contrast, traditional automation follows prewritten scripts, and workflows orchestrate the model through predefined code paths. Agents suit work where the steps can't be fixed in advance: incident response, data analysis, onboarding, and development with test feedback loops.

## Design practices

- **Start simple, scale intelligently:** single-purpose agents first, since they are cheaper, easier to debug and tie to clear metrics.
- **Pick the model per job** by capability, speed and cost; a premium model on simple high-volume work is slower and wasteful.
- **Design for modularity:** centralized prompt configs, tools as reusable modules, agents composed from only the tools they need. It names LangGraph and Mastra.
- **Extend with [[agent-skills|Agent Skills]]:** modular capability packages that compose (a compliance skill calls a document-analysis skill, which calls an extraction skill). Try adding Skills to one agent *before* going multi-agent.
- **Build observability in:** agents are non-deterministic, so you need traces of prompt chains, decisions, retrieval context and token use, not just stack traces.

## Architecture taxonomy

| Level | Pattern | Use when | Avoid when |
|---|---|---|---|
| Single agent | perceive → decide → act loop; model + prompt + tools ([[mcp\|MCP]]) + Skills | open-ended single-domain problems | you need a perfect answer first time, every time |
| Multi-agent, centralized | **hierarchical / supervisory** (also called orchestrator or router): subagents treated as tools, can nest | moderate control needs; specialization with oversight | — |
| Multi-agent, decentralized | **collaborative** (swarm, federated): group chat, event-driven, blackboard | low control needs: research, brainstorming | predictability matters |
| Agentic workflow | **sequential**: fixed paths, code- or AI-routed decision points | linear dependencies, audit trails, draft→review→polish | few stages, iteration or backtracking needed |
| Agentic workflow | **parallel**: fan-out/fan-in, sectioning or voting | independent subtasks; multiple perspectives | shared state, no conflict-resolution rule |
| Agentic workflow | **evaluator-optimizer**: generator + evaluator loop, typically 2–4 cycles | clear criteria, nuanced output | subjective criteria, real-time, tight budgets |
| Emerging | **dynamic agent generation** (runtime-assembled, then dissolved; "no production systems" yet); **network / peer-to-peer** | experimental | production |

Each pattern has a worked example: a research agent, a marketing campaign (hierarchical), competitive intelligence (collaborative), data-science requests (sequential), loan risk (parallel) and API docs (evaluator-optimizer).

## Key numbers and claims

- **Multi-agent payoff:** "internal Anthropic research" shows multi-agent systems beating single agents by **90.2%** on complex tasks that need parallel exploration. Single agents "fall off sharply" with two or more distractor domains.
- **Multi-agent cost:** roughly **10–15× more tokens** than single agents. "Do the math on your expected volume." A single agent can ship in weeks; multi-agent systems "take months to get right".
- **Context management** for orchestrators: context editing (clear stale tool calls near the limit), file-based memory tools, and tool responses capped at around 25,000 tokens with pagination and filtering defaults. See [[context-engineering]].
- **Swarm vs supervisor:** it quotes "early benchmarking" that swarm "slightly outperforms" supervisor, without naming the benchmark.
- **Customer figures** (vendor-reported): Coinbase 99.99% availability; Gradient Labs 80–90% resolution; Intercom Fin up to 86%; Inscribe fraud review 30 min → 90 s; Augment Code 2 weeks vs an estimated 4–8 months.

## Decision framework

Four questions:
1. **Control:** high → single agent or sequential workflow; moderate → hierarchical; low → collaborative.
2. **Domain complexity:** single domain → single agent; multi-domain but predictable → workflows; open-ended → multi-agent.
3. **Resources:** limited budget or time pressure → single agent with an evolution path.
4. **Expertise:** one domain → single agent plus Skills; several coordinating domains → multi-agent with Skills per agent.

**Hybrids:** hierarchical with parallel specialists; sequential with dynamic routing; single agent that escalates to a multi-agent team on edge cases. An e-commerce example evolves in five phases: single agent → routing → specialists with shared context → multi-agent coordination → evaluator agents.

## How it changes the 2024 vocabulary

- **"Agentic workflows" now names the static structure linking agents** (sequential, parallel, evaluator-optimizer), not single-LLM call graphs. The 2024 post's workflow/agent split becomes single-agent vs multi-agent plus workflows *between* agents.
- **Routing and orchestrator-workers are no longer listed as separate workflows.** They are folded into the hierarchical/supervisory family ("supervisory, orchestrator, or router patterns"). Prompt chaining becomes "sequential workflows".
- **New layers:** [[agent-skills|Skills]] as the step before multi-agent, decentralized patterns, and context management as an explicit architectural concern.

See [[agentic-workflow-patterns]].

## Concepts & entities

[[agentic-workflow-patterns]] · [[llm-agent]] · [[multi-agent]] · [[subagents]] · [[agent-skills]] · [[mcp]] · [[tool-use]] · [[context-engineering]] · [[prompt-chaining]] · [[langgraph]] · [[autogen]] · [[anthropic]]

## References

- [[building-effective-agents-anthropic-2024]] — the original pattern post this guide builds on
- [[effective-context-engineering-anthropic-2025]] — context editing and memory tools in more depth
