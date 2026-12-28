---
title: Agent-Computer Interface (ACI)
type: concept
created: 2026-06-19
updated: 2026-12-28
sources:
  - swe-agent-yang-2024.md
  - harnesstax-coding-agent-harness-cost-pan-2026.md
  - freehand-bitter-lesson-agent-harnesses-zeng-2026.md
  - timetravelcontainer-live-forking-sandbox-guo-2026.md
status: draft
importance: medium
tags:
  - 2026
---

# Agent-Computer Interface (ACI)

The Agent-Computer Interface (ACI) is the abstraction of a purpose-built tool and observation surface designed for an [[llm-agent|LLM agent]] rather than for a human operator. Carefully shaping the available commands and the feedback they return lets the agent act more reliably and with fewer mistakes. The concept was introduced and demonstrated by [[swe-agent]] as a core part of [[code-as-harness]] design.

## References

- [[swe-agent-yang-2024]]

## Related 2026 sources

- [[seeing-like-an-agent-shihipar-2026]] — Claude Code tool-design lessons: structured tools where the harness parses output, grep over RAG, fewer tools
- [[harnesstax-coding-agent-harness-cost-pan-2026]] — HarnessTax: 8 models × Claude Code / Codex CLI / Pi; harness barely moves success but changes cost up to 5.1×, mostly from re-sent context
- [[freehand-bitter-lesson-agent-harnesses-zeng-2026]] — Freehand: shell + self-managed memory + a meter beats first-party harnesses in all 11 settings (+5.1 pp at 45% lower cost)
- [[timetravelcontainer-live-forking-sandbox-guo-2026]] — TimeTravelContainer: gVisor-based rootless runtime that live-forks a running agent sandbox with copy-on-write for tree search and rollback
- [[advances-in-agentic-computer-graphics-liu-2026]] — survey of 300+ papers on LLM/VLM agents that operate graphics tools (Blender, CAD, SVG, simulators) and revise from feedback

## Lineage sources

- [[building-effective-agents-anthropic-2024]] — 'prompt engineering your tools': the ACI appendix (Dec 2024)
- [[aima-ch2-intelligent-agents-litman-pitt]] — sensors and actuators in classical agents
