---
title: "Suparagent codebase study (Anil-matcha/suparagent @ 46711ccb80, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - suparagent-codebase-study-2026-12-01.md
year: 2026
url: https://github.com/Anil-matcha/suparagent
status: complete
importance: medium
tags:
  - 2026
---

# Suparagent codebase study (December 2026)

Read on 2026-12-01 from [Anil-matcha/suparagent](https://github.com/Anil-matcha/suparagent) at commit `46711ccb80` (2026-12-01). Source files and a few docs (`README.md`, `AGENTS.md`, `docs/ARCHITECTURE.md`, `desktop-image/README.md`) were read. Nothing was installed, built or run, so this page records what the code says, not how well it works. Frontend components, mobile screens and the test suite were not studied in depth. Raw notes with file paths: `sources/suparagent-codebase-study-2026-12-01.md`.

## Summary

Suparagent is a self-hosted harness for named "AI coworkers". Each one has instructions, memory, routines, an optional isolated computer and an approval gate. It had 7,233 stars and 947 forks at read time (Apache-2.0). The repo description calls it an alternative to [[grok-bot]], [[claude-duet]], [[openai-dots]], [[meta-muse]] and others. It is the project earlier listed as **Open Duet** (Anil-matcha/open-duet). The README still says "Open Duet" in one place and one temp-file prefix is `duet-`, so its closest model is Claude Duet.

The GitHub repo was created in 2023, but its 931-commit history starts on 2026-09-29. The old repo was repurposed and its history replaced. The code is large: about 87k lines of backend Python, 69k lines of tests, 69 Alembic migrations, a Next.js frontend, an Electron desktop app and an Expo mobile app.

How faithful a clone it is: it is the broadest of the clones studied on 2026-12-01. It has named agents, a team lead that delegates, group rooms, routines with webhook and new-mail triggers, a daily "Needs you" card and per-agent computers. It has **no agent loop of its own**. All reasoning is delegated to the user's own [[claude-code|Claude Code]], [[openai-codex|Codex]] or an [[acp|ACP]] CLI.

## Architecture

| Aspect | What the code does |
|---|---|
| **Process model** | FastAPI backend (SQLAlchemy async; SQLite or PostgreSQL) with background `run_every` loops. **One engine CLI process per turn.** Deployment shapes: an Electron desktop app, a self-hosted Docker image, and a hosted service (suparagent.ai) whose relay code is not in the repo. |
| **Model loop** | `provider_adapter.py` defines the engine seam. Engines: `claude` (`claude -p` with `--permission-prompt-tool stdio`, so the CLI asks the app before each tool), `codex` (`codex app-server` over JSON-RPC), and ACP presets ([[cursor]], [[gemini-cli\|Gemini]], OpenCode, Copilot, Kimi and others). OpenAI-compatible, OpenRouter and MuAPI engines are **chat only**, with no tools or approvals. |
| **Turn runner** | `thread_runtime.py`: a 600 s stall watchdog (turns waiting on approval are exempt), a 10 s DB lease heartbeat for liveness, and an optional one-pass review by a "checker" agent. It never resumes or replays an interrupted turn. |
| **Channels** | Web/desktop UI, Slack (Socket Mode, owner linked by a one-time code), Discord, a legacy Telegram path that also receives notifications, and a paired Expo mobile app. Approvals can be answered from chat apps. There is no first-party phone, SMS or WhatsApp. |
| **Scheduler / triggers** | `RoutineScheduler` ticks every 5 s. Triggers: `schedule` (cron, weekdays, interval of 5 min to 7 days, once), `manual`, `webhook` (HMAC secret, max 3 pending), `retry` and `app_event`. App events are Composio Gmail new-mail pushes, debounced 5 min and capped at 12 runs/day. Routines have quiet hours, catch-up windows, retry limits and per-run spend checks. |
| **Sandbox / computer** | Per-agent Docker computers (`--cap-drop ALL`, `no-new-privileges`, CPU/memory/PID limits, network `none` or `bridge`). A desktop image adds TigerVNC, Firefox/Chromium and Playwright, with VNC and CDP on container loopback only. Cloud providers (Boat, boxd, MuAPI) keep their API keys in the backend. An agent with a computer runs its tools there or not at all, never on the host. |
| **Browser control** | Off by default. `browser_*` tools go through a Unix-socket broker in the desktop container. There are also a host headless-Chromium mode with an egress guard and native Mac control (desktop app only). |
| **Memory / state** | A durable event log (events stored before streaming over SSE). Per-agent `MEMORY.md` plus topic notes, with automatic recall inserted into the user message rather than the system prompt so the prompt cache survives. |
| **Credentials** | An encrypted credential store (`TOKEN_ENCRYPTION_KEYS`). Remote MCP endpoints and credentials stay in the backend, and engines see only local aliases. Owner-added MCP servers support OAuth with PKCE. |

## Action gate and approvals

Approval modes: `ask`, `accept_edits`, `approve_for_me` (relies on the engine's own safety reviewer), `plan` and `full_access` (Claude/Codex only, opt-in per agent).

`ThreadApprovalGate` handles each tool request in order:

1. Write a durable approval row.
2. Apply the central `tool_policy` table.
3. Apply any routine "uninterrupted" grant.
4. Apply a saved "always allow" Bash rule.
5. Otherwise show a card and wait (default 300 s).

Supporting layers:

- **One-use permit files.** The computer, Composio and team MCP shims act only after finding and consuming a permit or DB approval. Permits live in an app folder that is never mounted, so an agent cannot write its own. A misconfigured CLI that skipped asking would still be refused.
- **Safety floor.** A never-auto-approve list: deleting root, home or system directories, `mkfs`, force-push, fork bombs, and any command it cannot parse (command substitution, nested shells).
- **Composio writes always need a person's card**, and no saved rule applies to them. Marketplace MCP tools are never auto-allowed.
- **Agents cannot raise their own privileges.** Agent-created routines are saved paused. Team plans cannot carry approval or app settings. Unattended origins (routine, webhook) cannot create agents. Deleting a bot is always a person's card. Text from other agents is fenced as data, which limits [[prompt-injection]] between agents.
- **Audit and undo.** An append-only monthly decision log, and a workspace snapshot before each turn so file changes can be undone.
- **Spend caps.** Paid marketplace calls reserve against per-call, per-run and per-worker monthly limits.

"Sentinel" is **not** a screening agent like Meta Muse's. It is a read-only health scan with no model that groups tool errors, retry loops and repeated denials for the Needs-you card.

## Proactivity and notifications

- The daily **"Needs you" card** in the lead's chat lists pending approvals, failed or missed routines, signed-out engines, repeated faults and, if the lead has access, a read-only inbox and calendar snapshot.
- Deadline reminders for work-board items never start execution.
- Notifications go to an in-app feed with an optional copy to one Telegram chat.
- There is no free-running heartbeat that wakes an agent to look around. A cache "keep-warm" ping (off by default) sends tiny plan-mode turns only to keep subscription prompt caches alive.

## Memory and learning

- After a quiet 1:1 chat, **one model call extracts facts** into `MEMORY.md` as dated "(noticed)" lines. These are written directly but are journaled and can be undone.
- A deterministic, model-free proposer catches "remember that…" phrasing and queues it for Accept or Reject. A nightly tidy-up removes expired entries and contradictions ([[memory-consolidation]]).
- A support-worker track learns "lessons" from the owner's sent Gmail replies. It also has a **shadow mode** that ranks the inbox without touching it and compares its ranking with what the owner actually did. Nothing learned is used until the owner accepts it.
- Agents see only a fixed percentage share of mailbox threads, enforced on every Gmail call.

## Multi-agent

- A lead agent (must run Claude or Codex) delegates through blocking `ask_agent` calls or non-blocking hand-offs. Failed teammate turns are filed to a "Team incidents" thread.
- The lead can propose a team plan, which waits for the person's approval and is applied in one transaction with scoped undo.
- **Rooms** are group chats where one member speaks at a time, each through its own normal approval gate. "Chief of Staff" exists only as a frontend template name. See [[subagents]].

## Gaps vs. vendor products

- No in-house model loop. API engines get no tools, approvals or computers.
- No heartbeat and no routines learned by watching the user. The nearest are review-first lessons and skill drafts.
- Hosted mode is limited: `ask` runs as `dontAsk` (no approval cards), with no computers, team, memory search or connected apps.
- The Composio webhook envelope is marked "assumed, not yet seen in a real delivery".
- Memory edits an agent makes with its own file tools bypass the journal.
- Unresolved provenance: an "OpenBot" import path and an unnamed MIT project adapted in part.

## Key design choices

- **A harness, not an agent.** Bring your own subscription CLI. Suparagent owns durability, approvals, memory, scheduling and isolation around it.
- **Defence in depth on tool calls**: CLI permission prompt, then DB approval, then a one-use permit.
- **Nothing silently resumes**: interrupted turns and routine runs are marked interrupted, never replayed.
- **Review-first learning**, with automatic fact capture as the one exception.
- **Privacy minimisation**: webhook events are reduced to IDs, secrets are redacted, and agents see only part of the mailbox.

## Concepts & entities

[[always-on-agent]] · [[claude-duet]] · [[grok-bot]] · [[openai-dots]] · [[meta-muse]] · [[computer-use-agent]] · [[prompt-injection]] · [[claude-code]] · [[openai-codex]] · [[acp]] · [[mcp]] · [[cursor]] · [[gemini-cli]] · [[subagents]] · [[memory-consolidation]] · [[long-term-memory]] · [[openclaw]] · [[copilotkit-opendots-codebase-study-2026]] · [[anymodelbot-codebase-study-2026]] · [[hermes-proactive-radar-codebase-study-2026]]

## References

- Repository: https://github.com/Anil-matcha/suparagent @ `46711ccb80` (read 2026-12-01; nothing executed)
- Raw notes: `sources/suparagent-codebase-study-2026-12-01.md`
