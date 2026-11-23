---
title: "Frontier Design Benchmark leaderboard (Contra Labs × BenchFlow, Nov 2026)"
type: source
created: 2026-11-19
updated: 2026-11-19
sources:
  - frontier-design-benchmark-contra-labs-2026.md
venue: "contralabs.com/frontierdesign (web leaderboard)"
year: 2026
authors:
  - [[contra-labs]]
introduces:
  - [[frontier-design-benchmark]]
  - [[gestalt-stealth-model]]
tags:
  - 2026
  - leaderboard
status: complete
importance: medium
---

# Frontier Design Benchmark leaderboard (Contra Labs × BenchFlow, Nov 2026)

**[[contra-labs|Contra Labs]] with BenchFlow** — [contralabs.com/frontierdesign](https://contralabs.com/frontierdesign), [leaderboard](https://contralabs.com/frontierdesign/leaderboard). Launched 2026-11-18 in posts by Ben at Contra on X. Captured 2026-11-19.

> [!note] No arXiv ID
> A web leaderboard, not a paper. All figures are Contra's own and have not been checked independently.

## Summary

[[frontier-design-benchmark|The Frontier Design Benchmark]] asks models to build a working website for a real client brief from Contra's freelance marketplace. Professional designers then compare two outputs blind and pick one or call a tie, and the votes become Elo ratings. This is the [[chatbot-arena]] method, with expert judges in place of anonymous crowd voters. Contra pitches it as the fix for "random people on the internet" ranking design ability.

- **Scale:** 33 briefs, built from an analysis of 4,600 Contra design jobs. 4,311 blind votes. The leaderboard page says 35 designers; the home page says 68.
- **Rubric:** a 35-principle design-critique rubric flags concrete mistakes such as too many fonts or inconsistent spacing. Its scores agree with the designers' ranking at r = 0.94.
- **Not described:** the harness, tools and prompts used to run each model, and what BenchFlow contributed.

## Leaderboard (top 10 of 17, November 2026)

| Rank | Entry | Maker | Elo | Win rate |
|---|---|---|---|---|
| 1 | [[gestalt-stealth-model\|Gestalt]] | not disclosed | 1931 | 90% (95% CI 86–92), 420 votes |
| 2 | Human golden | Contra designers | 1739 | 74% |
| 3 | Claude Fable 5.2 | [[anthropic\|Anthropic]] | 1713 | 73% |
| 4 | [[claude-opus-5-5\|Claude Opus 5.5]] | Anthropic | 1691 | 73% |
| 5 | GPT-6.1 Sol | [[openai\|OpenAI]] | 1668 | 70% |
| 6 | [[claude-sonnet-5-5\|Claude Sonnet 5.5]] | Anthropic | 1667 | 69% |
| 7 | Kimi K3.1 Pro | [[moonshot-ai\|Moonshot AI]] | 1663 | 71% |
| 8 | [[gpt-6-astra\|GPT-6 Astra]] | OpenAI | 1638 | 66% |
| 9 | Qwen3.8 Max | [[alibaba\|Alibaba]] ([[qwen]]) | 1434 | 39% |
| 10 | Kimi K3 | Moonshot AI | 1415 | 40% |

"Human golden" is a set of designs a person picked, not a model. Kimi K3.1 Pro has a higher win rate than Sonnet 5.5 but a slightly lower Elo, so it ranks below it.

## Takeaways

- **An anonymous entry beats the human baseline by a wide margin.** [[gestalt-stealth-model|Gestalt]] leads "Human golden" by about 190 Elo, more than the whole spread from #2 to #8. Its maker is undisclosed.
- **Every named model is below the human picks.** The best named model, Claude Fable 5.2, sits 26 Elo under them.
- **A clear tier break:** the top eight entries, US labs plus Kimi K3.1 Pro, are at 1638 or above. Qwen3.8 Max and Kimi K3 drop to about 1420, with win rates under 40%.

## Caveats

- The leaderboard is self-reported, and judges come from Contra's own network.
- Elo here mixes the model with whatever harness ran it; see [[benchmark]] on harness swings.
- 420 votes for Gestalt is a modest sample, though its confidence interval stays well clear of #2.

## References

- [[frontier-design-benchmark]] · [[gestalt-stealth-model]] · [[contra-labs]]
- [[chatbot-arena]] · [[benchmark]]
