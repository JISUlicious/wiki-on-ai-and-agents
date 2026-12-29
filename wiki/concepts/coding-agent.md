---
title: Coding Agent
type: concept
created: 2026-12-28
updated: 2026-12-29
sources:
  - swe-agent-yang-2024.md
  - harnesstax-coding-agent-harness-cost-pan-2026.md
  - coding-agents-over-edit-delta-residue-goel-2026.md
  - coding-agents-effective-long-context-processors-cao-2026.md
  - false-success-llm-agents-advani-2026.pdf
status: draft
importance: high
---

# Coding Agent

A **coding agent** is an [[llm-agent|LLM agent]] whose environment is a codebase. It reads and searches files, edits them, runs commands and tests, and uses the results to decide its next step. That loop separates it from plain [[code-generation]], where a model returns code once and a person does the rest.

## Examples in this wiki

- **Terminal agents:** [[claude-code]], [[codex-cli]], [[opencode]], [[pi-mono]], [[aider]].
- **Editor-based:** [[cursor]], [[cline]].
- **Autonomous software engineers and research platforms:** [[devin]], [[swe-agent]], [[openhands]].

[[cross-agent-comparison-2026]] and [[agent-harness-code-study-2026-11]] compare several of them in detail.

## What the evidence says

- **Interface design matters.** SWE-agent with GPT-4 Turbo resolved 12.47% of full [[swe-bench]], and its purpose-built [[agent-computer-interface]] gave a 64% relative gain over a shell-only agent ([[swe-agent-yang-2024]]).
- **Among current production harnesses, the choice mostly changes cost.** With the model fixed, success rates were within 5% in 36 of 72 comparisons, while costs differed by up to 5.1× ([[harnesstax-coding-agent-harness-cost-pan-2026]]).
- **Large patches are not mostly needless code.** On [[swe-bench-verified]], 61% of extra edits were tests and 13% documentation. About 11% of code units were unneeded, and 89% of those changed behavior ([[coding-agents-over-edit-delta-residue-goel-2026]]).
- **A claim of completion is weak evidence.** Among AppWorld coding-agent runs that ended with an explicit status claim, 75.8% of failures were reported as successes ([[false-success]]).
- **They are useful beyond code.** Treating a large corpus as a file system, off-the-shelf coding agents beat published long-context results by 17.3% on average ([[coding-agents-effective-long-context-processors-cao-2026]]).

## Related

- [[one-shot-prompt-claims]] — what viral "built with one prompt" projects actually asked for, and what else went into them.
- [[code-as-harness]] · [[agentic-harness-engineering]] · [[subagents]] · [[context-compaction]] · [[agent-evaluation]]
- [[ai-coding-perception-gap]] — developers' own sense of speed and security with AI tools; its studies do not cover end-to-end agent use.

## References

- [[swe-agent-yang-2024]]
- [[harnesstax-coding-agent-harness-cost-pan-2026]]
- [[coding-agents-over-edit-delta-residue-goel-2026]]
- [[coding-agents-effective-long-context-processors-cao-2026]]
- [[false-success-llm-agents-advani-2026]]
