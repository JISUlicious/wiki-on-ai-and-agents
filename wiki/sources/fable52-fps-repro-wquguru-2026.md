---
title: "fable52-fps-repro: Re-running the Saltline Prompt"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - fable52-fps-repro-wquguru-2026.md
authors:
  - wquguru
year: 2026
status: complete
importance: medium
tags:
  - 2026
  - github
---

# fable52-fps-repro: Re-running the Saltline Prompt

**wquguru** — [repository](https://github.com/wquguru/fable52-fps-repro), runs dated 10 Nov 2026. In Chinese, with English and Japanese versions.

## Summary

Saltline is a browser shooter that Felix Rieseberg of Anthropic posted on X on 9 Nov 2026 as a one-prompt build with Claude Fable 5.2. This independent repository re-runs the published sentence and releases its prompts, scripts, outputs and token accounts. It contains no Saltline code.

## The prompt

- **The re-run's prompt:** *original checked* ([04-fps.md](https://github.com/wquguru/fable52-fps-repro/blob/main/prompts/04-fps.md)). Two or three sentences asking for a very detailed shooter with near-AAA, photorealistic graphics, but small in scope, like a tiny level.
- **Saltline's own prompt:** *secondary only*. The repository says it copied Rieseberg's sentence, dropped a few opening words and added an environment note (one HTML file, libraries from a CDN, no external assets). The X post was not opened.

## Key points

| | Saltline, as reported here | This re-run |
|---|---|---|
| Time | about 8 hours | 40.8 minutes |
| Input / output tokens | 445M / 2.7M | 6.61M / 0.193M |
| API-equivalent cost | about $550 | $15.96 ($60.57 without caching) |

- **Same sentence, different game.** The re-run produced a different setting, SUBLEVEL 07. The two runs also differ in setup, so the cost gap cannot be put down to the prompt.
- **The prompt was not the whole input.** An appended system prompt told the agent to decide everything itself and to check its page with browser screenshots. A script also set a budget cap.
- **Context leaks in.** Earlier runs in a folder with "saltline" in its name put that word on screen, so the shooter was run in an empty directory.
- **Known flaws:** crude forearms and gloves, and reflections only on the floor.

## Limitations

- Each experiment was run once. Costs are API-price conversions of subscription use.

## Concepts & entities

- [[one-shot-prompt-claims]] · [[claude-code]] · [[verifier]]

## References

- [wquguru/fable52-fps-repro](https://github.com/wquguru/fable52-fps-repro)
