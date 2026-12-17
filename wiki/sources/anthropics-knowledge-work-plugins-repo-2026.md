---
title: "anthropics/knowledge-work-plugins (repository snapshot)"
type: source
created: 2026-12-17
updated: 2026-12-17
sources:
  - anthropics-knowledge-work-plugins-repo-2026.md
authors:
  - "[[anthropic]]"
year: 2026
url: https://github.com/anthropics/knowledge-work-plugins
status: complete
importance: low
tags:
  - 2026
  - github
---

# anthropics/knowledge-work-plugins

[github.com/anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), read on 2026-12-17 at commit `f25a35d`. The repository was created 2026-01-23 and has about 38K stars. It is under Apache-2.0.

## Summary

[[claude-code-plugins|Plugins]] that make Claude act as a specialist for a job role. They are built for Claude Cowork and also work in [[claude-code|Claude Code]].

The README table lists 11 plugins: productivity, sales, customer-support, product-management, marketing, legal, finance, data, enterprise-search, bio-research and cowork-plugin-management. Each comes with a list of connectors, for example HubSpot and Clay for sales, or Snowflake and BigQuery for finance. The directory tree at this commit has more top-level folders than the table lists: design, engineering, human-resources, operations, small-business, partner-built and pdf-viewer.

## Key points

- **Same format as developer plugins.** Each plugin has a manifest, `.mcp.json` connectors, `commands/` for explicit slash commands such as `/sales:call-prep`, and `skills/` that Claude uses on its own when relevant. "Every component is file-based — markdown and JSON, no code, no infrastructure, no build steps."
- **Meant to be customized.** The README calls these "generic starting points". Users should change the connectors and add their company's terms, org structure and processes to the skill files. `cowork-plugin-management` builds new plugins or adapts existing ones.
- **Contributions move to claude.ai/directory/manage**, as with [[anthropics-claude-plugins-official-repo-2026|claude-plugins-official]].

## Related

- [[claude-code-plugins]] · [[agent-skills]] · [[mcp]]
- [[anthropics-skills-repo-2026]] — the underlying skill format and examples

## References

_Original source: `sources/anthropics-knowledge-work-plugins-repo-2026.md`_
