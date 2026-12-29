---
title: "Starfall: Repository and Prompt"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - starfall-repo-luan-2026.md
authors:
  - Mike Luan
year: 2026
status: complete
importance: low
tags:
  - 2026
  - github
---

# Starfall: Repository and Prompt

**Mike Luan** (e01.ai) — [repository](https://github.com/e01-ai/starfall) and [prompt.md](https://github.com/e01-ai/starfall/blob/master/prompt.md), 28 Jul 2026.

## Summary

A Homeworld-style space strategy game for the browser, written by Claude Opus 5 through a multi-agent workflow. It has thirteen ship classes and no image files; the audio is imported CC0 material.

## The prompt

*Original checked.* Five paragraphs. The first three adapt the [[claude-of-duty-repo-shumer-2026|Claude of Duty prompt]] to Homeworld, keeping the subagents, harsh critic and blind comparison. The last two add scope and technique: random mode only, several ship types, good UI and controls, and shaders, generative textures and instancing for performance.

## Key points

- **Cost of the first run:** about $633, with 4.6M output tokens and 837.2M cache-read tokens (creator's figures).
- **No design document or architecture was given up front**, according to the repository.
- **Self-checking scripts:** headless screenshots, scene probes, image histograms and gesture tests. The README credits them with finding almost every fix.

## What could not be checked

- The README's figures cover the *first run* and it refers to a history of fixes. How much later prompting shaped the published game is not stated.
- The build thread is on X and was not opened.

## Concepts & entities

- [[one-shot-prompt-claims]] · [[subagents]] · [[verifier]]

## References

- [e01-ai/starfall](https://github.com/e01-ai/starfall)
