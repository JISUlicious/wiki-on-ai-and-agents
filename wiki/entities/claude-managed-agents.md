---
title: Claude Managed Agents
type: entity
created: 2026-12-03
updated: 2026-12-17
sources:
  - anthropic-knowledge-wiki-quickstart-2026.md
  - anthropics-launch-your-agent-repo-2026.md
  - anthropics-claude-quickstarts-repo-2026.md
status: draft
importance: medium
tags:
  - product
developer: [[anthropic]]
---

# Claude Managed Agents

[[anthropic|Anthropic]]'s hosted agent platform on the Claude API. Anthropic runs the agent loop, the sandbox and the state. It was in beta in November 2026 and enabled by default for API organizations. The SDK calls live under `client.beta.*`. This page records only what the [[knowledge-wiki-quickstart-anthropic-2026|knowledge-wiki quickstart]] uses and states.

## Building blocks (as used in the quickstart)

- **Agents** (`agents.create`): each agent has a name, a model, a system prompt and tools, and is versioned.
  - The tool set `agent_toolset_20260401` turns on individual tools (`read`, `write`, `edit`, `glob`, `grep`, plus `web_search` and `web_fetch` when wanted).
  - Each tool carries a permission policy. The `auto` policy runs a call, refuses it, or pauses it for approval.
- **Environments** (`environments.create`): a cloud sandbox with network settings.
  - The network can be limited to an allowlist of hosts.
  - Package managers and MCP servers can be switched off.
- **Sessions** (`sessions.create`): one agent plus resources. Resources include uploaded files (Files API), mounted under `/mnt/session/uploads/`, and memory stores, mounted under `/mnt/memory/`.
  - A session also carries a **budget** at list price.
  - Sessions are archived or deleted when finished. An archived session keeps its history, including what its agents read.
- **Memory stores** (`memory_stores.create`): a directory of Markdown files that persists across sessions.
  - Each session mounts it `read_write` or `read_only`, with per-mount instructions.
  - Every write is a **memory version** that can be audited or rolled back for 30 days.
  - Each file is capped at 100 KB.
- **Multi-agent orchestration** (`multiagent_20261001`): a lead agent can run **[[dynamic-workflows|dynamic workflows]]**, which are workflow runs it writes itself.
  - A run can be limited to **predefined agents**, with inline agents and subagents switched off.
  - A run works up to 64 threads at a time and queues the rest.

## Constraints noted

- Sessions are not eligible for zero data retention or HIPAA.
- The `ant` CLI (version 2.0 or later) supports `ant auth login` as a credential source.

## Related

- [[claude-code]]: Anthropic's local harness. Its own dynamic workflows run on the user's machine, not in hosted sessions.
- [[claude-duet]]: Anthropic's hosted always-on consumer agent, a separate product.
- [[llm-wiki]], [[knowledge-wiki-quickstart-vs-llm-wiki]]
- [[anthropics-launch-your-agent-repo-2026]]: a Claude Code skill that interviews a founder, scopes a v0, launches it on CMA, grades it and schedules it.
- [[anthropics-claude-quickstarts-repo-2026]]: ten CMA example apps as of 2026-12-17 (daily brief, Sentry, Slack, Linear, MCP server, knowledge wiki and others).

## References

- [[knowledge-wiki-quickstart-anthropic-2026]]
