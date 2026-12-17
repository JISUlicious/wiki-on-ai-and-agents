---
title: "anthropics/claude-code-playground (repository snapshot)"
type: source
created: 2026-12-17
updated: 2026-12-17
sources:
  - anthropics-claude-code-playground-repo-2026.md
authors:
  - "[[anthropic]]"
year: 2026
url: https://github.com/anthropics/claude-code-playground
status: complete
importance: low
tags:
  - 2026
  - github
---

# anthropics/claude-code-playground

[github.com/anthropics/claude-code-playground](https://github.com/anthropics/claude-code-playground), read on 2026-12-17 at commit `569c528`. The repository was created 2025-09-25 and last pushed 2026-11-30. It has about 1.7K stars and is under Apache-2.0. It is maintained by Anthropic DevRel and does not take outside contributions.

## Summary

A shared folder of [[claude-code|Claude Code]] setups, skills and demos from Anthropic's DevRel team. The README is explicit about its status. It is "not an official Anthropic product", entries come with no support, and "nothing here is best-practice canon". Readers should take entries as "here is what we did", not "here is what you should do".

The planned layout has eight areas: hooks, `CLAUDE.md` files with commentary, `settings.json` examples, end-to-end personal workflows, [[claude-code-mods|mods]], skills outside the official marketplace, demos and launch demos. Every entry is meant to follow one template: what it shows, a demo, how it was built (public model, prompts, what did not work), how to run it, and its limits. Entries are exported from a private repository by hand. No CI job or bot publishes to the public one.

## What is actually there (at `569c528`)

> [!warning] Mostly placeholders so far
> Descriptions elsewhere present this repository as holding "the DevRel team's real hooks, CLAUDE.md files and settings.json, with notes". At this commit, `claude-code/claude-md/`, `hooks/`, `settings/`, `workflows/`, `skills/`, `demos/` and `launch-demos/` each hold **only a README describing what will go there**. The hooks README lists one entry as "Coming soon": a hook setup that reads your `CLAUDE.md` and points out rules that would work better as hooks.
>
> The only working entries are the three sample mods under `claude-code/mods/`: token-weather, blast-radius and replay-theater. These are already covered in [[claude-code-mods-docs-2026]].

The plan for the `CLAUDE.md` folder is still useful. Each file is to come with commentary on "which instructions earn their place, which ones we removed and why". That is the pruning practice [[catastrophic-remembering]] argues is missing.

## Related

- [[claude-code-mods]] — the only populated area
- [[claude-code-plugins]] — the mods folder is itself a plugin marketplace (`.claude-plugin/marketplace.json`)
- Sibling repositories it points to: [[anthropics-skills-repo-2026]], [[anthropics-claude-quickstarts-repo-2026]], [[anthropics-claude-plugins-official-repo-2026]]

## References

_Original source: `sources/anthropics-claude-code-playground-repo-2026.md`_ (root README, directory tree, file list and the README of each sub-folder)
