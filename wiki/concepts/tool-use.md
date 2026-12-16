---
title: Tool Use
type: concept
created: 2026-05-13
updated: 2026-12-16
sources:
  - react-yao-2022.md
  - function-calling-llms-promptingguide.md
  - last-mile-of-retrieval-survey-zhao-2026.md
  - sage-interaction-omni-agentic-delegation-xu-2026.md
status: draft
importance: high
---

# Tool Use

Tool use (sometimes "tool-augmented LLMs" or "function calling") is the practice of letting an LLM **invoke external tools** as part of its inference — search engines, code interpreters, calculators, databases, APIs, other models. The LLM emits a structured action (`Act:` token, JSON function call, etc.); the tool runs externally; the result is fed back into the model's context for further reasoning.

## Historical line

- **Calculator + LM** (Cobbe et al. 2021, "Training Verifiers"): early demonstration of tool augmentation for math.
- **[[react|ReAct]]** ([[react-yao-2022|Yao et al. 2022]]): unified reasoning + acting in a single LLM trajectory, the prototypical agent loop.
- **Toolformer** (Schick et al. 2023): LLM learns when to call which tool via self-supervised data generation.
- **OpenAI function calling** (June 2023): structured JSON arguments instead of text parsing; mainstream production interface.
- **Anthropic tool use** (mid-2024): similar structured tool interface for Claude.
- **MCP (Model Context Protocol)** (Anthropic, 2024): standardizes tool/resource interfaces across LLM clients.

## Why it matters

- **Mitigates [[hallucination|hallucination]]**: facts can be looked up rather than fabricated.
- **Extends capability**: LLMs are bad at arithmetic, perfect-recall, and current-events — tools fix these.
- **Connects to the real world**: agents can take actions (send emails, make purchases, run code), not just answer questions.
- **Inspectable**: the tool call log is a clearer audit trail than an opaque model rollout.

## Trade-offs

- **Latency**: every tool call adds round-trip time.
- **Reliability**: errors (bad parameters, tool timeouts) require careful handling.
- **Security**: a tool-using LLM is an attack surface — [[prompt-injection|prompt injection]], data exfiltration, unauthorized actions.
- **Agency limits**: how much autonomy to grant (read-only tools vs. arbitrary actuation) is a design and safety question.

## Function calling as the dominant mechanism (2024-2026)

By 2024, **[[function-calling]]** had consolidated as the production mechanism for tool use across major model providers. Where earlier approaches parsed free-form `Act:` tokens (see [[react|ReAct]]) or relied on self-supervised tagging (Toolformer), modern models are fine-tuned to emit **structured JSON** describing the function name and arguments to invoke. The application — never the model — executes the call and feeds the result back into context.

Function calling is *one* mechanism for tool use; tool use is the broader strategic concept. Concretely:

- **Tool use** = the strategic capability (should the model reach for an external system? which one?).
- **Function calling** = the mechanism (JSON-schema contract, fine-tuned JSON emission, separation of execution into the application layer).
- **Tool calls** = the tactical artifacts (individual JSON payloads).

See [[function-calling]] for the canonical treatment — the model/application contract, the 7-step workflow, the role of fine-tuning, the JSON-schema agreement, and how function calling relates to [[mcp|MCP]] and the [[agent-three-layer-model]].

## References

- [[react-yao-2022]]
- [[function-calling-llms-promptingguide]]

## Related 2026 sources

- [[programmatic-tool-calling]] — expose tools as typed code stubs instead of JSON schemas — wins on capable models and under parallel fan-out, loses on the 14-model mean
- [[is-bash-all-you-need-enterprise-agents-mak-2026]] — Microsoft: bash alone beats typed tools end-to-end (+5–25 pts, 19–72% fewer tokens); programmatic tool calling mixed
- [[seeing-like-an-agent-shihipar-2026]] — Claude Code tool-design lessons: structured tools where the harness parses output, grep over RAG, fewer tools
- [[last-mile-of-retrieval-survey-zhao-2026]] — Survey ordering retrieval systems by how much of the post-search 'last mile' (reading, link-following, query refinement) the LLM takes over
- [[sage-interaction-omni-agentic-delegation-xu-2026]] — Sage-Interaction: full-duplex audio-video interaction model that emits listen/speak/delegate tokens and hands long tasks to a background agent

## Lineage sources

- [[training-verifiers-math-word-problems-cobbe-2021]] — Cobbe et al. 2021, calculator annotations
- [[chatgpt-plugins-openai-2023]] — ChatGPT plugins (2023-03-23), the first consumer tool platform
- [[llm-powered-autonomous-agents-weng-2023]] — Weng's 2023 tool-use survey (MRKL, TALM, Toolformer, HuggingGPT)
- [[function-calling-api-updates-openai-2023]] — OpenAI function calling (2023-06-13)
