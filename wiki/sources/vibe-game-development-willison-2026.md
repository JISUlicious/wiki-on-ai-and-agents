---
title: "The October Inflection Point for Vibe Game Development"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - vibe-game-development-willison-2026.md
authors:
  - Simon Willison
year: 2026
status: complete
importance: medium
tags:
  - 2026
  - blog
---

# The October Inflection Point for Vibe Game Development

**Simon Willison** — [blog post](https://simonwillison.net/2026/Oct/28/vibe-game-development/), 28 Oct 2026.

## Summary

Willison describes four browser games he built without reading the code, and argues that [[claude-opus-5-5|Claude Opus 5.5]] has become good at game design. The post is useful because it publishes the prompts and separates the one game that needed a single prompt from the three that did not.

## Key points

- **Tree Appreciator: one prompt.** *Original checked* ([in the post](https://simonwillison.net/2026/Oct/28/vibe-game-development/#tree-appreciator)). About 40 words: the name, the mechanic (spot the differences between two generated trees), and a request to think hard about making it fun and beautiful. He says it needed no follow-up. It was made in the ordinary Claude chat, and the transcript is linked (not opened here).
- **Emberwick: many prompts.** A fantasy role-playing game grown in steps, followed by playtesting and fixes for quest bugs.
- **Battle Drones: many sessions.** Begun with an earlier model in July. Broad requests such as making it much more fun worked well once Opus 5.5 was used.
- **Human effort:** no project took more than four hours of his own time, plus many more hours of the agent working alone.
- **Technique:** asking for three.js works well, because the model can build 3D scenes without an image generator.

## Limitations

- One author's impressions, with no exhaustive comparison, as he says himself.
- The post does not give the run time of Tree Appreciator or name its model in that section. A [third-party article](https://stackness.dev/blog/build-a-game-with-a-coding-agent-stack-time-and-cost-of-eight-games) reports about 3 hours and 154 tool calls.

## Concepts & entities

- [[one-shot-prompt-claims]] · [[coding-agent]] · [[code-generation]] · [[claude-code]]

## References

- [simonwillison.net, 2026-10-28](https://simonwillison.net/2026/Oct/28/vibe-game-development/)
