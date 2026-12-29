---
title: "Claude of Duty: Repository and Prompt"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - claude-of-duty-repo-shumer-2026.md
authors:
  - Matt Shumer
year: 2026
status: complete
importance: medium
tags:
  - 2026
  - github
---

# Claude of Duty: Repository and Prompt

**Matt Shumer** — [repository](https://github.com/mshumer/Claude-of-Duty) and [prompt.md](https://github.com/mshumer/Claude-of-Duty/blob/main/prompt.md), 25 Jul 2026. Follow-up post: [The Gauntlet Loop](https://somethingbig.ai/gauntlet-loop), 27 Jul 2026.

## Summary

A browser first-person shooter in Three.js, about 55,000 lines across 11 subsystems, with every texture, mesh and sound generated in code. The repository publishes what it says is the entire prompt. The post names the model as Claude Opus 5, run in [[claude-code|Claude Code]] with the [[ultracode]] setting.

## The prompt

*Original checked.* 149 words in three paragraphs:

1. **Goal:** a shooter at the level of recent Call of Duty games, with everything at AAA quality.
2. **Process:** split the work among [[subagents]], loop on each item, and have a separate, very harsh critic check it visually.
3. **Stop rule:** continue until the critics, comparing blind and side by side with the real game, are won over. Use Three.js.

It names no architecture, feature list, budget or test commands.

## Key points

- **The stated goal was not met.** The README says so directly. Critic scores went 3.59 → 4.14 → 4.05 → 5.05 out of 10, and critics picked the real game in every blind comparison.
- **The stop rule never fired.** Shumer's post says he ended the run while it was still improving.
- **Parallel work was the weaker phase.** Three rounds of six agents, each owning a directory, added 0.46 points. One sequential pass with a single owner per coupled concern added 1.00.
- **Tooling mattered.** The repository holds reproducible screenshot capture, per-pixel image diffs and a gameplay profiler. A static-camera benchmark had reported 94 fps while real play ran at 12–17.
- **There was an agent contract.** `ARCHITECTURE.md` sets directory ownership and interfaces and calls itself the only coordination mechanism.

## What could not be checked

- Who wrote `ARCHITECTURE.md`, and when. The prompt does not mention it.
- The run itself: the repository has two commits and no session log. Run time is given only as many hours, and cost is not stated.

## Concepts & entities

- [[one-shot-prompt-claims]] · [[multi-agent]] · [[llm-as-a-judge]] · [[verifier]] · [[ralph-loop]]
- Remixed as [[starfall-repo-luan-2026|Starfall]].

## References

- [mshumer/Claude-of-Duty](https://github.com/mshumer/Claude-of-Duty)
- [The Gauntlet Loop](https://somethingbig.ai/gauntlet-loop)
