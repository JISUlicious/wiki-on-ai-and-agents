---
title: "anthropics/skills (repository snapshot)"
type: source
created: 2026-12-17
updated: 2026-12-17
sources:
  - anthropics-skills-repo-2026.md
authors:
  - "[[anthropic]]"
year: 2025
url: https://github.com/anthropics/skills
status: complete
importance: medium
tags:
  - 2025
  - github
---

# anthropics/skills

[github.com/anthropics/skills](https://github.com/anthropics/skills), read on 2026-12-17 at commit `c82f95b`. The repository was created 2025-09-22. It has **about 209K stars**, by far the most of the seven Anthropic repositories read that day.

## Summary

This is Anthropic's public repository of [[agent-skills|Agent Skills]], the companion to [[anthropic-agent-skills-2025]]. It has three parts. `skills/` holds 19 example skills, `spec/` holds the Agent Skills specification (the open standard now at [[agentskills-io-spec-2025|agentskills.io]]) and `template/` holds a starter skill.

The 19 skills at this commit:
- **Documents:** docx, pdf, pptx, xlsx. These are the skills that power Claude's own file creation. They are source-available rather than Apache-2.0.
- **Creative and design:** algorithmic-art, canvas-design, frontend-design, theme-factory, brand-guidelines, slack-gif-creator.
- **Development:** mcp-builder, webapp-testing, web-artifacts-builder, claude-api, skill-creator.
- **Communication and other:** internal-comms, doc-coauthoring, academy-guide, discernment-nudge.

The repository is also a [[claude-code-plugins|Claude Code plugin marketplace]]. `/plugin marketplace add anthropics/skills` exposes two plugins, `document-skills` and `example-skills`.

## Key points

- **Minimal format.** A skill is a folder with a `SKILL.md`. The frontmatter needs only `name` and `description`; see [[skill-md-format]].
- **Disclaimer.** The README says the skills are "for demonstration and educational purposes only". What Claude actually does in Claude.ai or the API "may differ from what is shown".
- **skill-creator** is the skill for writing new skills. A copy also ships in [[anthropics-claude-plugins-official-repo-2026|claude-plugins-official]].

## Related

- [[agent-skills]] · [[skill-md-format]] · [[anthropic-agent-skills-2025]] · [[agentskills-io-spec-2025]]
- [[anthropics-knowledge-work-plugins-repo-2026]] — role-based bundles built from the same skill format

## References

_Original source: `sources/anthropics-skills-repo-2026.md`_
