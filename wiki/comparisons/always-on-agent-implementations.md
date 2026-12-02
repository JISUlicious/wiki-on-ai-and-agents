---
title: Always-on agents — vendor products vs. open-source clones
type: comparison
created: 2026-12-02
updated: 2026-12-02
sources:
  - claude-duet-anthropic-2026.md
  - claude-duet-safety-anthropic-2026.md
  - introducing-dots-openai-2026.md
  - dots-safety-openai-2026.md
  - introducing-grok-bot-xai-2026.md
  - grok-bot-1-0-xai-2026.md
  - introducing-muse-meta-2026.md
  - openduet-codebase-study-2026-12-01.md
  - rakazo-codebase-study-2026-12-01.md
  - openmausbot-codebase-study-2026-12-01.md
  - kwant-codebase-study-2026-12-01.md
  - copilotkit-opendots-codebase-study-2026-12-01.md
  - suparagent-codebase-study-2026-12-01.md
  - anymodelbot-codebase-study-2026-12-01.md
  - hermes-proactive-radar-codebase-study-2026-12-01.md
  - grok-dots-oss-survey-readme.md
  - diggerhq-opendots-readme.md
  - opendots-python-readme.md
  - grok-bot-reconstructed-readme.md
status: complete
importance: high
tags:
  - 2026
---

# Always-on agents: vendor products vs. open-source clones

This page compares four vendor [[always-on-agent|always-on agents]] with eight open-source projects that imitate them. The vendor columns come from launch and safety posts, which describe intent, not verified behavior. The clone columns come from code reads done on 2026-12-01: nothing was run, and stars were counted that day.

## Vendor products

| | [[claude-duet\|Claude Duet]] | [[openai-dots\|OpenAI dots]] | [[grok-bot\|Grok Bot]] | [[meta-muse\|Meta Muse]] |
|---|---|---|---|---|
| Launch | 2026-10-21 (preview) | 2026-09-29 | beta 2026-08-11, 1.0 2026-11-11 | 2026-09-08 |
| Model | [[claude-opus-5-5\|Opus 5.5]] | [[gpt-6-astra\|GPT-6 Astra]], 6.1 Terra | not named | Muse Spark |
| Surfaces | own app (iOS, Android, web) | ChatGPT, Slack, Teams, voice | macOS, iOS, then Slack, Teams, calls | iOS, Android, web, WhatsApp |
| Unit | one agent | many named dots, each with its own computer | team of Bots under a chief of staff | one agent |
| Proactive cadence | every few hours (user-set) | not stated; read-only research | not stated | not stated |
| Browser | separate VM, fixed command set | Chrome on the dot's computer | cloud computer, no API or MCP | inside the Secure VM |
| Action gate | auto mode classifier + sensitive-info classifier, outside the model | Auto-review, outside the dot | not published | Sentinel agent gates all egress |
| Credentials | placeholder + outside proxy; single-use-key form | model paused during sign-in; encrypted service | not published | storage Muse can't read |
| Payments | Link one-time card, Shop Pay | merchant-saved cards, with approval | not published | Link one-time card |
| Hard blocks | trading, moving money, other people's accounts | password changes and transfers handed back | not published | not published |
| Learns by watching | no | no | **yes** (routines) | no |

## Open-source clones

| Project | Imitates | Stars | Loop | Most distinctive mechanism | Main weakness |
|---|---|---|---|---|---|
| [[openmausbot-codebase-study-2026\|OpenMausBot]] | Grok Bot | 29.5k | none; 31 drivers for the user's own CLIs | real chief of staff over up to 40 bots; daily brief built with no model; bubblewrap box with broker tokens | default permission is Full access |
| [[rakazo-codebase-study-2026\|Rakazo]] | Grok Bot | 10.5k | Pi library | LLM approval judge that sees only the owner's words; a judge error falls back to asking; teach-by-demonstration playbooks | chief of staff is only a prompt convention |
| [[suparagent-codebase-study-2026\|Suparagent]] | Claude Duet | 7.2k | user's Claude Code, Codex or ACP CLI | three approval layers (CLI prompt, DB approval, one-use permit file); agents can't raise their own privileges | API engines are chat-only; hosted `ask` runs as `dontAsk` |
| [[copilotkit-opendots-codebase-study-2026\|CopilotKit/OpenDots]] | OpenAI dots | 6.8k | own (OpenAI-compatible only) | approval stores exact arguments and runs once; 100 ms revoke watcher aborts turns | frozen and merged into OpenBot; fixed-interval schedules only |
| [[anymodelbot-codebase-study-2026\|AnyModelBot]] | Grok Bot, dots, Duet | 5.3k | DeepSeek Harness | delete and send always ask; observe→act rules; WeChat-aware delivery caps | computer use drives the real desktop without approval |
| [[kwant-codebase-study-2026\|kwant]] | Grok Bot (team model) | 0.7k | own Rust loop | "Verified" enforced by SQLite triggers; cross-family verifier; "no stays a no" | one container per team; Local mode by default on macOS |
| [[openduet-codebase-study-2026\|OpenDuet]] | Claude Duet | 12 | patched Hermes Agent inside a "fat" effect broker | effect classes, payload-hash-bound approvals, origin trust, a 60 s pulse with no model call, push caps 6/3 a day | Docker, not VMs; almost no adoption |
| [[hermes-proactive-radar-codebase-study-2026\|Hermes Proactive Radar]] | none; a [[hermes-agent]] plugin | 27 | Hermes | single-use HMAC consent tokens bound to a parameter hash; ask-first cron proposals from mined patterns | no sandbox; approved cron jobs run outside its firewall |

Smaller variants, recorded in the README sources only:

- diggerhq/opendots: a coordinator delegates to "topic" workers on cloud computers.
- Shashankss1205/OpenDots: a Python goal-driven runtime with an opt-in heartbeat and confidence-scored events.
- An unofficial reconstruction of the Grok Bot 0.18 macOS app, whose README credits Anysphere.

## What the clones show that the vendors don't

- **Gate placement matters more than gate intelligence.** The strongest clones put plain code between the model and side effects: hashes, verb classes, triggers and permit files. They use an LLM judge, if at all, only as a fallback that fails toward asking. This matches the vendors' choice to run classifiers outside the working model.
- **Proactivity is mostly a cheap code check.** Every serious clone avoids waking the model until something has changed ([[always-on-agent#The proactive loop]]).
- **Learning by watching is still Grok Bot's alone.**
  - Rakazo records demonstrations into fixed playbooks.
  - kwant and Radar mine repeated tasks.
  - OpenMausBot replays the bot's own saved steps.
  - None learns a new workflow from one watched demonstration.
- **Defaults are the weak point.**
  - OpenMausBot defaults to Full access.
  - AnyModelBot's desktop control needs no approval.
  - AnyModelBot made new rules act by default from 2026-11-01.
  - Suparagent's hosted mode skips `ask`.
- **No clone copies Muse's egress gate.** OpenMausBot's loopback-only box comes closest.

## Requirements and shared problems

A Japanese community survey dated 2026-11-07 records the vendor plan requirements:

- Grok Bot needs SuperGrok or Cursor and runs Grok only.
- dots needs ChatGPT Pro or Business Premium.
- Duet needs Pro, Max or Ultra, is US-only with a waitlist, and runs Opus 5.5.

The same survey lists problems the clones share: the backend must stay running, users tire of approvals, open models have limited tool use, and installers are unsigned (`sources/grok-dots-oss-survey-readme.md`).

## References

- Vendors: [[introducing-claude-duet-anthropic-2026]], [[claude-duet-safety-anthropic-2026]], [[introducing-dots-openai-2026]], [[dots-safety-openai-2026]], [[introducing-grok-bot-xai-2026]], [[grok-bot-1-0-xai-2026]], [[introducing-muse-meta-2026]]
- Clones: [[openduet-codebase-study-2026]], [[rakazo-codebase-study-2026]], [[openmausbot-codebase-study-2026]], [[kwant-codebase-study-2026]], [[copilotkit-opendots-codebase-study-2026]], [[suparagent-codebase-study-2026]], [[anymodelbot-codebase-study-2026]], [[hermes-proactive-radar-codebase-study-2026]]
