---
title: "TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - timetravelcontainer-live-forking-sandbox-guo-2026.md
arxiv_id: "2611.32255"
year: 2026
authors:
  - Zizheng Guo
  - Yanqing Zhang
  - Nathaniel Pinckney
  - Cunxi Yu
  - Brucek Khailany
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration

**Zizheng Guo, Yanqing Zhang, Nathaniel Pinckney, Cunxi Yu, Brucek Khailany** ([[nvidia]]) — [arXiv:2611.32255](https://arxiv.org/abs/2611.32255), Nov 2026. Systems paper; code on GitHub.

## Summary

Agents that drive **stateful tools** (interactive shells, chip-design tools, simulators) often want to clone a live session, try alternatives in parallel and roll back. That is the basis of tree search, Monte Carlo rollouts and speculative execution. Today's sandboxes cannot do this cheaply. Docker-based harnesses such as [[swe-agent]] and [[openhands]] must stop, commit and relaunch, which loses in-memory state. MicroVM sandboxes (AgentENV, CubeSandbox, forkd) snapshot by writing the full guest memory to disk, which is impractical when a tool holds tens of GB of RAM. Kernel-level approaches (TClone, DeltaBox) fork fast but need custom kernel modules or root.

**TimeTravelContainer (TTC)** is a **rootless container runtime** built on gVisor's userspace kernel (Sentry). All OS state (process trees, threads, memory, filesystem, network) lives inside one unprivileged process. TTC can therefore **live-fork an entire running container with copy-on-write**: clones share every page that predates the fork, and only pages a clone modifies use new memory. Fork cost depends on metadata size, not resident memory. The tool binary is unmodified and does not know it was forked. TTC runs on Linux, Apple Silicon macOS (via Hypervisor.framework) and Windows (WSL 2), and can itself run inside another sandbox.

## Key points

- **Lifecycle operations:** fork (instant in-memory clone), pause (release CPU, keep memory), **dehydrate** (write only branch-private pages to disk, keep CoW sharing; on resume, processes restart immediately and pages are fetched lazily in the background), and **remote fork** (clone or migrate a branch to another node, fetching pages on demand).
- **GPU support:** in-container Vulkan/OpenGL and CUDA on Linux, for example booting [[llama-cpp]] inference inside a forkable sandbox.
- **Evaluation on agentic EDA flows:** EDA tools hold tens to hundreds of GB of mostly read-only RAM, run as closed binaries and live on shared farms without root, which makes them a stress test.
  - **MAGE + Cadence Innovus** (interactive macro placement): environment cloning drops from 86.5 s to 1.03 s (**84.1×**). Resident memory falls by 31–72% across concurrent instances; for example, 40.9 GB under TTC vs. a larger baseline after full divergence is a 34% saving, and the saving is 37% right after forking.
  - **EvoDRC + KLayout** (evolutionary design-rule-violation repair): **1.8–2.1×** end-to-end speedup on the original small blocks; on larger designs, single-call speedups of 31.9× (AES), 103× (Ibex) and 173× (JPEG), and **8.0–9.7×** over 10 calls.
- **Argument:** without cheap live forking, agents either explore sequentially or pay a large latency and memory cost per clone. TTC removes that limit for agent-driven search over stateful environments.

## Concepts & entities

- [[llm-agent]], [[agent-computer-interface]] — sandbox infrastructure for agents that drive interactive tools.
- [[tree-of-thoughts]], [[test-time-compute]] — branching search and parallel rollouts that live forking makes cheap.
- [[swe-agent]], [[openhands]] — Docker-based harnesses cited as lacking live cloning.
- [[llama-cpp]] — GPU inference shown running inside a TTC container.
- [[nvidia]], [[apple-silicon]].

## References

- [arXiv:2611.32255](https://arxiv.org/abs/2611.32255)
- Young et al., *gVisor* [13]; CRIU [27]; TClone [11]; DeltaBox [12]; Fork-Explore-Commit [28].
- MAGE [4] (agentic macro placement); EvoDRC [5] (evolutionary DRC repair).
- E2B [7]; AgentENV [8], CubeSandbox [9], forkd [10] (microVM sandboxes).
