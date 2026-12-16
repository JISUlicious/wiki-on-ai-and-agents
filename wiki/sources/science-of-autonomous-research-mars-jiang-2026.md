---
title: "On the Science of Autonomous Research and Discovery I"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - science-of-autonomous-research-mars-jiang-2026.md
arxiv_id: "2612.15488"
year: 2026
authors:
  - Tianze Jiang
  - Dayal Kalra
  - Dhruva Karkada
  - Ethan Lake
  - Noam Levi
  - Boris Shigida
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: high
---

# On the Science of Autonomous Research and Discovery I

**Tianze Jiang** (Meta Superintelligence Labs intern, Princeton), Dayal Kalra, Dhruva Karkada, Ethan Lake, Noam Levi, Boris Shigida, Sanae Lotfi and **Andrey Gromov** (corresponding), all at Meta Superintelligence Labs ([[meta]]) — [arXiv:2612.15488](https://arxiv.org/abs/2612.15488), cs.AI, 9 Dec 2026. First paper in a planned series; about 35 pages of main text plus long appendices.

## Summary

The paper sets out a framework for measuring **Multiagent Autonomous Research Systems (MARS)**: one or many LLM agents that hill-climb code-optimization tasks against a hidden automatic verifier. It splits performance into three measurable quantities: (i) **continual learning** (improvement within a task from in-context feedback), (ii) **idea diversity**, and (iii) **multiagent speedup**. Each is measured against a matched-compute baseline.

It works on two tracks. The theory track models autoresearch as hill-climbing on Kauffman's **NK fitness landscape**, where one integer K sets how rugged the landscape is (small K = sequential task, large K = parallelizable task). The experimental track runs frontier LLMs (Muse Spark 1.3, GPT-6 Luna, Claude Sonnet/Opus 5.5) in a deliberately minimal loop of API calls. The main harness is the **Metropolis harness**: the context holds only the current program and its reward, and a proposal x' replaces x_t with probability min(1, exp[(R(x') − R(x_t))/T]). The temperature T is the single knob between exploitation and exploration. The baseline is **IID sampling** (best-of-n with a memoryless prompt), in a plain "Direct" variant and a "Diversity" variant that names the model's dominant strategy and forbids it.

The headline result: **a single agent at its optimal temperature is at least as compute-efficient as a cohort of agents.** Teams buy wall-clock speed, not compute savings. In the NK model this holds for every K. In the real tasks it holds except where a single agent anchors too hard on its first idea.

## Key points

- **Metrics.** Performance gap δ(C) = R̂(C) − R̂_IID(C) and compute efficiency l(C) = C_IID(R̂)/C(R̂). Continual learning helps when δ > 0 or l > 1. For teams, plot latency t_n against compute C_n at equal target reward.
- **Continual learning is non-monotonic in compute.** IID sampling wins at the smallest budgets. The Metropolis agent pulls ahead after roughly the first 4–16 requests. δ(C) peaks at intermediate compute and shrinks as both enter a slow-growth regime where R̂ ∝ √(ln C). So a harness comparison at one budget can point either way; the paper says to report l(C) as a curve.
- **Eight tasks:** online bin packing, circle packing (sum of radii over a range of n), GPU matrix multiplication, black-box function minimization, AtCoder Heuristic Contest 010 "loop lines", fast exact solutions to hard Codeforces problems, pruning half the weights of a frozen DINOv3 backbone, and protein design under a frozen protein LM. On DINOv3 pruning, Metropolis reaches rewards that take about **160×** as many IID calls. On protein design it does not beat IID in most settings.
- **Prompt steering is a strong baseline.** Naming and forbidding the dominant strategy moves the sampler to other ideas the model already knows. On matrix multiplication and circle packing, this prompt alone was as compute-efficient as the Metropolis harness. Generic "be creative" instructions did little.
- **Multiagent scaling.** Cohort cost and latency follow power laws, C_n ∝ n^α and t_n ∝ n^−β, explained by a Weibull-plus-floor model of first-passage times. In the NK model with 256 agents at the top target: K = 4 cuts latency only 5.4× for 48× the compute (t_n ∝ n^−0.3); K = 64 cuts it 40× for 6.3× compute; K = 448 gives near-perfect t_1/n speedup at about the same compute. Communication can add speed but did not beat the single agent on compute.
- **Memory and temperature.** Low-temperature agents remember their earlier programs for hundreds of steps (they get stuck). High-temperature agents forget within a few steps. The optimum sits near the "glass temperature" boundary. A cohort only beats a single agent at equal compute when that agent is badly tuned.
- **Distances between programs.** A semantic distance (embeddings of natural-language descriptions of each program) and a behavioral distance (fraction of probe inputs on which two programs differ). On bin packing, unrelated programs are about two correlation lengths apart (a fairly smooth, small-K landscape with a big plateau of Best-fit-like programs), but one LLM proposal is about one correlation length long, so each step scrambles more than half the reward information.
- **Limits of the theory.** The NK model assumes a uniform sampler making small moves. Real LLMs strongly prefer a few solutions, and real landscapes have large plateaus the NK model lacks.
- **Practitioner advice:** start with IID calls and inspect proposals; try prompt steering before building a harness; measure against the prompt-steered IID baseline across compute; track diversity over time (unrestricted communication tends to collapse it); use teams for latency, not compute; always compare against n independent agents.
- **Conclusion:** because results depend heavily on task and tools, the authors argue the harness will probably have to be learned during the task. The sequel will study harder tasks with standard harnesses.

## Concepts & entities

- [[automated-ai-research]] — a measurement framework for autoresearch systems.
- [[self-improving-agent]], [[recursive-self-improvement]] — autoresearch loops as iterative self-improvement on a task.
- [[ai-for-science]] — the broader agenda of automated discovery.
- [[continual-learning]] — defined here narrowly as in-context improvement within a task (roughly in-context RL).
- [[in-context-learning]] — the mechanism behind the Metropolis agent's gains.
- [[test-time-compute]], [[inference-time-compute]] — IID best-of-n as the compute-matched baseline.
- [[multi-agent]] — cohort vs. single-agent compute/latency trade-off.
- [[quality-diversity]] — idea diversity and diversity collapse.
- [[agentic-harness-engineering]] — harness choice as a first-class design variable.
- [[reward-hacking]] — the hidden verifier is meant to guard against it.
- [[meta]], [[meta-muse]] — Meta Superintelligence Labs; Muse Spark 1.3 is the main model used.
- [[claude-opus-5-5]], [[claude-sonnet-5-5]] — also evaluated.

## References

- [arXiv:2612.15488](https://arxiv.org/abs/2612.15488)
- Kauffman and Levin (1987), NK fitness landscapes.
- Metropolis et al. (1953), Metropolis–Hastings sampling.
- Romera-Paredes et al. (2024), FunSearch (bin packing); Novikov et al. (2025), AlphaEvolve (circle packing).
- Lazer and Friedman (2007) on how network structure affects collective exploration.
