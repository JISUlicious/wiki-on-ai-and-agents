---
title: Chain-of-Thought
type: concept
created: 2026-05-21
updated: 2026-12-16
sources:
  - chain-of-thought-wei-2022.md
  - a-heart-means-recursion-tartaglini-2026.md
  - lore-orchestrate-own-exploration-wu-2026.md
status: draft
importance: medium
---

# Chain-of-Thought

Chain-of-thought (CoT) is the technique of prompting an LLM to produce intermediate reasoning steps before its final answer. This page is a soft alias for [[chain-of-thought-prompting]] (the canonical detailed page).

- See [[chain-of-thought-prompting]] for the canonical write-up, history, and citations.

## Related

- [[chain-of-thought-prompting]] — canonical page
- [[latent-reasoning]] — reasoning that happens in hidden state rather than tokens
- [[looped-transformer]] — depth-recursion as a form of implicit CoT
- [[deepseek-r1]] — RL-trained long-form CoT

## References

- [[chain-of-thought-wei-2022]]
- [[chain-of-thought-prompting]]
- [[latent-reasoning]]

## Related 2026 sources

- [[illicit-distillation]] — reasoning traces are the target of capability theft, which is why Claude now summarizes its reasoning before responding and returns a *thinking signature* instead of the raw trace. Attackers defeated the signature by replaying it in a fresh session; Fable 5.1's preserved thinking closes that path
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE: trained orchestrator delegating complementary directions to parallel executors counters exploration contraction (TCSBench 11.1 → 34.2 at 9B)

## Newer evidence (2026-11-10 sweep)

- Visual symbols steer coding strategy while thinking traces omit or misattribute the cause: more evidence that traces are not faithful. ([[a-heart-means-recursion-tartaglini-2026]])
