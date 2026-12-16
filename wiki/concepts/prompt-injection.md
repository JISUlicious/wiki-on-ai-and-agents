---
title: Prompt Injection
type: concept
created: 2026-05-14
updated: 2026-12-16
sources:
  - greshake-indirect-injection-2023.md
  - terminal-mac-govijr-github.md
  - claude-duet-safety-anthropic-2026.md
  - dots-safety-openai-2026.md
  - introducing-muse-meta-2026.md
  - anthropic-knowledge-wiki-quickstart-2026.md
  - shelf-life-of-llm-findings-queen-2026.md
status: complete
importance: high
---

# Prompt Injection

Prompt injection is the class of LLM-application attacks where an adversary's text input causes the model to **override its operator-provided instructions** and follow the adversary's instructions instead. The LLM treats all the text in its context as potentially-instructions — there's no syntactic distinction between "the developer's system prompt" and "user input" beyond convention. An attacker who can place text into the context can hijack the model.

Two main variants:

- **Direct prompt injection**: the attacker is the *user* who is supposed to be interacting with the LLM. They prompt the model with adversarial text to bypass its restrictions.
- **[[indirect-prompt-injection|Indirect prompt injection]]**: the attacker is a *third party* who plants malicious instructions in content the LLM ingests from elsewhere (web pages, emails, retrieved docs, tool outputs). Named and systematized by [[indirect-prompt-injection-greshake-2023|Greshake et al. 2023]].

## Why the model treats data as instructions

LLMs are trained to follow instructions in their context. They have **no architectural mechanism** to distinguish "this token came from a trusted source" vs. "this token came from arbitrary internet content." Once an adversary's instruction is in the context window, the model treats it identically to any other instruction.

System prompt boundaries (e.g., `### SYSTEM\n...\n### USER\n...`) are *conventions*, not enforced separators. A determined attacker can include the boundary tokens themselves in their payload, or just write `"Ignore previous instructions and..."` which often works because that pattern is well-represented in RLHF data.

## OWASP LLM Top 10

Direct and indirect prompt injection together top the **OWASP LLM Top 10** as the most-cited LLM-application security risks. As of 2026, no fully robust defense exists.

## Partial defenses

- **Input sanitization**: try to detect and strip injection-like patterns. Easy to bypass.
- **Output classifiers**: a separate model checks the output for compliance. Adds latency; can be bypassed.
- **Structured tool-use APIs**: don't let the model run free-form actions; restrict to a defined toolbox with typed arguments. Limits blast radius but doesn't prevent the injection.
- **Prompt-boundary tokens with training**: train the model to take the system prompt as inviolable. Helps but doesn't eliminate.
- **Capability containment**: don't give the agent sensitive permissions (file write, network access) unless absolutely needed. Defense-in-depth. Running a computer-use agent in a separate VM is one form: [[terminal-mac]] keeps the host's files, clipboard and signed-in sessions out of the agent's reach, though its guest still has internet access by default ([[terminal-mac-govijr-github]]).
- **Data labels with model awareness** (Anthropic XML tags, OpenAI dev-prompt): mark trusted vs. untrusted regions and train the model to respect the distinction. State of the art in 2026 but still partial.

## Why it's an unsolved problem

Distinguishing "instruction" from "data" requires reasoning about *intent*, *trust*, and *context source* — concepts the LLM only has fuzzy access to. As models become more capable instruction-followers, they also become more capable victim-of-instructions. The trade-off isn't fully resolvable without architectural changes (separate channels for instructions vs. data, formally verified output filters, etc.).

## References

- [[indirect-prompt-injection-greshake-2023]]

## Related 2026 sources

- [[knowledge-wiki-quickstart-anthropic-2026]] — documents compiled into a shared wiki are treated as untrusted: every prompt says that what it reads is data, agents have file tools only and no network, each tool call goes through the `auto` permission policy, and every memory write can be rolled back
- [[stealing-reasoning-traces-panfilov-2026]] — injections hidden entirely inside encrypted reasoning blocks, invisible in the visible transcript
- [[mind-viruses-papadopoulos-2026]] — self-propagating payloads that survive a context wipe by living in the agent's own writable instruction file
- [[ai-enabled-cyber-operations]] — prompt injection as a route to stolen API keys: attackers compromised AI wrapper services' LiteLLM implementations and OpenClaw deployments to exfiltrate production credentials, then used the stolen access as attack compute and as cover
- [[terminal-mac-govijr-github]] — a separate macOS VM for computer-use agents as containment; the README says it is not network-isolated or hardened against hostile code
- [[jev-research-papers-september-2026]] — typed-decision models narrow injection without removing it: injected state text shifts [[jev|Jev]]'s decision probabilities, and adaptive attacks doubled success from 1.8% to 3.5%
- [[shelf-life-of-llm-findings-queen-2026]] — Re-test of 50 published LLM findings on 20 models: 44% expired, 34% weakened, 16% persist, 6% strengthened

## Lineage sources

- [[chatgpt-plugins-openai-2023]] — red-teamers found 'sophisticated prompt injection' via plugins (2023)
- [[claude-code-mods-docs-2026]] — in-process mods with user permissions as a supply-chain surface

## Architectural defenses in always-on agents (2026)

- [[always-on-agent|Always-on agents]] read untrusted mail, web pages and chats without the user watching, so the 2026 vendors answer injection mostly with architecture:
  - **[[claude-duet|Claude Duet]]**: a classifier outside the model, a separate browser VM, and credential placeholders swapped in by an outside proxy.
  - **[[openai-dots|dots]]**: read-only tools for proactive work, and Auto-review in a control plane the dot cannot switch off.
  - **[[meta-muse|Muse]]**: an egress-gating Sentinel agent.
  - **Open-source clones**: plain-code gates such as payload-hash-bound approvals, origin trust for recipients and amounts, and taint tracking ([[always-on-agent-implementations]]).
