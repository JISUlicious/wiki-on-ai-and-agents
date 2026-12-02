---
title: "AnyModelBot codebase study (modelflare-ai/AnyModelBot @ 59e98aae87, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - anymodelbot-codebase-study-2026-12-01.md
year: 2026
url: https://github.com/modelflare-ai/AnyModelBot
status: complete
importance: medium
tags:
  - 2026
---

# AnyModelBot codebase study (December 2026)

Read on 2026-12-01 from [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) at commit `59e98aae87` (2026-12-01, `package.json` version `0.1.50`). Source files and design docs were read. Nothing was installed, built or run, so this page records what the code says, not how well it works. PRDs under `prd/` were not read in full. Raw notes with file paths: `sources/anymodelbot-codebase-study-2026-12-01.md`.

## Summary

AnyModelBot ("anymodel bot") is a local-first desktop/tray app, CLI and Docker image that runs several personal bots. A bot is a persona, a default model and its memory. It had 5,317 stars and 135 forks at read time (MIT). Its description calls it an open-source alternative to [[grok-bot]], [[openai-dots]] and [[claude-duet]]. The README's comparison table contrasts the vendors' cloud computers and subscriptions with AnyModelBot running on the user's own machine with any model.

The vendor tie-in is architectural. Models are routed through the maker's **Modelflare** service (one key, 70+ models, per-bot budget keys), though official vendor API keys also work. Bot-to-bot handoff works only when both bots use Modelflare models. Code comments and most design docs are in Chinese, and the channels are China-first: WeChat (iLink) and Feishu, plus Telegram, Slack and Discord.

How faithful a clone it is: it imitates the "always-on bot that works in the background and asks only when needed" idea. It does **not** imitate the own cloud computer: bots share the user's real desktop and filesystem, inside a sandbox. Proactivity is user-authored rules plus background tasks. There is no heartbeat and no learned routines.

## Architecture

| Aspect | What the code does |
|---|---|
| **Process model** | A host app (Electron tray, CLI or Docker) plus **one [[deepseek\|DeepSeek]] Harness (DSH) child process per bot**, recycled after 100 sessions because the SDK cannot close sessions. A bundled Go gateway, magpie, carries model traffic. The host keeps all state: tasks, schedule, delivery, budgets, memory and approvals. |
| **Model loop** | **Not in this repo.** DSH (`@deepseek-ai/dsh` 0.2.1-rc.4) runs the loop. The host customises it through a generated YAML patch: a personal-assistant persona instead of DSH's coding persona, shell limits, sandbox runner and about 15 host plugins. Per model it picks the OpenAI Responses, Anthropic Messages or Chat Completions API, falling back to Chat Completions when a request is rejected. |
| **Host ↔ child bridge** | A loopback HTTP server with a bearer token. Plugins call it for asking the user, approvals, memory, collaboration, task reports and computer-use permission. Model credentials stay in the host, and the child's environment is stripped. |
| **Channels** | WeChat (QR login, derived from openclaw-weixin), Feishu (interactive cards with approval buttons), Telegram, Slack, Discord and a loopback web console. A **durable outbox** writes every reply, approval prompt and notice to SQLite before sending, retries with backoff and deduplicates by incoming message ID. |
| **Scheduler / triggers** | The host owns scheduling, not DSH. One timer is set for the earliest due rule and wakes at least every 5 min, plus on system resume or unlock. An optional keep-awake holds from 5 minutes before a due rule, on AC power only. Kinds: once, daily, weekly, every N ≥ 15 min, monthly, cron. Calendar schedules catch up within a 12 h grace window, running only the latest missed occurrence. **Event triggers are stubbed**: the type exists but nothing emits events, so there is no inbox watching. |
| **Sandbox** | Per-bot presets: `workspace-write` (default), `read-only`, `full`. On Linux a `bwrap` shim hides the whole app data directory (DB, channel tokens, gateway keys) behind an empty tmpfs, because DSH's own sandbox limits writes but not reads. If bubblewrap is missing, every command is refused. macOS uses Seatbelt and Windows uses ACLs. |
| **Computer / browser** | **No VM and no cloud computer.** [[computer-use-agent\|Computer use]] drives the user's real desktop through the bundled `cua-driver`, checked by SHA256, or an optional bridge to an installed Codex Computer Use. It needs macOS Accessibility and Screen Recording permission. There is no dedicated browser: web access is fetch plus a search fallback chain (Exa, then Bing, then DuckDuckGo). |
| **Memory / state** | SQLite via `node:sqlite`, plus Markdown memory files. Secrets are protected only by file mode 600; the system keychain is not used. |

## Action gate and approvals

- **Approvals in chat.** Approvals are SQLite rows with a 4-digit code. TTL is 10 min in chat, 12 h for tasks and 1 h for rules, and an expired approval is denied. A reply counts as an answer only if it quotes the prompt, starts with the code, or answers the latest prompt with an option number or y/n. Any other text is ordinary chat.
- **Connected-app gate by verb class.** Reads are allowed. **Delete and send always ask, at every permission level.** Writes ask unless the bot has full access. "Always allow" is bound to a hash of the tool definition. Tools are classified by user override, then catalog, then [[mcp|MCP]] annotations, then verbs in the tool name. `pay`, `purchase` and `transfer` count as send. A tool marked read-only whose name says delete is treated as a delete.
- **Self-approval guard.** Calls to the local management API that come from the DSH child or its tool processes are refused, so the agent cannot approve itself over 127.0.0.1. This check walks `/proc` and works **on Linux only**.
- **Rule runs are restricted.** No computer use, no media, no user-facing ask tools, and at most `workspace-write` even on a full-access bot. Observe-mode runs are read-only. If the host is unreachable, the run fails closed.
- **Defaults lean toward acting.** Computer use runs **without approval by default**; an "ask before input" mode is opt-in. On full access, a delete gate asks before recursive deletes, and its own header says it guards against accidents, not a hostile model.
- **Access control.** The owner is whoever scanned the WeChat QR code, or the first person to DM the bot elsewhere (trust on first use). Strangers get one refusal line per hour and never reach the model.
- **Budgets act as gates.** Defaults: $1 per task, $0.10 per rule run, $3 per rule per month. Background work stops when the bot's budget key drops below 20 %, keeping the rest for chat.

These are the main [[prompt-injection]]-relevant controls. There is no screening agent and no untrusted-content wrapping beyond tool restrictions.

## Proactivity and notification policy

The design doc (`background-tasks-and-proactive.md`, 949 lines) defines five concepts: Task, Rule, Run, Report and Attention. It explicitly rejects Trigger, Ticket and Subscription as separate concepts.

- **Rules** are standing instructions in the user's own words, with a trigger and a mode: `off`, `observe` or `act`. `check` rules make a model run and stay quiet when nothing matters. `remind` rules send fixed text at no cost. After 3 good observe runs a "Needs you" card offers to switch to act, but it never switches on its own. Three failures in a row pause a rule.
- A product decision dated 2026-11-01 flipped the defaults: new rules **act immediately**, and observe mode is opt-in.
- **Background tasks** get their own DSH session and folder, report `progress`, `needs_you`, `done` or `failed`, and keep working when a question has a default answer.
- **Check-backs.** A shell command still running after 30 s moves to the background, and the agent is woken in the same conversation when it ends.
- **Reserved human lane.** At most 2 task slots per bot and 4 in total; chat turns never take a slot.
- **Delivery policy** (`delivery/index.ts`), all deterministic rules:
  - Only results, decisions and failures are pushed; progress never is.
  - Quiet hours default to 22:00–08:00, bypassed if the user wrote in the last 10 min.
  - Messages within 2 minutes are merged into one digest.
  - Daily caps: WeChat 3, Feishu 5 per bot and conversation.
  - WeChat's 24-hour reply window drives reserved proactive sends, a renewal nudge 2 h before the window closes, and a merged "while you were away" message.
- A library of 20 ready-made routines becomes ordinary rules. Trial runs are read-only.

## Memory and learning

- Markdown memory in bot, group and team scopes, with size caps, a secrets filter and a journal. The agent reaches memory only through `remember`/`forget`/`recall` tools; the data directory is invisible to its shell.
- **"About me"** holds user facts shared across bots. Lines the user wrote are locked, and a bot can only propose changes. Addresses and phone numbers need a confirm card, and ID and card numbers are refused. Anything the user deletes goes on a "never re-learn" list.
- A post-turn memory review by a utility model returns add/remove operations ([[memory-consolidation]]). A context steward chooses between a segment switch and in-place [[context-compaction]] at 80 % of the context window.
- Per-conversation memory goes into the first message of a segment, not the system prompt, so all conversations of a bot share one cached prefix.
- User-triggered "save as skill" builds a draft that rewrites corrections into rules ([[agent-skills]]). It must be saved by hand.

## Multi-bot

There is no chief-of-staff bot. Bot-to-bot handoff is **user-initiated and one level deep**: bot A calls `message_bot`, bot B works on it as a background task, and A summarises the result. The host enforces limits: $1, 4 h and 2 redos per handoff, a daily cap, and redaction of text passed between bots. Four packaged "catalog bots" declare their permissions in `bot.json`. Undeclared tools are always refused.

## Gaps vs. vendor products

- No per-bot cloud computer, VM or container; bots share the user's machine.
- No event or inbox triggers, and no email or calendar connector at all. Watching means polling rules every 15 minutes or more.
- No heartbeat, no "work ahead" idle turns, no routines learned by watching.
- No team orchestration.
- The self-approval guard works on Linux only.
- The agent loop is DSH's and was not read. The DSH submodule is empty in a shallow clone.

## Key design choices

- **A wrapper around someone else's harness.** DSH is disposable. All state lives in the host, and every plugin crosses back through one authenticated bridge.
- **Act, and ask only when really needed.** A rule written in the user's own words counts as the mandate to act.
- **Channel economics drive the design.** WeChat's reply window explains the quota and nudge logic.
- **Fixed-price guardrails everywhere**, estimated from Modelflare reference prices.
- **Monetisation is built into the architecture** through Modelflare-only features.

## Concepts & entities

[[always-on-agent]] · [[grok-bot]] · [[openai-dots]] · [[claude-duet]] · [[computer-use-agent]] · [[prompt-injection]] · [[deepseek]] · [[mcp]] · [[openclaw]] · [[context-compaction]] · [[memory-consolidation]] · [[agent-skills]] · [[long-term-memory]] · [[copilotkit-opendots-codebase-study-2026]] · [[suparagent-codebase-study-2026]] · [[hermes-proactive-radar-codebase-study-2026]]

## References

- Repository: https://github.com/modelflare-ai/AnyModelBot @ `59e98aae87` (read 2026-12-01; nothing executed)
- Raw notes: `sources/anymodelbot-codebase-study-2026-12-01.md`
