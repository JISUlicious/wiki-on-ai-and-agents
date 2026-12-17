---
title: "anthropics/claude-quickstarts (repository snapshot)"
type: source
created: 2026-12-17
updated: 2026-12-17
sources:
  - anthropics-claude-quickstarts-repo-2026.md
authors:
  - "[[anthropic]]"
year: 2024
url: https://github.com/anthropics/claude-quickstarts
status: complete
importance: low
tags:
  - 2024
  - github
---

# anthropics/claude-quickstarts

[github.com/anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts), read on 2026-12-17 at commit `e8af19b`. The repository was created 2024-08-29 and has about 23K stars. It is under the MIT license and, unlike the other Anthropic repositories read that day, accepts contributions.

## Summary

Starter applications on the Claude API that you can deploy and extend. The README lists 19 quickstarts in four groups.

- **Classic apps:**
  - customer support agent with a knowledge base;
  - financial data analyst with charts.
- **Computer and browser use** ([[computer-use-agent]]):
  - the containerised Computer Use Demo, now on `computer_toolset_20260801`;
  - Computer Use Best Practices, a native macOS reference to run in a VM;
  - Browser Use Demo (Playwright);
  - minimal Browser Toolset (CDP) and Computer Toolset (VNC) examples in Python and TypeScript.
- **Agent SDK:**
  - Autonomous Coding Agent, with an initializer and a coding agent across sessions and progress kept in git;
  - Pull Request Review Crew, which splits review into find, prove, fix and review agents, with plain code deciding what stands.
- **[[claude-managed-agents|Claude Managed Agents]]**, ten apps:
  - Chat SDK;
  - CopilotKit / AG-UI;
  - Daily Brief, a scheduled deployment defined as files and applied with `ant apply`;
  - [[knowledge-wiki-quickstart-anthropic-2026|Knowledge Wiki]];
  - Linear, Slack and Sentry webhook bridges;
  - Sentry Autofix;
  - an MCP server exposing the Sessions API;
  - Road Trip Planner.

  The directory tree also has `assistant-ui` and `self-hosted-sandboxes`, which the README does not list.

## Key points

- Ten of the 19 listed quickstarts are Managed Agents apps, so the repository is now mostly a set of CMA examples.
- Every quickstart has its own README and setup. The common steps are clone, install, set the API key and run.

## Related

- [[claude-managed-agents]] · [[computer-use-agent]] · [[knowledge-wiki-quickstart-anthropic-2026]]
- [[anthropics-launch-your-agent-repo-2026]] — guided path to a first CMA agent

## References

_Original source: `sources/anthropics-claude-quickstarts-repo-2026.md`_
