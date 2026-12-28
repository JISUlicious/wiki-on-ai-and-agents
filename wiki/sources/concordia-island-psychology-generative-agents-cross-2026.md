---
title: "Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents"
type: source
created: 2026-12-23
updated: 2026-12-28
sources:
  - concordia-island-psychology-generative-agents-cross-2026.md
arxiv_id: "2612.16981"
year: 2026
authors:
  - Logan Cross
  - Stephanie C.Y. Chan
  - Davide Paglieri
  - Brian Eoff
  - Krishna Somandepalli
  - Adam Bales
  - et al.
tags:
  - 2026
status: complete
importance: medium
---

# Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents

**Logan Cross, Stephanie C.Y. Chan, Davide Paglieri, Brian Eoff, Krishna Somandepalli, Adam Bales** and others, last author Joel Z. Leibo ([[deepmind|Google DeepMind]]; one author at the [[university-of-toronto|University of Toronto]]) — [arXiv:2612.16981](https://arxiv.org/abs/2612.16981), cs.MA, 10 Dec 2026. Code in the `google-deepmind/concordia` repository.

## Summary

Concordia Island is a text-only simulated town, built on the Concordia framework, where LLM agents work, talk and react to life events. The paper asks whether the individual agents behave like psychologically coherent people, not only whether aggregate outcomes look right. It combines three checks: response to a shock over time, psychometric questionnaires, and automated qualitative review of the logs.

The main finding is that **these checks disagree**. Some model and scaffold combinations give stable, human-like questionnaire answers, yet no audited agent reads as a lived human life. Long runs also drift into model-specific fixations such as surveillance or lock-checking.

## Key points

- **Setup.** Five base models (Gemma 3 27B, Gemma 4 MoE, Gemini 2.5 Flash, Gemini 3.8 Flash, Qwen3-30B-A3B) × three decision logics. Each condition has 100 agents for 100 two-hour ticks, about 12.5 simulated days, run as five separate 20-agent shards.
- **Decision logics.** *Minimal* acts on the persona and the last 3 observations. *Rational* lists options and picks the highest utility. *Enacted Self Agent (ESA)* adds working memory, emotion appraisal and expression, self-perception, and a nightly journal saved to memory.
- **Shock.** On day 6, half the agents lose their job to AI automation or, in a separate run, have their phone stolen. After job loss, ESA shows the most lasting drop. With Gemma 4, life satisfaction falls from 4.3 to 1.25 and stays below 2.1 through day 11. Minimal agents mostly rebound as the event leaves their context. Gemma 3 and Qwen3 react weakly under every logic. After the theft, satisfaction drops and then recovers in all five models.
- **Questionnaires.** Trait–affect correlations match human data above chance in all 15 conditions (ESA r = 0.66–0.79; best is Gemma 3 with Rational, r = 0.88). Emotional structure is only partly human: factor congruence is 0.60–0.78, below the 0.85 threshold for a fair match.
- **Qualitative audit.** Claude Opus 4.6 scored 10 agents per condition on 12 dimensions (0–100).

| Model | Minimal | Rational | ESA |
|---|---|---|---|
| Gemini 2.5 Flash | 53.6 | 58.6 | **58.9** |
| Gemma 3 27B | 53.5 | 55.6 | 56.4 |
| Gemini 3.8 Flash | 46.1 | 45.3 | 49.2 |
| Gemma 4 MoE | 41.0 | 45.4 | 47.7 |
| Qwen3-30B-A3B | 34.4 | 29.8 | 22.5 |

- **No agent reaches the top band** ("Inhabited", ≥ 75). Base model matters more than decision logic. ESA scores highest for four models but lowest for Qwen3, whose agents loop on "preparing" for work and fall from 31.1 to 4.3 dialogue turns each. Qwen3 still has excellent test–retest reliability, so questionnaires alone would miss the collapse.
- **Fixations before any shock** (share of coded behavior). Gemini 2.5 Flash shows none in any run.
  - *Gemma 3 27B:* suspicion and surveillance, 12.0% under Rational and 11.3% under ESA; absent under Minimal.
  - *Qwen3, ESA:* neighborhood surveillance 18.5%, checking locks and cameras 17.8%, investigating suspicious items 13.1%.
  - *Gemini 3.8 Flash:* lock and appliance checks, 18.0–25.6% under all three logics.
- **Authors' interpretation.** ESA feeds appraisals and journals back into memory. This supports lasting reactions but also amplifies a model's existing biases.
- **Limitations.** The audit has 10 agents per cell, SDs of 2.8–9.2 and one LLM judge; no human-rater agreement is reported. Thematic coding is also done by an LLM (Gemini 3.8 Flash), itself one of the tested models. The Kerala and Lagos towns are demonstrations, not controlled comparisons, and the authors say cultural authenticity needs local experts.

> [!note] Newsletter vs paper
> "Hundreds of agents live for weeks" describes what the platform supports. The 15-condition study used 100 agents per run, in isolated groups of 20, for about 12 days. Qwen3's "nearly half on neighborhood surveillance" (49.4%) adds three categories; neighborhood surveillance alone is 18.5%. Gemma 3's 11–12% drift appears only under the two richer logics.

## Concepts & entities

- [[generative-agents]] — extends the Smallville line ([[generative-agents-park-2023]], 25 agents) with psychometric and qualitative validation.
- [[memory-stream]], [[reflection-mechanism]], [[cognitive-architectures-for-language-agents]] — ESA's journal is a reflection loop; compared with simpler scaffolds, it can also amplify fixations.
- [[llm-as-a-judge]], [[agent-evaluation]] — evidence-first auditing: each score must quote the logs or be withheld.
- [[multi-agent]], [[agentopia-long-term-life-simulation-wang-2026]] — the latter runs 100 agents for 10 simulated years and trains on the result.
- [[mind-viruses-papadopoulos-2026]] — another case where the themes agents converge on come largely from model priors.
- [[gemma]], [[qwen]], [[deepmind]], [[university-of-toronto]].
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2612.16981](https://arxiv.org/abs/2612.16981)
- Vezhnevets et al., *Concordia* (2023); Park et al., *Generative Agents* (2023); Piao et al., *AgentSociety* (2025).
