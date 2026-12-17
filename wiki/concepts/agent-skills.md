---
title: Agent Skills (Anthropic)
type: concept
created: 2026-05-16
updated: 2026-12-17
sources:
  - anthropic-agent-skills-2025.md
  - anthropic-engineering-skills-2025.md
  - agentskills-io-spec-2025.md
  - openai-codex-skills-2025.md
  - agent-skills-survey-xu-2026.md
  - terminal-mac-govijr-github.md
  - skillsbench-li-2026.md
  - anthropics-skills-repo-2026.md
status: complete
importance: high
tags:
  - 2025
---

# Agent Skills (Anthropic)

**Agent Skills** are [[anthropic|Anthropic]]'s architecture for packaging and distributing specialized capabilities for [[claude|Claude]] as portable, composable, versioned bundles of instructions, scripts, and resources. Announced October 16, 2025 and published as an open standard at **agentskills.io** in December 2025, a Skill is a directory whose entry point is a [[skill-md-format|SKILL.md]] file — YAML frontmatter (minimally `name` and `description`) plus a markdown body of workflow instructions, with optional executable code, templates, and reference files referenced from the body.

## Three-level progressive disclosure

The defining architectural choice. Context is loaded lazily across three levels so that a Claude instance can have thousands of skills installed without paying the context-window cost up front.

- **Level 1 — Metadata in system prompt**: at startup, only `name` + `description` of each installed skill is preloaded into Claude's system prompt. This is what Claude uses during planning to decide *whether* a skill applies.
- **Level 2 — Body loaded on demand**: once Claude judges a skill relevant to the task at hand, the full SKILL.md body (workflow steps, examples, constraints) is loaded into context.
- **Level 3 — Supporting files referenced from body**: scripts, templates, and reference docs in the skill directory are loaded only when the body's instructions explicitly reference them mid-execution.

The cumulative effect: planning sees a thin index; execution unfolds the relevant subtree on demand. Anthropic presents this as the principle that lets the format scale to organization-wide skill catalogs. The first controlled study ([[is-progressive-disclosure-all-you-need-he-2026|He et al. 2026]]) supports a narrower version. Disclosure helps when the agent would otherwise navigate badly, and adds nothing measurable under a strong harness (0.8943 vs 0.8977 flat). And adding levels of *always-loaded* descriptions can hurt badly: a hierarchical pack collapsed one task from 0.9126 to 0.6398 as child descriptions saturated the router's context. The study measured disclosure over document chunks, not over heterogeneous capability skills, so it qualifies the claim rather than overturning it. Its own prescription is one layered skill, not many parallel packages.

### Filesystem navigation + code execution (engineering deep-dive)

The [[anthropic-engineering-skills-2025|engineering companion]] to the announcement adds two mechanics absent from the headline framing:

- **L3+ is filesystem navigation, not a fixed third tier.** Because Claude can read bundled files by name on demand, the context a skill can reference is *effectively unbounded* — a skill directory is a tree Claude walks as needed, like an onboarding guide for a new hire, rather than a flat third level.
- **Bundled code runs without entering context.** A skill's scripts execute via bash; neither the script source nor its inputs are loaded into the context window — **only the output consumes tokens**. This gives code a dual role: a deterministic tool *and* embedded documentation. (Token budgets, per the spec: metadata ≈100 tokens at L1; SKILL.md body recommended <5000 tokens at L2.)

## The SKILL.md format

See [[skill-md-format]] for the cross-agent file-format specification. The minimal shape is:

```markdown
---
name: my-skill
description: One-line description of what this skill does
---

# Skill body — instructions the LLM follows when this skill is invoked.
```

Skills can include multiple files in their directory; reference content can be split out when the SKILL.md becomes unwieldy. The body may reference executable code that the runtime executes (in [[claude-code|Claude Code]]'s case, locally; in the API's case, via the Code Execution Tool sandbox).

> [!warning] Frontmatter is not just name + description
> The formal [[agentskills-io-spec-2025|agentskills.io spec]] (published 2025-12-18) defines **six** frontmatter fields — `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools` — with strict naming rules (`name` 1–64 chars, **must match the parent directory name**, no consecutive hyphens; `description` ≤1024 chars). [[claude-code|Claude Code]] adds ~15 more runtime-specific fields. See [[skill-md-format]] for the full schema table.

## Cross-platform availability

The same Skill works across Anthropic's surfaces — Anthropic's core portability promise:

- **Claude apps (claude.ai)** — Pro/Max/Team/Enterprise users. Three categories: platform-provided (e.g. document generation), example (customizable starters), and user-authored. A built-in **skill-creator** skill scaffolds new ones interactively.
- **[[claude-code|Claude Code]]** — plugins from the `anthropics/skills` marketplace, or manual install at `~/.claude/skills/`. Version-control-friendly: skills go in git like any other source asset.
- **Claude Developer Platform (API)** — skills attach via `container.skills[]` (**max 8 per request**, each `{type, skill_id, version}`); requires the code-execution tool plus beta headers (`code-execution-2025-08-25, skills-2025-10-02, files-api-2025-04-14`). Full `/v1/skills` CRUD + `/versions` for programmatic version management (upload limit <30 MB; not ZDR-eligible; handle the `pause_turn` stop reason for long operations).
- **Claude Agent SDK** — same Agent Skills support for building custom agents on Anthropic's stack.

## Four properties

Anthropic frames Skills around four properties differentiating them from naive tool integration:

| Property | Meaning |
|---|---|
| **Composability** | Skills stack. Claude identifies which apply and coordinates them — no manual selection. |
| **Portability** | Same format across apps, [[claude-code\|Code]], and API. Build once, run anywhere. |
| **Efficiency** | Load only what's needed, when it's needed (progressive disclosure). Conditional in controlled tests; more always-loaded levels can hurt. |
| **Power** | Skills can include executable code — deterministic execution beats token generation for many tasks. |

## Comparison with function calling and MCP

Skills are positioned against three adjacent approaches:

- **vs. [[function-calling|function calling]] / [[tool-use|tool use]]**: traditional tools require *upfront declaration* of every tool in the system prompt; Skills are *lazily loaded* and selected by relevance. Function-calling answers "what tools exist?"; Skills answer "what knowledge + workflow + tools does this task need, loaded just-in-time?"
- **vs. system prompts**: system prompts are static text; Skills are versioned artifacts you can deploy, update, audit, and revoke.
- **vs. [[mcp|MCP]]**: [[mcp|MCP]] standardizes the *wire protocol* for connecting agents to external tools (an N+M client-server protocol). Skills standardize *content portability* — the file format for instruction + code bundles. The two are complementary: an MCP server exposes tools an agent can call; a Skill tells the agent *how to use* tools (whether MCP-served or built-in) for a particular workflow. In the [[agent-three-layer-model|three-layer agent model]], Skills are an instruction-layer asset riding on top of L2 action surfaces.

## Security and governance

Because Skills can ship executable code (L3), Anthropic emphasizes a trust model:

- **Org-wide enable gate**: Team/Enterprise admins must explicitly enable Skills before individual users can access them.
- **Trusted sources warning**: Anthropic's own guidance — *"This feature gives Claude access to execute code. While powerful, it means being mindful about which skills you use—stick to trusted sources to keep your data safe."*
- **December 2025 updates**: organization-wide management for skills, a partner-built skills directory — moving toward marketplace + enterprise governance.
- **Decoupling reasoning from execution** also yields interpretability (which skill ran?), auditability (skill invocations create trails), and independent specialization (skills are versioned + improved separately from Claude itself).

## Open standard

**2025-12-18** publication of Agent Skills at **[[agentskills-io-spec-2025|agentskills.io]]** as an open standard for cross-platform portability, maintained by Anthropic with open ecosystem contributions (GitHub: `agentskills/agentskills`) and a reference validator (`skills-ref validate`). This parallels [[anthropic|Anthropic]]'s donation of [[mcp|MCP]] to the Linux Foundation a month earlier — both moves signal intent to establish these formats as community infrastructure rather than proprietary lock-in.

## Academic grounding

The concept now has dedicated academic treatment. [[agent-skills-survey-xu-2026|Xu & Yan 2026]] ([[zhejiang-university|Zhejiang University]]) is the **first survey dedicated to agent skills**, defining a skill as "composable packages of instructions, code, and resources that agents load on demand" — congruent with Anthropic's operational definition but generalized into a paradigm-level abstraction positioned beyond prompt engineering and tool use. The survey organizes the field across **architecture / acquisition / deployment / security** and traces the lineage through [[voyager]]'s executable [[skill-library]], the program-synthesis [[library-learning]] thread ([[dreamcoder]] → [[lilo-grand-2023|LILO]]), the self-authored [[tool-creation]] thread ([[llm-as-tool-makers-cai-2023|LATM]], [[craft-yuan-2023|CRAFT]]), and the natural-language [[experiential-learning]] counterpoint ([[expel-zhao-2023|ExpeL]]). See [[skill-acquisition]] for the acquisition taxonomy.

## Cross-vendor convergence

The SKILL.md format is converging into a genuine cross-vendor standard, not an Anthropic-only artifact:

- **[[openai-codex-skills-2025|OpenAI Codex]]** independently shipped `SKILL.md` — same directory + name/description + progressive-disclosure model (uses `.agents/skills`, an `agents/openai.yaml` metadata file, and ties to the AGENTS.md ecosystem).
- **Google Gemini CLI Extensions** bundle "Agent Skills" with explicit on-demand activation.
- 40+ adopters listed at agentskills.io (Cursor, GitHub Copilot, VS Code, Goose, [[letta|Letta]], …).
- The hyperscaler enterprise stacks keep proprietary equivalents (Microsoft Declarative Agents, AWS Bedrock Action Groups, OpenAI GPTs, Google Gems) that map to the same conceptual slots without sharing the file format.

See **[[agent-skills-cross-vendor]]** for the full comparison.

## Cross-agent adoption (2026 status)

By early 2026, the [[skill-md-format|SKILL.md format]] is read by all five documented agents in this wiki — though not all explicitly implement Anthropic's three-level progressive disclosure:

- [[claude-code]] — origin runtime; full L1/L2/L3 disclosure.
- [[opencode]] — explicit Claude-Code compatibility; walks `~/.claude/skills/` and `.agents/skills/`.
- [[pi-mono]] — walks `~/.pi/` and `~/.agents/`; refers to "Agent Skills v1" interop.
- [[hermes-agent]] — Anthropic-inspired plus agentskills.io compatibility; bundled + optional skills.
- [[openclaw]] — inherits from pi.

The convergence happened organically rather than via formal standardization, because the format is simple enough that adoption costs nothing and the network effect favors the format with the largest skill ecosystem.

## References

- [[anthropic-agent-skills-2025]] — the Oct 2025 announcement source
- [[anthropic-engineering-skills-2025]] — the engineering deep-dive (filesystem mechanics, code-execution model)
- [[agentskills-io-spec-2025]] — the formal open standard (six-field frontmatter schema)
- [[openai-codex-skills-2025]] — OpenAI's convergent SKILL.md adoption
- [[agent-skills-survey-xu-2026]] — the academic survey (Xu & Yan, Zhejiang University)
- [[agent-skills-cross-vendor]] — cross-vendor capability-packaging comparison
- [[skill-md-format]] — file-format details and cross-agent adoption notes
- [[skill-acquisition]] — how agents acquire skills
- [[skill-optimization]] — automatically improving a skill artifact (SkillOpt, SkillMOO, SkillReducer, Skill1, SAGE)
- [[skill-evaluation]] — measuring skill usefulness in realistic settings
- [[mcp]] — complementary tool-integration protocol
- [[function-calling]] — the prior pattern Skills extend
- [[tool-use]] — broader category
- [[agent-three-layer-model]] — where Skills fit architecturally
- Announcement: https://claude.com/blog/skills
- Engineering: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- Open standard: https://agentskills.io

> [!success] Resolved contradiction — progressive disclosure is conditional, and adding levels can hurt
> This page presents three-level progressive disclosure as what "makes the format scale to organization-wide skill catalogs," and lists Efficiency as an unqualified property. [[is-progressive-disclosure-all-you-need-he-2026|He et al. 2026]] is the first *controlled* study of the pattern, and qualifies both claims:
> - **Not a universal accuracy lever.** Under a strong harness on a single document, disclosure adds nothing measurable (Codex/gpt-5.4-mini: raw 0.8943 vs flat 0.8977 on En.MC — a tie within noise). The benefit is *conditional on the agent navigating badly on its own*; Codex's bare agent reconstructs locate-then-read by grepping. Their summary: **"progressive disclosure buys context, not intelligence."**
> - **Always-loaded descriptions do not scale by adding levels.** A `hierarchical` pack — many sibling skills each with a resident description, behind a meta-router — is structurally the same shape as a large L1 catalog, and it **collapsed En.MC 0.9126 → 0.6398** and **Zh.QA 0.7479 → 0.3890**, "as the always-loaded child descriptions saturate the router's context before it commits to a chunk."
>
> Their prescription is explicitly **one level**: *"package a book as one skill layered progressive disclosure, not as multiple parallel packages of child skills with always-loaded descriptions."*
>
> **Scope limits before over-reading it**: the study measures disclosure over **document chunks**, not over heterogeneous capability skills (the actual Agent Skills use case), and the authors flag a pre-training confound on the English multiple-choice subset. At **library scale the picture flips** — bundling twenty books sinks even Codex, and the flat pack becomes decisive. So the format's scaling claim survives; the *unconditional accuracy* claim and the *more-levels-is-better* intuition do not.
>
> **Resolved 2026-09-29:** the scaling claim above was rewritten as conditional, and the Efficiency row qualified, following He et al. 2026.

## Related 2026 sources

Surfaced via newsletter ingests; see [[index]] for full grouping.

- [[anthropics-skills-repo-2026]] — the anthropics/skills repository on 2026-12-17: 19 example skills (including the docx/pdf/pptx/xlsx skills behind Claude's file creation and skill-creator), the spec and a template; about 209K stars. Skills are packaged for installation as [[claude-code-plugins]]
- [[co-evolving-decision-and-skill-bank-agents-wu-2026]] — Co Evolving Decision and Skill Bank Agents (COS
- [[from-skill-text-to-skill-structure-liang-2026]] — From Skill Text to Skill Structure The Scheduling
- [[memento-skills-let-agents-design-agents-memento-team-2026]] — Memento Skills Let Agents Design Agents
- [[scaling-coding-agents-via-atomic-skills-ma-2026]] — Scaling Coding Agents via Atomic Skills
- [[skill-rag-failure-state-aware-retrieval-wei-2026]] — Skill RAG Failure State Aware Retrieval Augmentation via
- [[skill-zero-lu-2026]] — SKILL0 In Context Agentic [[reinforcement-learning|Reinforcement Learning]] for Skill
- [[skillnet-liang-2026]] — SkillNet Create, Evaluate, and Connect AI Skills
- [[skillos-learning-skill-curation-self-evolving-agents-ouyang-2026]] — SkillOS Learning Skill Curation for Self Evolving Agents
- [[webxskill-skill-learning-web-agents-wang-2026]] — WebXSkill Skill Learning for Autonomous Web Agents
- [[compositional-skill-routing-gao-2026]] — SkillWeaver: compositional multi-skill routing (decompose/retrieve/compose)
- [[openclaw-skill-collective-skill-tree-search-lin-2026]] — Collective Skill Tree Search — build + use a diverse skill tree
- [[beyond-domains-reusing-web-skills-he-2026]] — SkillMigrator: cross-site web skills via layout-keyed patterns
- [[generative-skill-composition-zhao-2026]] — skill composition as one joint plan, not retrieval ranking
- [[coding-agents-replicate-sciml-papers-hans-2026]] — a paper-replication *skill* whose completion criterion is workspace evidence, not the agent's self-report — 158/158 targets matched
- [[prefix-caching]] — progressive disclosure and stable skill preambles are prefill optimizations — invariant content placed first stays cacheable across turns
- [[is-progressive-disclosure-all-you-need-he-2026]] — the first controlled study of progressive disclosure — see the Contradiction callout above
- [[what-keeps-agent-skills-from-being-reusable-zhang-2026]] — ecosystem-scale audit of **138,133 public skills**: 89.3% violate the spec, 91.8% carry ≥1 defect, 67.0% have a routing defect. A 3-rule linter covers 71.9% of instances; LLM repair fixes 58.4% overall but **0% of bypass/injection defects**
- [[continualskillbench-guan-2026]] — maintaining an explicit skill library scores **0.602 vs 0.605 for plain [[in-context-learning|in-context learning]]** — no aggregate advantage; weaker models accumulate larger, more fragmented libraries
- [[reason-wide-not-deep-singh-2026]] — a 40–130 line distilled skill recovers 55–100%+ of the reasoning gap at zero reasoning tokens, for $1.28–$2.44 per domain
- [[harness-if-instruction-following-across-instruction-surfaces-huang-2026]] — **skill descriptions rank last in precedence** — system prompts, project files and user instructions all outrank tool and skill descriptions when they conflict
- [[catastrophic-remembering]] — why appended skills stop compounding
- [[j-space-cognition-suite]] — a ~2.1k-star skill package operationalizing the J-space workspace findings as an inference-time protocol — nine modules mapped 1:1 onto the paper's five functional properties; a well-documented specimen of the format, with an unvalidated performance claim
- [[ai-native-sdlc-playbook-anthropic-2026]] — the deployment guidance, and it states the limit correctly: skills are **advisory**, so anything that must always hold belongs in a hook or the PR gate. Its skill metric is *latency* (policy change → merged skill), which says nothing about whether the skill fires or helps
- [[ai-enabled-cyber-operations]] — the report's Appendix A is a table of skills threat actors built, each mapped to a MITRE ATT&CK technique — personas, `MEMORY.md` indexes, and a "dead-end ledger" of confirmed failures never to retry. Ordinary skill patterns, adversarial purpose
- [[building-an-ai-native-sdlc-plugin]] — a worked design that keeps the auto-invoked skill count at two by moving every human-initiated stage to `disable-model-invocation: true` skills, which cost no routing budget
- [[skill2env-capability-oriented-environment-synthesis-allspark-2026]] — Skill2Env: 3K public skills hardened into executable tasks; Terminal-Bench 2.1 44.9→58.4 (no distillation control)
- [[new-rules-of-context-engineering-claude-5-shihipar-2026]] — Shihipar: Anthropic cut 80%+ of Claude Code's system prompt for Claude 5 models with no measured loss
- [[getting-started-with-claude-code-mods-osmani-2026]] — Osmani's tutorial on Claude Code mods: in-process JS/TS hook modules shipped as plugins
- [[lessons-from-building-claude-code-how-we-use-skills-shihipar-2026]] — Anthropic's internal skill practice: categories, gotchas sections, trigger-style descriptions, on-demand hooks
- [[seeing-like-an-agent-shihipar-2026]] — Claude Code tool-design lessons: structured tools where the harness parses output, grep over RAG, fewer tools
- [[claude-code-mods]] — Claude Code mods: in-process, stateful hook modules shipped as plugins (Oct 2026)
- [[terminal-mac-govijr-github]] — [[terminal-mac]] ships one SKILL.md three ways: bundled with its MCP server as a Claude Code plugin, installed by its own CLI into any skills folder, and via `npx skills add`
- [[skillsbench-li-2026]] — SkillsBench v4: curated Skills +16.6 pp across 18 model–harness stacks; 2–3 focused Skills (+19.0 pp) beat 4+ (+10.1 pp)

## Lineage sources

- [[claude-code-changelog-2026]] — Claude Code skills support in v2.0.20 (2025-10-16)
- [[introducing-gpts-openai-2023]] — GPTs (2023): an instructions + knowledge + tools bundle, a consumer precursor
- [[babyagi-variants-nakajima-2023]] — BabyFoxAGI's chainable 'skills' (2023)
- [[adk-optimize-docs-2026]] — ADK optimizes skill instructions with GEPA
- [[claude-code-mods-docs-2026]] — official comparison: mods vs settings hooks vs skills vs MCP
- [[efficientskill-token-efficient-agents-shah-2026]] — moving code into workspace utilities removes its prompt-token cost; bloated skills cause stalled loops
- [[building-effective-ai-agents-guide-anthropic-2025]] — Anthropic positions Skills as the step before multi-agent: give one agent domain Skills first; skills compose and can be assigned per agent
