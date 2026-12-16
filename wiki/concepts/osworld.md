---
title: OSWorld
type: concept
created: 2026-05-21
updated: 2026-12-16
sources:
  - ui-tars-2-wang-2025.md
  - northcua-technical-report-zhang-2026.md
  - freehand-bitter-lesson-agent-harnesses-zeng-2026.md
status: draft
importance: medium
tags: []
---

**OSWorld** is a computer-use [[agent-benchmark|agent benchmark]] that provides a real desktop OS sandbox (browser, file manager, office apps) and scores agents on multi-step tasks executed via mouse / keyboard. Together with WebArena and AndroidWorld, it has become the canonical evaluation for general-purpose [[gui-agent]] and [[computer-use-agent]] systems such as [[ui-tars-2]] and [[magma]].

- Full desktop sandbox with realistic apps and files
- Tasks span web, office, and file-system workflows
- Evaluation by environment state, not by output text
- Widely reported in modern [[gui-agent]] papers

Related: [[computer-use-agent]], [[gui-agent]], [[ui-tars-2]], [[magma]]

## References
- [[ui-tars-2-wang-2025]]
- [[magma-yang-2025]]
- [[freehand-bitter-lesson-agent-harnesses-zeng-2026]] — Freehand: shell + self-managed memory + a meter beats first-party harnesses in all 11 settings (+5.1 pp at 45% lower cost)

## Newer evidence (2026-11-10 sweep)

- NorthCUA-Pro reports 88.6% on OSWorld-Verified. ([[northcua-technical-report-zhang-2026]])
