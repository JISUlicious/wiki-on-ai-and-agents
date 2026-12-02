---
title: "CopilotKit OpenDots codebase study (CopilotKit/OpenDots @ 521c8ce717, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - copilotkit-opendots-codebase-study-2026-12-01.md
  - copilotkit-opendots-readme.md
year: 2026
url: https://github.com/CopilotKit/OpenDots
status: complete
importance: medium
tags:
  - 2026
---

# CopilotKit OpenDots codebase study (December 2026)

Read on 2026-12-01 from [CopilotKit/OpenDots](https://github.com/CopilotKit/OpenDots) at commit `521c8ce717` (2026-11-30, `package.json` version `0.1.0`). Source files and README/docs excerpts were read. Nothing was installed, built or run, so this page records what the code says, not how well it works. Raw notes with file paths: `sources/copilotkit-opendots-codebase-study-2026-12-01.md`; README as ingested: `sources/copilotkit-opendots-readme.md`.

## Summary

OpenDots is CopilotKit's self-hosted, single-owner template for an [[always-on-agent]] in the style of [[openai-dots]]. The repo was created on 2026-09-29, the same day OpenAI announced Dots, and had 6,831 stars and 1,001 forks at read time (MIT, TypeScript). A **Dot** is one specialist agent with a name, role instructions, model and permissions. A **Space** holds Markdown pages, and each conversation is a CopilotKit Intelligence thread bound to one Dot. Users reach Dots through web chat, Slack and in-browser voice calls. Each Dot can also have its own persistent computer.

The README now says the project is **no longer maintained**: it has been merged into CopilotKit's OpenBot as a "skin". This page therefore describes a frozen snapshot. Even before the merge the repo depended on OpenBot for its per-Dot computers.

How faithful a clone it is: it copies the Dots surface (named specialist coworkers, text plus calls plus Slack, an own computer per Dot). It lacks most of the proactive machinery. The README admits schedules are "recurring instructions, not a complete goal or event-trigger system", and multi-Dot delegation is listed as future work.

## Architecture

| Aspect | What the code does |
|---|---|
| **Process model** | One Node 24 process: a Hono server on `127.0.0.1:4310` serves the React SPA, `/api/*` app routes and the `/api/copilotkit/*` runtime. Docker Compose adds an optional read-only browser service and the OpenBot computer supervisor. |
| **Model loop** | `DotAgent` extends the AG-UI `AbstractAgent`. Inside it, TanStack AI `chat()` runs the tool loop, capped at 5 iterations (10 with Composio or learned skills), 2,200 completion tokens and a 90 s turn limit. Backend: **OpenAI-compatible chat completions only**. There is no Anthropic SDK and no [[claude-code]] or [[openai-codex]] backend. |
| **Channels** | Web chat (AG-UI), Slack via `@copilotkit/channels` (allowlisted user IDs map to the owner), and browser WebRTC voice to the OpenAI Realtime API. The realtime model delegates real work through one `ask_compute` tool, capped at 6 compute turns per call. There is no phone, SMS or email channel. |
| **Scheduler / triggers** | Fixed-interval tasks only (60 s to 1 year), each bound to a conversation. A `Runner` ticks every 1 s, runs one task at a time globally and claims work with a lease in a `BEGIN IMMEDIATE` transaction. There is no cron syntax, no event trigger, no inbox watching and no heartbeat. |
| **Sandbox / computer** | One persistent container per Dot from OpenBot's supervisor, pinned to an exact git SHA. Containers run with `cap_drop: ALL` and `no-new-privileges`, with optional gVisor. A build-time patch gives each computer an HMAC-derived token instead of the master token, and the build fails closed if the upstream line changed. |
| **Browser control** | Through the computer: `navigate`, `read`, `snapshot`, `screenshot`, and `click`/`type` addressed by element ref plus snapshot id. There is also a separate read-only public-page Playwright service with JavaScript disabled and private addresses blocked. |
| **Memory / state** | Local SQLite (`node:sqlite`) holds settings, tasks, memories, pages, permissions, audit and MCP approvals. **All conversation messages live in CopilotKit Intelligence** (hosted or local Docker evaluation), which the app requires. |
| **Credentials** | Infrastructure secrets are scrubbed from computer responses. MCP bearer tokens are stored as plaintext SQLite columns. Composio handles OAuth for Gmail, Calendar and similar apps. |

## Action gate and approvals

- **Layered permission flags.** Global flags (paused, research, memory, apps) sit above per-Dot flags, a Composio toolkit allowlist and Space grants. Computer access has its own per-Dot flags (`enabled`, `browser`, `files`, `shell`), all off by default.
- **Live revocation.** A `check()` closure polled every 100 ms aborts a running turn when pause or any permission changes. Computer actions are re-checked every 50 ms. Revoking a permission also marks running tasks `interrupted` in the same transaction.
- **MCP approval binds stored arguments.** A tool without `readOnlyHint` gets `requiresApproval`. When the agent calls such a tool, an approval row is saved with the **exact arguments**. The model must then raise a human-in-the-loop card, and the owner's approval runs the stored arguments, not new ones from the client. Approvals expire after 60 minutes and allow one execution each.
- **No approval path in the background.** Slack and headless turns have no approval tools, so gated tools return `unavailable` there.
- **Composio is not gated in code.** Composio actions run directly. Only the system prompt tells the Dot not to send messages or buy anything without authorization.
- Human takeover of a computer is an explicit control state. `human_*` input actions are owner-only, and every computer action is written to an audit table.

This is the main [[prompt-injection]] defence alongside prompt framing: pages, tool output, memories and transcripts are all labelled untrusted data, and client `system`/`developer` messages are stripped.

## Proactivity and notifications

- Scheduled prompts are injected as user messages into the original conversation. Background turns call the app's own runtime over HTTP, so every surface ends in the same `DotAgent.run`.
- **No automatic retry of side-effectful runs.** An expired lease marks the run `interrupted`, and the UI offers "Retry after review".
- The only automatic follow-up turn is a voice "call receipt" written into the thread after a call ends.
- No notification policy beyond posting into the thread or Slack: no quiet hours, digests or daily caps.

## Memory and learning

- Memory is a list of owner-entered preference strings. All of them are injected into the system prompt as JSON. No agent tool writes memory, and there is no retrieval.
- "Automatic Learning" is a closed CopilotKit Intelligence feature. The repo only routes conversation evidence to a per-Dot container and loads skills that a human has reviewed and published (compare [[agent-skills]]).

## Gaps vs. OpenAI Dots

- No coordination between Dots: no chief of staff, no Dot-to-Dot messages, no group threads. Slack routes to one fixed Dot.
- No event triggers, inbox watching, heartbeat or learned routines. Only one scheduled run executes at a time across the whole install.
- Single model API (OpenAI-compatible); not fully self-hostable without CopilotKit's Intelligence service.
- [[mcp|MCP]] supports Streamable HTTP only, without OAuth, and its tokens are unencrypted.
- No screening agent; safety is flags, human approval and prompt text.
- The README says Slack and spoken compute delegation still need live verification. The repo is deprecated in favour of OpenBot.

## Key design choices

- A thin template over a vendor platform (CopilotKit runtime, Intelligence, OpenBot computers) rather than a standalone agent.
- One loop for every surface: web, Slack, schedules and voice all go through `DotAgent`.
- Revocation acts mid-turn, not only at the next turn.
- A small, bounded agent (5–10 iterations, 90 s) meant for short assistant tasks, not long autonomy.

## Concepts & entities

[[always-on-agent]] · [[openai-dots]] · [[claude-duet]] · [[grok-bot]] · [[computer-use-agent]] · [[prompt-injection]] · [[indirect-prompt-injection]] · [[mcp]] · [[agent-skills]] · [[openai]] · [[suparagent-codebase-study-2026]] · [[anymodelbot-codebase-study-2026]] · [[hermes-proactive-radar-codebase-study-2026]] · [[openclaw-codebase-study-2026]]

## References

- Repository: https://github.com/CopilotKit/OpenDots @ `521c8ce717` (read 2026-12-01; nothing executed)
- Raw notes: `sources/copilotkit-opendots-codebase-study-2026-12-01.md`
- README: `sources/copilotkit-opendots-readme.md`
