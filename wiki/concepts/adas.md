---
title: ADAS (Automated Design of Agentic Systems)
type: concept
created: 2026-05-21
updated: 2026-12-16
sources:
  - harness-engineering-self-improvement-weng-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - harness-evolution-hits-a-ceiling-tian-2026.md
status: draft
importance: medium
tags: []
---

# ADAS — Automated Design of Agentic Systems

ADAS (Hu, Lu, Clune 2024) frames agent construction itself as an open-ended search problem: a "meta agent" proposes new agent designs as code, evaluates them on tasks, and iterates. It treats the space of agent architectures (prompts, control flow, [[tool-use|tool use]], multi-agent topologies) as a programmable search space rather than a fixed template, and is a direct precursor to fully self-modifying systems like [[darwin-godel-machine]].

- Search is performed over executable code that defines an agent.
- A meta-agent reads prior designs + benchmark scores and proposes the next candidate.
- Demonstrates open-ended improvement on reasoning, coding, and tool-use benchmarks.
- Bridges the gap between hand-designed agent scaffolds and the [[self-improving-agent]] program.

## Related

- [[darwin-godel-machine]] — successor; self-modifying code agent
- [[self-improving-agent]]
- [[jeff-clune]] — co-author; open-endedness agenda
- [[sakana-ai]] — adjacent open-ended ML research

## References

- [[darwin-godel-machine]]
- [[self-improving-agent]]
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: 24 vision/robotics tasks where agents improve both solution and own harness; self-improvement works in 85% of runs, Opus 5.5 leads (91.6)
- [[harness-evolution-hits-a-ceiling-tian-2026]] — Harness evolution plateaus on content failures (F4) that the proposer cannot see; failure analysis decides when weight training should begin

## Lineage sources

- [[harness-engineering-self-improvement-weng-2026]] — Weng: meta-agent search as workflow design
