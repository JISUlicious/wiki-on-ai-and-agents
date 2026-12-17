---
title: Claude Code plugins
type: concept
created: 2026-12-17
updated: 2026-12-17
sources:
  - anthropics-claude-plugins-official-repo-2026.md
  - anthropics-knowledge-work-plugins-repo-2026.md
  - anthropics-skills-repo-2026.md
  - anthropics-claude-code-playground-repo-2026.md
status: draft
importance: medium
---

# Claude Code plugins

A plugin is a folder that packages extensions for [[claude-code|Claude Code]], and also for Claude Cowork. A plugin installs under one name. It can contain:
- [[agent-skills|skills]];
- slash commands;
- subagent definitions;
- hooks;
- [[mcp|MCP]] server connections.

Plugins are distributed through **marketplaces**. A marketplace is a repository with a `.claude-plugin/marketplace.json` that lists plugins. Users install a plugin with `/plugin install <name>@<marketplace>`.

## Layout

```
plugin-name/
├── .claude-plugin/plugin.json   # manifest (required)
├── .mcp.json                    # MCP connections (optional)
├── commands/                    # slash commands
├── agents/                      # subagents
├── skills/                      # SKILL.md folders, used automatically when relevant
└── hooks/                       # e.g. hooks.json
```

Commands are run explicitly by the user. Skills load on their own when relevant. The knowledge-work README stresses that everything is "markdown and JSON, no code, no infrastructure, no build steps".

## Marketplace mechanics

- **Names are immutable slugs.** Renaming a plugin breaks existing installs unless a `renames` map migrates them.
- **Skill bundles.** With `strict: false`, a marketplace entry can list `SKILL.md` folders from another repository that has no manifest.
- **The directory is moving to claude.ai.** As of December 2026, third-party plugins are submitted at claude.ai/directory/manage and served across Claude products. Anthropic's GitHub marketplaces are being cut back to Anthropic's own plugins.
- **Trust.** Anthropic "does not control what MCP servers, files, or other software are included in plugins". Users are told to trust a plugin before installing it.

## Anthropic's public marketplaces (December 2026)

| Repository | Audience | Contents |
|---|---|---|
| [[anthropics-claude-plugins-official-repo-2026\|claude-plugins-official]] | developers | 43 Anthropic plugins: language servers, code review, feature dev, plugin/skill/MCP authoring, claude-md-management, ralph-loop; plus channel plugins for Discord, Telegram and iMessage |
| [[anthropics-knowledge-work-plugins-repo-2026\|knowledge-work-plugins]] | non-developer roles | sales, support, product, marketing, legal, finance, data, search, bio-research and more, each with role connectors |
| [[anthropics-skills-repo-2026\|skills]] | everyone | `document-skills` and `example-skills` bundles |
| [[anthropics-claude-code-playground-repo-2026\|claude-code-playground]] | experimenters | three sample [[claude-code-mods\|mods]] |

## Related

- [[agent-skills]] — the most common plugin component
- [[claude-code-mods]] — plugins that change Claude Code's own interface
- [[chatgpt-plugins]] — an earlier, unrelated use of the word "plugin" (2023)
- [[catastrophic-remembering]] — every installed plugin adds skill descriptions and rules to the context

## References

- [[anthropics-claude-plugins-official-repo-2026]]
- [[anthropics-knowledge-work-plugins-repo-2026]]
- [[anthropics-skills-repo-2026]]
- [[anthropics-claude-code-playground-repo-2026]]
