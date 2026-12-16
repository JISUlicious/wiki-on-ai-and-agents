---
title: SWE-agent
type: concept
created: 2026-06-19
updated: 2026-12-16
sources:
  - swe-agent-yang-2024.md
  - timetravelcontainer-live-forking-sandbox-guo-2026.md
status: draft
importance: medium
tags:
  - 2026
---

# SWE-agent

SWE-agent is a software-engineering agent that introduced the [[agent-computer-interface|Agent-Computer Interface (ACI)]] — a purpose-built tool surface designed for an LLM rather than a human. By tailoring the commands and observations the agent works with, it substantially lifted [[swe-bench]] solve rates over general-purpose harnesses. It is a key example of [[code-as-harness]] thinking applied to autonomous bug-fixing.

## References

- [[swe-agent-yang-2024]]
- [[timetravelcontainer-live-forking-sandbox-guo-2026]] — TimeTravelContainer: gVisor-based rootless runtime that live-forks a running agent sandbox with copy-on-write for tree search and rollback
