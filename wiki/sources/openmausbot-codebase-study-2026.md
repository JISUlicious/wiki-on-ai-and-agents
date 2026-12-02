---
title: "OpenMausBot codebase study (milind-soni/OpenMausBot @ 1bb18be, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - openmausbot-codebase-study-2026-12-01.md
year: 2026
url: https://github.com/milind-soni/OpenMausBot
status: complete
importance: medium
tags:
  - 2026
---

# OpenMausBot codebase study (December 2026)

Read on 2026-12-01 from [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) at commit `1bb18be` (merge of PR #8254; package version `0.1.189`). Source headers, types, selected functions and a few topic docs were read. Nothing was installed, built or run, so this page records what the code says, not how well it works. The renderer, mobile apps, enterprise server and evals were not studied. Raw notes with file paths: `sources/openmausbot-codebase-study-2026-12-01.md`.

## Summary

OpenMausBot (formerly "OpenGrokBot") is an open-source [[grok-bot|Grok Bot]] alternative that gives bots a virtual machine to use, created on 2026-08-11, the day Grok Bot launched. Its README also positions it against [[meta-muse|Meta Muse]], [[openai-dots|OpenAI Dots]] and [[manus|Manus]]'s Cue. It is the most popular of the clones studied: 29,543 stars and 4,206 forks at read time.

It imitates Grok Bot's team model faithfully, including a real **Chief of Staff** bot that creates specialists, delegates and retries, departments, group rooms and per-bot computers. Unlike the others, it has **no agent loop of its own for the main engines**. It is a harness and chat UI over the person's own agent CLIs and subscriptions: 31 drivers covering [[claude-code|Claude Code]] (stream-json), [[openai-codex|Codex]] (app-server JSON-RPC), Pi, Meta's Muse Code, about 17 [[acp|ACP]] agents (Grok CLI, Gemini, Hermes, Cline, Cursor, OpenCode …) and OpenAI-chat-compatible APIs (xAI Grok, Meta Muse models, OpenRouter …).

It is not an [[openclaw|OpenClaw]] fork. `NOTICE` credits adapted parts of T3 Code, [[hermes-agent|Hermes Agent]] (background memory and skill review, group-chat capture), Vexa and Cache Tax, plus vendored Cua Driver, scrcpy and others. Scale: ~353k non-test server lines (one 15k-line `server/index.ts`) and ~183k renderer lines.

## Architecture

| Area | What the code does |
|---|---|
| **Process model** | One Node harness server bound to loopback that owns every engine process, wrapped by an Electron desktop app. Also runs headless, under Docker/Podman compose, or as "MausBot Cloud" (one Fly app per customer with an always-on machine; users bring their own Claude or ChatGPT subscription). A phone companion and a WebSocket relay pair phones. |
| **Runtime** | A store-driven runtime where `tick()` is the only place work is admitted or dispatched. A RAM-aware gate estimates ~700 MB per engine before starting another. Turn watchdog, automatic recovery and session rebuild when `--resume` is refused. |
| **Model loop** | Delegated to each engine. A `ProviderAdapter` contract (send, interrupt, respond to permission requests, steer) plus a capabilities object declaring which MCP mounts (computer, browser, email, phone, Composio) each engine can take. |
| **Scheduler / triggers** | `RoutineManager` with one due-timer; schedules `once`, `daily`, `cron`, `interval` and `limit_reset` (fires when an AI usage limit resets). Triggers: schedule, manual, webhook, startup, API, plus Composio app events long-polled from a broker. Bots create triggers themselves via a `trigger` tool and come back later with `check_back` (10 per conversation, 50 per bot, 1 min–90 days). |
| **Cheap pre-checks** | Routines can carry `calendar`, `mail` or `runs` checks that run in plain code each tick; nothing new means no AI turn. The daily brief is one server-built card rendered with no model. Inbox triage uses two small helper models (extract, then reply/important/skip) that cannot act. |
| **Sandbox / computers** | Bot computer kinds: cloud (Boat sandboxes, the project's sponsor), BYO VPS over Docker's SSH transport, local VM (Docker/Podman with all capabilities dropped, Cua Driver inside), the person's own machine, browser-only, or `auto` per turn. On Linux Cloud, a **bot box** wraps each engine in unprivileged bubblewrap: loopback-only network with an egress gate, private PID namespace, only the engine's own sign-in file visible, provider keys swapped for broker tokens, and a self-probe that tries what a hostile bot would. |
| **Browser** | Built-in browser with a public-only SOCKS5 egress gate (from T3 Code); headed Chrome on the cloud computer joins Meet/Teams as a meeting bot; Android phones over USB via scrcpy. |
| **Credentials** | Vault plus 1Password SDK and Bitwarden; credentials requested through cards, never in chat. The Composio project key stays in a Cloudflare Worker broker, out of desktop builds. Claude's MCP config is written to a 0600 temp file because argv is visible to `ps`. |
| **Memory / state** | Per-bot notebook (`MEMORY.md` index plus topic/log/thread docs); messages in Node's built-in SQLite with FTS (CJK-aware); other state in atomically written JSON files; DuckDB for data tools. |
| **Notifications** | Phone push, the daily brief with a 10-minute meeting reminder, and an incidents thread ("Problems to look at") for the Chief. Channels: desktop, web, iOS/Android apps, Slack; no SMS/Twilio, Telegram or WeChat. |

## Approval gate

- Levels `ask`, `edits`, `auto`, `full`, `custom` are mostly **the engine's own permission mode passed through**; OpenMausBot does not decide permissions itself except at Full. The **default is Full access**, following T3 Code.
- `autoVerdict` order: ask-a-person tools are never auto-answered; Full approves everything; sandbox widening is held below Full; **outbound tools are held** by a verb-based guard (send, reply, post, publish, pay, transfer, buy, dial …; a created comment or invoice counts as a send); then saved command and MCP grants, own-file reads, and web search under Auto. Every auto-approval shows a visible chip.
- Claude Code approvals route through `--permission-prompt-tool` to a per-thread Unix-socket broker (15-minute timeout); Codex approvals arrive as app-server requests; ACP permissions fail closed.
- The first screen action on the person's own computer, when they did not pick it, waits on an Allow once / Deny card at every level except Full.
- Routine access can be limited to read-and-draft (Gmail and Calendar reads, reply drafts; everything else refused).
- The Chief's approval level flows down to teammates, capped at what each engine supports.

## Memory hygiene against injection

`SOUL.md` and the memory journal live outside the bot-writable folder so a bot reading untrusted content cannot rewrite its persona or audit trail ([[prompt-injection]]). Persona changes need user confirmation. Team memory is bot-proposed and admin-reviewed. Removed "about me" facts are tombstoned and never re-added. A background "dream" pass reads 2–20 recent chats together for cross-chat learnings ([[memory-consolidation]]), and a skill review is ported from Hermes Agent.

## Gaps vs Grok Bot

- No routines learned by watching the user. "Saved steps" turn the bot's *own* computer-use journals into replayable recipes (max 40 steps, refused for secrets or final actions), not human demonstrations.
- "Sentinel" is an offline, model-free ops health scanner (cost spikes, retry loops, stalls), not a Meta-Muse-style action screener; the closest is the engines' native reviewers plus an isolated `reviewPermission` hook.
- Full access by default leaves safety resting on the outbound guard, consent cards and (on Cloud) the bot box.
- No SMS or phone-number channel for texting a bot.

## Maturity

29,543 stars, 4,206 forks; Apache-2.0 (plus a separately licensed `enterprise/` folder). 2,228 test files under `server/` and fake Claude, Codex and ACP CLIs for driver tests. Nothing was executed for this study.

## Notable quote

> "an audit trail the audited bot can rewrite is not an audit trail" — comment on the memory journal

## Concepts & entities

[[grok-bot]] · [[always-on-agent]] · [[meta-muse]] · [[openai-dots]] · [[claude-duet]] · [[manus]] · [[openclaw]] · [[hermes-agent]] · [[claude-code]] · [[openai-codex]] · [[pi-mono]] · [[cline]] · [[cursor]] · [[opencode]] · [[acp]] · [[mcp]] · [[computer-use-agent]] · [[prompt-injection]] · [[memory-consolidation]] · [[agent-skills]] · [[subagents]] · [[rakazo-codebase-study-2026]] · [[openduet-codebase-study-2026]] · [[kwant-codebase-study-2026]]

## References

- Repository: https://github.com/milind-soni/OpenMausBot @ `1bb18be` (read 2026-12-01; nothing executed)
- Raw notes: `sources/openmausbot-codebase-study-2026-12-01.md`
