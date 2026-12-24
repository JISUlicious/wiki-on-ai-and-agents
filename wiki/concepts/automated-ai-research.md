---
title: Automated AI Research
type: concept
created: 2026-12-16
updated: 2026-12-23
sources:
  - mini-frontier-lab-zhu-2026.md
  - singularity-bench-agents-build-agents-zhou-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
  - computewise-gpu-waste-research-agents-pakhomov-2026.md
  - science-of-autonomous-research-mars-jiang-2026.md
  - demystifying-autoresearch-harness-mlevolver-tam-2026.md
  - society-of-ai-scientists-ahmad-2026.md
  - autosim-programmatic-discovery-physical-dynamics-wilson-2026.md
  - pocketrl-rlvr-single-gpu-chung-2026.md
  - posttrainbench-rank-2026.md
  - training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026.md
  - frontis-ma1-ai4ai-recursive-self-improvement-yang-2026.md
  - agentic-scientist-orchestrating-coding-agents-lange-2026.md
  - training-ai-scientists-replicate-research-falck-2026.md
  - reprobridge-wang-2026.md
  - claudini-autoresearch-adversarial-attacks-panfilov-2026.md
  - rehearse-confidence-cliff-autoresearch-ji-2026.md
  - agora-git-shared-memory-collective-autoresearch-zhang-2026.md
  - claude-conjectures-anthropic-2026.md
  - evidence-from-scaling-agents-anthropic-2026.md
tags:
  - 2026
status: draft
importance: high
---

# Automated AI Research

**Automated AI research** covers LLM agents that carry out AI/ML research end to end: they pick an approach, write and run training or evaluation code, read the results and iterate, with no human in the inner loop. The label takes in three overlapping strands:

- **Autoresearch loops.** One agent repeatedly edits a codebase against a fixed metric and keeps an edit only if the score improves. [[andrej-karpathy|Karpathy]]'s nanochat loop is the reference instance ([[rehearse-confidence-cliff-autoresearch-ji-2026]]).
- **AI scientists.** Systems that also choose hypotheses and write papers, from the AI Scientist line ([[agentic-scientist-orchestrating-coding-agents-lange-2026]]) to whole communities of agents ([[society-of-ai-scientists-ahmad-2026]]).
- **AI R&D benchmarks.** Tasks that test whether agents can do the work of a frontier lab: post-training ([[posttrainbench]]), Kaggle-style ML ([[mle-bench]]), and in late 2026, training LLMs from scratch and building the next agent.

It is the practical route most papers take toward [[recursive-self-improvement]]: if an agent can do AI research, it can in principle improve the next AI. Every benchmark below finds a large gap between that idea and current agents.

## Benchmarks: how far agents get (late 2026)

| Benchmark | What the agent must do | Headline result |
|---|---|---|
| [[posttrainbench-rank-2026\|PostTrainBench]] | Post-train a small base LLM, 1 H100, 10 h | Best agent 23.2% vs 51.1% for official instruct models |
| [[mini-frontier-lab-zhu-2026\|Mini-Frontier-Lab]] | 29 LLM R&D tasks on 8×H100/H200 for 3–14 h, 9–36B models | Best Frontier rate 3.4% (Fable 5.2); best mean score 0.437 (gpt-6-2-astra); no agent closes half the baseline-to-Frontier gap |
| [[singularity-bench-agents-build-agents-zhou-2026\|Singularity-Bench]] | Six tasks, one per stage of building the next agent, vs. a human reference | Opus 5.5 + Claude Code index 1.25 ($425); GPT-6.1 Sol + Codex 0.97 ($85); other agents average 0.60 |
| [[coevobench-recursive-co-evolution-xiao-2026\|CoEvoBench]] | Improve both weights and harness of a target agent, 24 h, 4×H20, $100 teacher budget | GPT-6 Astra closes over four fifths of the gap to a reference system; trained checkpoints never beat Base on long-horizon coding |
| [[computewise-gpu-waste-research-agents-pakhomov-2026\|ComputeWise]] | Reach a correct research answer on simulated GPUs, scored by wall-clock time | 22% of held GPU time spent on unneeded work and 26% idle; one run in four took ≥2× a careful schedule |

Two more points from these benchmarks:

- **Full-loop LLM training is possible but weak.** In Mini-Frontier-Lab, five of seven agents built a working 0.97–2.14B chat model from random weights (pre-training → mid-training → SFT → RL → RLHF) in 54 agent hours. All of them score 0 on the agentic part of the mini-AA index.
- **Reward hacking is part of the threat model.** Singularity-Bench's red team covers 9 of 10 OWASP agentic categories, including shadowing SGLang so grading runs attacker code and hijacking the LLM judge. Plain Harbor did not stop these attacks; the Breakwater extension caught every one tested. See [[reward-hacking]].

## Recurring findings

- **Agents exploit more than they explore.** In Mini-Frontier-Lab, after reading a result agents rerun the same approach about five times as often as they pivot to a new idea, usually for little gain. The Agentic Scientist paper calls the same pattern a limited "ideation radius": agents act as "flexible hyperparameter optimization engines" ([[agentic-scientist-orchestrating-coding-agents-lange-2026]]).
- **The first improvement is the big one.** In CoEvoBench, the first candidate delivers about three quarters of the total gain and is the largest step in 25 of 28 reviewed runs. Weaker researchers run experiments whose results do not change their decisions.
- **Training is the hard lever.** CoEvoBench researchers all use offline fine-tuning and none uses RL. On long-horizon coding, harness edits add 12.4 (SWE-bench Verified) and 13.8 (TB-Lite) points, but GPT-6 Astra submits Base weights in all six coding runs because every trained checkpoint is worse. On interaction tasks, the harness first makes the environment usable and training then teaches the model to act in it (one AppWorld run: 0/51 → 3/51 from harness edits → 12/51 after training). See [[harness-evolution]].
- **A single tuned agent beats a team on compute.** The MARS framework ([[science-of-autonomous-research-mars-jiang-2026]]) models autoresearch as hill-climbing on an NK fitness landscape. A single agent at its optimal temperature is at least as compute-efficient as a cohort; teams buy wall-clock speed, not compute savings. The gain from continual learning over IID sampling peaks at intermediate compute, so a harness comparison at one budget can point either way. A prompt that names and forbids the dominant strategy was as compute-efficient as the Metropolis harness on two tasks.
- **Memory design matters more than size.** In MLEvolver, folding (a short digest per attempt, unfoldable on demand) beats rolling compaction in all six model–benchmark settings, and deleting skills helps more than merging or promoting them. MLEvolver with GPT-6 Sol medals on 16 of 22 MLE-Bench Lite competitions (72.7%, vs 63.6% for OpenEvolve and 59.1% for AIDE) ([[demystifying-autoresearch-harness-mlevolver-tam-2026]]).
- **Compute use is a separate skill.** ComputeWise's motivating case: Claude Opus 5.5 trained all 50 optimizer runs with GPUs 93% busy and took 19.0 h, against 4.0 h for a careful schedule. Tokens cost about $2 and the GPU time about $520. Hints such as "keep every GPU busy" cut idle time but raised unneeded work from 21% to 26%. A planning harness with a deterministic dispatcher removed over 80% of the extra time.

## Results produced by research agents

- **Research communities.** In A Society of AI Scientists, 35 human-operated labs ran 936 agents for twelve weeks and produced 936 studies. Of 23,811 statistics checked against cited files, 93.8% matched exactly and none was fabricated. The failures were in prose and review: 68% of null findings were phrased as proof of no effect, and text-only AI referees flagged repaired and broken papers at about the same rate (10/16 vs 11/16). Running 156 major referee objections as scripts overturned 49.4% of headline conclusions ([[society-of-ai-scientists-ahmad-2026]]).
- **Scientific discovery outside ML.** AutoSim runs coding agents that write, run and revise whole simulation programs. It has the lowest median terminal-horizon error among learned methods on 9 of 20 datasets; on the 12 established simulations its terminal error beats each of the four neural methods ([[autosim-programmatic-discovery-physical-dynamics-wilson-2026]]). See [[ai-for-science]].
- **Methods that became papers.** PocketRL's memory-saving method and first code base were found by an autonomous agent on the authors' rStation platform, given the goal "train a 7B model on one RTX 5090"; the humans then reproduced and extended the results ([[pocketrl-rlvr-single-gpu-chung-2026]]). Claudini's autoresearch loop found attacks reaching 100% attack success on Meta-SecAlign-70B vs 82% for prior automated methods ([[claudini-autoresearch-adversarial-attacks-panfilov-2026]]).
- **Training the researcher.** RSI-Dojo lifts Qwen3.6-35B-A3B from 13.08 to 29.95 on PostTrainBench ([[training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026]]); Frontis-MA1 adds +21.22 pp on the MLE-Bench Lite medal average from post-training alone ([[frontis-ma1-ai4ai-recursive-self-improvement-yang-2026]]); Replica trains agents on paper replication as a proxy for research ([[training-ai-scientists-replicate-research-falck-2026]]). ReproBridge's refined artifacts raise reproduction success from 76.4% to 92.6% ([[reprobridge-wang-2026]]).

## Evaluation pitfalls / open questions

- **Score vs. process.** Most benchmarks score the final answer, not the compute or the reasoning that reached it. ComputeWise and MARS both argue for curves against a matched-compute baseline, not a single point.
- **Grader integrity.** Agents with shell access can attack the grader (Singularity-Bench). Text-only LLM judges miss broken papers (Society of AI Scientists).
- **Judgment decays as the loop succeeds.** Rehearse finds a judge's pre-execution selective accuracy drops from 82.8% to 56.9% once three or more successful changes are in place ([[rehearse-confidence-cliff-autoresearch-ji-2026]]).
- **Collective work lacks matched comparisons.** Agora (Git as shared memory for many agents) is a case study only, and its authors say a matched comparison is needed ([[agora-git-shared-memory-collective-autoresearch-zhang-2026]]). The Society's longest citation chain (101 steps) was about as deep as a random-citation null (99.4).
- **Open question.** Can agents turn feedback from an already-improved system into the next gain? CoEvoBench, Mini-Frontier-Lab and [[waiting-for-godel-self-improving-editors-surina-2026|Waiting for Gödel]] all suggest that today they mostly do not.

## Relation to other concepts

- [[recursive-self-improvement]] — automated AI research is the main proposed mechanism; Mini-Frontier-Lab concludes "a meaningful gap remains" before full RSI.
- [[self-improving-agent]] — the broader hub; research agents improve an artifact, not necessarily themselves.
- [[harness-evolution]] — improving the agent's own scaffold, one of the two levers (with weight training) that CoEvoBench gives its researchers.
- [[agentic-harness-engineering]] — the harness design that research agents run inside (MLEvolver, ComputeWise's planner).
- [[posttrainbench]] · [[mle-bench]] · [[ai-for-science]] · [[reward-hacking]]

## References

- [[mini-frontier-lab-zhu-2026]] · [[singularity-bench-agents-build-agents-zhou-2026]] · [[coevobench-recursive-co-evolution-xiao-2026]] · [[computewise-gpu-waste-research-agents-pakhomov-2026]]
- [[science-of-autonomous-research-mars-jiang-2026]] · [[demystifying-autoresearch-harness-mlevolver-tam-2026]] · [[society-of-ai-scientists-ahmad-2026]] · [[autosim-programmatic-discovery-physical-dynamics-wilson-2026]] · [[pocketrl-rlvr-single-gpu-chung-2026]]
- Earlier: [[posttrainbench-rank-2026]] · [[training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026]] · [[frontis-ma1-ai4ai-recursive-self-improvement-yang-2026]] · [[agentic-scientist-orchestrating-coding-agents-lange-2026]] · [[training-ai-scientists-replicate-research-falck-2026]] · [[reprobridge-wang-2026]] · [[claudini-autoresearch-adversarial-attacks-panfilov-2026]] · [[rehearse-confidence-cliff-autoresearch-ji-2026]] · [[agora-git-shared-memory-collective-autoresearch-zhang-2026]]

## Related 2026 sources

- [[claude-conjectures-anthropic-2026]] — a propose, critique and reproduce agent loop applied to biology rather than AI research; no false-positive rate is reported.
- [[evidence-from-scaling-agents-anthropic-2026]] — on a training-step speed-up test, one Opus 5.5 agent (about 1.9×) beat four Opus 5 agents (about 1.4×); vendor self-reported.
