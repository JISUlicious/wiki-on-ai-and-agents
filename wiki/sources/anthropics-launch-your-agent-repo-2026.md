---
title: "anthropics/launch-your-agent (repository snapshot)"
type: source
created: 2026-12-17
updated: 2026-12-17
sources:
  - anthropics-launch-your-agent-repo-2026.md
authors:
  - "[[anthropic]]"
year: 2026
url: https://github.com/anthropics/launch-your-agent
status: complete
importance: low
tags:
  - 2026
  - github
---

# anthropics/launch-your-agent

[github.com/anthropics/launch-your-agent](https://github.com/anthropics/launch-your-agent), read on 2026-12-17 at commit `d5d0ffb`. The repository was created 2026-06-16 and last pushed 2026-09-23. It has about 1.7K stars and is under Apache-2.0. It is a reference implementation that is "not maintained and not accepting contributions".

## Summary

A [[claude-code|Claude Code]] skill, `/launch-your-agent`, that takes a technical founder from an idea to a live agent on [[claude-managed-agents|Claude Managed Agents]] (CMA). It runs in four phases:
1. **Interview.** It asks what the founder wants to build and scopes a v0.
2. **Stage and launch.** It launches the agent in the user's own API account.
3. **Grade and iterate.** It grades the agent against the user's own definition of done, then iterates.
4. **Run without you.** If the task recurs, it puts the agent on a scheduled deployment.

Anything bigger goes into an explicit v1/v2 plan. A companion `/wrap-up` skill recaps which CMA primitives the user now owns and suggests the next one or two upgrades.

The user ends up with a live agent, environment, graded run and optional schedule in their Console. They also get a `my-agent/` folder holding a build sheet, the exact API payloads, a resumable launch script, an eval scaffold, an overview page and `NEXT-DIRECTIONS.md`.

## Key points

- **Teaching first.** The skill explains each step, so the README warns it uses more tokens than a purpose-built agent would. Runs cost cents.
- **The API key stays out of the chat.** The key goes into a local `.env` file, never into the conversation.
- **Docs are the source of truth.** `cma-primitives.md` lists CMA primitives and limits from the public docs, and the CMA documentation stays the authority.
- **Evaluation is part of launch.** Defining done and grading against it happens before the agent is scheduled; see [[agent-evaluation]].

## Related

- [[claude-managed-agents]] · [[agent-skills]] · [[agent-evaluation]]
- [[anthropics-claude-quickstarts-repo-2026]] — its `managed-agents/` folder holds finished CMA apps (daily brief, Sentry, Slack, Linear, knowledge wiki)

## References

_Original source: `sources/anthropics-launch-your-agent-repo-2026.md`_
