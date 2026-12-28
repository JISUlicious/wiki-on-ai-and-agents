---
title: "Exo: A Harness Architecture for Runtime Self-Improvement"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - exo-self-improving-systems-runtime-krentsel-2026.md
arxiv_id: "2611.00463"
year: 2026
authors:
  - Alexander Krentsel
  - Sylvia Ratnasamy
  - [[ion-stoica]]
  - Martin Casado
  - Ankur Goyal
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Exo: A Harness Architecture for Runtime Self-Improvement

**Alexander Krentsel, Sylvia Ratnasamy, [[ion-stoica|Ion Stoica]]** ([[uc-berkeley]]), **Martin Casado** (Andreessen Horowitz), **Ankur Goyal** (Braintrust) — [arXiv:2611.00463](https://arxiv.org/abs/2611.00463), cs.AI, v1 30 Oct 2026. Open-source release. (The newsletter listed it as "Exo: An Architecture for Self-Improving Systems at Runtime"; the title above is from the v1 PDF.)

## Summary

Harness optimisers such as Meta-Harness, [[gepa]] and AlphaEvolve run an **external loop**: propose a harness, run it on a benchmark, revise. The paper names three problems with this. New domains rarely have benchmarks (75% of interviewed production teams evaluate without one). Long-horizon tasks make each candidate evaluation expensive. And the resulting policy stays fixed during real work, even when the agent can see an inefficiency.

**Exo collapses the optimiser into the agent.** The running agent can read and edit its own harness code (tools, prompts, context assembly and compaction, memory and skill retrieval, even its own improvement strategy) as an ordinary action during a task. Two properties make this possible. **Optimizer symmetry**: revisions use the same edit/run/test tools as task work. **Operational homoiconicity**: the policy is code in files the agent can see.

Self-editing creates two failure modes. A bad edit can break both the agent and the logic needed to repair it, and an edit can erase the history it would learn from. Following the exokernel idea of separating policy from mechanism, Exo splits the agent into an **evolvable policy layer** and a **minimal protected mechanism layer**. The protected layer holds an append-only execution history, credentials, the sandbox API, scheduling, and an independent **guardian** that builds a revised executor and activates it only if it passes a check (by default, build success). Executor code, durable state and sandboxes can each be rolled back independently, and history can be forked from an earlier event.

## Key points

- **Open-world game (RuneScape; combat, crafting, currency), gpt-6.1-sol at medium effort:** against Codex and Pi, Exo reaches the same completion at **12–53% lower model cost** and earns 44–125% more currency per model dollar. Transfer runs on fresh accounts, reusing learned tools, cut cost by 45–82% (72–82% for combat).
- **Graded benchmarks (gpt-5.6-sol), compared with the same starting policy without self-editing:**
  - [[appworld]]: held-out cost **−61%** at the same 96.9% pass rate; −43% total including learning; mean task time −13%. The learned harness adds API-documentation tools and changes context construction.
  - SREGym (20 held-out incidents): median diagnosis time and cost −35%, model rounds −38%. The learned procedures differ across seeds.
  - Continual Learning Bench (19 issues from `tablib` and `tenacity`, 5 runs): 6.28 vs. 7.42 shell steps and $0.436 vs. $0.507 per issue (−14% including reflection); both arms resolve every issue.
- **Intelligence floor:** with gpt-5-mini on AppWorld, Exo made few harness edits and did not reuse the tools it created ($6.63 / 59% vs. $6.73 / 55%). Runtime self-editing pays off only when the model can find and reuse good changes.
- **Early premium:** self-improvement costs extra at the start of a task and pays back later.
- **Interpretability:** adaptations are explicit code diffs that operators can review, test and revert through normal processes.
- **Future work:** richer guardians that watch candidate behaviour over time; parallel self-improvement.

## Concepts & entities

- [[harness-evolution]] — runtime self-editing of the harness, as opposed to an external evolution loop.
- [[agentic-harness-engineering]], [[context-engineering]] — the harness policy being adapted.
- [[self-improving-agent]], [[recursive-self-improvement]] — the agent can also revise its own improvement strategy.
- [[gepa]], [[prompt-optimization]] — external-loop optimisers contrasted with runtime adaptation.
- [[continual-learning]], [[experiential-learning]], [[skill-library]] — learning from ongoing work without weight updates.
- [[reflexion]] — retained-lesson baseline in related work.
- [[appworld]] — graded benchmark.
- [[codex-cli]], [[pi-mono]] — baseline harnesses (Codex, Pi).
- [[ion-stoica]], [[uc-berkeley]].

## References

- [arXiv:2611.00463](https://arxiv.org/abs/2611.00463)
- Engler et al., *Exokernel* (1995) — policy/mechanism separation.
- Lee et al., *Meta-Harness* (2026); Agrawal et al., *GEPA* (2025); Novikov et al., *AlphaEvolve* (2025).
- Pan et al., production agent study (2025); Asawa et al., *Continual Learning Bench* (2026).
- *RRSI: Regularized recursive self-improvement of agent harnesses* (2026).
