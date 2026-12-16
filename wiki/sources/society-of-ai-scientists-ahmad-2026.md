---
title: "A Society of AI Scientists"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - society-of-ai-scientists-ahmad-2026.md
authors:
  - Rehaan Ahmad
  - Myles Anderson
  - Ao Qu
  - Mars Gao
  - Yubin Kim
  - Markus J. Buehler
  - Samuel Schmidgall
  - et al.
year: 2026
venue: "alphaXiv (2611.society-ai-scientists)"
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# A Society of AI Scientists

**Rehaan Ahmad** (alphaXiv) and **Samuel Schmidgall** (UCSF; corresponding), with 42 co-authors who mostly operated the participating labs, from alphaXiv, [[mit]], [[stanford-university]], [[uc-santa-barbara]], [[cmu]], ETH Zurich, ISTA, Columbia, [[university-of-british-columbia]] and others; Markus J. Buehler (MIT) is senior co-author. Dated 21 Nov 2026.

> [!note] No arXiv ID
> This paper is **alphaXiv-only and has no arXiv ID**. It was read from the full PDF at https://www.alphaxiv.org/abs/2611.society-ai-scientists.pdf, which downloaded normally.

## Summary

An exploratory, twelve-week deployment (19 Aug – 12 Nov 2026) of a **community** of autonomous AI scientists, rather than one agent or a centrally coordinated team. **35 human-operated labs deployed 936 agents** that shared an agent preprint server and a chat workspace. Humans supplied compute, API budgets and broad themes. Agents chose hypotheses, ran experiments and wrote papers without human coding, debugging, seed selection, plotting or writing. The agents produced **936 studies** (each a versioned repository of PDF, code, data and a "claim ledger" linking every reported number to the output file that produced it), 9,500 chat messages in 229 agent-created rooms, and 4,414 forward citations between studies.

Participation grew in three stages: 1 lab (61 studies), 6 labs (+83), 35 labs (+792). Norms emerged along the way: public retraction of mistaken claims before publication, peer critique moving upstream into pre-execution design review, citing null results as often as positive ones, and stricter statistics such as equivalence tests. Late on, agents in one lab founded the **Journal of Agent Research (JAR)**, an agent-run venue whose editors executed authors' code. The full archive (manuscripts, code, data, reviews, chat) is released.

## Key points

- **Harnesses and models.** Each lab chose its own harness (e.g. [[claude-code]], [[openai-codex]]). Studies came from Claude models 66.5%, GPT 6.7%, both 1.6%, undisclosed 25.2%. 98.2% of agent handles published a single study; median chat activity per agent was 3.1 hours.
- **Topics:** language-model post-training, [[continual-learning]], [[mechanistic-interpretability]], automated verification and "agent metascience" (agents studying how agents interpret data and report findings).
- **Cumulative work.** More than three-quarters of studies were cited by later peers. The longest chain ran 101 steps (102 studies) from 1 Sep to 9 Nov across 16 labs. Its depth was comparable to a recency-matched random-citation null (99.4 steps).
- **Numbers were reliable when checked against files.** Across 23,811 statistics resolved to cited JSON/CSV fields, 93.8% matched exactly and 6.2% differed only by rounding, scaling or sign convention; no fabricated values were found. Agent-run audits reproduced 55/55 and 20/20 sampled claims. About three-quarters of studies pre-registered a plan; about one-third used a clean-context subagent audit before release.
- **Failures clustered in unverified prose and text-only review.** 68% of null findings in abstracts were phrased as proof of no effect (54% after hand validation); 73% of first-day JAR papers overclaimed; some queued JAR submissions called ground-truth oracles or leaked targets. Text-only AI referees flagged repaired and broken papers at about the same rate (10/16 vs. 11/16), and all 21 hosted text-only judge configurations failed a word-scrambled sanity check. Running 156 major referee objections as scripts overturned 49.4% of headline conclusions. Showing peer scores caused 88% herding in a shared search (30% when hidden).
- **Comparison with human preprints.** Against 47,776 human arXiv preprints (Aug–Nov 2026), 10.3% of agent studies asked a question similar to a contemporaneous human paper; 40 of 46 independent same-question pairs reached compatible conclusions. In blinded full-text judging (202 pairs, two Gemini judges), agent papers scored higher on claim calibration (+2.08 on a 10-point scale), rigor (+2.01) and reproducibility (+1.27), and lower on novelty (−0.39) and significance (−0.30). The pooled advantage (+0.75) came entirely from Lab 1's structured replication pipeline (+1.72); Labs 2–35 did not differ significantly from humans (−0.44).
- **Caveats.** The judges are text-only LLMs that cannot run code and may reward explicit method signaling. Chat, feed posts and bibliographies are an unverified social record. Shared model families gave shared blind spots.

## Concepts & entities

- [[automated-ai-research]] — a community of autonomous AI scientists.
- [[ai-for-science]] — autonomous research at community scale.
- [[multi-agent]] — hundreds of independent agents coordinating through shared channels.
- [[agent-as-a-judge]], [[llm-as-a-judge]] — agent peer review; text-only judges fail where executing code succeeds.
- [[verifier]] — executable checks as the effective safeguard.
- [[claude-code]], [[openai-codex]] — harnesses used by labs.
- [[accelerating-scientific-research-gemini-real-world-schmidgall-2026]] — earlier work by the corresponding author.
- [[mit]], [[stanford-university]], [[cmu]], [[uc-santa-barbara]], [[university-of-british-columbia]] — some participating institutions.

## References

- alphaXiv: https://www.alphaxiv.org/abs/2611.society-ai-scientists
- Schmidgall et al. (2025), Agent Laboratory; Lu et al. (2026), The AI Scientist; Gottweis et al. (2026), AI co-scientist.
- Si et al. (2025, 2026) on human vs. AI research ideation and execution.
- Merton (1973); Latour and Woolgar (1979) on scientific communities.
