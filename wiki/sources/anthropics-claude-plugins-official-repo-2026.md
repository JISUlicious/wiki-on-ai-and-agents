---
title: "anthropics/claude-plugins-official (repository snapshot)"
type: source
created: 2026-12-17
updated: 2026-12-17
sources:
  - anthropics-claude-plugins-official-repo-2026.md
authors:
  - "[[anthropic]]"
year: 2025
url: https://github.com/anthropics/claude-plugins-official
status: complete
importance: medium
tags:
  - 2025
  - github
---

# anthropics/claude-plugins-official

[github.com/anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official), read on 2026-12-17 at commit `03ee161`. The repository was created 2025-11-20 and has about 50K stars. It holds Anthropic's own [[claude-code-plugins|plugins]] and the `claude-plugins-official` marketplace for [[claude-code|Claude Code]].

## Summary

**The directory is moving.** Third-party plugins are now submitted at claude.ai/directory/manage and served across Claude products from there. `.claude-plugin/marketplace.json` is being cut back to Anthropic's own plugins, and pull requests here are not monitored. There are two folders:
- `plugins/` holds 43 Anthropic plugins.
- `external_plugins/` holds older third-party plugins and Anthropic's channel plugins: Discord, Telegram, iMessage, and fakechat for testing.

Anthropic's plugins include:
- language-server plugins for about a dozen languages;
- workflow plugins: code-review, pr-review-toolkit, feature-dev, commit-commands, code-simplifier, hookify, security-guidance and claude-security;
- authoring plugins: plugin-dev, skill-creator, mcp-server-dev and agent-sdk-dev;
- [[ralph-loop|ralph-loop]];
- output styles;
- claude-md-management.

**Plugin layout:** `.claude-plugin/plugin.json` is required. `.mcp.json`, `commands/`, `agents/` and `skills/` are optional.

**Two marketplace rules:**
- A plugin's `name` is an immutable slug. Renaming one breaks existing installs unless a `renames` map migrates them.
- A "skill-bundle" entry with `strict: false` can expose `SKILL.md` folders from another repository without a manifest.

## claude-md-management

A plugin by Isabella He (Anthropic) with two tools.
- **`claude-md-improver` (skill).** It audits every `CLAUDE.md` in a repository against the current code. It writes a scored report first and asks before editing. The 100-point rubric scores six things:
  - commands and workflows (20 points);
  - architecture clarity (20);
  - non-obvious patterns and gotchas (15);
  - conciseness (15);
  - currency, meaning commands and file paths still work (15);
  - actionability (15).

  Edits are limited to small additions; restating what the code already shows is ruled out.
- **`/revise-claude-md` (command).** It writes what a session taught into `CLAUDE.md` at the end of the session.

> [!note] What the audit does not check
> The rubric checks whether a file is complete and **current**. It does not check whether instructions **contradict each other**, across nested files or within one file. Claude Code's own docs treat contradiction as a separate failure: when two instructions contradict, "Claude may pick one arbitrarily". The docs' built-in `/doctor prompt-audit` is the tool that looks for files that contradict each other (Claude Code memory docs, 2026-11-18 snapshot used by [[claude-code-public-surface-study-2026]]). The improver's bias toward adding rules is also worth weighing against [[catastrophic-remembering]].

## Related

- [[claude-code-plugins]] · [[claude-code]] · [[agent-skills]] · [[mcp]]
- [[goal-command-lineage-repos-2026]] — history of the ralph-wiggum / ralph-loop plugin
- [[anthropics-knowledge-work-plugins-repo-2026]] — the same plugin format for non-developer roles

## References

_Original source: `sources/anthropics-claude-plugins-official-repo-2026.md`_ (root README, directory tree, and the claude-md-management README, SKILL.md and quality-criteria reference)
