---
title: Subagents
type: concept
created: 2026-10-06
updated: 2026-12-23
sources:
  - claude-code-changelog-2026-10-06.md
  - effective-context-engineering-anthropic-2025.md
  - building-effective-agents-anthropic-2024.md
  - harnesstax-coding-agent-harness-cost-pan-2026.md
  - are-they-really-multi-agent-langgraph-mastouri-2026.md
  - lore-orchestrate-own-exploration-wu-2026.md
  - parallel-agent-teams-test-time-compute-wang-2026.md
  - sage-interaction-omni-agentic-delegation-xu-2026.md
  - activation-contexts-harness-model-co-design-ngom-2026.md
  - more-agents-more-echo-huang-2026.md
  - what-do-additional-agents-buy-luyten-2026.md
status: draft
importance: medium
---

# Subagents

A lead agent delegates a focused task to a child agent that runs in its **own clean context window**. The child returns a condensed result, "often 1,000–2,000 tokens" per [[effective-context-engineering-anthropic-2025|Anthropic]].

Subagents are both a context-management technique and the run-time form of the [[agentic-workflow-patterns|orchestrator-workers]] pattern.

## Why

- **Context isolation.** Exploration that would fill the lead agent's context stays in the child, and only the distilled summary comes back. See [[context-engineering]] and [[context-rot]].
- **Specialization.** Each child gets its own instructions, tools and model.
- **Parallelism.** Independent subtasks run at the same time. Anthropic's multi-agent research system reported "a substantial improvement over single-agent systems on complex research tasks."

## Claude Code timeline

Dates are npm publish dates, from [[claude-code-changelog-2026]]:

| Date | Version | Change |
|---|---|---|
| 2025-04-18 | 0.2.74 | The `Task` tool can now write files and run bash, so delegated work can act |
| **2025-07-24** | 1.0.60 | **Custom subagents**: "Run /agents to get started" |
| 2025-07-28 | 1.0.62 | @-mention invocation of custom agents |
| 2025-11-17 | 2.0.43 | Subagents can auto-load skills (frontmatter `skills` field) |
| 2026-05 | — | [[dynamic-workflows]]: Claude writes scripts that spawn tens to hundreds of subagents |

## Caveats

- Multi-agent setups cost more tokens and can lose information at the hand-offs.
- Whether they beat a single agent *at matched compute* is contested; see [[multi-agent]].

## Related

[[multi-agent]] · [[agentic-workflow-patterns]] · [[dynamic-workflows]] · [[claude-code]] · [[context-engineering]] · [[babyagi]], whose 2023 executor/creator/prioritizer roles were an early role split.

## References

- [[claude-code-changelog-2026]]
- [[effective-context-engineering-anthropic-2025]]
- [[building-effective-agents-anthropic-2024]]
- [[harnesstax-coding-agent-harness-cost-pan-2026]] — HarnessTax: 8 models × Claude Code / Codex CLI / Pi; harness barely moves success but changes cost up to 5.1×, mostly from re-sent context
- [[are-they-really-multi-agent-langgraph-mastouri-2026]] — Empirical study of 443 deployed LangGraph systems: architecture vs. README claims vs. containerisation; separates agents from workflows by who picks the next step
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE: trained orchestrator delegating complementary directions to parallel executors counters exploration contraction (TCSBench 11.1 → 34.2 at 9B)
- [[parallel-agent-teams-test-time-compute-wang-2026]] — Many small flat agent teams in parallel beat best-of-N agents (+27% at 100 agents) and one big team (8–30%)
- [[sage-interaction-omni-agentic-delegation-xu-2026]] — Sage-Interaction: full-duplex audio-video interaction model that emits listen/speak/delegate tokens and hands long tasks to a background agent

## Related 2026 sources

- [[activation-contexts-harness-model-co-design-ngom-2026]] — reading subagents' full runs as vectors picks a correct run on 86.6% of mixed DeepMath problems, vs 76.5–77.2% for text synthesis.
- [[more-agents-more-echo-huang-2026]] — in orchestrator–worker setups, blind worker reports get worse as workers are added; telling workers what the decider already holds improves all 18 comparisons.
- [[what-do-additional-agents-buy-luyten-2026]] — running the same roles in one context does as well or better outside BrowseComp-Plus; parallel subagents mainly cut slow-case latency (p90 0.68–0.88×) at higher cost.

## Lineage sources

- [[claude-code-mods-docs-2026]] — agent.offer / agent.spawn hooks: withhold subagent types or choose their model
