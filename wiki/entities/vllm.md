---
title: vLLM
type: entity
created: 2026-05-16
updated: 2026-12-16
sources:
  - vllm-tool-calling-2025.md
  - neuron-explorer-lyramakesmusic-2026.md
  - mini-frontier-lab-zhu-2026.md
status: complete
importance: high
tags:
  - product
---

# vLLM

**vLLM** is a high-throughput, memory-efficient inference and serving engine for large language models. It originated at [[uc-berkeley]] (Sky Computing Lab) and is now a widely deployed open-source project used as a default serving layer for self-hosted LLMs.

## What it is

vLLM accepts a model checkpoint ([[huggingface|Hugging Face]] format or compatible) and exposes an OpenAI-compatible HTTP API (`/v1/chat/completions`, `/v1/completions`) so existing OpenAI-SDK clients can talk to it without code changes. It is designed for production serving — multi-tenant, high-QPS, GPU-resident.

## Key features

- **PagedAttention** — vLLM's signature contribution: manages the [[kv-cache]] in fixed-size blocks (analogous to OS virtual memory paging), eliminating internal fragmentation and enabling much higher batch sizes on the same hardware.
- **Continuous batching** — requests join and leave the running batch every decoding step, rather than waiting for a static batch to finish. Dramatically improves GPU utilization under variable-length workloads.
- **OpenAI-compatible API** — drop-in replacement for OpenAI endpoints, including streaming and tool calling.
- **Quantization support** — AWQ, GPTQ, FP8, INT4 paths.
- **[[speculative-decoding|Speculative decoding]]** — supports draft-model and Medusa-style speculation for latency reduction.
- **Distributed inference** — [[tensor-parallelism|tensor parallelism]] and [[pipeline-parallelism|pipeline parallelism]] for multi-GPU / multi-node serving.

## Tool-calling support

vLLM ships [[function-calling]] via ~25 model-family-specific parsers (see [[tool-call-parser]]). Activated with `--enable-auto-tool-choice --tool-call-parser <name>` at server start. Parsers cover Llama 3.x/4, Mistral, Hermes ([[nous-research|Nous Research]]) / Qwen, IBM Granite, DeepSeek v3/v3.1, Kimi K2, GLM 4.5/4.7, FunctionGemma, Salesforce xLAM, and more.

## Structured output backends

For schema-enforced generation, vLLM integrates three [[constrained-decoding]] backends:

- **xgrammar** — default as of 2025; <40 µs/token, up to 100× faster than naive FSM approaches.
- **outlines** — earlier mainstream backend; regex / JSON-schema / Lark grammars.
- **lm-format-enforcer** — alternative with similar feature set.

Selected via `--guided-decoding-backend`.

## Position in the inference-engine landscape

- **vs SGLang** — SGLang emphasizes RadixAttention (prefix caching) and a structured-programming front-end; vLLM emphasizes throughput and OpenAI compatibility. Both share xgrammar as a backend.
- **vs TensorRT-LLM** — NVIDIA's closed-source-leaning engine; lower-level, often faster on NVIDIA hardware but harder to operate. Also uses xgrammar as default in 2025.
- **vs llama.cpp** — CPU/GGUF-focused; targets single-user local inference, not multi-tenant serving.
- **vs Hugging Face TGI** — comparable scope, both OpenAI-compatible; TGI historically tighter integration with the Hugging Face stack.

## Cross-references

- API surface mirrors [[openai-api]] (chat completions, tools, tool_choice).
- Closely tied to [[function-calling]] and [[structured-outputs]] as runtime concepts.
- Origin: [[uc-berkeley]].

## Quantization support

vLLM is the reference serving engine in most published [[quantization]] evaluations. [[give-me-bf16-or-give-me-death-kurtic-2024|Kurtic et al.]] ran ~500,000 evaluations on it to establish the deployment rule: **W4A16 for single-stream latency, W8A8/FP8 for batched throughput** ([[quantization-performance]]). [[marlin-frantar-2024|Marlin]] kernels are integrated for W4A16.

## Inference efficiency

- [[paged-attention]] — the memory-management technique vLLM is built on
- [[prefix-caching]] — automatic KV reuse across requests

## Lineage sources

- [[decision-api-server-implementations-2026]] — native `/v1/systemone` on `main` since 2026-10-08 (#59299; not in v0.31.0): a 1-token logprob read, Qwen3/3.5 and DiffusionGemma allowlist; OpenAI Decisions PR #60465 open
- [[neuron-explorer-lyramakesmusic-2026]] — Goodfire's steering fork (RhizoNymph/vllm): per-request steering rows, CUDA-graph safe; ~3.8k tok/s on a 4090 for Qwen3.5-4B with 2–7% steering overhead

## Related 2026 sources

- [[qda-llm-quantization-design-agents-li-2026]] — the KL evaluator hooks vLLM's prompt log-probabilities inside the engine
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab: 29 LLM R&D tasks on 8-GPU nodes; best Frontier rate is 3.4%, though five of seven agents built a working ~1–2B chat model from scratch
