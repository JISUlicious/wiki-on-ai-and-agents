---
title: Agentic RL
type: concept
created: 2026-05-17
updated: 2026-12-16
sources:
  - deepseek-r1-2025.md
  - search-r1-jin-2025.md
  - s3-simple-scaling-of-swarms-jha-2026.md
  - difficulty-aware-rl-hybrid-intelligence-zhang-2026.md
  - lore-orchestrate-own-exploration-wu-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
  - mini-frontier-lab-zhu-2026.md
status: complete
importance: high
tags:
  - 2025
---

**Agentic RL** is the umbrella term for training LLM-based agents end-to-end with [[reinforcement-learning|reinforcement learning]] over **multi-step reasoning and tool-use trajectories**, optimizing for the final outcome of a long-horizon task rather than for single-turn preferences. Where classic [[rlhf]] elicits chat behaviors by fitting a reward model to human preference pairs over short completions, and where supervised tool-use fine-tuning imitates curated demonstrations, agentic RL lets the agent generate its own rollouts in an environment (a search engine, a shell, a browser, a code sandbox, a GUI), assigns reward only at the trace level (correctness, test-pass, task-success), and propagates that signal through the entire interleaved think-act-observe sequence. The 2025 inflection was [[deepseek-r1]] demonstrating that this works on pure parametric reasoning with rule-based outcome rewards; [[search-r1]] then established the canonical recipe for tool-use, and a wave of follow-ups extended it to coding, computer use, memory, and research agents.

## Core mechanism

- **[[outcome-based-reward|Outcome-based reward]]**: terminal scalar from the environment (exact-match answer, unit-test pass, benchmark resolved-rate) replaces learned preference models; this is the load-bearing simplification inherited from [[deepseek-r1]]-Zero and is explicitly chosen to avoid [[reward-hacking|reward hacking]] on long traces.
- **GRPO over PPO**: [[grpo]] (Group Relative Policy Optimization) drops the value network and computes advantages by normalizing rewards within a group of sampled rollouts, making long-rollout RL tractable at scale. Both [[ppo]] and GRPO remain in use; UI-TARS-2 stabilizes PPO with Decoupled-GAE for very long horizons.
- **Retrieved/observation token masking**: policy-gradient losses are computed only over LLM-generated tokens, never over tool outputs spliced back into the context — without this masking, gradient flow through retrieved or observed content destabilizes training ([[search-r1]] §3.1).
- **Environment-in-the-loop rollouts**: the rollout alternates `<think>` generation with action calls (`<search>`, click, edit, shell) until an answer block is emitted or a budget is exhausted; the environment is part of the MDP rather than a differentiable layer.
- **Emergent multi-step behaviors**: self-verification, backtracking, dynamic retrieval frequency, and growing CoT length appear without explicit process supervision — the central empirical claim of the agentic-RL paradigm.

## What it advances

Agentic RL is the post-training paradigm that turned LLMs from one-shot responders into trace-optimized agents. It made long-horizon tool-use, multi-hop QA, GUI control, and SWE-agent work measurable and improvable with a single scalar reward, decoupling agent capability from the quality of demonstration data. The open-weights release of DeepSeek-R1 in January 2025 made the recipe available to anyone, and the field rapidly produced Search-R1, Tool-R1, Agent-R1, Graph-R1, [[memory-r1]], [[mem-alpha]], DeepResearcher, and [[ui-tars-2]] — all variations on the same outcome-reward + masked-rollout template applied to a new action surface.

## Relation to other concepts

Sits adjacent to [[rlhf]] (preference-fitting on short chats) and [[constitutional-ai]] (rule-based preferences), but optimizes a different objective: long-trace task success. Subsumes the tool-use-RL recipe of [[search-r1]] and the reasoning-RL recipe of [[deepseek-r1]]. Compose with [[grpo]] and [[ppo]] as optimizers, with [[chain-of-thought]] as the surface form inside `<think>`, and with [[swe-gym]] / [[swe-bench-live]] as the training and evaluation surfaces for coding agents. Compare to [[self-improving-agent]] approaches like [[darwin-godel-machine]] which evolve scaffolds without weight updates.
- [[rl-environment-synthesis]] — automatic generation of the environments and verifiers agentic RL trains on (AutoGym, VERA, AutoEnvScaling, Agent-World and others).

## References

- [[deepseek-r1-2025]] — open-weights inflection point; R1-Zero pure-RL recipe.
- [[search-r1-jin-2025]] — canonical tool-use-RL formulation with retrieved-token masking.
- [[ui-tars-2-wang-2025]] — multi-turn agentic RL for computer-use at scale.
- [[memory-r1-yan-2025]], [[mem-alpha-wang-2025]] — agentic RL applied to [[memory-management|memory management]].

## Related 2026 sources

Surfaced via newsletter ingests; see [[index]].

- [[verification-horizon-qwen-2026]] — no fixed reward survives a stronger policy; verification co-evolves
- [[reinforcement-learning-with-metacognitive-feedback-liu-2026]] — RLMF: metacognition as the RL reward for faithful uncertainty
- [[gflowrl-scaling-distribution-matching-rl-liu-2026]] — distribution-matching RL that drops the learned partition function for an in-batch Monte-Carlo estimate; 2048 Codeforces Elo at 14B
- [[right-in-the-right-way-damani-2026]] — adds a human-demonstration discriminator alongside verifiable reward to stop style/diversity collapse
- [[agentopsd-recursive-self-distillation-agentic-rl-wang-2026]] — turn-level credit assignment as a bounded positive multiplier on GRPO's advantage; **−0.54** success points per extra turn vs GRPO's −2.91
- [[harness-r1-learning-to-edit-runtime-harnesses-shao-2026]] — RL applied to the harness instead of the policy, with the target agent frozen
- [[mimo-v2-6-scaling-reinforcement-learning-self-improvement-xiaomi-2026]] — Xiaomi's 1.02T MoE agentic RL at ~$2.6M: router freezing, multi-harness training, held-out harness gains
- [[score-centering-stabilizes-off-policy-rl-marek-2026]] — Sampler–trainer mismatch compounds into drift; subtracting the expected score cancels it where truncated IS fails
- [[autoenvscaling-data-flywheel-terminal-agents-yu-2026]] — proposer agent builds terminal RL envs from solver rollouts; +4.3–7.4 TB2.1 over matched static pool
- [[vera-verifiable-environments-agentic-co-evolution-liu-2026]] — 9,000+ stage-restartable rubric sandboxes; alternating GRPO / harness-skill edits
- [[autogym-blueprint-first-verifiable-agent-gyms-noronha-2026]] — blueprint-first gym generation with steerable difficulty (no held-out RL eval)
- [[mimesis-user-simulators-training-environments-phan-2026]] — trained 9B user simulator as RL environment; frontier 'users' inflate τ-bench success ~20 pp
- [[critical-state-rl-trainable-states-tool-use-chen-2026]] — nested sampling picks the one trainable call; +14.3 pp BFCL miss_func
- [[sharpening-tax-in-post-training-oh-2026]] — base models out-cover post-trained ones at pass@128 on agentic benchmarks (36/42 cases)
- [[logra-low-rank-gradient-sketches-rl-zhang-2026]] — full-weight RL with low-rank gradient sketches; −45.7% memory at 7B
- [[s3-simple-scaling-of-swarms-jha-2026]] — team-level GRPO advantage (G = 8 team attempts per problem) trains task actions and messaging together; beats matched best-of-N, individual rewards create a public-goods dilemma
- [[autorl-multi-agent-autonomous-rl-tang-2026]] — process-level agent supervision of RL, including a 14.7-day asynchronous coding-agent RL run
- [[difficulty-aware-rl-hybrid-intelligence-zhang-2026]] — Difficulty-aware GRPO for a local Qwen3-4B orchestrator: expert help is rewarded on problems the local model can't solve
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE: trained orchestrator delegating complementary directions to parallel executors counters exploration contraction (TCSBench 11.1 → 34.2 at 9B)
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: LLM researcher co-evolves a target agent's weights and harness in 24 h on 4 GPUs; harness edits help coding, training does not
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch
