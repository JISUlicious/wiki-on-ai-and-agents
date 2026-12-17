---
title: Claude Code
type: entity
created: 2026-05-14
updated: 2026-12-17
sources:
  - claude-code.md
  - comparison.md
  - claude-code-dynamic-workflows-2026.md
  - claude-code-dynamic-workflows-harness-2026.md
  - claude-effort-and-ultracode-docs-2026.md
  - anthropic-threat-intelligence-report-september-2026.md
  - claude-code-changelog-2026-10-06.md
  - neuron-explorer-lyramakesmusic-2026.md
  - terminal-mac-govijr-github.md
  - claude-code-public-surface-study-2026-11-18.md
  - harnesstax-coding-agent-harness-cost-pan-2026.md
  - freehand-bitter-lesson-agent-harnesses-zeng-2026.md
  - singularity-bench-agents-build-agents-zhou-2026.md
  - computewise-gpu-waste-research-agents-pakhomov-2026.md
  - mini-frontier-lab-zhu-2026.md
  - anthropics-claude-plugins-official-repo-2026.md
  - anthropics-claude-code-playground-repo-2026.md
family: agent-product
parameters: "n/a (powered by Claude)"
release_date: 2025-02-24
status: complete
importance: high
tags:
  - product
---

# Claude Code

Claude Code is [[anthropic|Anthropic]]'s official terminal-based coding agent. Originally distributed as the `@anthropic-ai/claude-code` npm package; as of 2026-11 the docs recommend a native, self-updating binary and the repo README marks npm installation as deprecated ([[claude-code-public-surface-study-2026]]). Powered by [[claude|Claude]] models (Opus / Sonnet / Haiku). The CLI maintaining this very wiki is Claude Code.

## Release and feature timeline

From the CHANGELOG plus npm publish dates; see [[claude-code-changelog-2026]].

| Date | Version | Milestone |
|---|---|---|
| **2025-02-24** | 0.2.x | First public release (research preview), the first npm publish |
| 2025-05-22 | 1.0.0 | 1.0 |
| 2025-06-30 | 1.0.38 | **Hooks** released |
| 2025-07-24 | 1.0.60 | **Custom [[subagents]]** (`/agents`) |
| 2025-10-09 | 2.0.12 | **Plugins** and marketplaces |
| 2025-10-16 | 2.0.20 | **[[agent-skills\|Skills]]** |
| 2026-03-06 | 2.1.71 | **`/loop`**: recurring prompts |
| 2026-05-11 | 2.1.139 | **`/goal`**: completion condition checked by an evaluator |
| 2026-05-28 | — | [[dynamic-workflows]] announced |
| 2026-10-01 | 2.1.287 | **[[claude-code-mods\|Mods]]** |

> [!success] Resolved: release date
> **Resolved 2026-10-06:** `release_date` was `2024-02-29`, which was wrong. The first npm publish (2025-02-24) confirms the February 2025 research-preview release.

## Architecture (per the 2026 sourcemap-snapshot writeup)

- **TypeScript / React-Ink TUI**.
- **~5,000-line REPL orchestrator** (`REPL.tsx`, 5,005 lines; `main.tsx` is the 4,683-line entry), **~1,700-line turn state machine** (`query.ts`).
- **~40 built-in tools** with a unified Zod-schema contract: Bash, Read, Edit, Write, Glob, Grep, Task (sub-agent dispatch), MCP, WebFetch, WebSearch, NotebookEdit, AskUserQuestion, ExitPlanMode, and more.
- **Sub-agents are first-class** via the `Task` tool; built-in subagent types include Explore, Plan, code-reviewer, claude-code-guide, etc. Subagents can run in worktree-isolated or remote-isolated modes.
- **Memory subsystem**: per-project file-based memory at `~/.claude/projects/{slug}/memory/`, with a background "auto-dream" consolidator that periodically distills memory into compact reusable forms.
- **Permissions system**: layered. Rules + classifier + plan-mode + hooks. Separates *whether* a call is allowed from *what runtime capabilities* it has.
- **Sandbox**: OS-level via `@anthropic-ai/sandbox-runtime` adapter (FS/network rules).
- **MCP**: first-class. Tools can be deferred and loaded on demand via `ToolSearch`.
- **Hooks**: pre-tool, post-tool, on-stop, on-error. Configurable in `settings.json`.
- **CLAUDE.md**: nested in project tree, auto-loaded at startup, holds domain-specific schema (the wiki you are reading lives in such a CLAUDE.md ecosystem).

> [!warning] Contradiction
> The bullets above come from the source-map writeup of a March 2026 snapshot, ingested into this wiki in May 2026 ([[claude-code-agent-doc-2026]]). The official docs read on 2026-11-18 ([[claude-code-public-surface-study-2026]]) differ on several points:
> - **Tools.** Above: "~40 built-in tools … Task (sub-agent dispatch) … Glob, Grep". Docs: `tools-reference` lists 45 current tools. `Task` was renamed `Agent` in v2.1.63, and Glob and Grep are absent by default on macOS, Linux and WSL, where search goes through Bash running embedded `bfs`/`ugrep`.
> - **Memory.** Above: a background "auto-dream" consolidator. Docs: auto memory is a `MEMORY.md` index (first 200 lines or 25KB loaded) plus typed topic files (`user`, `feedback`, `project`, `reference`). No consolidator is documented.
> - **Hooks.** Above: "pre-tool, post-tool, on-stop, on-error". Docs: 33 events and 5 handler types (`command`, `http`, `mcp_tool`, `prompt`, `agent`). The May source itself listed 27.
> - **Sub-agents.** Docs: built-ins are Explore, Plan and general-purpose. Subagents can nest up to 3 layers by default, with up to 20 running at once, and forks inherit the full conversation.
> - **Sandbox.** The `@anthropic-ai/sandbox-runtime` claim is confirmed by the docs. The sandbox is off by default, covers shell commands only, and uses Seatbelt (macOS) or bubblewrap + socat (Linux/WSL2). Native Windows runs unsandboxed.

## Documented surface (2026-11-18)

From the official docs and the public repo at `52dd3a1` (CHANGELOG 2.1.327). The implementation is closed, and nothing here was verified by running it. Details are in [[claude-code-public-surface-study-2026]].

- **Surfaces**: CLI, Desktop, VS Code, JetBrains, Web (cloud VMs), Mobile, Slack and Claude Tag, GitHub Actions, GitLab CI. Execution is Local, Cloud or Remote Control. The Agent SDK (Python/TS) runs the same loop.
- **Loop**: it ends on a response with no tool calls. Optional `maxTurns`/`maxBudgetUsd` caps. Read-only tools run concurrently; state-changing tools run sequentially.
- **Permissions**: the modes are `default` ("Manual"), `acceptEdits`, `plan`, `auto`, `dontAsk` and `bypassPermissions`. **Auto is the built-in starting mode for interactive sessions from v2.1.283.** Its classifier defaults to Sonnet 5 and can run server-side. Rules are evaluated deny, then ask, then allow.
- **Compaction**: triggers at the model's limit by default (about 967K tokens on native-1M models), adjustable with `/autocompact`. Afterwards it re-injects CLAUDE.md, auto memory, skill descriptions and the plan, and re-reads 5 recent files.
- **`/goal`**: documented as a wrapper around a session-scoped prompt-based Stop hook. A small fast model judges the condition from the transcript after each turn.
- **No ACP** in the docs index.
- **Repo**: plugin sources moved to `anthropics/claude-plugins-official`. `mods/` publishes six built-in mods. `.devcontainer/init-firewall.sh` is a default-deny iptables/ipset egress allowlist.

## Dynamic workflows (2026)

As of May–June 2026, Claude Code can **write and orchestrate its own multi-agent harness on the fly** via [[dynamic-workflows]]: Claude authors a JavaScript orchestration script that spawns tens-to-hundreds of parallel subagents (reusing the `Task`-tool subagent + worktree machinery above), executed by a background runtime while the session stays responsive. Enabled by [[claude-opus-4-8|Claude Opus 4.8]]; surfaced via the [[ultracode]] setting in the `/effort` menu (which pairs `xhigh` [[reasoning-effort|effort]] with standing workflow-launch permission) and composable with `/loop` and `/goal`. (Distinct from the unofficial community [[ultrawork]] trend.) See the [[claude-code-dynamic-workflows-2026|announcement]] and [[claude-code-dynamic-workflows-harness-2026|engineering deep-dive]]. This makes the self-authored harness a first-class Claude Code capability — the [[code-as-harness]] thesis applied to Claude Code itself.

## In the cross-agent landscape

- Distinguished by **scale** (~40 tools, first-class sub-agents, layered permissions, OS-level sandbox) — most other documented agents are simpler.
- **Compatible with the broader SKILL.md ecosystem**: pi-mono, opencode, Hermes, and OpenClaw all walk the same skill directories that Claude Code does, treating SKILL.md as a de-facto interop format.
- Source code was leaked via npm sourcemap in March 2026 and was mirrored locally for the writeup.

## In misuse reporting (2026)

Anthropic's September 2026 [[anthropic-threat-intelligence-report-september-2026|threat report]] names Claude Code in several cases. A Yemen-based cell used it "in place of human software engineers" to write guidance, navigation and control software for a guided rocket. A Russia-based group used it to write and test code for an autonomous FPV drone swarm, saving directly into their project files. On the distillation side, the report says DeepSeek recognized Claude Code users by their request strings and relayed their requests to Claude Opus. See [[ai-enabled-cyber-operations]] and [[illicit-distillation]].

> [!note] Update 2026-10-02
> - **Mods.** Beyond the `settings.json` hooks described above, Claude Code now supports [[claude-code-mods|mods]] (v2.1.287): in-process hook modules shipped as plugins, which can rewrite events and draw UI. Several built-in features are themselves mods.
> - **Tool count.** This page cites "~40 built-in tools" from a source-map writeup. Anthropic's own [[seeing-like-an-agent-shihipar-2026|Seeing like an agent]] (April 2026) says "~20 tools". The difference is probably counting method or date; neither source gives a list.
> - **Prompt size.** Anthropic reports cutting over 80% of the system prompt for Claude 5-generation models ([[new-rules-of-context-engineering-claude-5-shihipar-2026]]). The harness is built around prefix caching ([[lessons-from-building-claude-code-prompt-caching-is-everything-shihipar-2026]]).

## References

- [[claude-code-public-surface-study-2026]] — official docs and public repo as of 2026-11-18
- [[claude-code-agent-doc-2026]]
- [[cross-agent-comparison-doc-2026]]
- [[claude-code-dynamic-workflows-2026]] — dynamic workflows announcement
- [[claude-code-dynamic-workflows-harness-2026]] — dynamic workflows engineering deep-dive

## Related 2026 sources

- [[claude-code-plugins]] — how plugins and marketplaces package skills, commands, subagents, hooks and MCP servers; Anthropic's public repositories as of 2026-12-17: [[anthropics-claude-plugins-official-repo-2026]], [[anthropics-knowledge-work-plugins-repo-2026]], [[anthropics-skills-repo-2026]], [[anthropics-claude-code-playground-repo-2026]] (mostly placeholders beyond three mods)
- [[ai-native-sdlc]] — the lifecycle claim this tool anchors, and where the industry narrative meets the wiki's controlled measurements
- [[flash-moe-ssd-expert-streaming-woods-2026]] — a 24-hour *autoresearch* build: ~90 propose-run-read experiments, generating the Objective-C and Metal for an SSD expert-streaming engine that runs a 397B MoE on a 48 GB laptop. Also a caution — the loop's claim that 2-bit was "indistinguishable from 4-bit" was not backed by a described evaluation, and the 2-bit build broke tool calling
- **Plugin evals shipped** (product news, AI Agents Weekly 2026-09-12) — `claude plugin eval` runs a plugin's cases with and without the plugin; its use is documented on [[building-an-ai-native-sdlc-plugin]].
- [[building-with-claude-sonnet-5-5-osmani-2026]] — Osmani's Sonnet 5.5 launch guide: spec sheet, pricing, six breaking migration changes from Sonnet 5
- [[getting-the-most-out-of-opus-5-5-osmani-2026]] — Osmani on prompting Opus 5.5: define done, drop "think hard", stop rules in CLAUDE.md, subagents
- [[what-a-task-costs-on-opus-5-5-osmani-2026]] — Worked cost model for an agentic Claude Code task on Opus 5.5; what the "40% cheaper" claim actually means
- [[new-rules-of-context-engineering-claude-5-shihipar-2026]] — Shihipar: Anthropic cut 80%+ of Claude Code's system prompt for Claude 5 models with no measured loss
- [[getting-started-with-claude-code-mods-osmani-2026]] — Osmani's tutorial on Claude Code mods: in-process JS/TS hook modules shipped as plugins
- [[using-claude-code-spending-your-effort-shihipar-2026]] — Shihipar: on Terminal-Bench 3.0, more effort buys verification and edge-case testing, not better approaches
- [[lessons-from-building-claude-code-how-we-use-skills-shihipar-2026]] — Anthropic's internal skill practice: categories, gotchas sections, trigger-style descriptions, on-demand hooks
- [[lessons-from-building-claude-code-prompt-caching-is-everything-shihipar-2026]] — How Claude Code is built around prefix caching: static-first layout, no mid-session swaps, cache-safe compaction
- [[how-we-made-claude-ai-3x-faster-wang-2026]] — Anthropic case study: a Claude-driven two-week sprint made claude.ai ~3x faster using measurable proxies
- [[automating-eval-design-and-hillclimbing-martin-2026]] — Lance Martin on eval design and overfit-safe hill-climbing with the claude-api skill
- [[seeing-like-an-agent-shihipar-2026]] — Claude Code tool-design lessons: structured tools where the harness parses output, grep over RAG, fewer tools
- [[unreasonable-effectiveness-of-html-shihipar-2026]] — Shihipar's opinion piece: HTML rather than Markdown for agent output meant for humans
- [[claude-code-mods]] — Claude Code mods: in-process, stateful hook modules shipped as plugins (Oct 2026)
- [[terminal-mac-govijr-github]] — a third-party plugin marketplace in one GitHub repo (`/plugin install terminal-mac --marketplace govijr/terminal-mac`) bundling an MCP server and a skill for driving a separate macOS VM
- [[claude-dev]] — claude.dev, Anthropic's developer blog; hub of the posts ingested from it
- [[claude-opus-5-5]] — Claude Opus 5.5 (Sep 2026): cheaper tokens and cache reads, default effort medium
- [[claude-sonnet-5-5]] — Claude Sonnet 5.5 (2026-09-28): 1M context, same prices as Sonnet 5, stricter thinking semantics
- [[harnesstax-coding-agent-harness-cost-pan-2026]] — HarnessTax: 8 models × Claude Code / Codex CLI / Pi; harness barely moves success but changes cost up to 5.1×, mostly from re-sent context
- [[freehand-bitter-lesson-agent-harnesses-zeng-2026]] — Freehand: shell + self-managed memory + a meter beats first-party harnesses in all 11 settings (+5.1 pp at 45% lower cost)
- [[singularity-bench-agents-build-agents-zhou-2026]] — Singularity-Bench: six open-ended agent-building tasks; Opus 5.5 + Claude Code reaches index 1.25 vs. human references; red-team of grader attacks
- [[computewise-gpu-waste-research-agents-pakhomov-2026]] — ComputeWise: research agents spend only 52% of held GPU time on needed work; one run in four takes ≥2× the reference schedule
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch

## Lineage sources

- [[claude-code-changelog-2026]] — dated feature timeline: hooks 2025-06-30, subagents 2025-07-24, plugins 2025-10-09, skills 2025-10-16, /loop 2026-03-06, /goal 2026-05-11, mods 2026-10-01
- [[subagents]] — subagents
- [[claude-code-mods-docs-2026]] — official mods docs: about 40 events, the $ API, the security model, built-in mods (v2.1.287, 2026-10-01)
- [[neuron-explorer-lyramakesmusic-2026]] — the `claude` CLI embedded as an in-app research agent over an MCP server (with a home-folder shell); the research log was co-written with a coding agent

## Origins

The team describes an API experiment with "no master plan" in [[claude-code-latent-space-2025]]. Its first changelog mention of [[mcp|MCP]] is 0.2.31 (2025-03-05). No first-party statement found credits ReAct, SWE-agent, [[aider|Aider]] or Cursor. See [[context-and-tools-influence-evidence]].

On dropping RAG, see [[cherny-agentic-search-statements]].
