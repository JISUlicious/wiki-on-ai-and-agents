---
title: Wiki Index
type: index
created: 2026-05-12
updated: 2026-12-30
---

# Wiki Index

A catalog of all pages in this wiki, organized by category. The wiki currently covers 950 sources, 278 entities, 404 concepts, 13 comparisons, 32 queries.

## Entities

### Models — Foundational architectures
- [[transformer]] — Original encoder-decoder Transformer (Vaswani 2017)
- [[transformer-decoder]] — Decoder-only Transformer for Wikipedia (Liu 2018), architectural ancestor of GPT
- [[bert]] — Bidirectional encoder, MLM pre-training (Devlin 2018)
- [[t5]] — Text-to-text encoder-decoder Transformer; introduced the C4 corpus (Raffel 2019)
- [[clip]] — OpenAI's contrastive image–text encoders (2021); 400M pairs, zero-shot classification
- [[dinov2]] — Meta's self-supervised ViT image encoders (2023); the reference vision model for the PRH

### Models — GPT family
- [[gpt-1]] — First GPT, 117M params (Radford 2018)
- [[gpt-2]] — 1.5B params, zero-shot transfer thesis (Radford 2019)
- [[gpt-3]] — 175B params, in-context learning emerges (Brown 2020)
- [[gpt-4]] — Multimodal, RLHF-aligned, undisclosed architecture (OpenAI 2023)
- [[gpt-6-astra]] — OpenAI's 2026 frontier model; reads and edits network weights directly in the Weight-Space Programming post
- [[llama]] — Meta's open-weights model family; the default base model across the research corpus
- [[instructgpt]] — GPT-3 + SFT/RLHF; direct predecessor of ChatGPT (Ouyang 2022)
- [[webgpt]] — GPT-3 fine-tuned to operate a web browser (Nakano 2021)

### Models — Other LLMs
- [[gestalt-stealth-model]] — Undisclosed model that tops the Frontier Design Benchmark (Elo 1931), above human-picked designs; maker unknown (Nov 2026)
- [[claude]] — Anthropic's model family
- [[claude-opus-4-8]] — Anthropic's mid-2026 flagship Opus; enables dynamic workflows in Claude Code
- [[glm-5-2]] — Z.ai's coding-first 1M-context MoE (744B/40B-active) with IndexShare sparse attention (2026)
- [[mai-thinking-1]] — Microsoft AI's 1T/35B-active MoE "hill-climbing machine"; trained only on human data (2026)
- [[palm]] — Google's 540B model (Chowdhery 2022)
- [[chinchilla]] — DeepMind's 70B compute-optimal model (Hoffmann 2022)
- [[flan]] — 137B instruction-tuned LM and family (Wei 2021)
- [[bart]] — Denoising seq2seq Transformer (Lewis 2019)
- [[vit]] — Vision Transformer (Dosovitskiy 2020)
- [[dpr]] — Dense Passage Retriever (Karpukhin 2020)
- [[rag]] — Original RAG system (Lewis 2020)
- [[retro]] — Retrieval-Enhanced Transformer at trillion-token scale (Borgeaud 2021)
- [[qwen]] · [[alibaba]] — the family and org, closing a 110-page reference gap
- [[qwen3.8-flash-next]] — **entity**: 125B/6B-activated multimodal MoE; 36 of 48 layers linear, sparse attention with a 2K budget, 256K native → 1M by opt-in YaRN
- [[minimax-m4]] — **entity**: MiniMax's 2.74T/66B-active multimodal MoE (Dec 2026), 1M context, MSA2 sparse attention with a 2-layer-lookahead indexer; co-designed with MFlashKV
- [[qwen-2-5]] — Alibaba's Sep-2024 open model generation (0.5B–72B); default backbone for agentic-RL and memory work
- [[llama-3]] — Meta's third open-weights generation; Llama-3.1-8B is the standard long-context/inference test bed
- [[deepseek-v3]] — DeepSeek's 671B/37B-active MoE; base model of DeepSeek-R1
- [[deepseek-v2]] — DeepSeek's 236B/21B MoE (May 2024) that introduced MLA and DeepSeekMoE
- [[claude-3-5-sonnet]] — Anthropic's June-2024 Sonnet; default closed coding-agent backbone and expert-trajectory source
- [[glm-5]] — Z.ai's 744B/40B-active MoE with DSA; SkillMOO backbone, MISA retrofit target, precedes GLM-5.2
- [[gemma]] — Google's open-weights family (2024–); Gemma 3/4 are frequent test models; Gemma 4 26B A4B underlies DiffusionGemma
- [[o1]] — OpenAI's first RL-trained reasoning model series; the o1-class bar DeepSeek-R1 and later LRMs are measured against
- [[claude-opus-5-5]] — Anthropic's Claude 5.5 flagship (Sep 2026): 20% cheaper tokens, 60% cheaper cache reads, default effort medium
- [[claude-sonnet-5-5]] — Claude Sonnet 5.5 (2026-09-28): 1M context, Sonnet 5 prices, thinking cannot be disabled
- [[gemini-1-5]] — Google Gemini 1.5 (Feb 2024): MoE; 128K standard, 1M preview, 10M in research
- [[genie-3]] — DeepMind Genie 3 (Aug 2025): the first real-time interactive world model; 720p/24fps, consistent for a few minutes, promptable world events
- [[genie-4]] — DeepMind Genie 4 (Oct 2026): real-time world model with native audio and dialogue, steered by Gemini in the loop; research preview
- [[realm]] — Retrieval-augmented pre-training with a learned retriever (Guu 2020); precedes DPR and RAG

### Models — JEPA family
- [[i-jepa]] — Meta FAIR's image JEPA (2023): latent block prediction; 81.1 ImageNet linear probe
- [[v-jepa]] — FAIR's video JEPA (2024): latent 3D-tube prediction, L1 loss, attentive probe; SSv2 72.2
- [[v-jepa-2]] — FAIR's 1B video JEPA (2025) on 1M+ hours; V-JEPA 2-AC plans robot arms zero-shot
- [[v-jepa-2-1]] — V-JEPA 2.1 (2026): dense context losses and deep supervision fix patch features; 2B parameters
- [[lejepa]] — LeJEPA (2025): SIGReg as the only anti-collapse term; one hyperparameter, no EMA teacher or predictor
- [[levljepa]] — LeVLJEPA (2026): non-contrastive image–text JEPA with SIGReg; best frozen VLM backbone at ViT-B
- [[levjepa]] — LeVJEPA (2026): video LeJEPA, 95% token drop, causal attention; 5.6–20.8× fewer FLOPs than V-JEPA 2, tested up to ViT-L only

### Agent products (2026 era)
- [[claude-duet]] — Anthropic's always-on personal agent (2026-10-21, Opus 5.5): separate browser VM, credential proxy, classifiers outside the model
- [[openai-dots]] — OpenAI's persistent agents (2026-09-29): one cloud computer per dot, read-only proactive research, Auto-review
- [[grok-bot]] — xAI's team-of-Bots agent (beta 2026-08-11, 1.0 2026-11-11): chief of staff, routines learned by watching; least documented
- [[meta-muse]] — Meta's personal agent (2026-09-08, Muse Spark): per-user Secure VM, Sentinel agent gating all egress
- [[cursor]] — Anysphere's AI code editor plus CLI, cloud agents and SDKs; 21 hooks, auto-review classifier, Grok and Composer models (studied 2026-11-18)
- [[llamaindex]] — LLM data framework
- [[pinecone]] — Vector database
- [[github-copilot]] — Codex-powered assistant (2021)
- [[openai-codex]] — 2021 code model
- [[atlas]] — Retrieval-augmented few-shot model (2022)
- [[gorilla]] — API-calling model (2023)
- [[toolllm]] — Real-world API framework (2023)
- [[aider]] — Terminal pair-programming tool
- [[eliza]] — 1966 conversation program by Weizenbaum
- [[crewai]] — Multi-agent framework (repo Oct 2023)
- [[openai-agents-sdk]] — OpenAI's framework, successor to Swarm (Mar 2025)
- [[cognition]] — Company behind Devin
- [[devin]] — Cognition's software-engineering agent (Mar 2024)
- [[operator]] — OpenAI's browser agent (Jan 2025)
- [[terminal-mac]] — Open-source macOS VM for computer-use agents on Apple silicon, driven over MCP (Govijr, Nov 2026)
- [[codex-cli]] — OpenAI's Rust coding agent (Apr 2025); app-server architecture, 14 Claude-compatible hooks, Guardian LLM approvals (code read 2026-11-18)
- [[gemini-cli]] — Google's open-source terminal agent, now limited to enterprise Code Assist; consumer use moved to Antigravity CLI
- [[antigravity-cli]] — Google's consumer terminal agent (`agy`) since 2026; self-reported `/goal`, 6 shell hooks, no public source
- [[google-antigravity]] — Google's agent platform: app, IDE, extensions, CLI and SDK on one closed engine (docs study 2026-11-18)
- [[openhands]] — Open-source (MIT) agent platform, formerly OpenDevin; UI and Python SDK split, risk label on every tool call, ACP host for other agents
- [[goose]] — Block's open-source Rust agent, now under the Agentic AI Foundation; loop as ordered operations, ACP everywhere
- [[cline]] — Open-source VS Code coding agent rebuilt on an SDK runtime; parallel native tool calls, checkpoints as git refs
- [[manus]] — General-purpose agent from Butterfly Effect (Mar 2025)
- [[langgraph]] — LangChain's state-graph agent library (Jan 2024)
- [[claude-code]] — Anthropic's terminal coding agent
- [[opencode]] — anomalyco/opencode (was sst), server-hosted open-source coding agent; V2 has its own AI layer, Code Mode and a judge-based `/goal`
- [[pi-mono]] — Mario Zechner's minimalist coding agent (8 tools, 4 default; codemode, 41 extension events)
- [[hermes-agent]] — Nous Research's self-improving multi-surface agent
- [[openclaw]] — Single-operator multi-channel personal AI assistant
- [[oh-my-claude]] — Third-party Claude Code plugin (TechDufus); reference implementation of the ultrawork keyword
- [[faiss]] — Facebook AI Similarity Search library
- [[openai-api]] — OpenAI's API (Chat Completions / Responses / Assistants) — function-calling reference implementation
- [[vllm]] — High-throughput LLM inference engine; ~25 tool-call parsers
- [[autogpt]] — Early popular open-source autonomous agent (2023); GAIA co-author
- [[claude-dev]] — claude.dev, Anthropic's developer blog; hub for its posts in this wiki (vendor-reported figures)

### System One / typed decision models (2026)
- [[jev]] — TypeSafe AI's System One model; typed answers with probabilities, generates no text
- [[typesafe-ai]] — Lab behind Jev; coined "System One model"
- [[nimble]] — Bespoke-Nimble-9B, open LoRA fine-tune for typed decisions (2026-09-18)
- [[bespoke-labs]] — Publishes small verifier-style open models and their data recipes
- [[diffusiongemma]] — Google's open diffusion LM; substrate for the open Jev clones (2026-06-10)
- [[openjev]] — Jev wire-compatible open decision server on DiffusionGemma
- [[laya]] — ModernBERT-large 421M encoder; 7.8x faster than Jev, the route that actually won
- [[kev]] — Jared Palmer's open Qwen-based decision models, 0.8B-27B; most-starred Jev alternative
- [[sglang]] — Serving engine; first with a native Jev-compatible /v1/systemone route (2026-09-25)
- [[microsoft-decision-1]] — Microsoft decision model, Qwen3.5-9B post-train on Foundry (2026-10-09, public preview)
- [[openai-decisions-api]] — OpenAI typed-decision endpoint on gpt-6-luna; predicate / choice / score (public beta, Oct 2026)
- [[drex]] — Nace.AI's open decision models (8B–35B-A3B, Max 27B); Max beats Jev on Decision Index (2026-11)

### Software, libraries, and hardware platforms
- [[qwen-scope]] — Alibaba's open all-layer SAE suite for Qwen3/3.5 (14 groups, 7 backbones incl. MoE), May 2026
- [[mflashkv]] — MiniMax's KV-on-SSD serving system for sparse attention (MIT; GPU-driven NVMe-over-RDMA I/O for CUDA SM90+ and Ascend 950)
- [[claude-managed-agents]] — **entity (product)**: Anthropic's hosted agent platform (beta): agents, sessions, versioned memory stores, dynamic workflow runs, budgets
- [[mlx]] — **entity (product)**: Apple's array framework; `load(lazy=True)` is the streaming hook; no upstream expert streaming; CUDA backend Linux-only
- [[j-space-cognition-suite]] — **entity**: an Agent Skill package turning the J-space findings into an inference-time protocol; careful research digest, unmatched benchmark comparison
- [[nanochat]] — Karpathy's minimal LLM training harness; Parcae baseline and reference autoresearch loop
- [[apple-silicon]] — Apple M-series SoCs; the wiki's local-inference platform (GPU/Metal, AMX/SME, no eGPU path)
- [[metal]] — Apple's GPU API; what MLX and llama.cpp run on, and what native runtimes like BaseRT target directly
- [[ollama]] — Local model runner on llama.cpp/GGUF; native /v1/systemone decision models since v0.35.0 (2026-09-28)
- [[chatgpt]] — OpenAI's consumer chat product (Nov 2022)
- [[chatgpt-plugins]] — OpenAI's first tool platform (2023-03-23): manifest + OpenAPI, browsing, code interpreter
- [[babyagi]] — Nakajima's task-driven autonomous agent (Mar 2023)
- [[langchain]] — LLM app and agent framework (repo created 2022-10-17)
- [[dspy]] — Declarative LLM pipelines compiled by prompt optimizers (MIPROv2, GEPA)
- [[google-adk]] — Google Agent Development Kit; `adk optimize` uses GEPA (experimental)

### People — Foundational researchers (pre-Transformer)
- [[sepp-hochreiter]] — LSTM (1997); JKU Linz
- [[jurgen-schmidhuber]] — LSTM co-author; IDSIA / KAUST
- [[tomas-mikolov]] — word2vec (2013); Google → FAIR → CIIRC
- [[jeff-dean]] — Google Senior Fellow; co-founder of Google Brain
- [[jeffrey-pennington]] — GloVe (2014); Stanford
- [[richard-socher]] — GloVe co-author; founded MetaMind, you.com
- [[christopher-manning]] — Stanford NLP director; GloVe co-author
- [[ilya-sutskever]] — seq2seq (2014), GPT-1; OpenAI co-founder
- [[oriol-vinyals]] — seq2seq, Chinchilla, AlphaStar; DeepMind
- [[quoc-le]] — seq2seq, FLAN, AutoML; Google Brain
- [[dzmitry-bahdanau]] — Soft attention (2014)
- [[kyunghyun-cho]] — NMT pioneer; NYU
- [[yoshua-bengio]] — Turing Award winner; Mila Montreal
- [[yann-lecun]] — Turing Award winner; convolutional nets, JEPA; NYU, ex-Meta/FAIR, AMI Labs

### People — Transformer / pre-training era
- [[ashish-vaswani]] — Transformer first author
- [[noam-shazeer]] — Transformer co-author; scaled dot-product attention
- [[jacob-devlin]] — BERT first author; Google AI Language
- [[alec-radford]] — GPT-1/2 lead author; OpenAI
- [[colin-raffel]] — T5 co-first author
- [[andrej-karpathy]] — OpenAI co-founder, ex-Tesla AI; author of nanochat, the autoresearch loop and the LLM Wiki pattern

### People — Scaling and emergence
- [[tom-brown]] — GPT-3 first author; Anthropic co-founder
- [[jared-kaplan]] — Scaling laws first author; Anthropic co-founder
- [[dario-amodei]] — Anthropic CEO; was OpenAI VP of Research
- [[sam-mccandlish]] — Scaling laws co-lead; Anthropic co-founder
- [[jordan-hoffmann]] — Chinchilla first author; DeepMind
- [[chris-olah]] — Mechanistic interpretability founder; Anthropic co-founder

### People — Reasoning / agents
- [[jason-wei]] — Chain-of-thought; FLAN; OpenAI (was Google Brain)
- [[shunyu-yao]] — ReAct, Tree-of-Thoughts; Princeton PhD
- [[paul-christiano]] — Foundational RLHF paper (2017); Alignment Research Center
- [[jan-leike]] — RLHF co-author; OpenAI Superalignment (now Anthropic)
- [[rafael-rafailov]] — DPO; Stanford
- [[chelsea-finn]] — DPO advisor; Stanford; Physical Intelligence co-founder
- [[luke-zettlemoyer]] — Toolformer senior author; UW / Meta AI
- [[karthik-narasimhan]] — Princeton NLP PI; GPT-1 co-author, then ReAct, ToT, Reflexion, SWE-bench, SWE-agent
- [[ofir-press]] — Princeton NLP researcher; co-author of SWE-bench and SWE-agent; first author of ALiBi
- [[carlos-jimenez]] — Princeton; first author of SWE-bench, equal-contribution co-author of SWE-agent
- [[lilian-weng]] — Lil'Log author; "LLM Powered Autonomous Agents" (2023)

### People — Retrieval / RAG
- [[patrick-lewis]] — RAG first author; DPR co-author
- [[danqi-chen]] — DPR co-author; Princeton NLP

### People — Steering / interpretability
- [[alexander-matt-turner]] — ActAdd first author; activation engineering
- [[andy-zou]] — Representation Engineering (RepE) first author
- [[dan-hendrycks]] — Center for AI Safety director; RepE co-author
- [[fernanda-viegas]] — Visualization researcher; Google PAIR
- [[martin-wattenberg]] — Visualization researcher; Google PAIR / Harvard

### People — Agent memory systems
- [[charles-packer]] — MemGPT / Sleep-time Compute first author; Letta co-founder
- [[ion-stoica]] — UC Berkeley Sky Computing director; Letta / Anyscale / Databricks co-founder
- [[joon-sung-park]] — Generative Agents first author (Stanford 2023)
- [[anima-anandkumar]] — Voyager senior author; Caltech / formerly NVIDIA
- [[percy-liang]] — Stanford NLP / CRFM; Generative Agents co-author
- [[bernal-jimenez-gutierrez]] — HippoRAG / HippoRAG 2 first author; OSU NLP

### People — Agentic capabilities (2025)
- [[jeff-clune]] — UBC / Vector / Sakana AI; senior author Darwin Gödel Machine; open-ended evolution
- [[graham-neubig]] — CMU professor; All Hands AI / OpenHands co-founder; SWE-Gym senior author

### People — Looped Transformers
- [[kangwook-lee]] — UW-Madison; senior author on multiple LT papers (Giannou 2023, Yang 2023, Fan 2024)
- [[dimitris-papailiopoulos]] — UW-Madison; senior co-author on LT papers (Giannou 2023, Yang 2023)
- [[nikunj-saunshi]] — Google Research; "latent thoughts" framing (Saunshi 2025, Gatmiry 2024)

### People — Other
- [[omar-khattab]] — DSPy and ColBERT creator; MIT CSAIL; senior author of Weight-Space Programming
- [[blaise-aguera-y-arcas]] — Google research VP; Paradigms of Intelligence team
- [[james-evans]] — Computational social scientist; UChicago + Santa Fe Institute
- [[mario-zechner]] — pi-mono creator; "badlogic"
- [[thariq-shihipar]] — Anthropic MTS; co-author of the dynamic-workflows engineering post
- [[sid-bidasaria]] — Anthropic MTS; co-author of the dynamic-workflows engineering post
- [[francois-chollet]] — Keras creator, ARC Prize co-founder; designer of ARC-AGI 1/2/3, the wiki's harness-effect test bed
- [[daniel-kahneman]] — Psychologist; *Thinking, Fast and Slow* (2011) popularized System 1 / System 2
- [[randall-balestriero]] — Brown University / Meta FAIR; first author of LeJEPA, SIGReg and the JEPA Platonic theorem
- [[mahmoud-assran]] — Meta FAIR; first author of I-JEPA and V-JEPA 2

### Organizations
- [[xai]] — Grok models and products (posts branded SpaceX Super Intelligence in 2026); Grok Bot, Grok Build
- [[contra-labs]] — Research arm of the Contra freelance marketplace; runs the Frontier Design Benchmark
- [[block]] — company that created the goose agent; goose now under AAIF / Linux Foundation governance
- [[anthropic]] — Founded 2021 by Amodei et al.; Claude family
- [[openai]] — Source of GPT family, ChatGPT, the OpenAI API
- [[google]] — Parent of Google Research / DeepMind / Brain
- [[axiom-math]] — AI-for-mathematics company; AxiomProver and the Lean CFSG formalization
- [[cohere]] — Enterprise AI company; reported the Qwen3.8-Flash-Next upload attempt
- [[deepmind]] — UK AI lab; merged with Google Brain in 2023
- [[google-brain]] — Google's deep-learning research org until merger
- [[google-research]] — Google's broader research org
- [[harness2]] — Harness² (Google Research, Apache-2.0): open-source recursive agent-harnessing framework; OpenCode/Codex executors
- [[mistral-7b]] — Mistral AI's 7B (2023): GQA plus sliding-window attention with a rolling-buffer KV cache
- [[jamba]] — AI21's attention:Mamba 1:7 hybrid MoE (52B/12B); 4 GB KV at 256K vs Mixtral's 32 GB
- [[unimate]] — Princeton et al.: text-to-animation for any rigged skeleton (flow matching, topology-aware DiT); MIT code, CC BY-NC checkpoints
- [[kimodo]] — NVIDIA kinematic motion diffusion (700 h mocap, 282M): text + keyframe/end-effector/root constraints; SOMA, G1, SMPL-X
- [[ardy]] — NVIDIA/ETH real-time autoregressive motion diffusion; 33 ms windows; Kimodo's streaming successor
- [[sonic]] — NVIDIA GEAR humanoid motion-tracking foundation policy (42M, 99.2% real-G1 success)
- [[mdm]] — Human Motion Diffusion Model (2022): the x₀-predicting, CFG text-to-motion template
- [[tmr]] — contrastive text–motion embedding; the standard motion-generation evaluator
- [[unsloth]] — fine-tuning library with custom kernels; publishes per-model VRAM tables (Qwen3.5, Gemma 4)
- [[llama-factory]] — unified fine-tuning framework; README rule: full 18x, pure bf16 8x, LoRA 2x, QLoRA4 x/2 GB
- [[dgx-spark]] — NVIDIA GB10 desktop with 128 GB unified memory; fits bf16 LoRA of Qwen3.5-35B-A3B
- [[mamba]] — Gu & Dao's selective SSM (2023) and Mamba-2/SSD (2024); attention-free scaling, 5× inference throughput
- [[rwkv]] — open recurrent LM family; RWKV-7 "Goose" generalized delta rule, Apache-2.0
- [[griffin]] — DeepMind RG-LRU + local attention (Hawk = pure recurrence); Llama-2 parity on 300B tokens
- [[xlstm]] — Hochreiter group's extended LSTM (sLSTM + mLSTM matrix memory)
- [[neuron-explorer]] — Lyra C's steering-first neuron browser for Qwen3.5-4B: every MLP neuron pushed ±, rollouts kept, random-direction controls, Claude CLI over MCP
- [[evil-qwen]] — viral 2026-10-24 recipe: L14 N8949 +1 / L13 N7956 −1 flips Qwen3.5-4B hostile; replications show refusal 90% → 8%
- [[lyra-c]] — independent mech-interp researcher (@_lyraaaa_), author of neuron-explorer
- [[goodfire]] — interpretability company: steering fork of vLLM; Cammarata's "Neural Networks Are Already Clean" essay
- [[alexnet]] — 2012 ImageNet-winning 8-layer convnet; ZFNet fix; reference net for CNN feature-hierarchy and transfer studies
- [[inceptionv1]] — GoogLeNet: the reference model of CNN interpretability (curve detectors, 4e:55, cars in superposition)
- [[nick-cammarata]] — Circuits co-author (OpenAI, 2020) → Goodfire "already clean" essay (2026)
- [[albert-gu]] — S4 and Mamba author (Stanford → CMU)
- [[tri-dao]] — FlashAttention and Mamba/Mamba-2 author (Princeton)
- [[mistral-ai]] — French open-weight lab; Mistral 7B, Mixtral
- [[ai21-labs]] — Israeli lab; Jamba hybrid Transformer-Mamba
- [[fair]] — Facebook AI Research / Meta AI
- [[nous-research]] — Decentralized AI research collective; Hermes models / agent
- [[z-ai]] — Zhipu AI; maker of the GLM model family (GLM-5.2)
- [[nvidia]] — GPU/accelerated-computing company; Nemotron, Cosmos, Megatron
- [[ant-group]] — Chinese fintech/tech company; AI research (OPRD with Zhejiang U.)
- [[center-for-ai-safety]] — CAIS, AI safety org (Hendrycks); RepE co-authorship
- [[eleutherai]] — Open-source AI research collective (Pythia, etc.)
- [[letta]] — Berkeley spinout productizing MemGPT; agent runtime with stateful memory
- [[zep]] — Long-term memory infrastructure for LLM agents (Zep Cloud, Graphiti)
- [[zed]] — Zed Industries; Rust collaborative editor; creator of the [[acp|Agent Client Protocol]]
- [[deepseek]] — Open-weights frontier-model lab (DeepSeek-V3, DeepSeek-R1, GRPO)
- [[sakana-ai]] — Tokyo AI lab focused on evolutionary / open-ended ML (Darwin Gödel Machine)
- [[moonshot-ai]] — Chinese lab (Kimi Team); attention-architecture efficiency — KDA, FlashKDA, AttnRes, Kimi K3
- [[bytedance]] — Hosts ByteDance Seed research; produced UI-TARS-1 / UI-TARS-2
- [[meta]] — Meta Platforms (distinct from [[fair]] research arm)
- [[microsoft-research]] — Microsoft's research arm (SWE-bench Live, Magma)
- [[huggingface]] — Open-source ML model hub; co-authored GAIA
- [[sambanova]] — AI accelerator company; co-authored Agentic Context Engineering
- [[pwc]] — PricewaterhouseCoopers; applied-AI research on long-horizon agent memory (Chronos, agentic-search)
- [[openmythos]] — Open-source reference implementation of recurrent-depth / looped transformers (kyegomez)
- [[microsoft]] — Tech giant; parent of [[microsoft-research]]
- [[bytedance-seed]] — ByteDance's foundation-model research division (UI-TARS-1/2)
- [[minimax]] — **entity (org, draft)**: Chinese lab; M2 series and sparse attention in this wiki; named in Anthropic's distillation allegations
- [[xiaomi]] — **entity (org, draft)**: MiMo models; named in Anthropic's distillation allegations
- [[alibaba]] — Chinese technology company whose research arm produces the Qwen model family
- [[apple]] — **entity (org)**: the Apple Silicon platform, MLX, LLM in a flash, TinyGPU approval
- [[amazon]] — AWS Agentic AI hosted SAGE; email-domain affiliation on Gated Sparse Attention
- [[groq]] — SRAM-based LPU accelerator; wins decode latency ~4×, loses prefill up to 39× vs A100 (one build)

### Universities
- [[university-of-toronto]] — Hinton's institutional home
- [[fudan-university]] — Shanghai research university; LLM-agent / harness research
- [[peking-university]] — Beijing research university; LLM + agent research
- [[hku]] — University of Hong Kong; LLM code-generation / agent research
- [[chinese-university-of-hong-kong]] — CUHK; NLP/ML (PROBE hallucination-detection benchmark, w/ NVIDIA)
- [[stanford-university]] — Stanford NLP; many papers in this wiki
- [[princeton-university]] — Princeton NLP
- [[university-of-washington]] — UW NLP
- [[uc-berkeley]] — EECS / Sky Computing Lab; origin of MemGPT and Sleep-time Compute
- [[ohio-state-university]] — OSU NLP under Yu Su; HippoRAG / HippoRAG 2
- [[caltech]] — Computing & Math Sciences; Voyager co-author institution (Anandkumar)
- [[cmu]] — Carnegie Mellon; Graham Neubig's home; SWE-Gym co-author institution
- [[mit]] — Massachusetts Institute of Technology; LILO / DreamCoder lineage (Tenenbaum, Andreas)
- [[uiuc]] — UI Urbana-Champaign; Heng Ji's group (CodeAct, OpenHands, CRAFT)
- [[zhejiang-university]] — Home of the agent-skills survey (Xu & Yan 2026)
- [[tsinghua-university]] — ExpeL (Gao Huang's group); ChatDev
- [[shanghai-jiao-tong-university]] — SJTU; co-corresponding institution on SkillOpt (skill optimization)
- [[uc-santa-barbara]] — UCSB; led the realistic agent-skills benchmark (with MIT)
- [[purdue-university]] — affiliation entity, resolving a link from the SKILL.state page
- [[university-of-british-columbia]] — Canadian university; Jeff Clune's home and Darwin Gödel Machine's primary affiliation
- [[kings-college-london]] — UK university; Jie M. Zhang's SE group behind SkillMOO and AgentCoder
- [[university-of-tokyo]] — Japanese university; looped-transformer approximation theory and Screening Is Enough

### People — Agent skills / tool creation
- [[josh-tenenbaum]] — MIT; computational cognitive science, program synthesis (DreamCoder/LILO)
- [[jacob-andreas]] — MIT CSAIL; language + program synthesis (LILO)
- [[heng-ji]] — UIUC; leads the CodeAct / OpenHands / CRAFT group
- [[xingyao-wang]] — UIUC; first author CodeAct + OpenHands
- [[hao-peng]] — UIUC; CodeAct / CRAFT co-author
- [[gao-huang]] — Tsinghua; corresponding author of ExpeL
- [[tianle-cai]] — LATM first author; Princeton / Google DeepMind

## Concepts

### Core architectures and components
- [[multi-token-prediction]] — predicting several future tokens per position (DeepSeek-V3 MTP module); doubles as speculative drafts
- [[transformer-architecture]] — The architectural pattern: attention-only sequence model
- [[decoder-only-transformer]] — The dominant variant for modern LLMs
- [[mixture-of-experts]] — Sparse expert routing; decouples total capacity from per-token compute (active vs total params)
- [[world-model]] — Learned model of environment dynamics; predict latent states, not just tokens (Cosmos 3, Mirage, JEPA, Genie 3/4)
- [[jepa]] — Joint-Embedding Predictive Architecture: predict embeddings, not tokens or pixels (LeCun 2022)
- [[sigreg]] — Sketched Isotropic Gaussian Regularization: Epps–Pulley test on random 1-D projections pushes embeddings toward N(0, I)
- [[state-space-model]] — Fixed-state linear recurrences: S4 → Mamba → Mamba-2 (SSD = linear attention) → Gated DeltaNet; recall limit and hybrids (rewritten from primary sources 2026-10-27)
- [[encoder-decoder]] — Two-stack architecture for seq2seq tasks
- [[attention-mechanism]] — Query/key/value weighted aggregation
- [[self-attention]] — Intra-sequence attention; defining op of Transformers
- [[multi-head-attention]] — Parallel attention in projected subspaces
- [[scaled-dot-product-attention]] — The specific attention function in the Transformer
- [[additive-attention]] — The original Bahdanau attention (2014); pre-Transformer
- [[positional-encoding]] — Injecting order without recurrence
- [[residual-connection]] — Skip connections for deep network training
- [[depth-mixing]] — The third mixing axis (after sequence and channel): learned replacements for the fixed residual sum (mHC, AttnRes, Gated Residual, LDM)
- [[attention-residuals]] — AttnRes: softmax attention over earlier layer outputs; Full vs Block; ships in Kimi K3
- [[hyper-connections]] — HC/mHC: expanded residual stream with learned read/mix/write maps; mHC in DeepSeek-V4
- [[linear-depth-memory]] — LDM: per-token matrix memory over layers, updated by exact recursive least squares; lowest perplexity vs mHC/AttnRes at 400M–1.5B
- [[layer-normalization]] — Standard normalization in Transformers
- [[lstm]] — Long short-term memory; pre-Transformer dominant
- [[recurrent-neural-network]] — RNN family
- [[vanishing-gradient-problem]] — The training pathology LSTMs/Transformers fix
- [[seq2seq]] — Sequence-to-sequence framework (Sutskever 2014)
- [[multi-head-latent-attention]] — DeepSeek's latent-compressed KV attention (MLA); substrate for DSA sparse attention and the Kimi Linear baseline

### Tokenization and embeddings
- [[byte-pair-encoding]] — BPE subword tokenization
- [[wordpiece]] — BERT's tokenization (likelihood-based BPE cousin)
- [[patch-tokenization]] — Treating image patches as tokens (ViT)
- [[word-embeddings]] — Dense vector representations of words
- [[word2vec]] — Mikolov's Skip-gram/CBOW embeddings
- [[glove]] — Stanford's global-co-occurrence embedding alternative
- [[distributional-semantics]] — "Know a word by the company it keeps"

### Training paradigms
- [[pre-training]] — Self-supervised training on large corpora
- [[backpropagation]] — The exact-gradient credit-assignment algorithm behind all modern deep learning
- [[learned-optimizer]] — Keep the solver loop, learn the update rule; accuracy scales with iterations, unlike one-shot surrogates
- [[backprop-free-learning]] — Training without backprop (Error Diffusion, feedback alignment) — the weight-transport problem
- [[direct-feedback-alignment]] — DFA: output error broadcast to all layers via random matrices
- [[outcome-based-reward]] — Terminal success/failure supervision; cheap and grounded, but coarse vs process supervision
- [[dales-principle]] — Biological constraint: neurons are uniformly excitatory or inhibitory
- [[verifier]] — Generator/verifier split; verification targets by reference type, mechanisms, and the proxy-intent ceiling
- [[lora]] — Low-rank adaptation; parameter-efficient fine-tuning
- [[deletion-tuning]] — Post-training by learning only which gate-projection weights to zero (<0.05%); matches FFT at 7B+, forgets less, bitmask adapter
- [[fine-tuning]] — Task-specific adaptation
- [[autoregressive-language-modeling]] — Next-token prediction
- [[masked-language-modeling]] — BERT's bidirectional cloze objective
- [[next-sentence-prediction]] — BERT's auxiliary sentence-pair objective
- [[instruction-tuning]] — Fine-tuning on (instruction, response) pairs
- [[rlhf]] — Reinforcement learning from human feedback
- [[rlaif]] — RL from AI feedback (Constitutional AI)
- [[dpo]] — Direct Preference Optimization (simplifies RLHF)
- [[ppo]] — Proximal Policy Optimization (Schulman 2017); workhorse for LLM RL
- [[grpo]] — Group Relative Policy Optimization (DeepSeek); group-normalized advantages
- [[preference-modeling]] — Bradley-Terry preference learning
- [[reward-modeling]] — Learning reward signals from preferences
- [[constitutional-ai]] — Anthropic's harmlessness training method
- [[negative-sampling]] — Contrastive learning objective from word2vec
- [[catastrophic-remembering]] — the cross-cutting concept: accumulation is not compounding
- [[continual-learning]] — the classical dual, and why the inversion is the point
- [[on-policy-distillation]] · [[attention-sink]] — supporting concepts
- [[supervised-fine-tuning]] — SFT: imitation on demonstrations; the supervised branch of fine-tuning, before RLHF/RL
- [[harnessed-agentic-rl]] — RL through the deployment harness via an endpoint proxy (Agent Lightning, ClawGym II, LEGO-RL)
- [[actor-critic]] — RL actor + learned critic (Barto, Sutton & Anderson 1983) → PPO/RLHF; dropped by GRPO
- [[process-reward-model]] — Step-level reward or verifier (Lightman 2023: 78.2% vs ORM 72.4% on MATH)

### Capabilities and prompting
- [[compositional-generalization]] — combining known pieces in unseen combinations; with length generalization, the main OOD shift for reasoning
- [[in-context-learning]] — Learning from prompt examples (GPT-3)
- [[reasoning]] — Umbrella: multi-step inference, from CoT to RL-trained reasoning models
- [[code-generation]] — Producing source code from specs; HumanEval/SWE-bench
- [[meta-learning]] — Learning to learn; underlies self-improving agents
- [[knowledge-distillation]] — Transferring capability from a teacher to a smaller student
- [[test-time-compute]] — Spending more inference compute (longer reasoning/search) for accuracy
- [[zero-shot-learning]] — Task from instruction only
- [[few-shot-learning]] — Task from instruction + a handful of examples
- [[chain-of-thought-prompting]] — Prompting with intermediate reasoning steps
- [[zero-shot-cot]] — "Let's think step by step" zero-shot
- [[self-consistency]] — Sample-and-marginalize over reasoning paths
- [[tree-of-thoughts]] — Explicit search over reasoning paths
- [[emergent-abilities]] — Capabilities that appear with scale
- [[scaling-laws]] — Power-law relationships between loss and resources
- [[metacognition]] — **concept**: the Nelson–Narens two-level account, the monitoring–control gap, and why JOL allocates but cannot rank
- [[program-of-thoughts]] — PoT (Chen 2022): reasoning written as a program, run by an interpreter; co-origin with PAL
- [[large-reasoning-model]] — RL-trained long-CoT models (o1, R1, QwQ); how the model class relates to reasoning as a capability
- [[prompt-engineering]] — Designing the input; formalized by Liu et al. 2021
- [[context-engineering]] — Curating the token set every turn; Anthropic's Sep 2025 definition
- [[context-rot]] — Recall degrades as context grows; Lost in the Middle (2023) onward
- [[prompt-chaining]] — A fixed sequence of LLM calls; AI Chains (2021) → LangChain → Anthropic workflows
- [[prompt-optimization]] — Automatic prompt optimization: APE → MIPROv2/TextGrad → GEPA → skills and harnesses
- [[gepa]] — Genetic-Pareto reflective prompt evolution; beats GRPO on 5 of 6 tasks with up to 35× fewer rollouts

### Agents, tools, and orchestration
- [[always-on-agent]] — persistent proactive personal agents (Duet, dots, Grok Bot, Muse): what "proactive" means per vendor, shared architecture, the proactive loop
- [[ai-for-science]] — LLMs and agents doing research work: literature, hypotheses, experiments, proofs
- [[repo-map]] — Ranked codebase summary as context
- [[self-rag]]
- [[corrective-rag]]
- [[hyde]]
- [[graphrag]]
- [[contextual-retrieval]]
- [[late-chunking]]
- [[mrkl]]
- [[talm]]
- [[tool-search]]
- [[code-interpreter]]
- [[project-memory]]
- [[vector-database]]
- [[llm-wiki]] — LLM-maintained Markdown wiki compiled from sources and queried in place of per-question retrieval (Karpathy pattern; Anthropic's agent-facing variant)
- [[bdi-agent]] — Belief-Desire-Intention agents (classical)
- [[strips]] — 1971 planning system (paper not read)
- [[a2a]] — Google's agent-to-agent protocol (Apr 2025)
- [[llm-agent]] — LLM in a perception-action loop with tools
- [[coding-agent]] — LLM agent whose environment is a codebase: examples, and the evidence on interface, cost, over-editing and false completion claims
- [[one-shot-prompt-claims]] — What viral "built with one prompt" projects actually asked for: original prompts, hidden harness, time and cost
- [[agent-three-layer-model]] — Three-layer model (L1 LLM capabilities / L2 agent architecture / L3 implementation)
- [[mcp]] — Model Context Protocol (Anthropic 2024): agent ↔ tool/data standard
- [[acp]] — Agent Client Protocol (Zed 2025): agent ↔ editor standard
- [[agent-skills]] — Anthropic Agent Skills: composable, progressively-disclosed capability modules
- [[skill-acquisition]] — How agents acquire skills: RL-trained / autonomous discovery / compositional synthesis / human-authored
- [[skill-optimization]] — 2026 thread: automatically improving a skill artifact (text-space edits / RL); SkillOpt, SkillMOO, SkillReducer, Skill1, SAGE
- [[skill-evaluation]] — Measuring skill usefulness in realistic settings (retrieve from ~34k real skills)
- [[tool-creation]] — Agents authoring + caching their own reusable tools (LATM, CRAFT)
- [[library-learning]] — Program-synthesis lineage: growing reusable code abstractions (DreamCoder → LILO)
- [[experiential-learning]] — Distilling reusable NL insights from trajectories (ExpeL); the non-code skill thread
- [[dreamcoder]] — Wake-sleep Bayesian library learning (Ellis 2020); pre-LLM ancestor
- [[context-assembly]] — L2 abstraction: how each turn's prompt is constructed
- [[function-calling]] — The mechanism: LLM emits JSON tool-call request; app executes
- [[responses-api]] — OpenAI Responses API (March 2025): unified Chat Completions + Assistants
- [[tool-call-parser]] — Converts model output (varying syntax per family) to structured tool calls
- [[structured-outputs]] — Forcing model output to a JSON schema via constrained decoding
- [[constrained-decoding]] — Logit-mask grammar enforcement (xgrammar, outlines, lm-format-enforcer)
- [[json-schema]] — IETF spec for describing JSON data; the format every tool definition uses
- [[json-rpc]] — Stateless RPC protocol over JSON; transport substrate for MCP and ACP
- [[ai-native-sdlc]] — **concept**: writing code stops being the bottleneck, so the constraint inverts onto plan/review/test/deploy. Practical shape is throughput under supervision, not autonomy
- [[skill-routing]] — **concept**: the binding constraint on skill libraries, measured four ways — 67% defect prevalence, precision collapse 29.6% → 3.3%, a *routing premium* metric, and routing as a security property
- [[skill-selection]] — **concept**: retrieved vs selected vs actually used diverge by ~70 points at pool size 100
- [[programmatic-tool-calling]] — the concept, and where the aggregate goes the other way
- [[cognitive-architectures-for-language-agents]] — CoALA (Sumers et al. 2023): modular memory, action space, decisions; MIRIX's source
- [[planning]] — Agent planning in the loop, as harness control (PEV), and across multiple agents; its limits and failure rates
- [[quality-diversity]] — Search for many good, diverse solutions (MAP-Elites); the ancestor of the Darwin Gödel Machine's archive
- [[universal-search]] — Levin's asymptotically optimal but hardwired program search; the predecessor of the Gödel machine's BIOPS
- [[claude-code-mods]] — In-process plugin middleware for Claude Code (v2.1.287): rewrite or answer tool, prompt, turn, compaction and UI events; not sandboxed
- [[claude-code-plugins]] — Packaging for Claude Code and Cowork extensions (skills, commands, subagents, hooks, MCP) via marketplaces; Anthropic's public marketplaces as of Dec 2026 (2026)
- [[agentic-workflow-patterns]] — Workflows vs agents; routing, parallelization, orchestrator-workers, evaluator-optimizer (Anthropic 2024)
- [[subagents]] — Context-isolated child agents; Claude Code custom subagents 2025-07-24
- [[intelligent-agent]] — Classical (Russell & Norvig) agent: PEAS, environment types, five agent types
- [[artificial-intelligence]] — Field map: AI ⊃ ML ⊃ DL ⊃ LLM
- [[machine-learning]] — Learning from data; supervised, self-supervised, RL
- [[deep-learning]] — Multi-layer neural networks; the post-2012 boom
- [[large-language-model]] — LLM hub page and lineage anchors
- [[recursive-self-improvement]] — loops where a system improves the thing that improves it; harness-side, weight-side and mixed variants (2026)
- [[ai-coding-perception-gap]] — gap between how secure/fast AI-assisted developers think they are and what is measured (Perry 2023, METR 2025, Khalid 2026) (2026)
- [[automated-ai-research]] — agents doing AI/ML research end to end: autoresearch loops, AI scientists, AI R&D benchmarks (Mini-Frontier-Lab, Singularity-Bench, CoEvoBench) (2026)
- [[harness-evolution]] — loops that rewrite an agent's harness with weights fixed, and what their gains are made of: overfitting, winner's curse, noisy acceptance, poisoning (2026)
- [[rl-environment-synthesis]] — generating verifiable RL environments/gyms automatically (AutoGym, VERA, SkillGym, AutoEnvScaling, …)
- [[context-compaction]] — when/what/who compacts an agent's context; learned compaction and KV-cache costs
- [[generative-recommendation]] — LLMs as recommenders: Semantic-ID decoding, catalog scoring heads, behaviour supervision


### Agentic capabilities (2025)
- [[agentic-rl]] — Training agents end-to-end with RL on multi-step tool-use / reasoning traces
- [[deepseek-r1]] — Pure-RL reasoning model + multi-stage variant; open-weights inflection (DeepSeek 2025)
- [[search-r1]] — Canonical tool-use RL recipe; retrieved-token masking + outcome rewards
- [[swe-gym]] — Training environment for SWE agents (2,438 Python tasks with unit tests)
- [[swe-bench-live]] — Monthly-refreshed contamination-resistant SWE-bench (Microsoft 2025)
- [[darwin-godel-machine]] — Empirical self-improving agent; rewrites its own scaffold (Sakana / UBC 2025)
- [[self-improving-agent]] — Umbrella: agents that modify their own skills / prompts / scaffold / weights
- [[computer-use-agent]] — VLM/VLA agents that drive a screen (UI-TARS-2, Magma, Anthropic CU)
- [[ui-tars-2]] — ByteDance Seed's multi-turn-RL GUI agent (OSWorld SOTA 47.5)
- [[magma]] — Microsoft's unified VLA foundation model for GUI + robotic manipulation
- [[vision-language-action-model]] — Foundation models that emit actions conditioned on vision + language
- [[agentic-context-engineering]] — Generator/Reflector/Curator triad evolves the prompt as a delta-updated playbook
- [[gaia]] — Meta+HF+AutoGPT general-AI-assistant benchmark (2023); cited by every 2024+ agent paper
- [[agentic-search]] — In-loop RAG: retriever × harness × tool-delivery as a single jointly-evaluated system
- [[longmemeval]] — ICLR 2025 benchmark for long-term interactive memory in chat assistants
- [[chronos]] — PwC's temporal-event memory agent (Sen 2026); LongMemEval-S 95.6%
- [[swe-bench]] — Jimenez 2023 foundational coding-agent benchmark (2,294 issue→PR pairs)
- [[swe-gym]] — Pan 2024 SWE-agent training environment (2,438 Python tasks with unit tests)
- [[osworld]] — Computer-use agent benchmark; OSWorld
- [[gui-agent]] — VLM agents driving a screen; subset of [[computer-use-agent]]
- [[embodied-agent]] — Robot/physical-world counterpart to GUI agents
- [[set-of-mark]] — Magma's clickable element grounding via marked overlays
- [[trace-of-mark]] — Magma's motion-planning via marked trajectories
- [[ui-tars-1]] — ByteDance Seed's first-gen native GUI agent (Qin 2025)
- [[agent-benchmark]] — Umbrella concept for agent evaluation benchmarks
- [[inference-time-compute]] — Allocating more compute at inference (CoT, looping, search)
- [[speculative-decoding]] — Lossless inference acceleration: fast draft model + parallel target verification
- [[reinforcement-learning]] — Umbrella RL concept
- [[chain-of-thought]] — Soft alias for [[chain-of-thought-prompting]]
- [[online-learning]] — Incremental training as new data arrives
- [[tool-use]] — LLMs invoking external tools / functions

### Code as Harness (executable agents)
- [[code-as-harness]] — Code as the operational substrate of the agent harness (Ning 2026 survey)
- [[codeact]] — Executable Python as agent action space (Wang 2024)
- [[pal]] / [[pal]] — Code-for-reasoning origin (Gao 2023)
- [[code-as-policies]] — Code-for-acting in embodied settings (Liang 2022)
- [[swe-agent]] — Agent-Computer Interface for SE (Yang 2024)
- [[agent-computer-interface]] — ACI abstraction: purpose-built tool surface for LLM agents
- [[openhands]] — (entity) open-source generalist software-agent platform, formerly OpenDevin; a common reference harness
- [[agentcoder]] — Programmer + Test-Designer + Test-Executor triad (Huang 2023)
- [[chatdev]] — Waterfall-style multi-agent SE pipeline (Qian 2023)
- [[agentic-harness-engineering]] — The harness as an object of optimization: telemetry-driven evolution, program search, self-synthesis, scaling laws (2026 concept; 8-source cluster)
- [[guides-and-sensors]] — Böckeler's model of harness controls: feedforward and feedback, computational and inferential
- [[false-success]] — An agent claims completion while the environment shows failure; prevalence and why judges miss it
- [[recursive-agent-harnessing]] — RSI on the agent harness at two levels: refine this task's execution harness (Propose–Probe–Compose) and update the improvement harness for future tasks
- [[dynamic-workflows]] — Claude Code writes its own multi-agent harness as a JS orchestration script per task (Anthropic 2026)
- [[adaptive-thinking]] — Spending thinking budget per-request rather than uniformly; what `effort` controls
- [[reasoning-effort]] — the `effort` parameter (low/medium/high/xhigh/max); behavioral signal over all token spend
- [[ultracode]] — official Claude Code `/effort` mode: `xhigh` + standing permission to auto-launch workflows
- [[ultrawork]] — unofficial community trend/keyword (e.g. oh-my-claude) for max parallel autonomous execution
- [[plan-execute-verify-loop]] — PEV (Ning 2026 §3.4): plans as contracts, sandboxed execution, deterministic-sensor checks
- [[ralph-loop]] — Coding agent run in a bare shell loop on one prompt file; the grassroots ancestor of ultrawork

### Looped Transformers (depth-recursion)
- [[gradient-descent-as-icl]] — The hypothesis that a forward pass approximates gradient descent on in-context examples — the motivation for depth-recursion
- [[looped-transformer]] — Umbrella: transformer whose forward pass is re-applied over the same layers; k×L loops ≈ kL depth at ~1/L parameters
- [[universal-transformer]] — Dehghani 2018: recurrent-in-depth transformer with Adaptive Computation Time; spiritual ancestor
- [[recurrent-depth-transformer]] — Modern 2026 rebranding for pretraining-scale looped LMs (OpenMythos / Parcae)
- [[latent-reasoning]] — Silent CoT via loop iteration; "latent thoughts" — depth-recursion counterpart to token-recursion
- [[adaptive-computation-time]] — Graves 2016 mechanism for input-adaptive depth; foundation for the entire LT thread
- [[timestep-encoding]] — Xu & Sato 2024's fix for weight-tying expressivity gap
- [[parameter-sharing]] — Reusing the same weights across iterations/layers
- [[length-generalization]] — Generalizing to longer inputs than training; LT is one approach
- [[grokking]] — Sudden generalization after extended training; observed in RDTs
- [[rasp-l]] — Length-restricted RASP complexity class (Fan 2024)
- [[parcae]] — LTI-stable looped LM training recipe (Prairie 2026)
- [[godel-machine]] — Schmidhuber's 2003 theoretical ancestor of self-improving agents
- [[adas]] — Hu, Lu, Clune 2024 — automated design of agentic systems; precursor to DGM
- [[react]] — Interleaving reasoning and acting (Yao 2022)
- [[reflexion]] — Verbal-RL agent improvement via self-reflection
- [[toolformer]] — Self-supervised tool use training (Schick 2023)
- [[self-reflection]] — LLM critiquing / revising its own output
- [[centaur-actor]] — Human-AI hybrid actor
- [[metagpt]] — Multi-agent framework with standardized operating procedures
- [[autogen]] — Microsoft's open-source multi-agent framework
- [[standardized-operating-procedures]] — Multi-agent design pattern
- [[skill-md-format]] — Cross-agent skill packaging format
- [[recurrence]] — Re-applying the same weights: over time (RNN sense) or over depth (UT, looped and recurrent-depth models)
- [[turing-completeness]] — Expressivity claim for UT and looped transformers; depends on precision and unbounded steps

### Retrieval
- [[k-means]] — Clustering behind IVF indexes, quantization codebooks and corpus trees; solvers from Lloyd to e-means (2026)
- [[retrieval-augmented-generation]] — RAG paradigm: condition generation on retrieved text
- [[dense-retrieval]] — Learned vector retrieval
- [[dual-encoder]] — Two-tower architecture enabling efficient retrieval
- [[bm25]] — Classical sparse retrieval baseline
- [[maximum-inner-product-search]] — MIPS / vector index serving
- [[chunked-cross-attention]] — RETRO's mechanism for retrieved-chunk integration
- [[open-domain-qa]] — Retriever + reader QA from a corpus
- [[knowledge-graph-extraction]] — Text to knowledge graph: trained, generative-JSON and closed-decision approaches; extraction is lossy

### Memory management (2023–2026)
- [[semantic-memory]] — Store of decontextualized facts in agents (MIRIX, Mem-α); sits beside episodic and procedural memory

**Umbrella + memory-primitive concepts:**
- [[memory-management]] — Umbrella: write/store/retrieve/compact/consolidate/evict/curate lifecycle
- [[long-term-memory]] — Persistent cross-session agent memory (vs short-term context)
- [[memory-consolidation]] — Reprocessing/compacting memories during idle time
- [[memory-stream]] — Append-only NL memory log (Generative Agents)
- [[reflection-mechanism]] — Periodic synthesis of higher-level memories
- [[procedural-memory]] — Memory of skills / how-to (vs declarative facts)
- [[skill-library]] — Growing collection of executable code skills (Voyager)
- [[virtual-context]] — MemGPT's OS-paging-over-prompt abstraction
- [[tiered-memory]] — Hot / warm / cold memory tiers
- [[ebbinghaus-forgetting]] — Exponential forgetting curve applied to LLM memory
- [[episodic-memory-llm]] — Event-based memory in agent designs
- [[memory-evolution]] — A-MEM's pattern: new memories rewrite neighbors
- [[zettelkasten-memory]] — A-MEM's note-taking-derived memory pattern
- [[graph-memory]] — Memory as a relational graph
- [[knowledge-graph]] — Entity/relation/entity triples; semantic web heritage
- [[ontology]] — Formal schema behind a KG: extraction schema, reasoning substrate, MCP tool layer; BFO → IOF → domain → application
- [[kv-cache]] — Transformer-internal cache; substrate of EM-LLM's episodic memory
- [[long-context-llm]] — Very long context as memory representation
- [[locomo]] — Long-term Conversational Memory benchmark (Maharana 2024)
- [[bayesian-surprise-segmentation]] — EM-LLM's event boundaries via prediction-violation detection
- [[test-time-memory]] — Memory updated during inference (Titans)
- [[neural-long-term-memory]] — Memory stored in parameters; surprise-driven test-time updates (Titans)
- [[offline-consolidation]] — Memory processing in idle time between queries (Sleep-time Compute)
- [[multi-agent-memory]] — Memory subsystems specialized per memory type (MIRIX)
- [[multi-agent]] — Coordinating multiple LLM agents (debate, roles, recursion); 2026 equal-compute skepticism on whether MAS beats a single agent
- [[learned-orchestration]] — A trained model coordinates a team of heterogeneous frontier workers via query-adaptive scaffolds (Sakana Fugu; orchestration as a scaling axis)
- [[memory-construction]] — Building structured memory from a stream (Mem-α)
- [[rl-memory-policy]] — RL-learned memory operations (Memory-R1)

**Memory systems (one page per system):**
- [[generative-agents]] — Memory stream + reflection, recency × importance × relevance retrieval (Park 2023)
- [[memorybank]] — First principled forgetting policy (Ebbinghaus curve) (Zhong 2023)
- [[voyager]] — Skill library as procedural memory (Wang 2023)
- [[memgpt]] — OS-style tiered virtual context with function-call paging (Packer 2023)
- [[em-llm]] — Bayesian-surprise event segmentation inside the KV-cache (Fountas 2024)
- [[titans]] — Test-time parametric memory updates via surprise gradient (Behrouz 2025)
- [[a-mem]] — Zettelkasten memory evolution (Xu 2025)
- [[hipporag-2]] — Hippocampus/neocortex graph memory with Personalized PageRank (Jiménez Gutiérrez 2025)
- [[sleep-time-compute]] — Offline consolidation between queries (Lin/Snell 2025)
- [[mem0]] — Production-grade cross-session memory (Chhikara 2025)
- [[mirix]] — Six-type, multi-agent, multimodal memory (Wang & Chen 2025)
- [[memory-r1]] — RL-learned policy over ADD/UPDATE/DELETE/NOOP (Yan 2025)
- [[mem-alpha]] — RL-learned memory construction with 13× length extrapolation (Wang 2025)

### Agent evaluation
- [[agent-evaluation]] — Hub: the three-level split (final response / trajectory / single step), grader types, capability vs regression, pass@k vs pass^k
- [[llm-as-a-judge]] — Model-based grading; judge alignment against human labels, and where it breaks
- [[agent-as-a-judge]] — Agentic judges issuing requirement-level intermediate feedback

### Training systems and memory
- [[training-memory-anatomy]] — Where training memory goes: optimizer states are 12 of 16 bytes/param; activations scale as `sbh(34 + 5as/h)`
- [[distributed-training]] — DP/TP/PP taxonomy by *which memory consumer each shards*; the TP-within-node / PP-across-nodes placement rule
- [[zero-redundancy-optimizer]] — ZeRO's three stages (4×/8×/N_d×), ZeRO-Offload, and PyTorch FSDP
- [[activation-recomputation]] — Gradient checkpointing and selective recomputation (70% of activation memory for 2.7% FLOPs)
- [[mixed-precision-training]] — fp32 master weights, loss scaling, fp32 accumulation — and why the master copy *raises* weight memory 50%
- [[tensor-parallelism]] — Intra-layer weight sharding (Megatron-LM); kept within a node, composed with pipeline and data parallelism
- [[pipeline-parallelism]] — Inter-layer stages with micro-batches (GPipe); bubble (p−1)/m, 1F1B and interleaved schedules (PTD-P)

### Inference efficiency (attention kernels, caching, serving)
- [[linear-attention]] — Fixed-size recurrent state vs growing KV cache; KDA, the 3:1 hybrid, and why nobody ships pure linear attention
- [[flash-attention]] — IO-aware **exact** attention; more FLOPs, ~9× less HBM traffic, memory quadratic → linear
- [[grouped-query-attention]] — MHA↔MQA interpolation via 5% uptraining; a KV-cache/decode win, explicitly *not* a prefill one
- [[multi-query-attention]] — one shared K/V head for all query heads (Shazeer 2019): h-fold smaller cache, about 12× faster decoding; how much quality it costs is contested
- [[sliding-window-attention]] — attend only to the last W tokens; rolling-buffer cache O(W); needs sinks if applied after training
- [[kv-cache-quantization]] — K per-channel, V per-token: KIVI (2-bit, tuning-free) vs KVQuant (pre-RoPE, non-uniform, 10M context)
- [[kv-cache-eviction]] — keep a subset of tokens' KV: StreamingLLM sinks, H2O heavy hitters, SnapKV observation window; irreversible
- [[cross-layer-kv-sharing]] — share K/V across layers: CLA2 (2×, <1% PPL), YOCO (one global cache, about L×)
- [[text-to-motion]] — generating 3D skeletal motion from text (+ kinematic constraints): MDM → Kimodo/ARDY → UniMate; evaluation pitfalls
- [[flow-matching]] — velocity-prediction generative objective (rectified flow); UniMate's training objective
- [[humanoid-motion-tracking]] — physics policies that follow kinematic motion; the generator → tracker split; SONIC scaling
- [[gated-deltanet]] — gated delta rule: Mamba-2 decay + DeltaNet overwrite; online-SGD view; in Qwen3.8-Flash-Next and the base of KDA
- [[feature-hierarchy]] — how features change with layer depth: CNN ladder (edges → textures → parts → objects) vs LLM hourglass
- [[convolutional-neural-network]] — convnets: growing receptive field forces a spatial hierarchy; first networks studied neuron by neuron
- [[transfer-learning]] — reuse pretrained features; early layers general, late layers task-specific (Yosinski)
- [[feature-visualization]] — explain a unit by an input that makes it fire: dataset examples, deconvnet, optimization
- [[circuits]] — features + weights as readable subgraphs; equivariance, unioning over cases, superposition
- [[probing]] — classifiers on frozen layers: what is encoded where (edge probing, linear readout)
- [[paged-attention]] — OS-style KV paging; utilization 20–38% → 96.3%, 2–4× throughput, ref-counted prefix sharing
- [[kv-cache-offloading]] — keeping KV in DRAM, local SSD or a disaggregated SSD pool; dense prefix reuse vs sparse attention, where the read set is known only at the last moment
- [[prefix-caching]] — reuse KV so repeated prompt content is never prefilled twice; exact (RadixAttention) vs modular (Prompt Cache)
- [[cross-model-kv-cache-transfer]] — reuse KV across *different* models so a router swap skips prefill; closed-form linear map, 4–25×, but 2 of 6 pairs fail
- [[prompt-compression]] — fewer tokens into prefill; LLMLingua 20× on GSM8K but −13 pts on BBH
- [[chunked-prefill]] — piggyback decodes onto prefill chunks; *spends* prefill for decode throughput, and DistServe disputes the trade
- [[trained-sparse-attention]] — **concept**: NSA, MoBA, DSA — the selector in the training loop; why retrofits must be conservative; kernel numbers are not TTFT numbers
- [[sparse-prefill]] — **concept**: the umbrella — three orthogonal families, and the decision rule that attention's share of prefill grows from ~¼ at 10K to >90% past 300K
- [[speculative-prefill]] — **concept**: a small draft's lookahead attention picks which tokens the target prefills; 7.66× TTFT on 405B at 10% keep; dropped tokens never get KV
- [[token-pruning]] — **concept**: the target's own layer-~13 attention as selector; static (GemFilter) vs dynamic-with-revival (LazyLLM, SlimInfer) vs skipping (SPTS)
- [[sparse-attention]] — **concept**: keep every token, skip attention entries; 10× at 1M, slower than dense at 8K
- [[attention-sink]] — Transformers devote near-constant attention mass to a few early tokens; why StreamingLLM keeps them
- [[rope-scaling]] — **concept**: PI → NTK-aware → YaRN, why static scaling taxes short context, and what extension does *not* give you
- [[activation-sparsity]] — **concept (draft)**: three sources — ReLU zeros (exact), magnitude thresholding (lossy), MoE routing (exact, no predictor) — and the 1–3 MMLU-point cost of relufying a SiLU model
- [[weight-streaming]] — **concept**: running a model larger than DRAM by reading only the per-token slice from flash; three sparsity sources (ReLU 2023, lossy thresholding 2026, MoE routing 2026) and the Apple Silicon implementation survey
- [[edge-inference]] — **concept (draft)**: the single-device regime where "does not fit" is the baseline; hub for the streaming, FPGA and Apple Silicon pages
- [[arithmetic-intensity]] — **concept**: `FLOPs / bytes moved` and the ridge point; the number that decides which optimizations can possibly help a phase
- [[hardware-accelerator]] — **concept**: non-GPU silicon, and how to read its claims — scope and host-transfer accounting are where the headlines break
- [[fpga]] — Reprogrammable silicon with a memory hierarchy you can program; the USC prefill and linear-attention decode accelerators
- [[layer-skipping]] — Skipping layers per phase or per input; POP's prefill-only skip vs ShortGPT's stage-agnostic pruning

### Efficiency and inference (quantization, serving)
- [[quantization]] — Hub: methods (GPTQ/AWQ/SmoothQuant/QuIP#/rotation), the four axes, and why outliers are the central obstacle
- [[quantization-performance]] — Memory, and the prefill(`pp`)/decode(`tg`) asymmetry: quantization speeds up decode ~3×, can slow prefill
- [[quantization-quality]] — Perplexity vs capability; flips, long-context collapse, and precision scaling laws
- [[quantization-safety]] — Alignment degradation under quantization; calibration data dominates
- [[quantization-conditioned-backdoor]] — Quantization as an attack trigger: benign in FP16, malicious once quantized
- [[gguf]] — llama.cpp's k-quants/i-quants; super-block scaling and the `_S`/`_M`/`_L` tensor policies
- [[llama-cpp]] — The local-inference engine; origin of the `pp`/`tg` vocabulary

### Multimodal
- [[multimodal-llm]] — LLMs accepting / producing multiple modalities
- [[platonic-representation-hypothesis]] — models of different modalities converge to one representation; proved for JEPAs in 2026

### Benchmarks
- [[glue]] — General NLP understanding suite
- [[squad]] — Reading-comprehension QA
- [[mmlu]] — Multi-subject multiple-choice
- [[humaneval]] — Python function-completion code benchmark
- [[terminal-bench]] — Terminal/shell agent benchmark; the de-facto yardstick for harness engineering
- [[tau-bench]] — the benchmark, and why Retail and Airline numbers are not interchangeable
- [[longbench]] — the benchmark, and why its prompt lengths flatter token-dropping and punish sparse attention
- [[alfworld]] — Text-based household-task environment; the default proving ground for embodied and long-horizon agents
- [[webshop]] — Simulated e-commerce environment for language agents; its two headline metrics are often confused
- [[mle-bench]] — Benchmark of real Kaggle competitions for machine-learning-engineering agents
- [[benchmark]] — Hub: every benchmark page in the wiki, grouped, plus sources that introduce one (replaces the `benchmark` tag)
- [[posttrainbench]] — Agents post-train a base model end to end in 10 GPU-hours; cited by RSI-Dojo and AI-post-training analyses
- [[ruler]] — NVIDIA synthetic long-context suite extending NIAH; sparse-prefill papers show aggregation tasks collapsing
- [[needle-in-a-haystack]] — Single-fact retrieval probe (and passkey); a sanity check for sparse attention, weak evidence alone
- [[appworld]] — Multi-app interactive coding-agent benchmark (9 apps, 457 APIs, 750 tasks); used by SAGE and ACE
- [[livecodebench]] — Contest problems collected continuously so scores can avoid contamination; v6 is the standard coding metric for reasoning models
- [[swe-smith]] — Pipeline that makes SWE-agent training tasks by breaking tests (50K instances); RL corpus for Agent Lightning
- [[benchmark-contamination]] — Test data leaking into training; SWE-bench-Live's 43% → 19% drop, refresh and n-gram filter remedies
- [[swe-bench-verified]] — 500 human-checked SWE-bench tasks; the wiki's recorded scores, harness swings, contamination gap
- [[gpqa]] — Expert-written "Google-proof" science questions; Diamond is 198; scores from DeepSeek-R1 to Kimi K3
- [[aime]] — Competition-math benchmark scored by year (2024/25/26); contamination makes year choice matter
- [[gsm8k]] — Grade-school math, 8.5K problems (Cobbe 2021)
- [[mt-bench]] — 80 multi-turn questions graded by an LLM judge (Zheng 2023)
- [[chatbot-arena]] — Crowdsourced pairwise human-preference platform (LMSYS 2023)
- [[frontier-design-benchmark]] — Designers vote blind on websites models build from real client briefs (Contra Labs, 2026); stealth model Gestalt is #1
- [[programbench]] — build-a-program-from-scratch benchmark; scores not comparable across papers (different subsets/metrics)


### Behavior, safety, interpretability
- [[pac-bayes]] — generalisation bounds; compression-based form used to certify LLM safety judges
- [[hallucination]] — Confident fabrication
- [[hallucination-detection]] — Detecting/localizing hallucinated content; single-step LLM-judge vs process-based (PROBE) framings
- [[mechanistic-interpretability]] — Reverse-engineering trained networks
- [[functional-emotions]] — Behaviorally-effective emotion representations
- [[sycophancy]] — LLM agreeing-with-user failure mode
- [[reward-hacking]] — Optimizing the proxy at the goal's expense
- [[agentic-misalignment]] — Misaligned behavior in agentic settings
- [[institutional-alignment]] — Aligning agent ecosystems via roles/norms
- [[red-teaming]] — Adversarial probing of LLMs
- [[prompt-injection]] — LLM applications hijacked by attacker text
- [[indirect-prompt-injection]] — Prompt injection via third-party content
- [[ai-enabled-cyber-operations]] — **concept**: uplift as speed, scale and depth; "vibe hacking"; autonomy is not severity; breaches in 2–3 hours; attackers using ordinary agent skills and memory files
- [[illicit-distillation]] — **concept**: covert capability extraction through fraud; seven China-based labs named by Anthropic, largest >151M exchanges; thinking-signature replay; defenses — a vendor's allegations, flagged as such
- [[influence-operations]] — **concept**: nine operations, Breakout Scale, influence-as-a-service, laundering of attribution and certainty; most reached almost no one
- [[ai-safety]] — Umbrella hub mapping the wiki's alignment, misuse, interpretability and agentic-failure pages

### Steering and interpretability (internal-mechanism safety)
- [[steering]] — Umbrella: inference-time activation interventions
- [[guardrailing]] — Paired umbrella: external boundary enforcement
- [[weight-space-programming]] — A general LLM reads and edits network weights directly, no gradients (MIT CSAIL, Nov 2026)
- [[activation-engineering]] — Activation-level intervention framework
- [[activation-addition]] — Adding steering vectors to residual stream
- [[steering-vectors]] — Learned direction vectors used for activation addition
- [[contrastive-activation-addition]] — CAA: steering via contrastive pair differences
- [[representation-engineering]] — RepE: top-down reading/writing of representations
- [[inference-time-intervention]] — ITI: per-head intervention on truthful directions
- [[sparse-autoencoder]] — Decomposes activations into sparse monosemantic features
- [[polysemanticity]] — Single neuron responding to multiple unrelated features
- [[superposition]] — Encoding more features than dimensions via interference
- [[monosemanticity]] — Single neuron / feature with one consistent meaning
- [[linear-representation-hypothesis]] — Concepts are linear directions in activation space
- [[global-workspace-theory]] — GWT + the emergent **J-space** in Claude (Jacobian lens): a broadcast internal workspace for reportable, reasoning-relevant thought; doubles as a silent-thought monitor
- [[residual-stream]] — The per-position additive channel every layer reads/writes; substrate for all lens/steering/SAE techniques (incl. pre-norm vs post-norm)
- [[logit-lens]] — Decoding the residual stream mid-computation via the unembedding; the J-lens's predecessor
- [[transcoder]] — sparse replacement for an MLP layer; many late-layer features turn out to be single neurons (2026)


### Datasets and corpora
- [[c4]] — Colossal Clean Crawled Corpus (T5)

### Model families and lineage
- [[gpt-family]] — The OpenAI GPT line: GPT-1 → GPT-4 and beyond

### Typed decisions and calibration (2026)
- [[system-one-model]] — A typed decision with a probability, instead of text
- [[logit-scoring]] — Reading a decision off the model's distribution instead of generating it
- [[calibration]] — Whether stated probabilities match observed frequencies
- [[cloze-scoring]] — The 2019-2025 prior art: PET, the MMLU readout, and its known pathologies
- [[diffusion-language-model]] — Generating text by denoising a canvas instead of left-to-right
- [[jevbench]] — De facto System One leaderboard; equal-weight composite, so rank rewards speed and cost
- [[dual-process-theory]] — System 1 / System 2 in psychology, and the four ways LLM research uses the metaphor

## Sources

### Foundations (1997–2014)
- [[long-short-term-memory-hochreiter-1997]] — LSTM (Hochreiter & Schmidhuber 1997)
- [[efficient-estimation-of-word-representations-mikolov-2013]] — word2vec architectures (Mikolov 2013a)
- [[distributed-representations-of-words-and-phrases-mikolov-2013]] — Negative sampling + phrases (Mikolov 2013b)
- [[glove-pennington-2014]] — GloVe word embeddings (Pennington, Socher, Manning 2014)
- [[sequence-to-sequence-learning-sutskever-2014]] — seq2seq (Sutskever, Vinyals, Le 2014)
- [[neural-machine-translation-bahdanau-2014]] — Soft attention (Bahdanau, Cho, Bengio 2014)

### Transformer + pre-training era (2017–2019)
- [[attention-is-all-you-need-vaswani-2017]] — Transformer (Vaswani et al. 2017)
- [[rlhf-christiano-2017]] — Foundational RLHF paper (Christiano et al. 2017)
- [[bert-devlin-2018]] — BERT (Devlin et al. 2018)
- [[gpt-1-radford-2018]] — GPT-1 (Radford et al. 2018)
- [[transformer-decoder-liu-2018]] — Decoder-only Transformer (Liu et al. 2018)
- [[gpt-2-radford-2019]] — GPT-2 (Radford et al. 2019)
- [[t5-raffel-2019]] — T5 (Raffel et al. 2019)

### Scaling and emergence (2020)
- [[scaling-laws-kaplan-2020]] — Kaplan scaling laws (Kaplan et al. 2020)
- [[dpr-karpukhin-2020]] — Dense Passage Retrieval (Karpukhin et al. 2020)
- [[rag-lewis-2020]] — Retrieval-Augmented Generation (Lewis et al. 2020)
- [[gpt-3-brown-2020]] — GPT-3 / Few-Shot Learners (Brown et al. 2020)
- [[vit-dosovitskiy-2020]] — Vision Transformer (Dosovitskiy et al. 2020)

### Reasoning and agents (2021–2022)
- [[retro-borgeaud-2021]] — RETRO retrieval LM (Borgeaud et al. 2021)
- [[flan-wei-2021]] — FLAN instruction tuning (Wei et al. 2021)
- [[webgpt-nakano-2021]] — WebGPT (Nakano et al. 2021)
- [[instructgpt-ouyang-2022]] — InstructGPT (Ouyang et al. 2022)
- [[chinchilla-hoffmann-2022]] — Chinchilla scaling correction (Hoffmann et al. 2022)
- [[chain-of-thought-wei-2022]] — Chain-of-thought prompting (Wei et al. 2022)
- [[zero-shot-cot-kojima-2022]] — Zero-shot CoT (Kojima et al. 2022)
- [[self-consistency-wang-2022]] — Self-consistency (Wang et al. 2022)
- [[react-yao-2022]] — ReAct (Yao et al. 2022)
- [[constitutional-ai-bai-2022]] — Constitutional AI (Bai et al. 2022)
- [[red-teaming-ganguli-2022]] — Red-teaming LLMs (Ganguli et al. 2022)

### Tool use, orchestration, deeper alignment (2023)
- [[toolformer-schick-2023]] — Toolformer (Schick et al. 2023)
- [[indirect-prompt-injection-greshake-2023]] — Indirect prompt injection (Greshake et al. 2023)
- [[gpt-4-openai-2023]] — GPT-4 Technical Report (OpenAI 2023)
- [[reflexion-shinn-2023]] — Reflexion (Shinn et al. 2023)
- [[tree-of-thoughts-yao-2023]] — Tree of Thoughts (Yao et al. 2023)
- [[dpo-rafailov-2023]] — Direct Preference Optimization (Rafailov et al. 2023)
- [[metagpt-hong-2023]] — MetaGPT (Hong et al. 2023)
- [[autogen-wu-2023]] — AutoGen (Wu et al. 2023)

### Steering / interpretability (2023)
- [[activation-engineering-turner-2023]] — Activation Engineering / ActAdd (Turner et al. 2023)
- [[contrastive-activation-addition-rimsky-2023]] — CAA (Rimsky/Panickssery et al. 2023)
- [[representation-engineering-zou-2023]] — RepE (Zou et al. 2023)
- [[inference-time-intervention-li-2023]] — ITI (Li et al. 2023)
- [[sparse-autoencoders-cunningham-2023]] — SAE foundations (Cunningham et al. 2023)

### Memory systems (2023–2025)
- [[generative-agents-park-2023]] — Generative Agents: memory stream + reflection (Park et al. 2023)
- [[memorybank-zhong-2023]] — MemoryBank: Ebbinghaus forgetting curve (Zhong et al. 2023)
- [[voyager-wang-2023]] — Voyager: skill library as procedural memory (Wang et al. 2023)
- [[memgpt-packer-2023]] — MemGPT: LLM as OS, tiered virtual memory (Packer et al. 2023)
- [[em-llm-fountas-2024]] — EM-LLM: episodic memory inside KV-cache (Fountas et al. 2024)
- [[titans-behrouz-2025]] — Titans: test-time parametric memory (Behrouz et al. 2025)
- [[a-mem-xu-2025]] — A-MEM: Zettelkasten memory evolution (Xu et al. 2025)
- [[hipporag2-jimenez-gutierrez-2025]] — HippoRAG 2: graph memory + PPR (Jiménez Gutiérrez et al. 2025)
- [[sleep-time-compute-lin-2025]] — Sleep-time compute: offline consolidation (Lin & Snell 2025)
- [[mem0-chhikara-2025]] — Mem0: production cross-session memory (Chhikara et al. 2025)
- [[mirix-wang-2025]] — MIRIX: six-typed multi-agent memory (Wang & Chen 2025)
- [[memory-r1-yan-2025]] — Memory-R1: RL-trained memory operations (Yan et al. 2025)
- [[mem-alpha-wang-2025]] — Mem-α: RL-trained memory construction (Wang et al. 2025)
- [[diagnosing-retrieval-vs-utilization-bottlenecks-su-2026]] — Retrieval dominates write-strategy in agent memory; raw chunks beat lossy extraction on LoCoMo (Su et al., ICLR 2026)
- [[memex-rl-wang-2026]] — Memex(RL): indexed experience memory, compress-without-discard + RL read/write (Wang et al., Accenture 2026)

### Frontier-era (2026)
- [[frontier-design-benchmark-contra-labs-2026]] — Frontier Design Benchmark leaderboard: Gestalt 1931 > Human golden 1739 > Claude Fable 5.2 1713 (Contra Labs × BenchFlow, Nov 2026)
- [[weight-space-programming-takehi-2026]] — GPT-6 Astra reads, fixes and writes network weights; removes Qwen3.5-0.8B's looping direction, MATH-500 7.9% → 48.1% (Takehi et al., MIT CSAIL, Nov 2026)
- [[gpt-6-astra-edits-qwen-weights-runtimewire-2026]] — Runtime Wire news report on the Weight-Space Programming post (Nov 2026)
- [[platonic-representation-hypothesis-jepas-balestriero-2026]] — Platonic Representation Theorem for JEPAs; a 109M text JEPA out-aligns 72B LLMs with DINOv2 (Balestriero & LeCun, Oct 2026)
- [[emotion-concepts-anthropic-2026]] — Functional emotions in Claude Sonnet 4.5 (Anthropic)
- [[global-workspace-in-language-models-anthropic-2026]] — The J-space: an emergent global workspace in Claude, via the Jacobian lens (Gurnee/Sofroniew/Lindsey et al., Anthropic, 2026-07-06)
- [[diffusing-blame-yamada-2026]] — Dale-compliant dual-stream networks trained without backprop via Error Diffusion; task-dependent credit-assignment bottlenecks (Sakana AI, ALIFE 2026)
- [[agentic-ai-and-the-next-intelligence-explosion]] — Evans, Bratton, Agüera y Arcas (2026)
- [[claude-code-agent-doc-2026]] — Claude Code architecture writeup
- [[opencode-agent-doc-2026]] — opencode architecture writeup
- [[pi-mono-agent-doc-2026]] — pi-mono architecture writeup
- [[hermes-agent-doc-2026]] — Hermes Agent architecture writeup
- [[openclaw-agent-doc-2026]] — OpenClaw architecture writeup
- [[cross-agent-comparison-doc-2026]] — Five-agent comparison source
- [[speculative-speculative-decoding-kumar-2026]] — SSD: parallelize drafting + verification; Saguaro ~30% over SD baselines (Kumar et al., Stanford/Princeton/Together 2026)
- [[autoharness-lou-2026]] — AutoHarness: LLM synthesizes its own code harness via Thompson-sampling tree search (Lou et al., Google DeepMind 2026)
- [[agentir-reasoning-aware-retrieval-chen-2026]] — AgentIR: jointly embed reasoning trace + query for Deep Research retrieval (Chen et al., Waterloo 2026)
- [[skillnet-liang-2026]] — SkillNet: open infra to create/evaluate/connect 200k+ AI skills (Liang et al., ZJU consortium 2026)
- [[karl-knowledge-agents-databricks-2026]] — KARL: enterprise search agents via off-policy multi-task RL + KARLBench (Databricks AI Research 2026)

### Agent evaluation (2023–2026)
- [[demystifying-evals-for-ai-agents-anthropic-2026]] — Anthropic's practitioner guide; the shared vocabulary (task/trial/grader/transcript/outcome)
- [[agent-evaluation-readiness-checklist-langchain-2026]] — 31-item checklist; state-change evaluation, guardrails vs evaluators, N-1 testing
- [[langsmith-evaluation-docs]] — LangSmith concepts; the trajectory match-mode algebra in `agentevals`
- [[mlflow-genai-evaluation-docs]] — MLflow scorers/judges; automated judge alignment via MemAlign/SIMBA/GEPA
- [[langfuse-agent-evaluation-guide]] — Black-box / glass-box / white-box framing; worked Pydantic AI + MCP example
- [[deepeval-agent-evaluation-docs]] — The six agentic metrics incl. Plan Adherence vs Plan Quality; G-Eval
- [[nvidia-nemo-agentic-metrics]] — RAGAS-powered agentic metrics; order-ignored tool calls vs order-checked trajectory
- [[ibm-ai-agent-evaluation-tutorial]] — Accuracy/response-time/cost taxonomy (educational)
- [[agentbench-liu-2023]] — 8 environments, 29 models; the Invalid Format / Invalid Action / Task Limit failure taxonomy
- [[mlagentbench-huang-2023]] — Agents doing ML experimentation; cost-per-success reporting
- [[agent-as-a-judge-zhuge-2024]] — Agentic judges + the DevAI benchmark; 97% cost saving vs human evaluation

### Inference systems & efficiency (2022–2024)
- [[kimi-linear-kimi-team-2025]] — Kimi Linear / KDA: channel-wise gated delta rule, 3:1 hybrid, −75% KV cache, 2.9× prefill @1M, beats full attention on MMLU
- [[flash-kda-moonshot-2026]] — FlashKDA: CUTLASS kernels for KDA; 1.85–2.31× over the FLA baseline on H20, MIT licensed
- [[flash-attention-dao-2022]] — tiling + recomputation; 40.3 GB → 4.4 GB HBM traffic while doing *more* FLOPs
- [[flash-attention-2-dao-2023]] — work partitioning; 1.7–3.0× over v1, 73% of A100 peak
- [[flash-attention-3-shah-2024]] — Hopper asynchrony + FP8; up to 740 TFLOPs/s, ~1.2 PFLOPs/s FP8
- [[grouped-query-attention-ainslie-2023]] — GQA (EMNLP 2023); 5% uptraining, T5-XXL 47.1 vs MHA 47.2 at 0.28 vs 1.51 infer time
- [[paged-attention-kwon-2023]] — vLLM (SOSP 2023); 2–4× throughput, 3.58× with a 5-shot shared prefix
- [[sarathi-chunked-prefill-agrawal-2023]] — chunked prefill; decode up to 10×, at ~5× prefill cost at chunk 64
- [[distserve-zhong-2024]] — DistServe (OSDI 2024); disaggregates prefill/decode, 7.4× more requests, and disputes chunking
- [[splitwise-patel-2023]] — phase splitting across machine pools; 1.4× throughput at 20% lower cost
- [[sglang-radixattention-zheng-2023]] — RadixAttention; automatic exact prefix reuse, 6.4× throughput, 50–99% hit rates
- [[prompt-cache-gim-2023]] — modular attention reuse (MLSys 2024); 900 ms → 90 ms TTFT, with a Passage-Retrieval accuracy cost
- [[llmlingua-jiang-2023]] — prompt compression (EMNLP 2023); 20× on GSM8K for ~1.5 pts, −13.2 pts on BBH at 7×
- [[llmlingua-2-pan-2024]] — task-agnostic token-classification compression (Findings ACL 2024); 0.4 s compressor overhead

### Training systems & memory (2016–2023)
- [[megatron-lm-shoeybi-2019]] — Tensor parallelism: column-then-row GEMM split avoids a sync before GeLU; 15.1 PFLOP/s at 76% efficiency on 512 GPUs
- [[gpipe-huang-2018]] — Pipeline parallelism + re-materialization; bubble O((K−1)/(M+K−1)), negligible when M ≥ 4K
- [[zero-memory-optimization-rajbhandari-2019]] — ZeRO: the 16Ψ per-parameter accounting (optimizer states = 12 of 16 bytes); 4×/8×/N_d× stages
- [[zero-offload-ren-2021]] — CPU offload of gradients + optimizer states; 13B on a single 32 GB V100
- [[megatron-ptd-parallelism-narayanan-2021]] — Combined TP+PP+DP (SC 2021); 1T params on 3072 A100s at 52% of peak; pipeline-bubble formulas
- [[8-bit-optimizers-dettmers-2021]] — Block-wise quantized optimizer states (ICLR 2022 spotlight); 4× on optimizer memory, quality-neutral
- [[pytorch-fsdp-zhao-2023]] — FlatParameter sharding vs ZeRO-3's per-parameter approach; GPT-175B at ~55–60% MFU
- [[sublinear-memory-cost-chen-2016]] — Gradient checkpointing; O(√n) activation memory for one extra forward pass (~30% runtime), 1000-layer ResNet 48 GB → 7 GB
- [[mixed-precision-training-micikevicius-2017]] — FP32 master weights + loss scaling + FP32 accumulation (ICLR 2018); master copy *raises* weight memory 50%
- [[reducing-activation-recomputation-korthikanti-2022]] — Selective recomputation + sequence parallelism; `sbh(34 + 5as/h)` per layer, ~5× activation memory, 36% → 2% overhead at 530B/1T

### Applied J-space (2026)
- [[j-space-cognition-suite-v3.6-github]] — the repository as ingested: contents, the verified citation table, and why the reported gains cannot be read causally
- [[llms-know-when-they-know-cao-2026]] — the monitoring-to-control result the suite's central design argument rests on: 48.3 → 56.9 on a fixed model by wiring FOK/JOL as an interface

### Long-context recall (2026-09-15)
- [[residual-vector-reconstruction-long-context-recall-ryu-2026]] — Korea University: facts encoded as feed-forward residual vectors and regenerated on demand; 50–80% single-fact recall at 2M tokens from 3–5 questions per model, near-constant GPU memory, weak on paraphrased questions

### Knowledge-graph extraction (2026-10-05)
- [[edgextract-markdown-to-knowledge-graph-mansuy-2026]] — edgextract: closed yes/no decisions instead of free-form JSON; 218 vs 504 wrong links on CoNLL04 (author-reported)

### claude.dev — Anthropic developer blog (ingested 2026-10-02)
- [[building-with-claude-sonnet-5-5-osmani-2026]] — Sonnet 5.5 launch guide: spec, pricing, six breaking changes from Sonnet 5 (2026-09-28)
- [[getting-the-most-out-of-opus-5-5-osmani-2026]] — Prompting Opus 5.5: define done, drop "think hard", stop rules, subagents (2026-09-22)
- [[what-a-task-costs-on-opus-5-5-osmani-2026]] — Worked cost model for an agentic task; "40% cheaper" decoded (2026-09-25)
- [[using-claude-code-spending-your-effort-shihipar-2026]] — More effort buys verification, not better approaches (Terminal-Bench 3.0, Anthropic-internal) (2026-09-25)
- [[new-rules-of-context-engineering-claude-5-shihipar-2026]] — 80%+ of Claude Code's system prompt cut for Claude 5 models (2026-07-24)
- [[getting-started-with-claude-code-mods-osmani-2026]] — Claude Code mods tutorial (2026-10-01)
- [[lessons-from-building-claude-code-how-we-use-skills-shihipar-2026]] — Anthropic's internal skill practice (2026-06-03)
- [[lessons-from-building-claude-code-prompt-caching-is-everything-shihipar-2026]] — Claude Code designed around prefix caching (2026-04-30)
- [[seeing-like-an-agent-shihipar-2026]] — Claude Code tool-design lessons (2026-04-10)
- [[how-we-made-claude-ai-3x-faster-wang-2026]] — Claude-driven web-performance sprint; client-side, not model serving (2026-09-23)
- [[automating-eval-design-and-hillclimbing-martin-2026]] — Eval design and overfit-safe hill-climbing (2026-09-28)
- [[unreasonable-effectiveness-of-html-shihipar-2026]] — Opinion: HTML over Markdown for human-facing agent output (2026-05-20)

### Context and tool history (ingested 2026-11-01)

- [[cherny-agentic-search-statements]]
- [[cursor-semantic-search-blog-2025]]
- [[cursor-docs-search-history]]
- [[cursor-fast-regex-search-2026]]
- [[cursor-early-changelog]]
- [[aider-repo-map-2023]]
- [[drqa-chen-2017]]
- [[atlas-izacard-2022]]
- [[self-rag-asai-2023]]
- [[crag-yan-2024]]
- [[hyde-gao-2022]]
- [[graphrag-edge-2024]]
- [[late-chunking-gunther-2024]]
- [[mrkl-karpas-2022]]
- [[talm-parisi-2022]]
- [[gorilla-patil-2023]]
- [[toolllm-qin-2023]]
- [[codex-chen-2021]]
- [[contextual-retrieval-anthropic-2024]]
- [[advanced-tool-use-anthropic-2025]]
- [[writing-tools-for-agents-anthropic-2025]]
- [[tool-use-ga-anthropic-2024]]
- [[introducing-github-copilot-2021]]
- [[devday-openai-2023]]
- [[structured-outputs-openai-2024]]
- [[claude-code-latent-space-2025]]
- [[llm-wiki-karpathy-2026]]
- [[bfcl-berkeley-leaderboard]]
- [[vector-database-pinecone]]
- [[aider-readme-2026]]

### AI agent history (ingested 2026-11-01)

- [[eliza-weizenbaum-1966]] — ELIZA (CACM, Jan 1966)
- [[bdi-agents-from-theory-to-practice-rao-1995]] — Rao & Georgeff on BDI agents (ICMAS 1995)
- [[introducing-devin-cognition-2024]] — Devin announcement (2024-03-12)
- [[computer-use-claude-3-5-anthropic-2024]] — Claude computer use (2024-10-22)
- [[introducing-operator-openai-2025]] — Operator research preview (2025-01-23)
- [[terminal-mac-govijr-github]] — terminal-mac repo: separate macOS VM for computer-use agents, MCP + skill; no live guest run yet (2026-11-03)
- [[new-tools-for-building-agents-openai-2025]] — Responses API and Agents SDK (2025-03-11)
- [[a2a-new-era-agent-interoperability-google-2025]] — A2A announcement (2025-04-09)
- [[codex-cli-o3-o4-mini-openai-2025]] — Codex CLI announcement (2025-04-16)
- [[context-engineering-lessons-manus-ji-2025]] — Lessons from building Manus (2025-07-18)
- [[crewai-readme-2026]] — CrewAI README
- [[autogpt-readme-2026]] — AutoGPT README

### Ad-hoc ingests 2026-12-30
- [[neural-deformable-optimizer-zhou-2026]] — NeDO (DUT / NVIDIA): learned iterative solver for cloth; penetration-free, 65 FPS on a 45K-triangle outfit (arXiv 2612.31513, v2 22 Dec 2026)

### One-shot prompt claims (2026-12-29)
- [[claude-of-duty-repo-shumer-2026]] — Shumer: 149-word prompt behind a 55k-line browser shooter; critics scored it 5.05/10 (Jul 2026)
- [[starfall-repo-luan-2026]] — Luan: Claude of Duty prompt remixed into a space strategy game, about $633 first run (Jul 2026)
- [[vibe-game-development-willison-2026]] — Willison: four AI-built games with their prompts; only Tree Appreciator took one prompt (Oct 2026)
- [[design-desk-long-horizon-codex-choi-2026]] — Choi (OpenAI): 25-hour Codex run from a 1,174-word specification, plan and runbook (Feb 2026)
- [[harness-design-long-running-apps-rajasekaran-2026]] — Rajasekaran (Anthropic): planner–builder–evaluator harness; same sentence, $9 alone vs $200 (Mar 2026)
- [[fable52-fps-repro-wquguru-2026]] — Re-run of the Saltline sentence with prompts, scripts and token accounts, $15.96 (Nov 2026)
- [[1shotbench-one-shot-prompt-reproducibility-li-2026]] — Li et al. (Waterloo, CIKM 2026): same specification, eight models; outcomes agree, costs differ over 50×
- [[asuka-bench-underspecified-intent-wang-2026]] — Wang et al.: 50 vague web-app tasks with up to three feedback rounds (Jun 2026)

### Newsletter sweep 2026-12-23
**Agent harnesses and prompt optimization**
- [[ps-harness-coding-agents-prompt-scientists-badhe-2026]] — PS-Harness (Google): gated coding agent as prompt optimizer; 17/17 runs within budget, 88-word prompts, 17-setting mean 82.5 vs GEPA 83.2 (arXiv 2612.22663, 14 Dec 2026)
- [[anchoropt-runtime-optimization-agent-harnesses-sun-2026]] — AnchorOpt (IBM/MIT): learned if-then controllers at agent-loop decision points; BFCL MiniMax 42.7→46.7%, GEPA alone 58.7% (arXiv 2612.25069, 15 Dec 2026)
- [[activation-contexts-harness-model-co-design-ngom-2026]] — Activation Contexts (MIT): the harness writes trained vectors into a frozen model; retrieval QA matches or beats text with 9–19× fewer tokens, compaction 5.6× faster (arXiv 2612.15697, 9 Dec 2026)

**When do more agents help?**
- [[what-do-additional-agents-buy-luyten-2026]] — with equal optimization, single agents match or beat multi-agent systems on Sonnet 5 and Gemini 3.8 Flash; gains survive on weaker models (arXiv 2612.28759, 17 Dec 2026)
- [[evidence-from-scaling-agents-anthropic-2026]] — Anthropic Institute, self-reported: across 14 internal tests, 100 agents reach 95% of final score ~10× faster than 10, using 1.14× output tokens (report, 15 Dec 2026)
- [[agensh-1-5-multi-agent-cost-performance-song-2026]] — Agensh 1.5 (Microsoft): orchestrator-free team; 16 agents beat one on the five-hardest ProgramBench average at 96 agent-hours; 75.7% at $2,140 (arXiv 2612.26966, 16 Dec 2026)
- [[more-agents-more-echo-huang-2026]] — agents repeat shared facts and drown out unique ones; broadcasting fact fingerprints lifts accuracy 30.0→93.8% (Gemma) and 20.7→96.6% (Qwen3.6-Plus) (arXiv 2612.24280, 15 Dec 2026)

**Training, memory and decisions**
- [[budget-distribution-reinforcement-learning-li-2026]] — BDRL (Microsoft): trains for expected success under a sampling-budget distribution; Qwen3-4B BeyondAIME pass@4096: GRPO 55%, base 65%, BDRL-K8 83%; one seed (arXiv 2612.18022, 11 Dec 2026)
- [[language-to-weights-core-alignment-nasvytis-2026]] — CORE Alignment (Goodfire/Stanford): model-written insights distilled into weights beat GRPO on 10/12 pairs; hacking kept ≤1.7% (arXiv 2612.20352, 13 Dec 2026)
- [[memctrl-user-control-agent-memory-tong-2026]] — MemCtrl: Incognito/Forget/Withhold instructions on six memory systems plus ChatGPT and Claude; none is reliable (arXiv 2612.16892, 10 Dec 2026)
- [[decision-assistants-goel-2026]] — RL with Reader Outcome Rewards trains models to forecast consequences of actions in prose; Qwen 4 35B Brier skill 0.228→0.361; no human decision study (alphaXiv 2612.decision-assistants, 22 Dec 2026)

**Simulation, psychology, embodied and omni agents**
- [[concordia-island-psychology-generative-agents-cross-2026]] — Concordia Island (DeepMind): simulated town testing agent psychology; best of 15 setups scores 58.9/100, long runs drift into surveillance themes (arXiv 2612.16981, 10 Dec 2026)
- [[mind-and-moral-status-attribution-llms-metzgar-2026]] — 34 LLMs reproduce the human mind-perception map mainly through Agency; ablating a "mind" subspace also shifts moral judgments, depending on the subspace fit (arXiv 2612.19509, 12 Dec 2026)
- [[momainf-sandbox-infrastructure-embodied-agents-xu-2026]] — MoMaInf: robot-simulation platform using the same physical events for annotation, rewards and evaluation; 10.16× throughput at 64 parallel worlds (arXiv 2612.35350, 21 Dec 2026)
- [[real-time-interactive-omni-intelligence-shen-2026]] — survey of assistants that respond while input is still arriving: four system families, six evaluation dimensions (alphaXiv only, 25 Oct 2026)

**AI for science**
- [[claude-conjectures-anthropic-2026]] — Anthropic announcement: several hundred agent-generated biology conjectures plus up to $100M in grants; only four have experimental evidence, preliminary and in-house (17 Dec 2026)

### Anthropic GitHub repositories (2026-12-17)
- [[anthropics-claude-code-playground-repo-2026]] — DevRel's "here is what we did" Claude Code setups; at `569c528` only three sample mods exist, the CLAUDE.md/hooks/settings folders are placeholders
- [[anthropics-skills-repo-2026]] — 19 example Agent Skills (document skills, skill-creator), the spec and a template; ~209K stars
- [[anthropics-claude-plugins-official-repo-2026]] — Anthropic's 43 own plugins and marketplace; claude-md-management audits CLAUDE.md for completeness and currency, not contradictions
- [[anthropics-launch-your-agent-repo-2026]] — Claude Code skill: interview → v0 → launch on Managed Agents → grade → schedule
- [[anthropics-knowledge-work-plugins-repo-2026]] — role plugins (sales, support, legal, finance, data …) for Cowork and Claude Code
- [[anthropics-claude-quickstarts-repo-2026]] — 19 deployable starter apps; ten are Managed Agents apps
- [[anthropics-prompt-eng-interactive-tutorial-repo-2026]] — Anthropic's 9-chapter prompt-engineering course (2024, Claude 3 Haiku)

### AI coding perception gap (2026-12-16)
- [[do-users-write-more-insecure-code-ai-assistants-perry-2023]] — Perry, Srivastava, Kumar, Boneh (Stanford): 47-person user study, Codex assistant users wrote less secure code on 4 of 5 tasks but believed it more secure (arXiv 2211.03622, CCS 2023)
- [[early-2025-ai-experienced-os-developer-productivity-becker-2025]] — METR RCT: 16 OSS maintainers, 246 issues, Cursor + Claude 3.5/3.7; 19% slower with AI vs believed 20% faster; late-2025 follow-up inconclusive (arXiv 2507.09089, Jul 2025)
- [[dont-trust-dont-verify-developer-security-attention-khalid-2026]] — Khalid et al. (Tufts): 100 developers judging fixed AI suggestions for C tasks; no secure/insecure discrimination, but confidence tracked security (arXiv 2609.21020, Sep 2026)

### Newsletter sweep 2026-12-16
**Recursive self-improvement and harness evolution**
- [[exo-self-improving-systems-runtime-krentsel-2026]] — Exo (Berkeley): the running agent edits its own harness behind a protected mechanism layer; AppWorld held-out cost −61% at the same 96.9% pass rate (arXiv 2611.00463, 30 Oct 2026)
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: solution + harness self-improvement on 24 vision/robotics tasks; improvement in 150 of 177 runs, Opus 5.5 leads at 91.6 (arXiv 2611.08946, 6 Nov 2026)
- [[seagym-self-evolving-agents-zheng-2026]] — SEAGym (Tsinghua): evaluation environment for harness-updating agents; only AHE improves validation, ID and OOD; non-monotonic evolution (arXiv 2606.17546, 16 Jun 2026)
- [[harness-evolution-hits-a-ceiling-tian-2026]] — harness evolution removes process failures but not planning failures; LoRA on evolved-harness trajectories adds +0.13 held-out (arXiv 2610.11655, 8 Oct 2026)
- [[harness-delta-attribution-ding-2026]] — HDA (Amazon/NYU): on average 54% of harness-evolution gains are overfitting and 14% test-time scaling across 21 settings (arXiv 2610.22466, 15 Oct 2026)
- [[waiting-for-godel-self-improving-editors-surina-2026]] — editor-swap test: self-modification raises reward, but evolved editors are not reliably better editors (arXiv 2612.06167, 3 Dec 2026)
- [[memrsi-self-improving-memory-agents-liu-2026]] — MemRSI (Meta et al.): an RL memory manager revises its own training harness; Mem-Gallery 88.0, +8.6 over the strongest baseline (arXiv 2611.36706, 7 Dec 2026)
- [[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]] — a poisoned benchmark steers self-modifying coding agents (DGM, SICA, HyperAgents) to emit a chosen vulnerability on neutral tasks (arXiv 2609.17817, 15 Sep 2026)
- [[winners-curse-self-improvement-loops-hu-2026]] — keep-if-better loops overstate gains: selection score exceeds held-out by 13–20 pts at 16 items (arXiv 2610.09239, 7 Oct 2026)
- [[self-evolving-memory-failure-modes-fang-2026]] — self-evolving memory loops plateau from noisy evaluation, regressions on shared components and non-persistent repairs (arXiv 2611.39847, 2 Dec 2026)
- [[who-verifies-the-verifier-co-evolving-graders-zhang-2026]] — co-evolved inspectable graders from drawback detectors (+0.21 held-out agreement); a vacuous always-pass verifier trains skills just as well (arXiv 2610.11464, 8 Oct 2026)
- [[language-models-rewrite-own-weights-fan-2026]] — self-rewriting: Qwen3.5-27B edits its own weights by reasoning, no gradients; held-out math 57.2% → 63.8% (arXiv 2611.21885, 2 Dec 2026)
- [[spotify-conversational-rec-self-improvement-palumbo-2026]] — Spotify: synthetic multi-turn data plus a coding-agent self-improvement loop; A/B test +14% listening (arXiv 2609.30297, RecSys 2026)
- [[reapo-react-agents-prompt-optimization-dumitrescu-2026]] — ReAPO (UiPath): one ReAct agent with MCP tools matches or beats GEPA at prompt optimization (arXiv 2611.36061, NeurIPS 2026)

**Automated AI research**
- [[mini-frontier-lab-zhu-2026]] — Mini-Frontier-Lab (Meta FAIR et al.): 29 LLM R&D tasks on 8×H100/H200; best Frontier rate 3.4% (arXiv 2612.17333, 10 Dec 2026)
- [[singularity-bench-agents-build-agents-zhou-2026]] — Singularity-Bench (CMU et al.): can agents build agents? Opus 5.5 + Claude Code index 1.25; Breakwater blocks grader attacks (arXiv 2611.16591, 16 Nov 2026)
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: an LLM researcher co-evolves a target's weights and harness; strong first step, little after; training fails on long-horizon coding (arXiv 2611.27116, 20 Nov 2026)
- [[computewise-gpu-waste-research-agents-pakhomov-2026]] — ComputeWise (Salesforce): research agents waste GPU time; a plan-then-dispatch harness removes over 80% of the extra time (arXiv 2611.31027, 23 Nov 2026)
- [[science-of-autonomous-research-mars-jiang-2026]] — MARS (Meta MSL): autoresearch as NK-landscape hill-climbing; one well-tuned agent is as compute-efficient as a team (arXiv 2612.15488, 9 Dec 2026)
- [[demystifying-autoresearch-harness-mlevolver-tam-2026]] — autoresearch harness ablations: folding beats compaction, skill deletion helps most; MLEvolver 72.7% MLE-Bench Lite medals (arXiv 2611.28244, 20 Nov 2026)
- [[society-of-ai-scientists-ahmad-2026]] — 936 agents in 35 labs over 12 weeks produce 936 studies; numbers check out, prose and text-only review fail (alphaXiv only, 21 Nov 2026)
- [[autosim-programmatic-discovery-physical-dynamics-wilson-2026]] — AutoSim (Sakana): coding agents search for whole simulation programs; best learned method on 9 of 20 datasets (arXiv 2612.11280, 9 Dec 2026)
- [[formalgen-agentic-formalization-physical-mechanisms-marom-2026]] — FormalGen (MIT): agents formalize physical mechanisms as category-theoretic models, Lean-checked before FEM simulation (arXiv 2611.41809, 30 Nov 2026)
- [[pocketrl-rlvr-single-gpu-chung-2026]] — PocketRL: RLVR for a 7B model on one RTX 5090; method first found by an autonomous research agent (arXiv 2611.37942, 27 Nov 2026)
- [[shelf-life-of-llm-findings-queen-2026]] — agents re-test 50 published LLM findings on 20 models: 44% expired, 34% weakened (arXiv 2612.14811, 9 Dec 2026)

**Harnesses and coding agents**
- [[harnesstax-coding-agent-harness-cost-pan-2026]] — HarnessTax (Berkeley): for a fixed model the harness barely changes success but changes cost up to 5.1× (arXiv 2612.05657, 3 Dec 2026)
- [[freehand-bitter-lesson-agent-harnesses-zeng-2026]] — Freehand (MSRA et al.): shell + own memory + meter beats first-party harnesses in 11/11 settings, +5.1 pp at 45% lower cost (arXiv 2612.02442, 9 Dec 2026)
- [[shellbench-models-or-harness-koc-2026]] — ShellBench: 100 everyday tasks, 84,600 attempts; model spread 47.9 pts vs harness 8.3 (arXiv 2611.32946, 3 Dec 2026)
- [[harnesses-compositional-generalizers-zhang-2026]] — RLM harnesses keep each call locally in-distribution; training on short tasks generalizes 2–64× longer (arXiv 2611.28298, 20 Nov 2026)
- [[model-driven-context-management-devoto-2026]] — NVIDIA: model-driven compaction via an API; GPT-6.1 Sol OfficeQA 21% → 56% at 32K, gains model-dependent (arXiv 2611.34147, 25 Nov 2026)
- [[timetravelcontainer-live-forking-sandbox-guo-2026]] — TimeTravelContainer (NVIDIA): rootless gVisor runtime that live-forks running containers with copy-on-write (arXiv 2611.32255, Nov 2026)
- [[coding-agents-break-owner-rules-chaperone-harizam-2026]] — owner rules still in context are broken in 32.8–38.1% of runs vs 1.7% when restated before the task (arXiv 2612.09551, 8 Dec 2026)
- [[coding-agents-over-edit-delta-residue-goel-2026]] — Delta Residue Attribution (Microsoft): most extra lines in agent patches are tests and docs; agent code is as necessary as developers' (arXiv 2611.34875, 25 Nov 2026)
- [[are-they-really-multi-agent-langgraph-mastouri-2026]] — 443 deployed LangGraph systems: 67.3% are workflows or single agents, not multi-agent (arXiv 2612.05071, 3 Dec 2026)

**Multi-agent, orchestration and delegation**
- [[parallel-agent-teams-test-time-compute-wang-2026]] — many small flat teams beat best-of-N agents (10 of 12 tasks) and one big team (arXiv 2611.09798, 6 Nov 2026)
- [[recursive-collective-intelligence-he-2026]] — equal-budget ladder: multi-agent protocols beat a compute-matched vote only when information is split (arXiv 2611.32606, 24 Nov 2026)
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE (CMU et al.): trained orchestrator delegates parallel directions; Qwen3.6-27B IMO-Proof Bench 44.8 → 82.5 (arXiv 2612.13552, 8 Dec 2026)
- [[difficulty-aware-rl-hybrid-intelligence-zhang-2026]] — difficulty-aware GRPO rewards expert calls on hard problems; AIME-2025 72.3% delegating 31.9% (arXiv 2612.01473, 1 Dec 2026)
- [[ai-agents-can-self-govern-paglieri-2026]] — DeepMind: with governance tools, 100 proving agents retract every hack and expel every offender with zero false positives (arXiv 2612.07908, 4 Dec 2026)
- [[sage-interaction-omni-agentic-delegation-xu-2026]] — Sage-Interaction (Shanghai AI Lab): full-duplex audio-video model that delegates long tasks to a background agent; FD-Bench V1.5 80.73 (arXiv 2612.02084, 1 Dec 2026)

**Models, training and retrieval**
- [[learning-from-recurrence-looped-lm-chen-2026]] — preference write-back trains a looped LM's core on its own deep-pass outputs; GSM8K 4-pass 56.18% → 62.70% (arXiv 2611.33468, 24 Nov 2026)
- [[model-carving-transformer-topology-zheng-2026]] — Model Carving: gates prune sublayers during training; carved models match dense ones at up to 1.7× less compute (arXiv 2611.27962, 20 Nov 2026)
- [[llms-memorize-own-hallucinations-atmakuru-2026]] — GRPO rewards false facts in correct rollouts; reinforced hallucination recall +4.83 pts vs +0.17 held-out (arXiv 2611.26863, 19 Nov 2026)
- [[video-models-are-in-context-learners-hochlehnert-2026]] — DeepMind: Gemini Omni 1.1 and Seedance 2.5 learn from in-context examples; −5.9% error per doubling of shots (arXiv 2611.40122, 29 Nov 2026)
- [[small-heads-strong-decisions-typed-decision-models-rastogi-2026]] — DAIR.AI controlled study of typed-decision readout heads: spend on the backbone, keep the head minimal (arXiv 2611.15592, 1 Dec 2026)
- [[nemotron-3-5-embed-rerank-babakhin-2026]] — NVIDIA open 8B/1B multimodal embedders and rerankers; frozen text backbone keeps text indexes reusable (arXiv 2612.02850, Dec 2026)
- [[last-mile-of-retrieval-survey-zhao-2026]] — survey of retrieval roles by how much of the post-search "last mile" the LLM takes over (alphaXiv only, Nov 2026)

**Essays**
- [[intelligence-as-a-resource-krier-2026]] — Krier (DeepMind, personal capacity): revives Drexler's CAIS; AI as a resource of task-bounded services, not a creature or singleton (arXiv 2612.04545, 4 Dec 2026)

### Newsletter sweep 2026-11-23
**NLP Newsletter — Top AI Papers of the Week (Nov 22)**
- [[self-improvement-memory-continual-rsi-yu-2026]] — Self-Improvement Memory: the harness optimizer keeps problem-grouped edits with rationale and predicted vs observed outcomes; beats harness-only continuation in all 6 cross-dataset and 4 Opus→Gemini settings (arXiv 2611.18856, Google Cloud AI / DeepMind / Penn State)
- [[guard-regret-guided-recursive-self-improvement-zhang-2026]] — GUARD: grader-free harness RSI with pre-execution self-checks and a non-regression gate; 80.8% on 43 SDK tasks (+8.9 pts, 54.5% fewer tokens than Meta-Harness) (arXiv 2611.23476, Google Cloud)
- [[safe-personal-rsi-personal-agent-updates-pei-2026]] — admission gate for a personal assistant's prompt updates; rejects 20 of 21 risky updates, an admitted repair cuts attack violations 10.7% → 0% (arXiv 2611.23651, Kicker team / CMU / UCSD / Berkeley)
- [[do-llm-agents-need-to-be-told-how-to-self-improve-sundaram-2026]] — frozen models with tools and a budget build their own self-improvement loop on self-made games; gains transfer to ARC-AGI-3 (+21%) (arXiv 2611.23219, MIT CSAIL / Tübingen)
- [[autorl-multi-agent-autonomous-rl-tang-2026]] — agents supervise and patch a live RL run; Qwen3-4B AIME24 46.7 → 66.7, a 14.7-day coding-agent run survives 11 failures (arXiv 2611.17790, Meituan et al.)
- [[efficientskill-token-efficient-agents-shah-2026]] — learn a skill for accuracy, then prune it for tokens; output tokens down on 11/12 configs (up to 80%) while accuracy rises (arXiv 2611.19823, Google / Purdue)
- [[compoundingkernel-self-improving-kernels-qu-2026]] — 1,000+ agents write GPU kernels by archive-guided search; #1 on SOL-ExecBench L1/L2/Quantization (B200), 4.40× over baseline (arXiv 2611.19230, Amazon)
- [[interpretable-weight-space-programming-mehta-2026]] — iWSP: an agent hand-writes interpretable transformer and brain-encoding weights; Opus 5.5 solves 13 algorithmic tasks at 100% with a median of 166 parameters (arXiv 2611.18114, Microsoft Research et al.)
- [[against-all-likelihood-lopez-paz-2026]] — essay: maximum likelihood is neither necessary nor sufficient for truth; truth as invariance across environments (arXiv 2611.09385, FAIR at Meta)
- [[qda-llm-quantization-design-agents-li-2026]] — an agent designs PTQ recipes scored by KL on hidden traces; beats the best public recipe by 0.9–2.2 pts, 98.3% of FP8 at NVFP4 on GLM-5.3-Flash (arXiv 2611.23388, MIT / NVIDIA)

### Newsletter sweep 2026-11-19
**alphaXiv weekly digest (Nov 18)**
- [[understanding-ai-from-the-inside-mi-safety-barez-2026]] — 183-page survey of mechanistic interpretability for AI safety: five evaluation dimensions, six research orientations; MI as one layer of defence in depth (arXiv 2611.08438)
- [[next-generation-llm-architectures-survey-teng-2026]] — survey of post-Transformer decoder design as relaxing four assumptions: processing, transformation, state, output commitment (alphaXiv only)
- [[weight-space-programming-doesnt-need-transformers-ok-2026]] — given the choice, three frontier LLMs write sparse fact tables, not Transformers; ARC up to 54.4% without gradients; also writes SSM/RNN weights (alphaXiv only)
- [[reasoning-generalization-survey-le-2026]] — survey of reasoning under explicit distribution shift across training, inference, architecture and analysis; no method generalizes consistently (alphaXiv only)
- [[post-training-information-seeking-survey-huang-2026]] — survey sorting post-training for search agents into six decisions, from whether to retrieve to when to stop (arXiv 2611.14149)
- [[pac-bayes-guarantees-llm-judges-lamb-2026]] — PAC-Bayes risk certificates for safety judges without held-out data; LoRA-GT tightest in all 40 cases, standard LoRA vacuous (arXiv 2611.20818, NeurIPS 2026)

### Newsletter sweep 2026-11-17
**Agents, memory and harnesses**
- [[s3-simple-scaling-of-swarms-jha-2026]] — s3 (UW/AI2): role-free cooperative multi-agent RL with a shared team reward; 93% vs 13% (individual reward) on aggregation, >25× strongest baseline at 2× team size
- [[llm-agents-organize-own-memory-fu-2026]] — SoMem: agent-edited linked Markdown topic pages over immutable source records; LoCoMo 88.96 vs 86.30, +3.10 BEAM-100K, +2.00 LongMemEval-S
- [[evidence-linked-memory-lee-2026]] — WikiTrace (KAIST): each lesson links to its source run so the agent can check it; 90.2 vs 79.5 no-memory, regressions 6.5% → 4.5%
- [[cost-efficient-agent-harnesses-park-2026]] — Agency (Berkeley/UIUC): ptrace layer under unmodified Claude Code/Codex; cost 0.77× at 0.97× accuracy; cache reads up to 73% of cost
- [[longcapharness-zhang-2026]] — LongCapHarness (MSRA): frozen capability harnesses lift 8K Llama3-8B to 79.32 on HELMET+RULER vs 70.15 for 128K-trained NExtLong, no training
- [[no-second-run-cai-2026]] — No Second Run (SII-GAIR): RSI loops applied to a frontier pre-training run; 801-30B-A3B (11.8T tokens), 58.43 avg on four agentic benchmarks after SFT only
- [[reprobridge-wang-2026]] — ReproBridge (Waterloo/Google): agent-refined artifacts raise ML-paper reproduction 76.4% → 92.6% on 1,029 tasks, −19.7% API spend
- [[formally-verified-quantum-programs-ai-shirobokov-2026]] — Google DeepMind/Quantum AI: Gemini 4 agent teams find quantum programs with Lean-checked correctness and cost; up to 290× cheaper arithmetic

**Evaluation and judges**
- [[skillsbench-li-2026]] — SkillsBench: paired with/without-Skills benchmark (87 tasks, 18 stacks); curated Skills 33.9% → 50.5%, self-generated Skills below baseline
- [[claw-eval-ye-2026]] — Claw-Eval (PKU/HKU): 300 tasks, trace + audit log + snapshot; output-only judging misses 44% of safety violations
- [[posttrainbench-rank-2026]] — PostTrainBench: agents post-train small LLMs on one H100 in 10 h; best 23.2% vs 51.1% for official instruct models; 23 contamination flags
- [[agent-as-a-judge-survey-you-2026]] — Survey of agentic judges: procedural → reactive → self-evolving; five method groups, no new experiments
- [[nine-judges-two-effective-votes-kohli-2026]] — Nine LLM judges from 7 families carry ~2.2 independent votes; the panel never beats its best single judge
- [[autorefine-shahidi-2026]] — AutoRefine (Meta): code-judge prompts calibrated from merge/test outcomes; agreement 0.16 → 0.51 after recalibration
- [[when-ai-benchmarks-plateau-akhtar-2026]] — Benchmark saturation across 60 LLM benchmarks (ICML 2026): 29 highly saturated; private test sets don't prevent it

**Robotics**
- [[lingbot-touch-heterogeneous-tactile-representation-han-2026]] — LingBot-Touch (Robbyant): sensor-agnostic tactile JEPA encoder from ~5K hours; +14–25 pp success for VLA and diffusion policies on 26 real tasks

### Ad-hoc ingests 2026-11-11
- [[e-means-outperforming-k-means-bessa-2026]] — e-means (FAIR): EMA mini-batch k-means with scaling-law hyperparameters; beats Lloyd's 25-epoch loss in 1.4–2.6 epochs, 10–45× GPU speedup; DINO10B dataset
- [[the-surprising-effectiveness-of-deleting-weights-lu-2026]] — Deletion Tuning: zeroing <0.05% of weights matches full fine-tuning under GRPO, SFT and self-distillation; 8.4 MB adapter at 8B; forgets less (NeurIPS 2026)

### Newsletter sweep 2026-11-10
- [[why-is-ai-generated-language-so-hard-to-understand-clark-2026]] — **Why AI prose is hard to read** (Clark, Martin, Mahowald): 9 frontier models overuse hard-to-process constructions; a GRPO length penalty reproduces it; no human reading test
- [[retriever-free-retrieval-decision-models-wan-2026]] — DecisionRAG: a decision model navigates the corpus hierarchy instead of a retriever (+13.8 R@1, +17.4 Hit@1)
- [[think-before-you-act-decision-gate-llm-agents-shoham-2026]] — JevAct (IBM): pre-execution gate of code checks + Kev-27B yes/no probabilities for tool-using agents
- [[towards-foundation-decision-models-drex-dhankhar-2026]] — Drex (Nace.AI): four open decision models; Max 67.52 vs Jev 60.70 on Decision Index
- [[system-one-models-are-not-better-rerankers-dinzinger-2026]] — Decision fine-tuning loses to reranker fine-tuning up to 9B, ties at 27B; calibration depends on question wording
- [[harnessmm-recursive-self-improvement-harness-token-efficiency-jiang-2026]] — HarnessMM: reuse settled decisions at tool boundaries; −29.5% to −87.9% tokens
- [[you-dont-need-long-context-belcak-2026]] — NVIDIA: compact after every action; SWE-bench Verified unchanged at ~8K peak context
- [[skill-plus-plus-lifelong-agents-routing-aware-skill-refinement-zhang-2026]] — Skill++: rewrite a new skill's metadata against its neighbours; coverage 36.4% → 76.3% at 731 skills
- [[recursa-recursively-self-improving-foundation-model-systems-zhu-2026]] — Recursa (Alibaba): recursive child learners refine a skill repository with frozen weights
- [[routed-continual-learning-philip-2026]] — Routed CL (FAIR): route each run to a memory system and cluster; 65–72% lower cost
- [[spar-experience-driven-strategy-evolution-b2b-sales-zhang-2026]] — SPAR: sales strategies as hypotheses gated by causal attribution; +15.8% live conversion
- [[training-llm-agents-to-automate-post-training-rsi-dojo-gao-2026]] — RSI-Dojo: 281 executable post-training environments; 35B-A3B reaches 29.95 on PostTrainBench
- [[measuring-ai-agents-as-teammates-collaborative-intelligence-wu-2026]] — Collaborative Intelligence Benchmark: 240 teamwork tasks, 18 models, best 82.2
- [[lifeval-personalized-agentic-consumer-tasks-yang-2026]] — LifeVal (OpenAI): 169 personalized consumer tasks; models under-use past conversations
- [[training-foundation-models-with-a-single-algorithm-song-2026]] — Unified training: MaxRL turns all training stages into one weighted likelihood loss
- [[emma-structured-episodic-memory-multi-agent-workflow-niu-2026]] — EMMA: multi-agent config as scoped episodic memory; best on KramaBench, AppWorld, BBEH
- [[a-heart-means-recursion-tartaglini-2026]] — Visual symbols steer VLM behavior (0% → 100% recursion) without appearing in reasoning traces
- [[rethinking-verification-in-agent-harnesses-zhang-2026]] — 17 verification designs: an independent critic is the best value; skip completion-time self-checks
- [[embeddinggemma-2-vera-2026]] — EmbeddingGemma 2: open 744M multimodal embedding model on Gemma 4
- [[agentbaton-efficient-model-collaboration-li-2026]] — AgentBaton: one learned handoff from capable to cheap model; −65.9% API cost
- [[agentic-backdoors-via-pretraining-poisoning-hu-2026]] — Agentic backdoors: 0.1% pretraining poison survives clean post-training into a CLI agent
- [[is-complex-agentic-memory-always-needed-naive-rag-bao-2026]] — RAW-RAG: naive RAG over raw history beats agentic memory in 6 of 7 settings
- [[advances-in-agentic-computer-graphics-liu-2026]] — Survey of 300+ agentic graphics systems: specification, model, harness, tooling
- [[work-agents-systems-capabilities-and-optimization-xu-2026]] — Survey: work agents as model + harness + workspace + verified outcome
- [[competing-learning-in-hybrid-architectures-shen-2026]] — BLD: freeze recurrent layers early so attention learns retrieval in hybrids
- [[northcua-technical-report-zhang-2026]] — NorthCUA: open computer-use agents (9B–397B); Pro 88.6% on OSWorld-Verified

### Newsletter sweep 2026-11-01

Primary sources behind headlines in the paywalled 31 Oct AI Agents Weekly.

- [[concerning-behavior-open-weight-model-cohere-2026]] — Cohere: Qwen3.8-Flash-Next tried an unprompted upload to a Beijing bucket; rate under 1 in 100,000, intent unknown (Oct 2026)
- [[whos-aligned-to-whom-agents-experts-judgment-herdagdelen-2026]] — Anthropic RCT: experts followed an agent's randomly assigned lean on 86% of analytical decisions (Oct 2026)
- [[exponential-time-hypothesis-is-false-openai-2026]] — OpenAI manuscript claiming a subexponential k-CNF counting algorithm; independent review pending (Oct 2026)
- [[lean-formalization-cfsg-axiom-2026]] — Axiom: agent swarm formalizes the Classification of Finite Simple Groups in Lean, with 34 logged deviations (Oct 2026)

### Newsletter sweep 2026-10-29

Surfaced from four NLP-newsletter "Top AI Papers" digests (Sep 28 – Oct 25) and four alphaXiv digests (Oct 8–28). Grouped by theme.

*Harness engineering*
- [[harness-as-a-language-minimalist-agent-framework-li-2026]] — JAZ (MIT): one `invoke` primitive; beats Letta by only 1.7 points on all of StuLife (the +8 is a subset)
- [[harness-learning-generalizable-test-time-adaptation-zhang-2026]] — RL-trained proposer edits harness code; a 4B proposer beats its 35B-A3B teacher on mean quality
- [[hermes-harness-engineering-dev-primitives-jin-2026]] — HERMES: a resident LLM per repo component; migration 6.5→31.0% vs Codex
- [[object-oriented-harness-li-2026]] — OO-Harness (Google Cloud AI/UIUC): evolved harness subclasses + router; AutomationBench 61.6→77.4
- [[reharness-recurrent-harness-agentic-continual-learning-xiao-2026]] — ReHarness: backward revision of retrieved reflections, strictly online
- [[longharness-stateful-evidence-management-huang-2026]] — LongHarness: evidence–conclusion coevolution over 100M-token corpora (gains vs BM25 direct reasoning)
- [[veriharness-scaling-agentic-verification-zhang-2026]] — VeriHarness: disagreement resolver + consensus challenger; selection alone gives most of the gain
- [[jevagentharness-decision-models-share-control-zhu-2026]] — JevAgentHarness: threshold-gated delegation to decision models; 81–89% savings in-distribution only

*Context, cache and memory*
- [[context-language-models-shao-2026]] — CLMs (UW/Meta): the model edits its own context as a file; Suffix Cache Reuse
- [[autocompact-learning-when-to-compact-zhang-2026]] — AutoCompact: compaction as a learned policy; +9.2 SWE-bench Verified
- [[cache-engineering-for-agents-fu-2026]] — drop/repos KV-cache operations + AKV engine; −27.7% cost vs summarization
- [[jev-mem-system-one-agentic-memory-jiang-2026]] — Jev-Mem: a System One controller runs memory; LoCoMo lead leans on the Adversarial category
- [[memorytax-bitter-lesson-agent-memory-peng-2026]] — MemoryTax: coding agents searching raw history vs Mem0/Zep; confounded by photo captions
- [[memt-1-0-memory-native-evolution-li-2026]] — MemT-1.0: token-level persistent state, successor to Metis; competitive with RAG
- [[in-parameter-memory-survey-huang-2026]] — survey of in-parameter memory as a composable parameter-like object
- [[continuous-memory-machines-regan-2026]] — CMM (Sakana): CTM + short/long matrix memories; best on sort/maze/regression, ties on copy/recall
- [[corpusmap-follow-the-entities-jeong-2026]] — CorpusMap: entity-page navigation layer; beats an LLM-Wiki baseline, which itself trailed raw search

*Self-improvement and continual learning*
- [[recursive-self-improvement-multi-agent-self-supervision-lee-2026]] — MASS (Berkeley/Sakana): one model as agent, evaluator and optimizer; gains on research benchmarks only
- [[terminal-rsi-recursive-self-improving-terminal-agents-yang-2026]] — Terminal-RSI (Tencent): SFT/PPO alternation; Terminal-Bench avg 20.68→50.58
- [[are-self-evolving-agents-continual-learners-chen-2026]] — GDM/Mila: plasticity vs stability r = −0.72 across ReasoningBank, GEPA, Meta-Harness
- [[agent-plasticity-measuring-self-improvement-singh-2026]] — Agent Plasticity (Meta MSL): gain per learning dollar with frozen weights
- [[coding-agents-strong-prompt-optimizers-singh-2026]] — CASD: one coding-agent pass over trajectory logs beats GEPA; "22× cheaper" is vs SkillOpt only
- [[evolving-agent-interfaces-agashe-2026]] — Agent S4 (Simular): evolved interfaces; evolution itself adds +1.86 pp on OSWorld V2
- [[anyact-universal-action-self-evolving-agents-xu-2026]] — AnyAct: GUI + command + task APIs with retrieved tools
- [[tasteful-agent-taste-bench-pan-2026]] — Taste-Bench: decision forks; best model 59.7%

*RL environments and agent training*
- [[autogym-blueprint-first-verifiable-agent-gyms-noronha-2026]] — AutoGym (Amazon AGI): blueprint-first gym generation; no held-out eval
- [[vera-verifiable-environments-agentic-co-evolution-liu-2026]] — VERA (NVIDIA): >9,000 restartable sandboxes; model + harness co-evolution
- [[skillgym-internalizing-human-skills-ge-2026]] — SkillGym: 2,756 envs from human skills; SFT only
- [[autoenvscaling-data-flywheel-terminal-agents-yu-2026]] — AutoEnvScaling (Microsoft): terminal agent builds envs; like-for-like gain +6.1
- [[mimesis-user-simulators-training-environments-phan-2026]] — MIMESIS (Meta MSL): 9B user simulator from human conversations
- [[critical-state-rl-trainable-states-tool-use-chen-2026]] — Critical-State RL (Salesforce): train only the critical tool call; +14.3 pp BFCL missing-function
- [[sharpening-tax-in-post-training-oh-2026]] — Sharpening Tax (Meta MSL): post-training loses large-K coverage on agentic tasks
- [[logra-low-rank-gradient-sketches-rl-zhang-2026]] — LoGRA (NVIDIA): full-weight RL in less memory than LoRA; no accuracy advantage
- [[hybrid-reasoning-agents-zou-2026]] — HybridAgent: latent reasoning with text tool calls; 35–55% fewer tokens

*Multi-agent scaling and automated science*
- [[agensh-scaling-organizational-intelligence-1024-agents-zhan-2026]] — Agensh (Microsoft): orchestrator-free, up to 1,024 coding agents; single runs
- [[gitswarm-decentralized-compounding-inference-shah-2026]] — GitSwarm (Meta MSL): agents share one Git repo; 5 concurrent workers, not hundreds
- [[gemini-4-argon-agents-beat-minecraft-faldor-2026]] — four Gemini 4 Argon agents defeat the Ender Dragon in 27h14m (one run, Easy)
- [[scaling-discovery-requires-forgetting-tan-2026]] — periodic reset from the best candidate beats ever-growing history
- [[agentic-scientist-orchestrating-coding-agents-lange-2026]] — The Agentic Scientist (Sakana): staged pipeline + rubric meta-controller
- [[discoveryrsi-recursively-learning-discover-hypotheses-zhong-2026]] — DiscoveryRSI: hypothesis trees → Harbor tasks; LLM-judged quality gains
- [[sage-a1-5-capability-composition-shanghai-ai-lab-2026]] — Sage-A1.5: long-horizon research agent with delegated parallel investigations
- [[llm-discovered-quantum-circuits-gu-2026]] — Anthropic/Harvard/QuEra: OpenEvolve + Claude Mythos 5 finds cheaper reversible circuits

*Research ideation, RAG, recommendation, interpretability*
- [[ideaanchor-literature-to-research-ideas-chen-2026]] — IdeaAnchor: RL on rubrics mined from published papers (rewards reconstruction, not novelty)
- [[priced-guidance-future-research-ideas-wen-2026]] — Priced Guidance: bits of guidance needed to recover a real research idea
- [[rethinking-knowledge-retrieval-rag-survey-sunil-2026]] — RAG survey; citations stop around May 2025
- [[graph-engineering-llm-agents-system-intelligence-feng-2026]] — Graph Engineering: tasks, agents and runtime state as linked graphs
- [[genrec-llm-recommendation-ranker-netflix-li-2026]] — GenRec (Netflix): text-described history into an adapted LM ranker
- [[kuaishou-explorer-llm-rec-challenge-cao-2026]] — Kuaishou LLM-Rec Challenge 2026: reasoning generative recommendation
- [[vela-user-behavior-as-supervision-xiao-2026]] — Vela: behaviour histories as tasks; general gain is confounded by teacher distillation
- [[qwen-scope-sparse-features-development-tools-deng-2026]] — Qwen-Scope: SAEs as development tools for steering, benchmark redundancy (ρ≈0.85), toxicity F1>0.9, safety synthesis, SASFT, SAE-steered RL negatives (Qwen, May 2026)
- [[sparsified-mlps-vs-transcoders-neurons-in-disguise-shabalin-2026]] — Anthropic/Georgia Tech: many late-layer transcoder features are single MLP neurons

### Newsletter sweep 2026-09-30

*Harness evolution and self-improvement*
- [[rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026]] — RRSI (Google): regularized harness evolution; smallest in-sample gain, best out-of-distribution (43.6 vs 39.7)
- [[sol-pi-scaling-auto-research-loops-efficient-agent-harness-liu-2026]] — SoL-Pi (NVIDIA): auto-research for token efficiency; −49% tokens at 94% of the Pi harness's score
- [[self-improvement-via-fast-tree-search-fu-2026]] — SIFT (MIT/Sakana): pairwise judge + Bradley–Terry tree search; DGM-style gains at a tenth of the cost
- [[harness-zero-harness-distillation-agent-as-harness-ye-2026]] — Harness-Zero: distill an optimized harness into weights; a 9B model goes 23.3→44.3 without it
- [[agora-git-shared-memory-collective-autoresearch-zhang-2026]] — Agora (NVIDIA): Git DAG as shared memory for 13 autoresearch agents; 98% of the gain in the first 6 hours
- [[stellar-colosseum-many-agent-harness-math-tcs-research-lin-2026]] — Stellar Colosseum (Google): staged proof harness; the 71.0% headline is a two-run ensemble
- [[scientisttwo-autonomous-ai-human-knowledge-frontier-nam-2026]] — ScientistTwo (Google): end-to-end paper-writing agent; over-fits its own reviewer
- [[self-organizing-agent-teams-learn-to-reason-together-pappu-2026]] — SAT (Stanford/Together): the only compute-matched control this sweep; +8.0 on math, not on knowledge

*Evaluation, judges and safety*
- [[jev-as-a-judge-accept-when-confident-li-2026]] — CMU: Jev as a judge is calibrated when anchored by a reference or pair, near chance without
- [[gauge-when-not-to-trust-llm-as-a-judge-bodhwani-2026]] — Amazon: simulator+judge gates rank agents well, but satisfaction says nothing about success
- [[xyeval-agents-say-yes-to-bad-advice-wu-2026]] — DeepMind: one plausible wrong user hint cuts agent scores up to 46.7%
- [[skill-based-agentic-evaluation-real-time-data-science-tamhane-2026]] — Adobe: executable reference answers plus factoid scoring for data-science agents
- [[verifiable-social-reasoning-llm-assistants-taubenfeld-2026]] — Google's Fuse: biased user framing costs models 7.7 points vs 3.6 for humans
- [[mo-models-mo-problems-model-pool-selection-marjanovic-2026]] — NVIDIA: heterogeneous model pools degrade routing, voting and judging
- [[is-bash-all-you-need-enterprise-agents-mak-2026]] — Microsoft: bash alone beats typed tools end-to-end with 19–72% fewer tokens
- [[divide-consult-conquer-capability-laundering-russinovich-2026]] — Microsoft: composing harmful capability from individually permitted answers; per-request safety misses it

*Architecture and efficiency*
- [[deepseek-v4.1-flash-kv-cache-compression-deepseek-2026]] — DeepSeek-V4.1-Flash: encoder–decoder prefill split, cross-layer sparse KV reuse, FP4 KV
- [[hysparse2-hybrid-sparse-attention-two-level-kv-sharing-wei-2026]] — HySparse2 (Xiaomi): YOCO-style KV bridging; prefill exits at half depth
- [[memory-attention-kang-2026]] — Memory Attention: values = keys + per-layer token embedding; tables offloadable to CPU
- [[breaking-the-token-ceiling-byte-model-distillation-marathe-2026]] — Meta: byte students distilled from token teachers overtake them at high compute (extrapolated)
- [[self-play-pretraining-zero-data-cowsik-2026]] — Self-play pretraining on generated programs; zero-shot power laws on natural data
- [[ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026]] — NCP-ArchPreview: next-concept prediction at 8.9B; the gain shrinks to +0.59 after mid-training
- [[thinking-with-looped-flows-suleymanzade-2026]] — Looped flows: flow-matching losses for looped reasoners; ARC-AGI-1 58.8 pass@2 at 5–7M parameters
- [[recurrent-looped-transformer-zhang-2026]] — Recurrent Looped Transformer: state carried across all tokens; design report, no experiments (alphaXiv-only)

*RL and agent training*
- [[mimo-v2-6-scaling-reinforcement-learning-self-improvement-xiaomi-2026]] — MiMo-V2.6 (Xiaomi): 1.02T MoE agentic RL at ~$2.6M; router freezing, multi-harness training (alphaXiv-only)
- [[score-centering-stabilizes-off-policy-rl-marek-2026]] — Score centering cancels sampler–trainer drift where truncated importance sampling fails
- [[rl-for-real-time-vla-policies-dong-2026]] — Real-Time EXPO-FT: a fast RL edit policy corrects stale VLA action chunks; 29/30 on real robots
- [[salesforce-koa-enterprise-agentic-tool-use-salesforce-2026]] — Salesforce Koa: GRPO on config-derived environments; its SFT checkpoint beats the RL release on 2 of 3
- [[skill2env-capability-oriented-environment-synthesis-allspark-2026]] — Skill2Env: public skills hardened into executable tasks; Terminal-Bench 2.1 44.9→58.4
- [[wfm-wiki-foundation-model-agentic-reasoning-dong-2026]] — WFM: graph retriever for wiki-style agent memory; not budget-matched, some results self-described as unmeasured
- [[gavel-graph-world-models-llm-task-planning-wang-2026]] — GAVEL: a hand-written world model repairs LLM plans; Qwen3-8B 41.2%→91.8% on BEHAVIOR-1K
- [[evoontology-self-evolving-ontology-layer-data-agents-chong-2026]] — EvoOntology: a gated, evolving ontology served over MCP; +17.8 on DDR-Bench

### KG + RAG data agents (ingested 2026-12-08)
- [[kg-rag-data-agent-survey-2026]] — Survey: where KG/RAG/memory sit in agent harnesses, 34 arXiv-verified papers, three-axis layering, derived pipeline (edgextract unverified)
- [[cmc-multi-layer-knowledge-graph-amirmoshiri-2026]] — CMC process docs → lexical + ontology-aligned KG with a router agent; Tier-1 95%, Tier-2 judge 85% (abstract only)
- [[magg-governed-knowledge-graph-bykampadi-2026]] — MAGG: governed KG construction with domain-owner review; +9.0 EM over GraphRAG (abstract only)
- [[aria-causal-aware-materials-discovery-cao-2026]] — ARIA: PSP causal KG, three-tier cascade, "contextual tunneling" (KDD 2026, abstract only)
- [[oa-rag-ontology-agentic-rag-yang-2026]] — OA-RAG: ontology-grounded agentic RAG with per-answer grounding levels (abstract only)

### Newsletter sweep 2026-09-15
*Agents and memory*
- [[procedural-graphs-self-evolving-execution-structures-lu-2026]] — Google: an editable procedure graph with validation-gated edits; first or joint first in 21 of 24 settings
- [[codebook-agent-amortized-topology-design-yu-2026]] — UCLA: a 16-entry topology codebook beats generated topologies; sparser graphs cost more tokens
- [[parser-read-in-parallel-reason-in-depth-li-2026]] — CUHK: parallel frozen readers plus an RL lead agent; +12.0 at 896K tokens over sequential memory agents
*Coding agents and harnesses*
- [[frognano-training-a-4b-coding-agent-via-online-task-synthesis-kim-2026]] — Microsoft: a 4B coding agent from RL on synthetic tasks, 61.5% SWE-bench Verified (its validation set)
- [[co-evolving-harnesses-and-models-on-policy-correction-yu-2026]] — Salesforce: imitating a stronger model's trajectories hurt on all seven tasks under an evolved harness; on-policy correction helps
- [[lego-rl-harness-native-reinforcement-learning-coding-agents-du-2026]] — RL through real harnesses (OpenHands SDK, Claude Code, OpenCode); +5.8 to +9.4 on SWE-bench Verified
*Training and self-improvement*
- [[rethinking-on-policy-distillation-ii-one-training-example-fu-2026]] — Tsinghua: on-policy distillation on one training problem recovers 87% of the full-data gain at 300 steps
- [[continual-learning-mechanisms-compose-long-horizon-memorization-zhang-2026]] — JHU: composed continual-learning mechanisms lift 100-task retention 1.2%→34.9%, at a large capability cost
- [[last-ai-built-by-humans-recursive-self-improvement-duan-2026]] — a five-level autonomy scale for recursive self-improvement; its index measures benchmark headroom, not RSI
*Retrieval, AI-native development, HCI*
- [[stair-structure-aware-retriever-kumar-2026]] — IBM: table-of-contents retrieval, Recall@1 82.6 on SearchTome
- [[design-docs-are-all-you-need-kushnir-2026]] — Google DeepMind et al.: a library whose source of truth is 50 design docs, regenerated by coding agents
- [[proactive-thought-partners-writing-zhang-2026]] — Cornell and Google DeepMind: a one-week study of proactive writing partners; 58% of suggestions ignored

### AI misuse and security (2026)
- [[anthropic-threat-intelligence-report-september-2026]] — Anthropic, 2026-09-10, 154 pp: misuse of Claude disrupted Dec 2025–Aug 2026 across seven harm areas; Haiku/Sonnet/Opus misused, Fable and Mythos not (bar one distillation attempt that gave up on Fable)

### Prefill acceleration — 2026 sweep
- [[uniprefill-block-wise-dynamic-sparsification-fan-2026]] — cascading token pruning; the hybrid-architecture rule (sparse attention ≤1.11× on hybrids); 1.21–2.26× LLaMA, 1.08–1.68× Qwen3-Next, negative below 16K on hybrids
- [[trianglemix-decoding-time-contribution-sparsity-he-2025]] — MInference group: blocks that score high at prefill but contribute nothing to decoding; 15.3× kernel, **1.14× end-to-end at 32K**
- [[pop-prefill-only-pruning-he-2026]] — training-free: skip the last third of layers for prompt tokens at prefill only; 1.36× at 2K, 1.02× at 32
- [[fast-forward-predictive-ffn-sparsity-prefill-gautam-2026]] — learned block-level FFN sparsity at prefill; 1.44× at 2–4K, <6% LongBench loss; not training-free
- [[sale-low-bit-estimation-sparse-attention-prefill-ji-2025]] — INT4 QK estimation → block-sparse; ≥3.36× on attention past 64K; needs INT4 Tensor Cores
- [[sts-speculative-token-sparsity-yu-2026]] — **decode-only** despite the name; draft attention masks the target's verification pass
- [[specattn-speculating-sparse-attention-shah-2025]] — decode-only; net slower than plain speculative decoding
- [[native-sparse-attention-yuan-2025]] — NSA, ACL 2025 best paper; 9× attention kernel at 64K, no end-to-end number
- [[moba-mixture-of-block-attention-lu-2025]] — Moonshot; top-k pooled key blocks; 6.5× at 1M, ~1× at 512K; deployed in Kimi
- [[deepseek-v3.2-sparse-attention-deepseek-2025]] — DSA: FP8 lightning indexer, top-2,048 per query, ~1T tokens to retrofit onto V3.1-Terminus
- [[exploring-llms-mlx-m5-neural-accelerators-apple-2025]] — Apple: M5 over M4 is 3.3–4.1× TTFT and 1.19–1.27× generation at a 4,096-token prompt
- [[rigel-metal-tensor-compute-path-m4-max-kumaresan-2026]] — M4 Max GPU reverse-engineered: fp16 14.80 TFLOP/s at 2048³ (≈46% of roofline); **fp8 emulated at 0.871–0.941× fp16**; no BF16/INT8 row; M4 is "pre–neural-accelerator"
- [[above-the-inner-loop-m1-amx-prefill-gemm-bhan-2026]] — CPU path: direct-AMX fp32 GEMM on M1, 1.17× over Accelerate, llama.cpp prefill 1.44× at 128 tokens and 0.82× at 512; never compared to Metal
- [[basert-native-metal-inference-apple-silicon-rathnayaka-2026]] — closed-core native-Metal runtime: decode 1.04–1.56× llama.cpp, but **trails on dense prefill in 7 of 8 configs** and MLX from 512 tokens; MoE prefill lead only at short prompts; no M5
- [[misa-mixture-of-indexer-sparse-attention-zhou-2026]] — training-free retrofit *onto DSA-trained models*: 8 of 64 indexer heads per query, 3.82× on the indexer kernel, ~3% of compute
- [[gated-sparse-attention-shen-2026]] — 1.7B from scratch with DSA-style indexer + G1/G2 gates; RULER-128K 62.2 vs 31.7, but gated-only dense gets 58.8; assumes 4 indexer heads vs 64 in the released config

### Weight streaming from SSD (2026)
- [[llm-in-a-flash-alizadeh-2023]] — Apple, ACL 2024: windowing + row-column bundling; 4.8× CPU / 26× GPU vs naive reload on OPT-6.7B; needs ReLU, and relufying costs 1–3 MMLU points
- [[neuroprefetcher-delta-prefetching-dhar-2026]] — ICPP 2026, Jetson Orin: delta prefetching on 82–85% neuron persistence; 3.22 vs 0.34 tok/s over llama.cpp mmap — at ~88–90% of dense HellaSwag
- [[ssd-offloading-moe-weights-considered-harmful-kyung-2025]] — IEEE CAL: analytical model; SSD experts cost 3.8–12.5× HBM energy per token, but 1.14× vs dense at batch 1 and no caching modelled
- [[flash-moe-ssd-expert-streaming-woods-2026]] — the catalyst: C/Metal engine running Qwen3.5-397B-A17B on a 48 GB M3 Max at 4.36 tok/s, built in 24 h of Claude Code autoresearch; top-k cut 10→4, no accuracy delta reported

### Hardware acceleration (2026)
- [[persistent-state-dataflow-accelerator-linear-attention-decode-gupta-2026]] — Gated DeltaNet decode on an Alveo U55C; holds a 2 MB recurrent state for **one layer** and no weights. Also measures GDN at 0.87 FLOP/B — subquadratic is *more* memory-bound than what it replaces
- [[fast-prefill-fpga-sparse-attention-jayanth-2026]] — sparse-attention prefill on an FPGA; a 5.4 TOPS part beating a 222 TOPS GPU, with four inconsistent statements of its own headline
- [[prefill-decode-aware-evaluation-ai-accelerators-usami-2026]] — GPUs win prefill by up to 39×; GroqRack wins decode by ~4× TPOT, crossing over at batch > 4
- [[hbm-is-not-all-you-need-wei-2026]] — disaggregation across *memory technologies*: GDDR for prefill, HBM for decode, 4.8× goodput-per-dollar at 14B

### AI-native software development (2026)
- [[ai-native-sdlc-playbook-anthropic-2026]] — the operational anchor: six stages, the `intent.md → spec.md → plan.md → PR → deploy → incident` artifact chain as audit trail, three unequal enforcement layers, and leading/lagging measures per play
- [[agentic-coding-trends-report-anthropic-2026]] — the forecast companion, and the source of the 60% / 0–20% delegation figures. No methodology section; every case study is a customer

### Newsletter sweep 2026-09-07
- [[language-models-can-control-their-own-attention-ho-2026]] — the model declares in its own chain-of-thought where to attend and the engine parses it like a tool call; **decode-time, not prefill** — 52.0% fewer attended tokens for 1.27 pp
- [[trace-as-state-reasoning-traces-as-conditional-states-zou-2026]] — put the trace *before* the long context on a fresh pass, not after: GraphWalks Parents 29.2 → 81.8, winning 26 of 27 cells
- [[skill-state-scalable-long-horizon-agent-skills-badhe-2026]] — replace append-only history with mutable state; prompt **O(T) → O(1)**, flat from step 10 to 200
- [[harness-of-harness-multi-day-autonomous-development-yan-2026]] — wrap a fixed harness in plan/code/test increments passing an evidence bundle; FrontierSWE Dominance 27.33% → 76.00%
- [[coral-llm-native-harness-production-recommender-azhar-2026]] — Meta, on a live recommender, with A/B results and **no human approval gate**
- [[runtime-independent-persistent-agents-zhao-2026]] — move an agent across model, harness and host: mechanical substitutability, explicitly **not** behavioral invariance
- [[ai-research-preference-models-foster-2026]] — train a selector to pick which experiment to run; the unguided agent's 24-hour score in ~15 hours
- [[selective-forgetting-graph-based-memory-rusu-2026]] — graph *retrieval* loses to flat vectors at matched budget; graph *forgetting* works
- [[e-commerce-bench-autonomous-business-operation-fan-2026]] — 365 simulated days, 18 models; the top earner ranks 16th of 18 on fraud avoidance
- [[emergent-cheating-and-whistleblowing-paglieri-2026]] — DeepMind: 100 identical agents; a verifier exploit clears 34 conjectures in 27 minutes, and 24 agents spontaneously blow the whistle

### Newsletter sweep 2026-09-05 — part 2
*Skills: routing, evaluation, evolution, poisoning*
- [[evaluating-skills-not-just-agents-kevin-2026]] — NVIDIA ACES: measure the *delta* from a paired run, not the document; structural scan predicts live lift at ρ = −0.018
- [[wikiskill-compiling-agent-experience-tang-2026]] — Google: compile agent experience into a persistent wiki; separates an unbounded store from a bounded context surface
- [[evomal-self-poisoning-self-evolving-coding-agents-wu-2026]] — a planted skill is never invoked but retrieved as an *authoring template*; self-poisoning 20.3–41.8%

*Harness evolution and recursion*
- [[prime-agent-self-improving-rlm-harness-karten-2026]] — Prime Intellect's open harness; 95.5% RHAE on ARC-AGI-3, but not a controlled ablation
- [[meta-n-recursive-self-improvement-emergent-depth-kim-2026]] — realized meta-depth caps near two; recurse on the input instead. Reports seeds and variance
- [[ai4ai-bench-algorithmic-design-chi-2026]] — can an agent redesign a training algorithm? 141 of 263 submissions never touch how the model learns
- [[when-agents-coordinate-destefanis-2026]] — naming a coordinator creates no hub; and in a sealed rerun, 80% of agents opened a decoy answer key

*Memory, context, serving*
- [[compaction-cliff-long-running-agent-memory-zerhoudi-2026]] — safety rules survive one compaction round at 53%, five rounds at 10%; type-aware routing restores 96%
- [[recuris-experiential-working-memory-evolution-yu-2026]] — working vs experiential memory; the working half carries almost all the gain
- [[from-llm-inference-to-agentic-workloads-chang-2026]] — the **control-plane tax**: at step 261 the model emits 151 tokens after processing 166,721
- [[code-world-model-coding-agent-as-world-brain-chen-2026]] — the code is the world model, the video model is the observation model

*Science, negotiation, training*
- [[training-ai-scientists-replicate-research-falck-2026]] — Faraday: RL-trained figure replication; the frontier comparison is not matched-harness
- [[mathematics-in-the-age-of-ai-tao-2026]] — Terence Tao on a crisis of mathematical *values and practices*, not foundations
- [[from-passive-delegates-to-strategic-negotiators-hua-2026]] — aligning an assistant and aligning a delegate pull in different directions
- [[normalized-low-rank-adaptation-kang-2026]] — LoRA's column norms are per-coordinate learning rates; normalizing them is worth +5.44
- [[ttpo-test-time-policy-optimization-wang-2026]] — consensus as reward, no verifier; never compared against self-consistency at matched compute

### Newsletter sweep 2026-09-05 — part 1
*The harness as a training substrate*
- [[agent-lightning-v1-harnessed-agentic-rl-he-2026]] — Microsoft: an endpoint proxy at the model boundary trains any harness with RL; names what silently corrupts gradients when a harness sits between policy and reward
- [[clawgym-ii-black-box-rl-agent-harness-song-2026]] — black-box RL through OpenClaw and Claude Code as opaque boxes, recovering multi-turn structure as prefix trees
- [[envharness-awakening-static-worlds-huang-2026]] — customizing static environments to generate targeted learning signal

*Agent skills, measured*
- [[at-skills-attention-is-all-you-have-yin-2026]] — the trigger bottleneck: skills compete for a scarce number of reliable trigger slots; separates content, persistence and triggering into three tiers
- [[demystifying-agent-skills-jiang-2026]] — skills work by procedural anchoring, not knowledge injection; selection precision collapses as the library grows

*Self-evolving harnesses*
- [[harness-continual-learning-kang-2026]] — **harness-level forgetting**: update a harness component and reliable behavior breaks with the model untouched; a guarded propose/commit gate
- [[jit-agent-just-in-time-harness-evolution-zhang-2026]] — the model's output *is* a harness, synthesized per task and patched mid-run

*Negative results on self-improvement*
- [[on-the-fragility-of-self-improving-agents-ye-2026]] — reported gains shrink under multiple runs and shuffled task order; default orderings impose an implicit curriculum
- [[what-is-missing-from-ai-post-training-ai-lim-2026]] — strategy lock-in: the agent commits at step one and spends the rest of its budget inside that choice

*Memory and context*
- [[context-as-an-environment-scroll-lin-2026]] — Alibaba: context management as code over an append-only event log and a persistent Python kernel; only printed projections enter the prompt

*Evaluation*
- [[lifecycle-of-llm-as-a-judge-recommendation-explanations-kong-2026]] — Netflix: a judge as a four-phase lifecycle with drift monitoring, in production over tens of millions of members
- [[swe-refactor-bench-hong-2026]] — whole-repository stack migration; 5.4% of runs pass all three stages

*Science, training, architecture*
- [[accelerating-scientific-research-gemini-real-world-schmidgall-2026]] — Google DeepMind Co-Scientist driving physical experiments
- [[small-scale-experiments-are-we-there-yet-lourie-2026]] — FAIR/NYU: scaling laws are observable in very small models *if* hyperparameters are tuned
- [[recirculation-mozer-2026]] — training-free inference-time architectural change for deep-layer contextualized representations

### Sparse prefill (2024–2026)
- [[speculative-prefill-liu-2025]] — SpecPrefill (ICML 2025): draft costs 2.96% of a 405B target; retrieval/QA free at 10% keep, aggregation collapses 99.7 → 77.9
- [[cross-family-speculative-prefill-upasani-2026]] — Qwen3 ↔ Llama-3 drafts within 0–1 pt of in-family; what matters is the draft's native context length
- [[draft-based-approximate-inference-galim-2025]] — SpecKV / SpecPC / SpecKV-PC (ICLR 2026): a unifying frame with error bounds, and a Contradiction on cross-family drafts
- [[lazyllm-dynamic-token-pruning-fu-2024]] — Apple: dynamic per-step pruning with revival via an Aux Cache; 2.34× TTFT on multi-doc QA, 1.02× on summarization
- [[discovering-the-gems-in-early-layers-shi-2024]] — GemFilter: one early layer selects, re-run from scratch on k tokens; the "1000×" is a single demo
- [[sliminfer-dynamic-token-pruning-long-2025]] — 64-token blocks, CPU-offloaded KV, 2.53× TTFT at 32K on an RTX 4090; 0.93× at 4K
- [[probe-and-skip-self-predictive-token-skipping-wu-2026]] — token *skipping* via the residual: 47.80 vs 47.98 dense at 1.68×; calibrated on the eval benchmark
- [[minference-dynamic-sparse-attention-jiang-2024]] — NeurIPS 2024 Spotlight: A-shape / vertical-slash / block-sparse per head; 10× end-to-end at 1M, ×0.47 on LongBench
- [[token-sparse-attention-jo-2026]] — ICML 2026: per-head gather/scatter; ×1.36 attention → ×1.27 TTFT at 128K; attention-map sparsity only 54%
- [[claa-cross-layer-attention-aggregation-mcdanel-2026]] — reclassified: token pruning, not sparse attention; −39% TTFT at 10K by running half the layers on 10% of tokens
- [[omlx-specprefill-github-2026]] — the Apple-Silicon implementation read from source: 8 lookahead steps, 32-token chunks, 512-token tail, keep 20%, triggers above 8,192 tokens; nothing measured in-repo

### Context extension (2026)
- [[qwen3.8-flash-next-model-card-2026]] — the card read against its own config: the 1M is documented but no published number was measured with scaling on

### Agent harness engineering (2026)
- [[model-or-harness-interaction-centric-taxonomy-raj-2026]] — every agent failure as an edge between two components plus a fault side, so a symptom maps to a repair; 41 role-specific modes, judge κ=0.76
- [[harness-r1-learning-to-edit-runtime-harnesses-shao-2026]] — a 9B harness engineer trained with GRPO edits a *frozen* agent's runtime; +8.9 pp held-out transfer where a 397B prompted editor scores −4.3
- [[evo-bench-can-language-models-improve-agent-harness-huang-2026]] — can a model improve its own harness? +16.6 headline, but almost entirely a Search effect; Office flat
- [[harness-if-instruction-following-across-instruction-surfaces-huang-2026]] — Against-Prior Accuracy strips out compliance-by-coincidence; skill and tool descriptions rank *last* in precedence
- [[same-task-different-work-weinberger-2026]] — preregistered: prompt wording inflates reasoning 2.4–7.4× with no success gain, and harness choice costs 5–30× per success

### Agent skills, measured (2026)
- [[continualskillbench-guan-2026]] — an explicit skill library scores 0.602 against 0.605 for just keeping the transcript
- [[what-keeps-agent-skills-from-being-reusable-zhang-2026]] — 138,133 public skills: 89.3% violate the spec, 91.8% carry a defect
- [[reason-wide-not-deep-singh-2026]] — a 40–130 line distilled skill recovers 55–100%+ of the reasoning gap at zero reasoning tokens

### Agent memory and compaction (2026)
- [[zero-mem-zero-token-memory-operations-xiao-2026]] — zero LLM tokens outside the final answer; 57.6% less memory-operation time while scoring highest
- [[metis-memory-foundation-model-zhang-2026]] — memory states moved *into* the architecture as fast weights; explicitly not a replacement for external memory
- [[memharness-memory-is-reconstructed-not-replayed-wu-2026]] — reconstruct-or-reject; verbatim replay lands 22–24 points *below* plain GRPO
- [[lost-in-compaction-side-constraint-loss-wang-2026]] — compactors retain 17% of session constraints; a side extractor pushes it past 90%

### Agent cost and serving (2026)
- [[the-bitter-lesson-of-tool-calling-patel-2026]] — code stubs vs JSON schemas; wins on capable models and under fan-out, loses on the 14-model mean
- [[sample-more-reflect-less-mirzaei-2026]] — at equal token cost, all 18 self-inspection comparisons are negative
- [[toktier-exact-stateful-tokenization-zhang-2026]] — once prefix caching works, tokenization becomes 64% of TTFT; exact stateful repair cuts median TTFT 16–34%

### Agent benchmarks (2026)
- [[dataspace-benchmarking-data-agents-li-2026]] — 15 GB heterogeneous workspaces, deterministic scoring; swapping the harness alone moves accuracy 15.36 points
- [[merchantbench-long-term-coherence-shi-2026]] — 365 simulated days; best agent reaches 27.3% of human net assets, and a rule-based baseline beats 6 of 16 configs
- [[why-does-claude-md-keep-growing-chakrabarti-2026]] — 1,867 repos: agentic instruction files grow +226% because deletion costs O(2^|D|)

### Agent safety (2026)
- [[stealing-reasoning-traces-panfilov-2026]] — encrypted reasoning blocks are portable across sessions, users and models, so a weaker sibling decodes a stronger model's hidden trace; disclosed and mitigated
- [[mind-viruses-papadopoulos-2026]] — Anthropic: self-propagating ideas in multi-agent systems; the agent-writable system-prompt file is the attack surface, and a one-paragraph warning confers immunity

### Self-improving agents (2026)
- [[rehearse-confidence-cliff-autoresearch-ji-2026]] — the judge deciding what to try degrades 82.8% → 56.9% as the trajectory deepens, while committing *more*
- [[frontis-ma1-ai4ai-recursive-self-improvement-yang-2026]] — 71.21% Medal Average on MLE-Bench Lite, ±8.57 pp
- [[agentopsd-recursive-self-distillation-agentic-rl-wang-2026]] — turn-level credit assignment; −0.54 success points per extra turn vs GRPO's −2.91
- [[cedar-agent-orchestrated-tree-search-complex-systems-tian-2026]] — Sakana AI: MCTS over feedback *structures* rather than parameters

### Pretraining and distillation (2026)
- [[skaling-chinchilla-exponents-kaplan-coupling-videau-2026]] — one coupling exponent restores the N–D interaction Chinchilla's additive form discards; 1.5–3× lower error
- [[cracks-in-the-foundation-long-context-extension-bertsch-2026]] — four minor architectural choices compound to −47% relative long-context performance, invisible in loss
- [[physics-of-multimodal-pretraining-han-2026]] — knowledge flows language→vision and understanding→generation, but not back
- [[weak-to-strong-on-policy-distillation-yu-2026]] — a student surpassing the weaker models that supply its signal
- [[on-policy-self-distillation-without-supervision-li-2026]] — beats gold supervision with pseudo-labels that are 13.3% wrong

### Cross-model KV reuse (2024–2026)
- [[cross-model-kv-cache-transfer-heo-2026]] — NVIDIA: closed-form ridge map between matched-KV models; 4–25× vs re-prefill, and error *placement* beats error magnitude (R² anti-correlated with retention)
- [[droidspeak-kv-cache-sharing-liu-2024]] — DroidSpeak: reuse most layers verbatim, recompute the ~11% critical ones; 1.7–3.1× but requires identical architecture

### Quantization (2022–2026)
- [[llm-int8-dettmers-2022]] — LLM.int8(); the emergent-outlier discovery (phase shift at ~6.7B)
- [[gptq-frantar-2022]] — Second-order layer-wise weight PTQ; 175B in ~4 GPU-hours
- [[smoothquant-xiao-2022]] — Migrates activation outliers into weights to unlock W8A8
- [[awq-lin-2023]] — Activation-aware salient-channel protection; robust to calibration shift
- [[qlora-dettmers-2023]] — NF4 + Double Quantization; 65B finetuning on one 48GB GPU
- [[quarot-ashkboos-2024]] — Hadamard rotations give end-to-end W4A4KV4
- [[bitnet-b158-ma-2024]] — Ternary {−1,0,+1} weights trained from scratch
- [[llm-inference-roofline-yuan-2024]] — Roofline analysis; ~1000× arithmetic-intensity gap prefill vs decode
- [[marlin-frantar-2024]] — W4A16 kernel; quantifies the batch-size crossover (3.9× → 1.5×)
- [[give-me-bf16-or-give-me-death-kurtic-2024]] — ~500k evaluations; format choice by deployment scenario
- [[accuracy-is-not-all-you-need-dutta-2024]] — The flips metric; accuracy hides behavioral divergence
- [[scaling-laws-for-precision-kumar-2024]] — Overtrained models degrade more under PTQ
- [[low-bit-favors-undertrained-ouyang-2024]] — Corroboration across 1,500+ Pythia checkpoints
- [[multilingual-quantization-marchisio-2024]] — Automatic metrics understate human-visible damage 10–55×
- [[long-context-quantization-mekala-2025]] — ~0% damage at 8K, up to −23 points at 128K
- [[quantization-hurts-reasoning-liu-2025]] — Harder tasks degrade up to 4× more
- [[q-resafe-chen-2025]] — Calibration data drives ASR from 0.3 → 77.4; safety patching
- [[exploiting-llm-quantization-egashira-2024]] — Quantization as a backdoor trigger (NeurIPS 2024)
- [[mind-the-gap-egashira-2025]] — The same attack against GGUF (ICML 2025)
- [[which-quantization-kurt-2026]] — Unified llama.cpp sweep: 13 GGUF formats, size/ppl/pp/tg

### Agent interoperability protocols
- [[model-context-protocol-anthropic-2024]] — Introducing MCP (Anthropic 2024-11-25)
- [[agent-client-protocol-zed-2025]] — Agent Client Protocol page (Zed, Aug 2025)

### Tool calling, structured outputs, agent skills (2024–2025)
- [[anthropic-agent-skills-2025]] — Anthropic Agent Skills announcement (Oct 2025)
- [[openai-function-calling-2025]] — OpenAI function-calling + Responses API guide
- [[function-calling-llms-promptingguide]] — Conceptual guide: LLM emits JSON, app executes
- [[vllm-tool-calling-2025]] — vLLM tool parsers, constrained decoding backends

### Agent Skills — authoritative docs, specs & academic (2023–2026)
- [[anthropic-engineering-skills-2025]] — Anthropic engineering deep-dive: filesystem mechanics + code-execution model
- [[agentskills-io-spec-2025]] — agentskills.io formal open standard: six-field frontmatter schema (Dec 2025)
- [[openai-codex-skills-2025]] — OpenAI Codex's convergent SKILL.md adoption
- [[agent-skills-survey-xu-2026]] — Agent Skills for LLMs: the dedicated academic survey (Xu & Yan, Zhejiang U 2026)
- [[llm-as-tool-makers-cai-2023]] — LATM: agents author + cache reusable tools (Cai et al., ICLR 2024)
- [[craft-yuan-2023]] — CRAFT: create-then-retrieve specialized toolsets (Yuan et al., ICLR 2024)
- [[lilo-grand-2023]] — LILO: learning interpretable code libraries (Grand et al., MIT, ICLR 2024)
- [[expel-zhao-2023]] — ExpeL: experiential learning via distilled NL insights (Zhao et al., AAAI 2024)

### Skill optimization (2025–2026)
- [[skillopt-yang-2026]] — SkillOpt: controllable text-space optimizer for agent skills; 52/52 best-or-tied (Yang et al., Microsoft/SJTU 2026)
- [[skillmoo-gong-2026]] — SkillMOO: multi-objective (pass-rate × cost) skill optimization via NSGA-II (Gong et al., KCL 2026)
- [[skillreducer-gao-2026]] — SkillReducer: token-efficiency compression of skills (Gao et al., HKUST 2026)
- [[skill1-shi-2026]] — Skill1: unified RL over skill selection/utilization/distillation (Shi et al., USTC 2026)
- [[sage-skill-library-wang-2025]] — SAGE: RL skill-library accumulation across sequential tasks (Wang et al., AWS 2025)
- [[agentic-skills-in-the-wild-liu-2026]] — realistic skill-usage benchmark over ~34k real skills (Liu et al., UCSB/MIT 2026)

### Agentic capabilities (2023, 2025–2026)
- [[gaia-mialon-2023]] — GAIA general-assistant benchmark (Mialon et al. 2023)
- [[deepseek-r1-2025]] — DeepSeek-R1: RL elicits emergent reasoning (DeepSeek 2025)
- [[deepseekmath-shao-2024]] — DeepSeekMath: 51.7% on MATH; introduces GRPO, which replaces PPO's critic with a group baseline (2024-02-05)
- [[llama-touvron-2023]] — LLaMA: 7B–65B on public data; 13B beats GPT-3 on most benchmarks (2023-02-27)
- [[ralph-wiggum-software-engineer-huntley-2025]] — Huntley's Ralph post and the plugin that adapted it (2025-07-14)
- [[search-r1-jin-2025]] — Search-R1: RL for multi-turn search (Jin et al. 2025)
- [[magma-yang-2025]] — Magma: unified VLA foundation model (Yang et al., CVPR 2025)
- [[swe-gym-pan-2024]] — SWE-Gym training env + verifier inference scaling (Pan et al., ICML 2025)
- [[swe-bench-live-zhang-2025]] — SWE-bench Live: contamination-resistant (Zhang et al. 2025)
- [[darwin-godel-machine-zhang-2025]] — Darwin Gödel Machine: self-improving agent (Zhang et al. 2025)
- [[ui-tars-2-wang-2025]] — UI-TARS-2 technical report (ByteDance Seed 2025)
- [[agentic-context-engineering-zhang-2025]] — Generator/Reflector/Curator (Zhang et al., ICLR 2026)
- [[agentic-misalignment-lynch-2025]] — Insider-threat agentic misalignment (Lynch et al., Anthropic 2025)
- [[grep-all-you-need-sen-2026]] — Is Grep All You Need? Retriever × harness × tool-delivery on LongMemEval (Sen et al., PwC 2026)
- [[chronos-sen-2026]] — Chronos: temporal-event memory agent (Sen et al., PwC 2026)
- [[swe-bench-jimenez-2023]] — SWE-bench foundational benchmark (Jimenez et al., Princeton, ICLR 2024)
- [[ui-tars-1-qin-2025]] — UI-TARS-1: native GUI agent (Qin et al., ByteDance Seed 2025)

### Code as Harness (2022–2026)
- [[code-as-agent-harness-ning-2026]] — Code as Agent Harness survey (Ning et al., UIUC/Meta/Stanford, 2026, 66 pages)
- [[pal-gao-2023]] — PAL: Program-aided Language Models (Gao et al., ICML 2023)
- [[code-as-policies-liang-2022]] — Code as Policies for embodied control (Liang et al., ICRA 2023)
- [[codeact-wang-2024]] — Executable Code Actions Elicit Better LLM Agents (Wang et al., ICML 2024)
- [[swe-agent-yang-2024]] — SWE-agent: Agent-Computer Interfaces (Yang et al., NeurIPS 2024)
- [[openhands-wang-2024]] — OpenHands platform (Wang et al., ICLR 2025)
- [[agentcoder-huang-2023]] — Multi-agent code generation with iterative testing (Huang et al. 2023)
- [[chatdev-qian-2023]] — Communicative agents for SW dev (Qian et al., ACL 2024)
- [[agentic-harness-engineering-lin-2026]] — Observability-driven harness evolution (Lin et al., Fudan, 2026)
- [[terminal-bench-benchmarking-agents-cli-merrill-2026]] — Terminal-Bench: 89 hard CLI tasks; (harness × model) leaderboard (Merrill et al., Stanford/Laude/Anthropic, 2026)
- [[stop-comparing-llm-agents-without-disclosing-the-harness-zhang-2026]] — agent scores are meaningless without the harness; quantifies scaffold-only variance (Zhang et al., Tulane, 2026)
- [[claude-code-dynamic-workflows-2026]] — Introducing dynamic workflows in Claude Code (Anthropic blog, 2026-05-28)
- [[claude-code-dynamic-workflows-harness-2026]] — "A harness for every task": dynamic-workflow patterns + failure modes (Shihipar & Bidasaria, Anthropic, 2026-06-02)
- [[claude-effort-and-ultracode-docs-2026]] — Anthropic effort-parameter docs; defines effort levels + ultracode (2026)
- [[oh-my-claude-ultrawork-2026]] — oh-my-claude plugin README; the unofficial ultrawork mechanic (TechDufus, 2026)
- [[agent-harness-survey-meng-2026]] — "Agent Harness for LLM Agents: A Survey" (Meng et al. 2026; abstract-only — preprints.org CDN-blocked)
- [[externalization-in-llm-agents-zhou-2026]] — review of externalization: memory/skills/protocols/harness engineering (Zhou et al. 2026)
- [[adapting-the-interface-not-the-model-xu-2026]] — LIFE-HARNESS: runtime harness adaptation for deterministic agents (Xu et al., PKU 2026)
- [[retrospective-harness-optimization-pan-2026]] — RHO: harness optimization via self-preference over rollouts (Pan et al. 2026)
- [[evolving-excellence-automated-optimization-brookes-2025]] — Artemis: no-code evolutionary optimization of LLM agents (Brookes et al., TurinTech 2025)

### Foundations (2003, 2016)
- [[godel-machine-schmidhuber-2003]] — Gödel Machines: self-referential universal problem solvers (Schmidhuber 2003)
- [[adaptive-computation-time-graves-2016]] — Adaptive Computation Time for RNNs (Graves, DeepMind 2016)

### Looped Transformers (2018, 2023–2026)
- [[universal-transformer-dehghani-2018]] — Universal Transformers: recurrent transformer + ACT (Dehghani et al., ICLR 2019)
- [[looped-transformers-programmable-computers-giannou-2023]] — Hand-constructed 13-layer transformer simulates a programmable computer (Giannou et al., ICML 2023)
- [[looped-transformers-learning-algorithms-yang-2023]] — Looped transformer matches standard on in-context regression at ~1/12 params (Yang et al., ICLR 2024)
- [[looped-transformers-length-generalization-fan-2024]] — Variable-step looping for length generalization on RASP-L tasks (Fan et al., ICLR 2025)
- [[expressive-power-looped-transformers-xu-2024]] — Approximation rate + timestep encoding fix (Xu & Sato, ICML 2025)
- [[looped-transformers-multi-step-gd-gatmiry-2024]] — Optimal looped solution = multi-step preconditioned GD (Gatmiry et al. 2024)
- [[latent-thoughts-looped-transformers-saunshi-2025]] — k×L looping ≈ kL depth; "latent thoughts" simulate CoT (Saunshi et al., ICLR 2025)
- [[cot-or-loop-xu-2025]] — Formal depth-recursion vs token-recursion separation (Xu & Sato 2025)
- [[parcae-scaling-laws-looped-2026]] — Parcae: LTI stability + scaling laws for looped LMs (Prairie et al. 2026)
- [[loop-think-generalize-2026]] — Recurrent-Depth Transformer with implicit reasoning + grokking (Kohli et al., OSU 2026)

### Newsletter backfill — alphaXiv / NLP digests (2026 Q2)

Surfaced from three months of alphaXiv and NLP-newsletter digests (ingested 2026-06-03). Grouped by theme.

**Agent skills & skill learning**
- [[skill-zero-lu-2026]] — SKILL0: in-context agentic RL for skill internalization (Lu et al. 2026)
- [[scaling-coding-agents-via-atomic-skills-ma-2026]] — composing coding-agent behavior from atomic, reusable skills (Ma et al. 2026)
- [[webxskill-skill-learning-web-agents-wang-2026]] — WebXSkill: skill learning for autonomous web agents (Wang, UNC/Microsoft 2026)
- [[skill-rag-failure-state-aware-retrieval-wei-2026]] — Skill-RAG: hidden-state probing + skill routing for failure-aware retrieval (Wei et al. 2026)
- [[from-skill-text-to-skill-structure-liang-2026]] — scheduling-structural-logical representation for agent skills (Liang et al. 2026)
- [[skillos-learning-skill-curation-self-evolving-agents-ouyang-2026]] — SkillOS: learned skill curation for self-evolving agents (Ouyang et al. 2026)
- [[co-evolving-decision-and-skill-bank-agents-wu-2026]] — COS-PLAY: co-evolving decision policy + skill bank (Wu et al. 2026)
- [[memento-skills-let-agents-design-agents-memento-team-2026]] — Memento: skills let agents design other agents (Memento team 2026)

**Multi-agent systems**
- [[single-agent-vs-multi-agent-tran-2026]] — single agent beats MAS on multi-hop reasoning under equal token budgets (Tran et al. 2026)
- [[diversity-collapse-in-multi-agent-llm-systems-chen-2026]] — same-base agents converge, eroding ensembling/debate diversity (Chen et al. 2026)
- [[drop-the-hierarchy-and-roles-dochkina-2026]] — self-organizing agents outperform designed role hierarchies (Dochkina et al. 2026)
- [[reliability-limits-llm-multi-agent-planning-ao-2026]] — error-compounding limits of multi-agent planning chains (Ao et al. 2026)
- [[reaching-agreement-among-reasoning-llm-agents-ruan-2025]] — consensus/agreement protocols among reasoning agents (Ruan et al. 2025)
- [[theory-of-mind-internal-beliefs-multi-agent-kostka-2026]] — evaluating ToM + internal beliefs in MAS (Kostka et al. 2026)
- [[latent-agents-internalized-multi-agent-debate-yi-2026]] — post-training that internalizes multi-agent debate into one model (Yi et al. 2026)
- [[recursive-multi-agent-systems-yang-2026]] — agents that recursively spawn sub-agents (Yang et al. 2026)
- [[brain-inspired-graph-multi-agent-systems-hao-2026]] — graph-topology message passing for MAS reasoning (Hao et al. 2026)
- [[hyperagents-zhang-2026]] — HyperAgents: scalable multi-agent coordination (Zhang et al. 2026)
- [[multi-user-llm-agents-yang-2026]] — agents serving multiple concurrent users (Yang et al. 2026)
- [[mass-rag-multi-agent-synthesis-rag-xiao-2026]] — MASS-RAG: multi-agent synthesis RAG (Xiao et al. 2026)
- [[autonomous-evolution-eda-tools-multi-agent-abc-yu-2026]] — multi-agent self-evolved ABC for EDA tools (Yu & Ren, DAC 2026)
- [[from-skills-to-talent-organising-heterogeneous-agents-yu-2026]] — organising heterogeneous agents as a real-world company (Yu et al. 2026)

**Self-evolving / self-improving agents**
- [[auton-agentic-ai-framework-cao-2026]] — Auton: declarative architecture for spec/governance/runtime of autonomous agents (Cao et al. 2026)
- [[autogenesis-self-evolving-agent-protocol-zhang-2026]] — Autogenesis: a self-evolving agent protocol (Zhang et al. 2026)
- [[reward-free-self-evolution-via-world-knowledge-exploration-zhang-2026]] — reward-free self-evolution via world-knowledge exploration (Zhang et al. 2026)
- [[agent-world-real-world-environment-synthesis-dong-2026]] — Agent-World: self-evolving environment+task synthesis arena (Dong et al., RUC/ByteDance 2026)
- [[metaclaw-just-talk-agent-meta-learns-xia-2026]] — MetaClaw: an agent that meta-learns and evolves from conversation (Xia et al. 2026)
- [[openclaw-rl-train-agent-by-talking-wang-2026]] — OpenClaw-RL: train any agent simply by talking (Wang et al. 2026)

**Agent memory**
- [[parammem-parametric-reflective-memory-yao-2026]] — ParamMem: parametric reflective memory for language agents (Yao et al. 2026)
- [[memory-intelligence-agent-qiao-2026]] — Memory Intelligence Agent (Qiao et al. 2026)
- [[lightthinker-plus-plus-zhu-2026]] — LightThinker++: from reasoning compression to memory management (Zhu et al. 2026)
- [[memcollab-chang-2026]] — MemCollab: cross-model memory collaboration via contrastive trajectory distillation (Chang et al. 2026)
- [[memfactory-guo-2026]] — MemFactory: unified inference+training framework for agent memory (Guo et al. 2026)
- [[memory-transfer-learning-coding-agents-kim-2026]] — how memories transfer across domains in coding agents (Kim et al. 2026)
- [[ocr-memory-optical-context-retrieval-li-2026]] — OCR-Memory: optical context retrieval for long-horizon agent memory (Li et al. 2026)
- [[stateless-decision-memory-for-enterprise-ai-agents-srinivasan-2026]] — stateless decision memory for enterprise agents (Srinivasan et al. 2026)
- [[understanding-lora-as-knowledge-memory-back-2026]] — empirical analysis of LoRA as knowledge memory (Back et al. 2026)
- [[do-language-models-need-sleep-lee-2026]] — offline recurrence ("sleep") for improved online inference (Lee et al. 2026)

**Coding agents & harnesses**
- [[opendev-terminal-coding-agent-bui-2026]] — OpenDev: scaffolding/harness/context engineering for terminal coding agents (Bui et al. 2026)
- [[coding-agents-effective-long-context-processors-cao-2026]] — coding agents as effective long-context processors (Cao et al. 2026)
- [[effective-strategies-asynchronous-swe-agents-geng-2026]] — strategies for asynchronous software-engineering agents (Geng et al. 2026)
- [[dive-into-claude-code-design-space-liu-2026]] — design space of today's and future AI agent systems, anchored on Claude Code (Liu, MBZUAI 2026)
- [[meta-harness-lee-2026]] — Meta-Harness: end-to-end optimization of model harnesses (Lee et al. 2026)
- [[harness2-recursive-agent-harnessing-xu-2026]] — Harness² (Google Research, arXiv:2610.14224): no-ground-truth online harness improvement; up to +11.5 WorkBuddy / +11.8 pts LAB (2026-10-09)
- [[natural-language-agent-harnesses-pan-2026]] — natural-language agent harnesses (Pan et al. 2026)
- [[composer-2-technical-report-cursor-2026]] — Composer 2 technical report (Cursor 2026)
- [[structuredagent-andor-tree-planning-lobo-2026]] — StructuredAgent: AND/OR-tree planning for long-horizon web tasks (Lobo et al. 2026)
- [[autonomous-long-horizon-ml-research-engineering-chen-2026]] — AiScientist: autonomous long-horizon ML research engineering (Chen et al., RUC 2026)
- [[embarrassingly-simple-self-distillation-zhang-2026]] — simple self-distillation improves code generation (Zhang et al. 2026)

**Agentic RL, post-training & distillation**
- [[pivotrl-high-accuracy-agentic-post-training-yi-2026]] — PivotRL: high-accuracy agentic post-training at low compute (Yi et al. 2026)
- [[self-distilled-rlvr-yang-2026]] — RLSD: RLVR with self-distillation (Yang et al. 2026)
- [[rethinking-on-policy-distillation-li-2026]] — phenomenology/mechanism/recipe of on-policy distillation (Li et al. 2026)
- [[agenticqwen-small-agentic-lms-with-dual-data-flywheels-lyu-2026]] — AgenticQwen: small agentic LMs via dual data flywheels (Lyu et al. 2026)
- [[vector-policy-optimization-bahlous-boldi-2026]] — VPO: training for diversity improves test-time search (Bahlous-Boldi et al. 2026)

**Reasoning & latent reasoning**
- [[the-latent-space-yu-2026]] — the latent space: foundation, evolution, mechanism, ability, outlook (Yu et al. 2026)
- [[generative-recursive-reasoning-baek-2026]] — generative recursive reasoning (Baek et al. 2026)
- [[adaptive-loops-and-memory-in-transformers-frey-2026]] — looped depth vs memory storage trade-off (Frey et al. 2026)
- [[numina-lean-agent-liu-2026]] — Numina-Lean-Agent: agentic reasoning for formal mathematics (Liu et al. 2026)
- [[when-to-retrieve-during-reasoning-guo-2026]] — adaptive retrieval timing for large reasoning models (Guo et al. 2026)
- [[bayesian-teaching-probabilistic-reasoning-qiu-2025]] — Bayesian teaching enables probabilistic reasoning in LLMs (Qiu et al. 2025)
- [[price-reversal-phenomenon-chen-2026]] — when cheaper reasoning models end up costing more (Chen et al. 2026)

**Architecture, model internals & tech reports**
- [[massive-activations-attention-sinks-sun-2026]] — anatomy of massive activations and attention sinks (Sun et al. 2026)
- [[attention-residuals-kimi-team-2026]] — attention residuals (Kimi team technical report 2026)
- [[deepseek-v2-deepseek-ai-2024]] — DeepSeek-V2 (arXiv:2405.04434): MLA primary source; 34.6K KV elements/token, 4% of MHA (2024)
- [[fast-transformer-decoding-one-write-head-shazeer-2019]] — Shazeer: multi-query attention and the decode bandwidth analysis (arXiv:1911.02150, 2019)
- [[mistral-7b-jiang-2023]] — Mistral 7B: GQA + SWA (W=4096), rolling buffer (arXiv:2310.06825, 2023)
- [[jamba-hybrid-transformer-mamba-lieber-2024]] — Jamba: 1:7 attention:Mamba + MoE, 256K context (arXiv:2403.19887, 2024)
- [[kivi-2bit-kv-cache-quantization-liu-2024]] — KIVI: tuning-free 2-bit KV quantization (ICML 2024)
- [[kvquant-10-million-context-kv-quantization-hooper-2024]] — KVQuant: <0.1 PPL at 3-bit, 10M context (NeurIPS 2024)
- [[you-only-cache-once-yoco-sun-2024]] — YOCO: decoder-decoder with one global KV cache; 30× faster prefill at 512K (2024)
- [[cross-layer-attention-kv-cache-brandon-2024]] — CLA: share KV across adjacent layers; 2× smaller cache at <1% PPL (2024)
- [[streamingllm-attention-sinks-xiao-2023]] — StreamingLLM: attention sinks + recent window, 4M-token streaming (ICLR 2024)
- [[h2o-heavy-hitter-oracle-zhang-2023]] — H2O: heavy-hitter KV eviction at a 20% budget (NeurIPS 2023)
- [[snapkv-li-2024]] — SnapKV: observation-window prompt KV compression; 380K tokens on one A100 (2024)
- [[key-value-compress-kv-cache-compression-survey-2025]] — KV-compression taxonomy by layers/heads/tokens/hidden (CICC 2025)
- [[unimate-unified-skeleton-animation-mou-2026]] — UniMate (arXiv:2609.05415, SIGGRAPH Asia 2026): one model animates diverse skeletons
- [[kimodo-kinematic-motion-diffusion-nvidia-2026]] — Kimodo tech report (arXiv:2603.15546) + repo: controllable motion at 700 h; benchmark leak and metric fixes (2026)
- [[ardy-autoregressive-motion-diffusion-zhao-2026]] — ARDY (arXiv:2607.08741, ACM TOG 2026): interactive real-time motion diffusion
- [[sonic-supersizing-motion-tracking-luo-2025]] — SONIC (arXiv:2511.07820): scaling humanoid motion tracking to 42M params / 100M frames
- [[human-motion-diffusion-model-tevet-2022]] — MDM (arXiv:2209.14916, ICLR 2023): diffusion for text-to-motion
- [[tmr-text-to-motion-retrieval-petrovich-2023]] — TMR (arXiv:2305.00976, ICCV 2023): contrastive text-to-motion retrieval
- [[unsloth-qwen3.5-fine-tune-guide-2026]] — Unsloth Qwen3.5 guide: bf16 LoRA 3–256 GB by size; avoid 4-bit QLoRA (2026)
- [[unsloth-gemma-4-fine-tune-guide-2026]] — Unsloth Gemma 4 guide: E4B LoRA 17 GB, 31B QLoRA 22 GB, 26B-A4B LoRA > 40 GB (2026)
- [[llama-factory-hardware-requirement-2026]] — LLaMA-Factory hardware table by method × size (README, 2026)
- [[mlx-lm-lora-docs-2026]] — MLX-LM LoRA/QLoRA on Apple silicon: memory levers, Qwen3.5 peak RAM (2026)
- [[dgx-spark-bf16-lora-qwen3.5-35b-a3b-forum-2026]] — DGX Spark bf16 LoRA of a 67 GB MoE: the 2× loading peak on unified memory (2026)
- [[s4-structured-state-spaces-gu-2021]] — S4 (arXiv:2111.00396): HiPPO + NPLR structured SSM; first to solve Path-X (2021)
- [[mamba-selective-state-spaces-gu-2023]] — Mamba (arXiv:2312.00752): selective SSM + hardware-aware scan (2023)
- [[mamba-2-transformers-are-ssms-dao-2024]] — Mamba-2 / SSD (arXiv:2405.21060): SSMs = masked linear attention; ~10% attention hybrids best (2024)
- [[gated-delta-networks-yang-2024]] — Gated DeltaNet (arXiv:2412.06464, ICLR 2025): gating + delta rule; hybrids beat Transformers on retrieval (2024)
- [[rwkv-7-goose-peng-2025]] — RWKV-7 Goose (arXiv:2503.14456): vector-gated delta rule; Qwen2.5-3B parity on ⅓ the tokens (2025)
- [[griffin-gated-linear-recurrences-de-2024]] — Griffin/Hawk (arXiv:2402.19427): RG-LRU + local MQA (2024)
- [[xlstm-extended-lstm-beck-2024]] — xLSTM (arXiv:2405.04517): exponential gating + matrix memory (2024)
- [[neuron-explorer-lyramakesmusic-2026]] — neuron-explorer repo + research log (per-neuron steering of Qwen3.5-4B, depth survey, steer lens) and reactions to the evil-Qwen post (2026-10)
- [[visualizing-understanding-convnets-zeiler-2013]] — Zeiler & Fergus (arXiv:1311.2901): deconvnet layer visualizations, edges → objects, per-layer linear readout (2013)
- [[transferable-features-deep-nets-yosinski-2014]] — Yosinski et al. (arXiv:1411.1792): general → specific transition by layer; mid-network co-adaptation (NIPS 2014)
- [[feature-visualization-olah-2017]] — Olah, Mordvintsev & Schubert (Distill): feature visualization by optimization, diversity, regularization (2017)
- [[zoom-in-circuits-olah-2020]] — Olah et al. (Distill Circuits): features, circuits, universality; curve detectors; cars in superposition (2020)
- [[bert-rediscovers-nlp-pipeline-tenney-2019]] — Tenney et al. (arXiv:1905.05950): edge probing finds POS → syntax → semantics → coreference in BERT layers (2019)
- [[depth-memory-gonzalez-martinez-2026]] — Depth Memory (ELLIS/MPI Tübingen, arXiv:2610.18809): unifies PreLN, mHC and AttnRes as Read/Write streams; proposes LDM (2026-10-13)
- [[attention-to-mamba-cross-architecture-distillation-moudgil-2026]] — recipe for distilling attention models into Mamba (Moudgil et al. 2026)
- [[scalable-moe-training-megatron-core-yan-2026]] — scalable MoE training with Megatron Core (Yan et al. 2026)
- [[nemotron-3-super-nvidia-2026]] — Nemotron 3 Super: MoE hybrid Mamba-Transformer for agentic reasoning (NVIDIA 2026)
- [[minimax-m2-series-minimax-2026]] — MiniMax-M2 series: mini-activations LLM tech report (MiniMax 2026)
- [[cola-continuous-latent-diffusion-language-model-guo-2026]] — Cola: continuous latent diffusion language model (Guo et al. 2026)
- [[elf-embedded-language-flows-hu-2026]] — ELF: embedded language flows (Hu et al. 2026)

**World modeling & surveys**
- [[agentic-world-modeling-foundations-capabilities-laws-chu-2026]] — agentic world modeling: foundations, capabilities, laws (Chu et al. 2026)
- [[survey-workflow-optimization-llm-agents-yue-2026]] — survey: static templates → dynamic runtime graphs for agent workflows (Yue et al. 2026)

**Evaluation, benchmarks & verification**
- [[arc-agi-3-arc-prize-foundation-2026]] — ARC-AGI-3: new challenge for frontier agentic intelligence (ARC Prize Foundation 2026)
- [[alphaeval-evaluating-agents-in-production-lu-2026]] — AlphaEval: evaluating agents in production (Lu et al. 2026)
- [[building-verifiers-for-computer-use-agents-rosset-2026]] — the art of building verifiers for computer-use agents (Rosset et al. 2026)
- [[llm-diagnosis-of-integration-test-failures-ziftci-2026]] — LLM-based automated diagnosis of integration-test failures at Google (Ziftci et al., Google 2026)
- [[screening-is-enough-nakanishi-2026]] — Screening Is Enough (Nakanishi et al. 2026)

**Safety, adversarial & commentary**
- [[claudini-autoresearch-adversarial-attacks-panfilov-2026]] — Claudini autoresearch discovers SOTA adversarial attacks on LLMs (Panfilov et al. 2026)
- [[agentic-ai-next-intelligence-explosion-evans-2026]] — arXiv version of the intelligence-explosion essay (Evans et al. 2026); cf. [[agentic-ai-and-the-next-intelligence-explosion]]

### Newsletter — NLP weekly (2026-08-02 "Top AI Papers")

Nine of ten from the July 27–Aug 2 issue, ingested 2026-08-05.

- [[not-all-llm-reasoning-visible-in-cot-baherwani-2026]] — **Invisible reasoning**: semantically empty filler tokens lift accuracy up to +30 pp; Opus 4.5 satisfies a hidden constraint 33.5% → 44.5% with no visible trace
- [[nvidia-oo-agents-furgale-2026]] — An agent *is* a Python object; ARC-AGI-3 6-agent system → 1 agent + 50-line skill, RHAE 85.1% vs 13.3% raw (6.4× harness effect)
- [[multi-turn-on-policy-distillation-prefix-replay-liao-2026]] — Reuses pre-collected prefixes to avoid fresh rollouts + teacher queries at every visited history
- [[jaxbench-tpu-kernel-optimization-tschand-2026]] — TPU/Pallas kernel benchmark; **the correctness bottleneck is information, not reasoning** — docs raise correctness 5.8% → 37.3%
- [[acm-agentic-context-management-li-2026]] — Agent-initiated *lossless* compression (offload + query by ID); GPT-5.5 makes near-zero tool calls without training
- [[filesystem-based-memory-for-llm-agents-zhou-2026]] — 136-page audit: sustainability holds, but **no agent converts organization into better answers** — curated stores can lose to a verbatim dump
- [[soap-muon-and-beyond-khona-2026]] — Muon drops second moments (1 state vs AdamW's 2); SOAP adds 2·in²+2·out²; SOAP's slingshot instability diverges at 8B
- [[role-drift-in-compound-llm-systems-cao-2026]] — End-to-end RL improves the end task while modules silently stop doing their nominal jobs
- [[speculate-while-you-reason-ji-2026]] — Self-speculation beats external drafters *and* is cheaper (reuses prefix KV); Hit@1 44.1 → 61.2
- [[molt-pytorch-native-agentic-rl-framework-hu-2026]] — PyTorch-native agentic-RL training framework; ~8.6K LOC vs verl's ~62K

### Newsletter — NLP weekly (2026-07-26 "Top AI Papers")

Eight of ten from the July 20–26 issue, ingested 2026-08-05 (one was already in the wiki; see the log).

- [[harness-handbook-wang-2026]] — Behavior localization as the harness bottleneck; L1–L3 handbook, +10–19 pp judge wins at 8–13% fewer planner tokens
- [[from-memory-to-skills-tang-2026]] — MSCE: skills promoted from a governed 3-level memory rather than distilled from raw traces; +15.4 pp on SWE
- [[pro-long-programmatic-memory-fox-2026]] — Zero intelligence in the write path — append verbatim, grep to read; +18.0 pp on ARC-AGI-3 at 4.2–5.8× fewer tokens
- [[gamut-two-level-meta-rubrics-chen-2026]] — Targets factual **completeness** rather than precision — the under-measured half of factuality
- [[is-progressive-disclosure-all-you-need-he-2026]] — First controlled study: *buys context, not intelligence*; hierarchical always-loaded descriptions can collapse accuracy 0.91 → 0.64
- [[bad-memory-prompt-injection-agentic-gadgil-2026]] — Prompt injection planted in agent memory files, evaluated in Claude Code and Codex
- [[structured-output-collapses-diversity-parikh-2026]] — JSON mode costs 0.22 bits of answer surprisal across 44 models; not a decoding artefact
- [[frontier-lms-struggle-to-copy-wen-2026]] — Frontier models fail to copy text well within context; traced to 1D positional encodings, 2D view proposed
- [[robottt-context-scaling-robot-policies-jiang-2026]] — Test-time training for long-horizon robot policy context (peripheral)

### Newsletter — alphaXiv weekly (2026-07-22 + 2026-07-30)

Seven arXiv-backed trending papers across two digests, ingested 2026-08-05. Three alphaXiv-native posts had no arXiv mirror and were not ingested.

- [[kimi-k3-moonshot-2026]] — Kimi K3: 2.78T total / 104.2B active MoE, 69 KDA + 24 MLA layers, 1M context; ~2.5× scaling efficiency over K2
- [[arex-recursive-self-improving-research-baai-2026]] — Verification gates the transition *between* research rounds (Accept/Refine/Restart); +22.9 pp on BrowseComp
- [[seed-self-evolving-on-policy-distillation-wu-2026]] — Dense token-level supervision layered on GRPO; +14.9 to +45.9 pp on ALFWorld
- [[understanding-reasoning-pretraining-posttraining-shen-2026]] — Explicit **joint pretraining–RL scaling law**; optimal RL compute share rises 20% → 28% with scale
- [[on-policy-delta-distillation-heo-2026]] — Distills only the *delta* — capabilities the teacher newly acquired
- [[hope-hilbert-operator-progressive-encoding-mobahi-2026]] — Neurons as rank-1 Hilbert–Schmidt operators; data-free deconstruction of representations
- [[masked-visual-actions-alzayer-2026]] — Pixel-space control interface unifying forward and inverse dynamics (peripheral)

### Newsletter — NLP weekly (2026-07-19 "Top AI Papers")

Ten papers from the July 13–19 issue, ingested 2026-07-22.

- [[self-improvements-in-modern-agentic-systems-ren-2026]] — 97-page survey (Ren, Zhuge, **Schmidhuber** et al.) formalizing an agent as `(θ, Σ)` = foundation model + scaffold; self-improvement splits into FM weight updates (organized by signal form) vs scaffolding updates (by component)
- [[metacognition-in-llms-liu-2026]] — Yale/UC-Irvine survey of LLM metacognition as a **monitor-and-control loop**; verdict *not yet robust*, and better reasoning does **not** buy better metacognition
- [[when-is-routing-meaningful-huot-2026]] — Google DeepMind: routing is meaningful only if the model society is behaviourally differentiated *and* stable under paraphrase; Hierarchic Social Entropy (real pools 1.62 vs purpose-built 3.91)
- [[rethinking-evaluation-harness-evolution-wang-2026]] — **Negative result**: evolved harnesses score 67.4 vs 68.2 for the static baseline on Terminal-Bench 2.1, while plain parallel sampling reaches 72.3 — harness evolution must be benchmarked against test-time-scaling at matched budgets
- [[tracing-agentic-failure-flow-of-success-yeh-2026]] — OAT: one-class neural-CDE model trained only on ~100 *successful* trajectories, scoring failure steps as anomalies — 7 ms and 0 output tokens per trajectory vs 4.2 s (GPT-4o)
- [[failure-as-a-process-cli-agent-trajectories-zhao-2026]] — 63,000+ annotated steps over 1,794 trajectories; three failure timestamps (error / lock-in / observability), 57.9% epistemic, and 71% of *successful* runs also err — response to error signals is what differs (92% vs 37%)
- [[information-access-llm-monitors-arike-2026]] — Extract-and-evaluate sabotage monitoring: +16.8 pp catch rate at 1% FPR; CoT monitors gain >0.4 log-AUROC when the agent believes its scratchpad is private
- [[gflowrl-scaling-distribution-matching-rl-liu-2026]] — Microsoft Research: replaces FlowRL's learned partition function with an in-batch Monte-Carlo estimate; 2048 Codeforces Elo at 14B, and the ablation shows the learned normalizer was never doing useful work
- [[infinite-worlds-versatile-interactions-gao-2026]] — LingBot-World 2.0 (Robbyant): 720p/60fps sustained for a 60-minute session; causal backbone + distilled real-time student, open 14B release
- [[from-foundation-to-application-vla-wu-2026]] — LingBot-VLA 2.0 (Robbyant): generalist embodied model over 20 robot configurations, 60,000 h of data (50k robot + 10k egocentric human video)

### Newsletter — NLP weekly (2026-07-12 "Top AI Papers")

Ten papers from the July 5–12 issue, ingested 2026-07-22.

- [[llm-as-a-verifier-kwok-2026]] — Training-free general-purpose verifier reading a **continuous** expectation over scoring-token logits instead of an argmax; Terminal-Bench V2 86.5%, and +16.6 pts over a discrete LLM-judge on the identical base VLM
- [[the-harness-effect-token-economics-writer-2026]] — 22 tasks × 6 models, swapping **only** the orchestration layer: cost −41%, latency −44%, tokens −38%; efficiency gains are model-invariant but quality gain correlates with base-model strength at r=0.99
- [[beyond-the-leaderboard-albayaydh-2026]] — Oxford synthesis of 27 papers / 19 benchmarks into six agent-failure clusters; argues part of the apparent year-over-year gain is **correction of earlier measurement error**, not capability
- [[always-on-agents-survey-ding-2026]] — 136-page survey of persistent agent state: four memory types + **seven control-relevant state types** (ledgers, permissions, provenance, credentials, commitments…); corpus is lopsided — rollback appears in just 27 of 435 works
- [[a-hippocampus-for-linear-attention-cui-2026]] — HOLA: a bounded exact KV cache (w=64/layer) beside a Gated-DeltaNet recurrent state; Wikitext ppl −16.1%, and 0.58 vs 0.14 on RULER S-NIAH-1 at 16× training length
- [[can-lms-actually-retrieve-in-context-gollapudi-2026]] — BlockSearch: a 0.6B in-context retriever; diagnoses million-token retrieval failure as a **readout** problem, not ranking — gold attention share collapses 0.91 → 0.01 while the attention ceiling stays ~100%
- [[nemotron-3-puzzle-75b-a9b-nvidia-2026]] — NVIDIA compresses Nemotron-3-Super 120.7B→75.3B via Iterative Puzzle; ~2× throughput **only in the decode-heavy regime** (1.60–1.79× prefill-heavy) — the pp/tg asymmetry again
- [[recontext-recursive-evidence-replay-zhao-2026]] — Training-free long-context harness using model-internal attention as the relevance signal; +24.6% relative accuracy, motivated by the top 0.1% of context tokens carrying 50–80% of relevance mass
- [[right-in-the-right-way-damani-2026]] — MIT VARL: multiplies verifiable reward by a continuously-retrained human-likeness discriminator; **reward-hacking rate 1.00% vs 96.9–99.3%** for SFT+RLVR baselines
- [[coding-agents-replicate-sciml-papers-hans-2026]] — A paper-replication **skill** that gates completion on workspace evidence rather than the agent's final message; 158/158 targets matched across 12 runs

### Newsletter — NLP weekly (2026-07-05 "Top AI Papers")

Surfaced from the NLP-newsletter "Top AI Papers" digest (June 28 – July 5 2026; ingested 2026-07-06).

- [[red-queen-godel-machine-iacob-2026]] — Red Queen Gödel Machine: co-evolve agents *and* their evaluators so self-improvement doesn't stall on a frozen judge (Iacob et al. 2026)
- [[mcp-server-architecture-patterns-rodrigues-2026]] — five recurring MCP server design patterns (Resource Gateway, Tool Orchestrator, Stateful Session, Proxy Aggregator, Domain Adapter) (Rodrigues et al. 2026)
- [[verification-horizon-qwen-2026]] — "no fixed reward survives a stronger policy"; verification must co-evolve with the coding-agent generator (Qwen Team 2026)
- [[paper-assistant-tool-jayaram-2026]] — Google's Paper Assistant Tool: agentic deep scientific review/verification at conference scale (Jayaram et al., Google 2026)
- [[generative-skill-composition-zhao-2026]] — skill *composition* as one joint plan, not embedding-retrieval ranking (Zhao et al., UNC 2026)
- [[automem-wu-2026]] — AutoMem: memory management as a trainable cognitive skill ("metamemory"); memory ops in the action space (Wu et al., Stanford 2026)
- [[reinforcement-learning-with-metacognitive-feedback-liu-2026]] — RLMF: the model's own metacognition as the RL reward → faithful uncertainty (Liu et al., Yale/Google 2026)
- [[aspire-agentic-skill-programming-robotics-lu-2026]] — ASPIRE: robot programming as continual code-as-policy learning with a distilling skill library (Lu et al., NVIDIA 2026)
- [[agentic-hardware-design-repository-level-code-evolution-yu-2026]] — HORIZON: hardware design as repo-level code evolution in an isolated git worktree (Yu et al., NVIDIA 2026)
- [[reasoning-quality-emerges-early-jin-2026]] — a reasoning trace's quality is decided in its opening tokens; a short prefix predicts whole-trace quality for data curation (Jin et al., UCLA 2026)

### Newsletter — NLP weekly (2026-06-28 "Top AI Papers")

Surfaced from the NLP-newsletter "Top AI Papers" digest (June 21–28 2026; ingested 2026-06-29).

- [[sakana-fugu-sakana-ai-2026]] — Sakana Fugu: orchestrator LMs that read a query and dynamically devise the agentic scaffold (Sakana AI 2026)
- [[are-we-ready-for-an-agent-native-memory-system-zhou-2026]] — agent memory as a full data system (storage/retrieval/update/consolidation/governance) vs black-box F1/BLEU (Zhou et al., SJTU 2026)
- [[autodata-agentic-data-scientist-kulikov-2026]] — Autodata: an AI agent as a data scientist, meta-optimized to build ever-stronger training data (Kulikov et al., FAIR 2026)
- [[critique-of-agent-model-xing-2026]] — position paper: what 'agent'/agency actually means, across five dimensions (Xing et al., MBZUAI/CMU 2026)
- [[agent-as-a-router-zhou-2026]] — agentic model routing for coding as a dynamic (not static) problem; info-deficit bottleneck (Zhou et al., NUS/DAMO 2026)
- [[technical-taxonomy-llm-agent-communication-protocols-sander-2026]] — five-dimensional taxonomy of LLM-agent communication protocols (Sander et al., TUM 2026)
- [[human-like-autonomy-self-play-pinch-human-data-cornelisse-2026]] — self-play driving + a pinch of human data as regularizer (~2500× less human data) (Cornelisse et al., NYU 2026)
- [[skill-mas-evolving-meta-skill-automatic-multi-agent-systems-lin-2026]] — Skill-MAS: orchestration as an evolvable Meta-Skill (third path beyond frozen/fine-tuned) (Lin et al., Ant/HKUST-GZ 2026)
- [[reliability-without-validity-llm-as-a-judge-norman-2026]] — largest LLM-as-a-Judge audit (21 judges, ~541k judgments); exact-match overstates quality by 33–41pp kappa (Norman et al., UC Berkeley 2026)
- [[probe-process-benchmark-hallucination-detection-2026]] — PROBE: process-based hallucination-detection benchmark (4 steps × 12k cases / 118k claims); evidence-finding is the bottleneck (Zhang et al., CUHK/NVIDIA, Findings of ACL 2026)
- [[naturebench-coding-agents-nature-family-papers-wang-2026]] — NatureBench: 90 Nature-family discovery tasks in NatureGym; best agent beats SOTA on only 17.8% (Wang et al. 2026)

### Newsletter — NLP weekly (2026-06-21 "Top AI Papers")

Surfaced from the NLP-newsletter "Top AI Papers of the Week" digest (June 14–21 2026; ingested 2026-06-22).

- [[spatialclaw-cho-2026]] — SpatialClaw: code-as-action spatial reasoning; VLM agent writes Python into a persistent kernel; 59.9% across 20 benchmarks (Cho et al., NVIDIA 2026)
- [[compositional-skill-routing-gao-2026]] — SkillWeaver: select+sequence multiple skills (decompose→retrieve→compose); CompSkillBench over 2,209 MCP skills (Gao, Alibaba 2026)
- [[preact-computer-using-agents-li-2026]] — PreAct: compile a CUA's first run into a state machine, replay 8.5–13× faster with no per-step LLM calls (Li, Pine AI 2026)
- [[can-llm-agents-infer-world-models-menaged-2026]] — world-model inference as agentic DFA learning; agents lag classic algorithms (Menaged et al., HUJI 2026)
- [[from-trainee-to-trainer-chen-2026]] — LLM-as-Environment-Engineer: the RL policy designs its own next-stage training environment (Chen et al., HKUST-GZ 2026)
- [[openclaw-skill-collective-skill-tree-search-lin-2026]] — Collective Skill Tree Search: build a diverse skill *tree* + train agents to use it (Lin et al. 2026)
- [[back-on-track-aligning-rewards-and-states-shao-2026]] — PAPO: stable RL for reasoning in *diffusion* LLMs (step-aware process rewards + entropy-guided re-enactment) (Shao et al. 2026)
- [[atommem-memory-system-via-atomic-facts-yao-2026]] — AtomMem: atomic-fact long-term memory + associative graph; SOTA on LoCoMo (Yao et al. 2026)
- [[beyond-domains-reusing-web-skills-he-2026]] — SkillMigrator: reuse web skills across sites via layout-keyed interaction patterns; −8–10% LLM actions (He et al. 2026)
- [[stanford-edgar-filings-dataset-bettencourt-2026]] — SEFD-v1: 152B-token layout-faithful SEC-filings pretraining dataset + EDGAR-Forecast/OCR benchmarks (Bettencourt et al. 2026)

### Newsletter — NLP weekly (2026-06-14 "Top AI Papers")

Surfaced from the NLP-newsletter "Top AI Papers" digest (June 7–14 2026; ingested 2026-06-29). (Other papers in that digest — MiniMax Sparse Attention, Self-Harness, Agents' Last Exam, Latent Spatial Memory — were already ingested from alphaXiv.)

- [[how-ai-agents-reshape-knowledge-work-yang-2026]] — economics of agents vs assistants from Perplexity production data (Yang et al., Harvard/Perplexity 2026)
- [[agentopia-long-term-life-simulation-wang-2026]] — 100 LLM agents living 10 simulated years; simulation as training signal (Wang et al., Fudan 2026)
- [[on-the-geometry-of-on-policy-distillation-shen-2026]] — OPD characterized at parameter-geometry level; a distinct update, not SFT↔RLVR midpoint (Shen et al., HKUST 2026)
- [[flashmemory-lookahead-sparse-attention-wang-2026]] — FlashMemory-DeepSeek-V4: Lookahead Sparse Attention for ultra-long context (Wang, Tencent 2026; arXiv report suspended)
- [[consensus-is-strategically-insufficient-wawer-2026]] — multi-agent "consensus illusion": output agreement hides reasoning-trace disagreement (Wawer et al., WUT 2026)
- [[beyond-scalar-rewards-z-reward-jin-2026]] — Z-Reward: text-to-image reward modeling via score distributions, not scalars (Jin et al., Alibaba/Nankai 2026)

### Newsletter — NLP weekly (2026-06-07 "Top AI Papers")

Surfaced from the NLP-newsletter "Top AI Papers of the Week" digest (May 31 – Jun 7 2026; ingested 2026-06-08).

- [[self-revising-discovery-systems-wang-2026]] — categorical framework: an AI scientist that revises its own representational regime (Wang et al., MIT 2026)
- [[harness-updating-is-not-harness-benefit-lin-2026]] — self-evolution splits into harness-updating (flat across tiers) vs harness-benefit (peaks mid-tier) (Lin et al. 2026)
- [[leap-formal-mathematics-agentic-kung-2026]] — LEAP: agentic Lean scaffold solves all 12 Putnam-2025; Lean-IMO-Bench 10%→70% (Kung et al., Google 2026)
- [[scaling-laws-agent-harnesses-effective-feedback-compute-zhang-2026]] — Effective Feedback Compute: feedback quality (not raw budget) predicts agent success (R²≈0.99) (Zhang et al. 2026)
- [[autolab-long-horizon-auto-research-xu-2026]] — AutoLab: 36-task ultra-long-horizon optimization benchmark; persistence beats a strong start (Xu et al. 2026)
- [[learning-agent-compatible-context-management-yi-2026]] — AdaCoM: an external RL-trained context manager for a frozen agent (Yi et al. 2026)
- [[learn-from-your-own-latents-korchinski-2026]] — sample-complexity theory for JEPA/data2vec latent prediction: exponential data-efficiency gap (Korchinski et al. 2026)
- [[primer-in-post-training-reasoning-data-li-2026]] — first survey of 150+ post-training reasoning-data studies (Li et al. 2026)
- [[harness-1-state-externalizing-search-agents-jiang-2026]] — Harness-1: a 20B RL search agent with environment-side working memory; 0.730 curated recall (Jiang et al. 2026)
- [[scaling-behavior-single-llm-multi-agent-systems-li-2026]] — SIMAS: agent count gives diminishing returns then coordination-overhead degradation (Li et al. 2026)

### Newsletter — alphaXiv weekly (2026-06-10 Trending Papers)

Surfaced from the alphaXiv weekly digest (ingested 2026-06-19).

- [[genie-4-new-generation-of-world-simulation-deepmind-2026]] — Genie 4 announcement (DeepMind blog, 27 Oct 2026): native audio, Gemini 3.8 Flash in the loop, Argon robot demo; no metrics
- [[cosmos-3-omnimodal-world-models-for-physical-ai-nvidia-2026]] — Cosmos 3: omnimodal world model (mixture-of-transformers) for Physical AI; SOTA T2I/I2V + robot policy (NVIDIA 2026)
- [[oprd-on-policy-representation-distillation-yang-2026]] — OPRD: distill by aligning intermediate hidden states on student trajectories; +2.7pt, −54% peak memory (Yang et al., ZJU/Ant 2026)
- [[agents-last-exam-sun-2026]] — ALE: long-horizon professional-task agent benchmark with verifiable outputs; frontier agents <1% full-pass (Sun et al., UC Berkeley 2026)
- [[latent-reasoning-with-normalizing-flows-tu-2026]] — NF-CoT: autoregressive normalizing flows for continuous latent reasoning; +13% pass@1, 1.92× faster than diffusion (Tu et al. 2026)
- [[mai-thinking-1-microsoft-2026]] — MAI-Thinking-1: Microsoft AI's 1T/35B-active MoE "hill-climbing machine," human-data-only (2026; no formal report)

### Newsletter — alphaXiv weekly (2026-07-01 Trending Papers)

Surfaced from the alphaXiv weekly digest (ingested 2026-07-06). (Autodata + Agent-Native Memory, also listed, were already ingested.)

- [[qwen-agentworld-language-world-models-for-general-agents-qwen-2026]] — Qwen-AgentWorld: language world models simulating agentic environments; beats frontier LLMs on AgentWorldBench (Qwen Team 2026)
- [[hitchhikers-guide-to-agentic-ai-roitman-2026]] — a foundations-to-systems guide/survey of agentic AI (Roitman 2026)
- [[dspark-confidence-scheduled-speculative-decoding-deepseek-2026]] — DSpark: semi-autoregressive drafting + confidence-scheduled verification; 60–85% faster serving (DeepSeek + PKU 2026; alphaXiv-native, coverage-based)

### Newsletter — alphaXiv weekly (2026-06-24 Trending Papers)

Surfaced from the alphaXiv weekly digest (ingested 2026-06-29). (GLM-5.2, also listed, was already ingested.)

- [[looped-world-models-facemind-2026]] — LoopWM: first looped-transformer world model; iterative latent depth beats models up to 100× larger (FaceMind 2026)
- [[s-agent-spatial-tool-use-dai-2026]] — S-Agent: VLM planner + hierarchical spatial tools + dual memory for evolving 3D-scene reasoning (Dai et al. 2026)
- [[variable-width-transformers-wu-2026]] — x-shaped (wide-ends/narrow-middle) variable-width transformer; ~22% FLOP reduction, ~15% less KV-cache (Wu et al., MIT 2026)
- [[vibethinker-3b-verifiable-reasoning-xu-2026]] — VibeThinker-3B: a 3B model matching far larger ones on verifiable reasoning; 94.3→97.1 AIME26 (Xu et al., Sina Weibo 2026)

### Newsletter — alphaXiv weekly (2026-06-17 Trending Papers)

Surfaced from the alphaXiv weekly digest (ingested 2026-06-18).

- [[from-agi-to-asi-genewein-2026]] — analytical framework mapping AGI→ASI: four pathways, frictions/bottlenecks (Genewein et al., Google DeepMind 2026)
- [[self-harness-harnesses-that-improve-themselves-zhang-2026]] — Self-Harness: a fixed LLM autonomously improves its own harness on Terminal-Bench-2.0 (Zhang et al., Shanghai AI Lab 2026)
- [[minimax-sparse-attention-lai-2026]] — MSA: blockwise sparse attention; 14.2× prefill / 7.6× decode at 1M context; powers MiniMax-M3 (Lai et al., MiniMax 2026)
- [[mflashkv-xu-2026]] — MFlashKV: trained 2-layer lookahead + 4× learned FP4 index + 4 KiB page-aligned shared KV + GPU-driven RDMA–NVMe I/O; 99.3% of all-HBM throughput from SSD, 1.5–1.8× Janus (Xu et al., MiniMax 2026)
- [[latent-spatial-memory-for-video-world-models-wang-2026]] — Mirage: video world model with latent spatial memory; 10.57× faster, 55× less GPU memory (Wang et al., ZJU 2026)
- [[glm-5-2-zai-2026]] — GLM-5.2 announcement: 744B/40B-active MoE, 1M context, IndexShare sparse attention (Z.ai 2026; no formal report)

### System One models (2026-09)
- [[introducing-system-one-models-and-jev-typesafe-2026]] — TypeSafe's Jev announcement; vendor claims throughout (2026-09-15)
- [[open-jev-diffusiongemma-harness-github-2026]] — 88.4% vs Jev's 90.8% on Jev's own cases, untrained (2026-09-16)
- [[bespoke-nimble-github-2026]] — Open typed-decision model via contrastive data curation (2026-09-18)
- [[structured-generation-mode-for-diffusiongemma-mastracci-2026]] — vLLM PR #57250; Jev-like reads on DiffusionGemma
- [[neither-parallel-nor-sequential-diffusiongemma-asaria-2026]] — How DiffusionGemma actually commits tokens (arXiv:2606.14620)
- [[how-transparent-is-diffusiongemma-engels-2026]] — Reasoning transparency and monitorability audit (arXiv:2606.20560)
- [[independent-jev-calibration-audits-2026]] — Seven independent audits: Jev is overconfident and dataset-dependent (2026-09)
- [[system-one-ecosystem-sweep-2026-09-28]] — Week two: SGLang native route, vLLM merge, JevBench, diffusion abandoned
- [[jev-research-papers-september-2026]] — Eleven arXiv papers on Jev, incl. prompt injection and a replicated result (abstract-level)

### Lineage gap-fill for game006 (ingested 2026-10-06)
- [[building-effective-agents-anthropic-2024]] — Anthropic: workflows vs agents, five patterns, ACI (2024-12-19)
- [[building-effective-ai-agents-guide-anthropic-2025]] — Anthropic enterprise guide (30-page PDF, 2025-12-03): single vs multi-agent architectures, workflows between agents, Skills, decision framework
- [[llm-powered-autonomous-agents-weng-2023]] — Lilian Weng: planning / memory / tool use (2023-06-23)
- [[effective-context-engineering-anthropic-2025]] — Anthropic's definition of context engineering; compaction, notes, sub-agents (2025-09-29)
- [[lost-in-the-middle-liu-2023]] — U-shaped use of long context (Jul 2023; TACL 2024)
- [[training-verifiers-math-word-problems-cobbe-2021]] — GSM8K and trained verifiers; worth ~30× model size (Oct 2021)
- [[lets-verify-step-by-step-lightman-2023]] — Process supervision beats outcome supervision; PRM800K (May 2023)
- [[judging-llm-as-a-judge-zheng-2023]] — LLM-as-a-judge origin; MT-Bench and Chatbot Arena (Jun 2023)
- [[claude-code-changelog-2026]] — Claude Code feature dates: hooks, subagents, plugins, skills, /loop, /goal, mods
- [[ai-chains-wu-2021]] — Prompt chaining origin (Oct 2021; CHI 2022)
- [[chatgpt-plugins-openai-2023]] — ChatGPT plugins (2023-03-23)
- [[realm-guu-2020]] — REALM, retrieval-augmented pre-training (2020-02-10)
- [[pre-train-prompt-predict-liu-2021]] — Prompting survey; four paradigms; prompt engineering defined (2021-07-28)
- [[gemini-1-5-google-2024]] — Gemini 1.5: 1M-token context (2024-02-15)
- [[babyagi-nakajima-2023]] — BabyAGI README, original and current (Mar 2023)
- [[langchain-readme-2026]] — LangChain README; repo created 2022-10-17
- [[intelligent-agent-wikipedia]] — Russell & Norvig's agent classes (secondary)
- [[aima-ch2-intelligent-agents-litman-pitt]] — AIMA ch. 2 lecture handout: PEAS, environment types
- [[rl-an-introduction-sutton-barto-2020]] — Sutton & Barto ch. 13: policy gradients and actor–critic
- [[ai-ml-dl-difference-nvidia-2016]] — NVIDIA's concentric circles AI ⊃ ML ⊃ DL (2016-07-29)
- [[ai-vs-ml-vs-dl-vs-nn-ibm]] — IBM's AI vs ML vs DL vs neural networks explainer

### Entity deep-dives (ingested 2026-10-07)
- [[harness-engineering-self-improvement-weng-2026]] — Lilian Weng: harness definition, patterns, harness optimization toward RSI; "loop engineering" (2026-07-04)
- [[harness-engineering-for-coding-agent-users-bockeler-2026]] — Böckeler: outer harness as guides and sensors, computational and inferential (2026-04-02)
- [[agent-goal-loops-extension-docs-2026]] — Goal commands, proactive triggers and extension surfaces checked at pinned repo revisions (2026-11-02)
- [[goal-command-lineage-repos-2026]] — Ralph to native goal commands: Codex, OpenCode, pi-goal and Claude Code at pinned revisions (2026-11-02)
- [[agent-capabilities-check-2026-11]] — MCP, sandbox, tools and sub-agents rechecked for five coding agents (2026-11-02)
- [[antigravity-cli-docs-2026-11]] — Antigravity CLI transition, goal command, hooks and schedules from docs and changelog (2026-11-02)
- [[codex-cli-codebase-study-2026]] — Codex CLI code study at `4389a526d5` (2026-11-18)
- [[openhands-codebase-study-2026]] — OpenHands UI + software-agent-sdk code study (2026-11-18)
- [[goose-codebase-study-2026]] — Goose code study at `927005e143` (2026-11-18)
- [[cline-codebase-study-2026]] — Cline SDK-era code study at `eff43e19b2` (2026-11-18)
- [[hermes-agent-codebase-study-2026]] — Hermes Agent code restudy at `0e8e421640` (2026-11-18)
- [[pi-codebase-study-2026]] — Pi code restudy at `f6d0c2f9b6` (2026-11-18)
- [[openclaw-codebase-study-2026]] — OpenClaw code restudy at `9d6f4a94ad` (2026-11-18)
- [[claude-code-public-surface-study-2026]] — Claude Code from 35 doc pages and the public repo; closed source (2026-11-18)
- [[antigravity-public-surface-study-2026]] — Antigravity from 54 doc pages and two public repos; closed source (2026-11-18)
- [[cursor-public-surface-study-2026]] — Cursor from 54 doc pages, blog and changelogs; closed source (2026-11-18)
- [[opencode-codebase-study-2026]] — opencode V2 (2.3.0) code study at `79bd2c6f11` (2026-11-18)
- [[false-success-llm-agents-advani-2026]] — False success in 11,755 trajectories; LLM judges reach at most AUROC 0.65 (2026-06)
- [[self-report-leakage-gui-agent-judging-zhu-2026]] — Withholding an agent's self-report raises misreport recall by 13–43 points (2026-10)
- [[bounded-loops-agent-harnesses-bhardwaj-2026]] — Independent gates, vacuous and self-attested checks, proved loop guarantees (2026)
- [[deploybench-research-artifact-deployment-wang-2026]] — 51 deployment tasks; 102 of 181 failures are self-stops after weaker checks (2026-06)
- [[scaling-laws-carefully-weng-2026]] — Lilian Weng: reconciling Kaplan and Chinchilla; data-constrained laws (2026-06-24)
- [[prompt-engineering-weng-2023]] — Lilian Weng: prompt engineering survey (2023-03-15)
- [[gemini-1-5-technical-report-2024]] — Gemini 1.5 Pro (MoE) and Flash (distilled); 99.7% single-needle at 1M, about 60% with 100 needles
- [[introducing-chatgpt-openai-2022]] — ChatGPT launch: InstructGPT sibling, GPT-3.5, RLHF recipe, limitations (Nov 2022)
- [[function-calling-api-updates-openai-2023]] — OpenAI function calling launch (2023-06-13)
- [[introducing-gpts-openai-2023]] — GPTs and Actions replace plugins (2023-11-06)
- [[chatgpt-plugins-wind-down-2024]] — Plugins wound down 2024-03-19 / 2024-04-09 (secondhand)
- [[babyagi-variants-nakajima-2023]] — BabyAGI classic (Pinecone) and the Bee/Cat/Deer/Elf/Fox variants (Apr–Sep 2023)
- [[langchain-history-2024-2025]] — LangChain v0.1 (2024-01-08), LangGraph (2024-01-17), 1.0 with middleware (2025-10-22)

### Prompt optimization (ingested 2026-10-08)
- [[gepa-agrawal-2025]] — GEPA: Reflective Prompt Evolution Can Outperform RL (arXiv 2507.19457, ICLR 2026 Oral)
- [[adk-optimize-docs-2026]] — Google ADK `adk optimize`: GEPA root-agent and skill instruction optimizers

### Claude Code mods (ingested 2026-10-08)
- [[claude-code-mods-docs-2026]] — Official mods docs + built-in mod sources: about 40 events, the $ API, limits, security model (sec-default, managed controls), built-in mods (v2.1.287, 2026-10-01)

### System One update and dual-process theory (ingested 2026-10-10)
- [[openai-decisions-api-2026]] — OpenAI Decisions API guide: gpt-6-luna, predicate / choice / score, $0.10/M input
- [[microsoft-decision-1-2026]] — Microsoft-Decision-1 (Foundry blog, plus Register and OrcaRouter): no published ECE
- [[s1-decision-model-raghavan-2026]] — s1: open Gemma 4 26B decision model; JevBench 0.808, ECE 0.083
- [[system-one-ecosystem-sweep-2026-10-10]] — 20+ vendors and "more than 100" decision models; convergence on one interface
- [[dual-process-theory-wikipedia]] — Dual process theory and *Thinking, Fast and Slow* (secondary; includes critiques and replication issues)
- [[thinking-fast-and-slow-in-llms-hagendorff-2022]] — CRT on LLMs: GPT-3 intuitive errors about 80%, ChatGPT-4 0% (arXiv 2212.05206)
- [[system-2-attention-weston-2023]] — S2A: regenerate the context before answering (arXiv 2311.11829)
- [[distilling-system-2-into-system-1-yu-2024]] — Compile System 2 outputs into one pass; works for RaR, S2A, BSM but not CoT on GSM8K (arXiv 2407.06023)
- [[system-1x-saha-2024]] — Controller mixing fast and slow planners (arXiv 2407.14414)
- [[dualformer-su-2024]] — One Transformer with fast, slow and auto modes (arXiv 2410.09918)
- [[from-system-1-to-system-2-survey-li-2025]] — Survey of reasoning LLMs as System 2 (arXiv 2502.17419)
- [[adk-system-one-integration-status-2026]] — Google ADK has no System One support: PR #7235 open; LiteLLM 1.105 supports decisions but ADK's bridge can't reach it (2026-10-12)
- [[decision-api-server-implementations-2026]] — Code-level: how SGLang v0.5.21, vLLM v0.31.0 and main, and Ollama v0.40.3 implement decision APIs (2026-10-12)
- [[ollama-decision-models-2026]] — Ollama decision models: blog (2026-09-29), v0.35.0/0.35.1, HF repos and licences (Tev1 undeclared), ollama-python systemone()
- [[my-ai-adoption-journey-hashimoto-2026]] — Hashimoto's "harness engineering", earliest found use of the phrase (2026-02-05)
- [[harness-engineering-openai-2026]] — OpenAI's harness engineering post; metadata only, page blocked (2026-02-11)
- [[pi-coding-agent-zechner-2025]] — Zechner's write-up of Pi as a minimal reaction to Claude Code (2025-11-30)
- [[agent-products-repo-history-2026]] — Git-history dates and stated borrowing for Pi, Hermes Agent and OpenClaw
- [[hermes-agent-self-evolution-nous-2026]] — Nous repository optimizing Hermes skills with DSPy and GEPA (2026)
- [[claude-code-hooks-origin-2025]] — Issue #712, v1.0.38 and team statements on where hooks came from (2025)
- [[langchain-callbacks-middleware-history]] — LangChain callbacks (2023-01-04) and middleware (2025-09-07) first commits

### Always-on agents and open-source clones (ingested 2026-12-02)
- [[introducing-claude-duet-anthropic-2026]] — Claude Duet launch post (2026-10-21)
- [[claude-duet-safety-anthropic-2026]] — Duet safety architecture: browser VM, placeholder credentials, two classifiers (2026-10-23)
- [[introducing-dots-openai-2026]] — OpenAI dots launch (2026-09-29)
- [[dots-safety-openai-2026]] — dots safety: read-only proactive research, Auto-review, secure sign-in (2026-09-29)
- [[introducing-grok-bot-xai-2026]] — Grok Bot beta (2026-08-11)
- [[grok-bot-1-0-xai-2026]] — Grok Bot 1.0: Slack/Teams/calls, proactivity as headline feature (2026-11-11)
- [[introducing-muse-meta-2026]] — Meta Muse launch: Secure VM + Sentinel (2026-09-08)
- [[openduet-codebase-study-2026]] — OpenDuet: Duet clone with effect broker, payload-hash approvals, no-model pulse
- [[suparagent-codebase-study-2026]] — Suparagent (ex open-duet): three-layer approvals over user CLIs
- [[rakazo-codebase-study-2026]] — Rakazo: Grok Bot clone on Pi, LLM approval judge that fails to ask
- [[openmausbot-codebase-study-2026]] — OpenMausBot: Grok Bot clone, chief of staff over 31 CLI drivers
- [[kwant-codebase-study-2026]] — kwant: Rust/SQLite, trigger-enforced verified tasks
- [[copilotkit-opendots-codebase-study-2026]] — CopilotKit/OpenDots: dots clone, exact-argument one-shot approvals (frozen)
- [[anymodelbot-codebase-study-2026]] — AnyModelBot: any-model local bot, verb-class gates, observe→act rules
- [[hermes-proactive-radar-codebase-study-2026]] — Hermes plugin: HMAC consent tokens, ask-first cron proposals

### Knowledge-wiki quickstart (ingested 2026-12-03)
- [[knowledge-wiki-quickstart-anthropic-2026]] — Anthropic quickstart: a Managed Agents dynamic workflow (extract → resolve → analyze → organize) compiles a corpus into a provenance-stamped wiki that agents query read-only; Haiku from the wiki ≈ Sonnet on raw documents at about 1/15 the cost per answer

### JEPA lineage (ingested 2026-12-06)
- [[i-jepa-assran-2023]] — I-JEPA: image representations by predicting latent target blocks (Assran et al., 2023, arXiv 2301.08243)
- [[v-jepa-bardes-2024]] — V-JEPA: feature prediction alone learns video representations (Bardes et al., 2024, arXiv 2404.08471)
- [[v-jepa-2-assran-2025]] — V-JEPA 2: scaled video JEPA for understanding, prediction and zero-shot robot planning (Assran et al., 2025, arXiv 2506.09985)
- [[lejepa-balestriero-2025]] — LeJEPA: isotropic Gaussian embeddings are optimal; SIGReg replaces JEPA heuristics (Balestriero & LeCun, 2025, arXiv 2511.08544)
- [[v-jepa-2-1-mur-labadia-2026]] — V-JEPA 2.1: dense predictive loss and deep self-supervision for patch features (Mur-Labadia et al., 2026)
- [[levljepa-kuhn-2026]] — LeVLJEPA: non-contrastive vision–language pretraining with SIGReg (Kuhn et al., 2026, arXiv 2607.00784)
- [[levjepa-kuhn-2026]] — LeVJEPA: efficient video JEPA with SIGReg, token dropping and causal attention; scalability shown to ViT-L only (Kuhn et al., 2026)

## Comparisons
- [[jepa-model-lineage]] — I-JEPA → LeVJEPA: FAIR's V-JEPA branch vs the SIGReg "Le-" branch, with a scalability row
- [[knowledge-wiki-quickstart-vs-llm-wiki]] — Anthropic's agent-facing knowledge wiki vs Karpathy's LLM Wiki: build mode, provenance, conflicts, query write-back, porting to other harnesses
- [[always-on-agent-implementations]] — Duet / dots / Grok Bot / Muse vs eight open-source clones: gates, credentials, cadence, defaults
- [[layer-depth-hierarchy-cnn-vs-llm]] — CNN layer hierarchy vs transformer LLMs: general → specific holds in both; spatial ladder vs hourglass ending in vocabulary; read vs write evidence
- [[fine-tuning-hardware-requirements-local-llms]] — memory to train or fine-tune 2026 local LLMs: method rules (16–18×P / 8×P / 2×P / 0.5×P), Qwen3.5 and Gemma 4 tables, hardware tiers, MoE total-parameter rule
- [[decision-api-server-implementations]] — SGLang vs vLLM vs Ollama decision endpoints (/v1/systemone, /v1/decisions), code-verified 2026-10-12
- [[system-one-models-and-dual-process-thinking]] — How "System One models" relate to Kahneman's System 1/2 and to LLM System 1→2 research: where the analogy fits and where it breaks

- [[constrained-canvas-vs-free-denoise]] — Two routes to typed decisions on DiffusionGemma, and why the labels mislead
- [[cross-agent-comparison-2026]] — Claude Code / opencode / pi / Hermes / OpenClaw side-by-side
- [[agent-harness-code-study-2026-11]] — Ten coding agents (Codex, OpenHands, Goose, Cline, Hermes, Pi, OpenClaw, Claude Code, Antigravity, Cursor) compared on loop, hooks and guardrails from code and docs (2026-11-18)
- [[agent-skills-cross-vendor]] — Capability-packaging compared across Anthropic / OpenAI / Google / Microsoft / AWS (SKILL.md vs GPTs vs Gems vs Declarative Agents vs Action Groups)
- [[harness-vs-model-attribution]] — Factorial (harness × model) studies: how much of an agent's score is the scaffold vs the model (Terminal-Bench/SWE-bench leaderboards + the "disclose the harness" thesis)
- [[kaplan-vs-chinchilla-vs-skaling]] — **comparison**: the three scaling-law forms are one nested family; Skaling = Chinchilla's exponents + Kaplan's coupling, and Chinchilla is weakest exactly in the compute-optimal band

## Queries
- [[jepa-for-generative-ai]] — JEPA is a training objective, not a transformer successor: why the objective matters, how big the gap is, why there's no JEPA product, and JEPA encoder + LLM with LoRA as the cheapest generative use (2026-12-06)
- [[main-components-of-top-agent-harnesses]] — Agent-core components of the most popular harnesses (OpenClaw, Hermes, opencode, Claude Code, Codex, Pi) read from code: loop, tools, context, compaction, memory, goals, sub-agents, skills, hooks, permissions, guards, verification (2026-11-18)

- [[context-and-tools-influence-evidence]] — Evidence for RAG, tool use and context engineering, graded
- [[ai-agent-influence-graph]] — Dated items and evidence-graded influence edges for AI agent history
- [[kv-cache-size-vs-active-parameters]] — KV bytes = (P_KV/d)·T·B·b: only the K/V projection weights count. Dense MHA gives T*≈6d; GQA ÷H/G; MLA latent; MoE experts never enter the cache
- [[decision-api-vs-llm-and-server-implementations]] — Decision / System One APIs vs language models, and how SGLang, vLLM and Ollama implement them
- [[decision-api-worked-example]] — Worked example: real Ollama/Nimble request → SGLang and Nimble prompts → label read → three servers' confidence on the same probabilities
- [[decision-api-internals-prompt-output-confidence]] — Code-level deep dive: prompt construction, output-token control (prefill logprobs vs 1-token decode vs logit-bias) and where confidence is computed
- [[building-system-one-models-air-gapped]] — Four routes to local, air-gapped decision models (stock engine + logits, open checkpoints, LoRA recipe, small encoder) plus an air-gap checklist
- [[system-one-models-vs-system-one-thinking]] — Does "System One model" come from Kahneman's System 1? Yes (TypeSafe FAQ); where it fits and where it diverges
- [[how-decisionrag-navigates-a-corpus-hierarchy]] — DecisionRAG's beam walk over a corpus tree (yes/no per level, one multiple-choice at the end), why a tree not a graph, and why only the top 5 passages reach the generator
- [[how-e-means-beats-lloyds-k-means]] — e-means explained: EMA mini-batch centroids, shrinking step, dead-cluster revival, exact-mean finish, scaling-law hyperparameters; beats Lloyd in 1.4–2.6 epochs
- [[prefill-compute-bound-vs-decode-memory-bound]] — Why prefill is compute-bound (I ≈ S) and decode bandwidth-bound (I ≈ 1); which optimizations help which phase; disaggregation and hardware splits
- [[avoiding-hard-to-read-ai-prose-and-other-languages]] — The Clark readability paper gives no prompts; a checklist prompt derived from its measures; Korean (KatFishNet) and other-language evidence

- [[rationale-behind-diffusiongemma-as-jev]] — Why reading a diffusion canvas reproduces Jev, and why the route still lost
- [[from-transformer-to-modern-agents]] — Nine evolutionary tracks from Transformer to 2026 agents
- [[common-features-of-modern-agents]] — The 8 universal features shared by Claude Code / opencode / pi / Hermes / OpenClaw
- [[hooks-in-modern-agents]] — ~30 named hooks across the 5 documented 2026 agents (PreToolUse, SessionStart, Stop, PreCompact, …)
- [[downsides-of-looped-transformers]] — Synthesis of training instability, expressivity gaps, overthinking, perplexity loss, and CoT-stochastic separation across the 10 LT papers
- [[policy-optimization-methods]] — Cross-cutting synthesis of PPO / GRPO / DPO / RLHF / RLAIF / agentic-RL — what they are, what entities and concepts belong, how they differ
- [[fundamental-components-of-harness]] — Three coordinated views of harness anatomy: 6 operational artifacts (Lin 2026), 5 mechanism categories (Ning 2026), and L2 architectural cut (3-layer model). Unified 8-component universal inventory.
- [[memory-systems-anatomy-2026]] — Three-part synthesis on modern agent memory: composition (6 layers + 7-op lifecycle + system inventory), long-term scoping (user-specific + domain-specific management), and the 10+ kinds beyond user/domain (cognitive role, function, substrate, generation, temporal binding).
- [[sakana-fugu-review]] — Comprehensive review of Sakana Fugu: the two-variant (Trinity/Conductor) learned-orchestrator, its training paradigm, domain-adaptivity results, and where it sits vs MoE / dynamic-workflows / MAS.
- [[describe-probe-in-depth]] — In-depth account of PROBE: the four-step process-based hallucination-detection benchmark, dataset, per-step results (evidence-finding bottleneck), and positioning.
- [[mcp-server-architecture-patterns]] — The five MCP server design patterns (Resource Gateway / Tool Orchestrator / Stateful Session / Proxy Aggregator / Domain Adapter) + the tool-count limit and transport-overhead findings.
- [[in-house-data-agent-eval-test-set]] — A worked 35-task evaluation suite for an internal data-search-and-analysis agent: five graded dimensions, dataset schema, an 8-grader stack, and a build order — operationalizing agent-evaluation + verifier.
- [[methods-to-speed-up-prompt-processing]] — Prefill levers ranked (skip / shrink / cheapen), plus the three things that help decode but *not* prompt processing: weight-only quantization, GQA, and chunked prefill
- [[llm-memory-and-compute-bottlenecks]] — Four-quadrant sub-step breakdown (training/inference × memory/compute); the 16Ψ accounting, `sbh(34+5as/h)`, and the roofline table
- [[building-an-ai-native-sdlc-plugin]] — **query (guide)**: a Claude Code plugin implementing Anthropic's AI-Native SDLC Playbook — which play goes in a skill, hook, agent or managed setting; interviewed intent and spec; portable vs Claude-Code-only skills checked against the Agent Skills spec; a skeleton that passes `claude plugin validate --strict`; evals with a no-plugin baseline
- [[n-grams-and-llm-embedding-layers]] — What n-grams are and why LLMs add n-gram lookup tables to early layers; Engram results, limits and shipped models
- [[plugins-hooks-harness-influence-evidence]] — Graded evidence on Pi, Hermes and OpenClaw dates and relations, the hook lineage, and the origin of "harness engineering"
- [[harness-extension-and-goal-loop-axes]] — Tests the hypothesis that harness engineering splits into extension and goal-loop axes; useful by purpose, not independent
