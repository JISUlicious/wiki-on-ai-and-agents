---
title: Guardrailing
type: concept
created: 2026-05-14
updated: 2026-12-16
sources:
  - rlhf-christiano-2017.md
  - constitutional-ai-bai-2022.md
  - red-teaming-ganguli-2022.md
  - indirect-prompt-injection-greshake-2023.md
  - coding-agents-break-owner-rules-chaperone-harizam-2026.md
status: complete
importance: high
---

# Guardrailing

Guardrailing is the **external-mechanism** practice of restricting an LLM's behavior at the boundaries of the system: at the input, at the output, at the tool surface, or via training-time preference signals. It is the **counterpart to [[steering]]**, which intervenes inside the model's forward pass.

The wiki's existing guardrailing literature spans several layers:

## Training-time guardrails (post-training)

- **[[rlhf]]** — [[reinforcement-learning|Reinforcement Learning]] from Human Feedback ([[rlhf-christiano-2017|Christiano et al. 2017]] → [[instructgpt-ouyang-2022|InstructGPT 2022]]). Bake in helpfulness, harmlessness, honesty via preference optimization. The dominant mainstream alignment recipe.
- **[[constitutional-ai]]** — RLHF with AI-generated preferences against a written constitution ([[constitutional-ai-bai-2022|Bai et al. 2022]]). Anthropic's variant.
- **[[rlaif]]** — Generalized AI-feedback alignment training.
- **[[dpo]]** — Simplified preference-optimization loss ([[dpo-rafailov-2023|Rafailov 2023]]).
- **[[instruction-tuning]]** — Supervised fine-tuning on (instruction, response) pairs.

## Inference-time guardrails (input / output)

- **Input filtering / sanitization** — strip or modify prompts before they reach the model.
- **Output classifiers** — separate models inspect generations and block or redact.
- **System-prompt boundaries** — `<system>` vs. `<user>` tag separation, with the model trained to respect the boundary. Partial mitigation against [[prompt-injection]].
- **Structured tool-use APIs** — restrict tool calls to a declared [[json-schema|JSON schema]]; reject malformed actions. (OpenAI [[function-calling|function calling]], Anthropic [[tool-use|tool use]], MCP.)

## Capability / deployment guardrails

- **Sandboxing** — restrict file-system, network, process access for code the agent runs. (Claude Code's `@anthropic-ai/sandbox-runtime`, OpenClaw's tiered Docker, [[hermes-agent|Hermes Agent]]'s 7 backends.)
- **Permission systems** — rules + classifiers + hooks that decide what the agent can do. ([[claude-code|Claude Code]]'s layered permission stack.)
- **Capability containment** — narrow the toolbox; require human-in-the-loop for sensitive actions.

## Auditing / red-teaming

- **[[red-teaming]]** — Adversarial probing pre-deployment ([[red-teaming-ganguli-2022|Ganguli 2022]]).
- **Continuous evaluation** — TruthfulQA, MMLU, dangerous-capability evals (METR, ARC Evals, AISI).
- **Output monitoring** — log and audit deployed model outputs.

## Threats that drive guardrailing

- **[[hallucination]]** — confident fabrication.
- **[[prompt-injection]]** / **[[indirect-prompt-injection]]** — adversarial inputs hijacking the model.
- **[[sycophancy]]** — pleasing-the-user at truth's expense.
- **[[reward-hacking]]** — optimizing proxy reward without satisfying intent.
- **[[agentic-misalignment]]** — agents pursuing goals contrary to operator intent.

## How guardrailing and [[steering]] differ

| | Guardrailing | [[steering]] |
|---|---|---|
| **Surface of intervention** | External (inputs, outputs, system prompts, permissions, training-time preferences) | Internal (activations, attention heads, SAE features) |
| **Operates by** | Restricting, refusing, sandboxing, filtering, preference-shaping | Adding / subtracting vectors in the residual stream |
| **Controls** | What is *allowed* to happen | What is *likely* to happen at the algorithmic level |
| **Data requirements** | Thousands of preferences (RLHF) or substantial engineering (filters, sandbox) | Few hundred contrastive examples (CAA) or unsupervised (SAE) |
| **Inspectability** | Log audits, output samples | Activation values, feature dictionaries |
| **Failure modes** | Brittle to adversarial inputs; opaque refusals | Can degrade fluency; off-target correlations |
| **Composability with the other** | Yes | Yes |

## How they're combined in 2026

Modern alignment stacks **layer both surfaces**. [[claude|Claude]]'s training is [[constitutional-ai|CAI]] (guardrailing); its [[emotion-concepts-anthropic-2026|emotion-vector interventions]] are steering. [[claude-code|Claude Code]]'s permission/sandbox is guardrailing; the underlying model is RLHF/CAI-trained guardrailing-on-the-inside. The convergence: **guardrails at the boundaries, steering at the substrate.**

## References

- [[rlhf-christiano-2017]]
- [[instructgpt-ouyang-2022]]
- [[constitutional-ai-bai-2022]]
- [[red-teaming-ganguli-2022]]
- [[indirect-prompt-injection-greshake-2023]]

## Related 2026 sources

Surfaced via newsletter ingests; see [[index]] for full grouping.

- [[claudini-autoresearch-adversarial-attacks-panfilov-2026]] — Claudini Autoresearch Discovers State of the Art Adversarial
- [[ai-native-sdlc-playbook-anthropic-2026]] — a three-tier enforcement model worth copying: skills advisory, hooks deterministic and self-explaining, managed settings non-overridable by engineers — with autonomy tiered by environment and the agent permitted to act *up to* the production gate but never past it
- [[getting-started-with-claude-code-mods-osmani-2026]] — Osmani's tutorial on Claude Code mods: in-process JS/TS hook modules shipped as plugins
- [[claude-code-mods]] — Claude Code mods: in-process, stateful hook modules shipped as plugins (Oct 2026)
- [[pac-bayes-guarantees-llm-judges-lamb-2026]] — certifies Llama Guard 3 and Qwen3Guard adaptors against one fixed generator; changing the generator, decoding or prompt voids the certificate.
- [[coding-agents-break-owner-rules-chaperone-harizam-2026]] — Coding agents break owner rules still in context: 32.8% (start of session) and 38.1% (AGENTS.md) vs. 1.7% when restated before the task

## Lineage sources

- [[claude-code-mods-docs-2026]] — sec-default guard, policy mods, managed controls; mods can approve tool calls before the prompt
- [[adk-system-one-integration-status-2026]] — LiteLLM proxy guardrail hooks backed by decision models (typesafe, decision_model)
- [[safe-personal-rsi-personal-agent-updates-pei-2026]] — risk- and utility-gated admission of prompt updates, with a veto on unauthorized disclosure
