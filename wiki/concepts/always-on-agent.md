---
title: Always-on agent
type: concept
created: 2026-12-02
updated: 2026-12-23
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
  - openclaw-automation-index-doc.md
  - hermes-automation-blueprints-doc.md
  - sage-interaction-omni-agentic-delegation-xu-2026.md
  - real-time-interactive-omni-intelligence-shen-2026.md
status: complete
importance: high
tags:
  - 2026
builds-on:
  - [[computer-use-agent]]
---

# Always-on agent

An **always-on agent** (also called a proactive or persistent personal agent) is an agent that keeps running between conversations. It has its own cloud computer, remembers the user, reaches them through channels they already use (an app, Slack, Teams, WhatsApp, voice), and starts work on its own: it checks accounts, follows up, and suggests or takes actions. The user does not prompt each step.

The open-source assistants [[openclaw|OpenClaw]] and [[hermes-agent|Hermes Agent]] made this shape popular in early 2026. Four vendors shipped their own versions between August and November 2026:

| Product | Vendor | Launch | Model |
|---|---|---|---|
| [[grok-bot\|Grok Bot]] | [[xai]] | beta 2026-08-11, 1.0 2026-11-11 | not named |
| [[meta-muse\|Meta Muse]] | [[meta]] | 2026-09-08 | Muse Spark |
| [[openai-dots\|OpenAI dots]] | [[openai]] | 2026-09-29 | [[gpt-6-astra\|GPT-6 Astra]], later GPT-6.1 Terra |
| [[claude-duet\|Claude Duet]] | [[anthropic]] | 2026-10-21 | [[claude-opus-5-5\|Claude Opus 5.5]] |

Open-source clones followed quickly. They are compared in [[always-on-agent-implementations]].

## What each vendor means by "proactive"

The four vendors use the same word for different amounts of initiative:

| Product | Vendor's definition | Cadence | Can it act without asking? |
|---|---|---|---|
| Claude Duet | Morning brief, background checks of connected accounts, notification when a task finishes or needs review | **Every few hours**; the user sets topics and frequency | Low-risk actions yes; send, pay, sign and delete need an approval card |
| OpenAI dots | "Proactive research": background tasks with read-only tools (enforced in code), writing private notes | Not stated | Background work is read-only by construction; actions go through Auto-review |
| Grok Bot | Beta: emerges over time. 1.0: monitors projects, offers to take on work, follows up | Not stated | "Asks before sensitive actions"; no mechanism published |
| Meta Muse | Unprompted suggestions from memory; comes back when something changes or needs approval | Not stated | All outbound traffic passes the Sentinel gate |

In short, proactivity is mostly about **noticing and proposing**. Acting unprompted is restricted everywhere. Dots builds the restriction into the tool set: proactive work has no write tools at all.

## Shared architecture

Despite different branding, the vendor designs and the stronger clones converge on the same parts:

1. **Channels**: app, chat platforms, voice. One thread or context follows the user across them.
2. **Scheduler / coordinator**: wakes the agent on a timer, an event, or a watch condition. It lives outside the model loop.
3. **Model loop in a sandboxed cloud computer**, one per user or per agent.
4. **Separate browser machine** driven by a fixed command set (Duet), or a browser inside the sandbox (dots). Cookies and site code stay away from the model.
5. **Action gate outside the model**:
   - Duet: the auto mode classifier plus a sensitive-information classifier.
   - dots: Auto-review.
   - Muse: Sentinel on network egress.
   - The model cannot switch its own gate off.
6. **Credential isolation**: placeholder tokens and an outside proxy (Duet), a paused model during sign-in (dots), storage the agent cannot read (Muse).
7. **Memory and state outside the sandbox**, so resetting a computer does not wipe what the agent knows.

## The proactive loop

The open-source implementations make the loop explicit. The vendors describe only its ends.

1. **Trigger**: a cron tick, a webhook or mail event, or a watch condition.
2. **Cheap check in code**: no model call yet.
   - [[openduet-codebase-study-2026|OpenDuet]]'s 60-second pulse never calls a model.
   - [[openmausbot-codebase-study-2026|OpenMausBot]] builds its daily brief without one.
   - [[rakazo-codebase-study-2026|Rakazo]]'s watches fire only on change.
3. **Wake the model** only if the check finds something.
4. **Read-only work**: research and drafting, as in dots' proactive research or kwant's reversible-only "work-ahead" turns.
5. **Propose**: an approval card, a suggestion, or an ask-first cron proposal ([[hermes-proactive-radar-codebase-study-2026|Hermes Proactive Radar]]).
6. **Gate and approve**:
   - Approvals bound to a hash of the exact payload (OpenDuet, Radar, [[copilotkit-opendots-codebase-study-2026|CopilotKit/OpenDots]]).
   - Verb classes where send, pay and delete always ask ([[anymodelbot-codebase-study-2026|AnyModelBot]], [[kwant-codebase-study-2026|kwant]]).
   - A judge failure falls back to asking (Rakazo).
7. **Execute**, sometimes through a deterministic handler instead of the model (Radar sends email this way).
8. **Notification policy**: quiet hours, daily caps (OpenDuet: 6 "soon" and 3 "urgent" pushes a day; Radar: 20), merging, and a silence convention (`[SILENT]` in Hermes, `NO_REPLY` in OpenClaw, `[NOTHING]` in kwant).

## Why it matters

- **Attack surface**: an always-on agent reads untrusted content (mail, web, chats) without the user watching, so [[prompt-injection|prompt injection]] is the central risk. Every vendor answers it architecturally, by moving the gate, browser and credentials away from the model, and not only by training.
- **Cost**: background checks consume plan limits (Duet counts them; dots does not count conversations). The clones therefore avoid calling the model when nothing has changed.
- **Approval fatigue**: the clones' own survey names approval fatigue as a shared problem, alongside always-on backends and limited tool use by open models.

## Relation to other concepts

- [[computer-use-agent]]: always-on agents use computer use, usually with the browser split off.
- [[long-term-memory]], [[procedural-memory]]: Grok Bot's routines learned by watching are procedural memory; Duet and Muse keep user memory server-side.
- [[agent-skills]], [[mcp]]: the channels through which these agents reach tools. Grok Bot advertises signing into apps without APIs or MCP.
- [[multi-agent]]: Grok Bot's chief of staff over specialists, and dots' specialist dots.

## Open-source precursors

- [[openclaw|OpenClaw]] used a heartbeat file and now migrates it into ordinary editable cron "Automations" jobs, including a disabled-by-default "Proactive check" (`sources/openclaw-automation-index-doc.md`).
- [[hermes-agent|Hermes Agent]] ships automation blueprints: cron, signed GitHub webhooks and API webhooks, delivered to chat apps, with `[SILENT]` suppressing delivery (`sources/hermes-automation-blueprints-doc.md`).

## References

- [[introducing-claude-duet-anthropic-2026]], [[claude-duet-safety-anthropic-2026]]
- [[introducing-dots-openai-2026]], [[dots-safety-openai-2026]]
- [[introducing-grok-bot-xai-2026]], [[grok-bot-1-0-xai-2026]]
- [[introducing-muse-meta-2026]]
- [[always-on-agent-implementations]]
- [[sage-interaction-omni-agentic-delegation-xu-2026]] — Sage-Interaction: full-duplex audio-video interaction model that emits listen/speak/delegate tokens and hands long tasks to a background agent

## Related 2026 sources

- [[real-time-interactive-omni-intelligence-shen-2026]] — favors a fast foreground loop with slower background reasoning and tools, checking late results against a versioned task state.
