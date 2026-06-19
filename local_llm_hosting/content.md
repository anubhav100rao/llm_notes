# Open-Source LLMs: A Practical Learning Guide

_A field guide to choosing, sizing, deploying, and interacting with open-weight language models. Snapshot as of mid-2026 — model versions churn fast, so treat specific names and numbers as a starting point for your own evaluation, not fixed truth._

---

## Table of contents

1. [The open model landscape — families, sizes, and usage areas](#1-the-open-model-landscape)
2. [Which model for which task](#2-which-model-for-which-task)
3. [Parameters — what they are and why they matter](#3-parameters)
4. [Hardware requirements — and the "why" behind them](#4-hardware-requirements)
5. [Deployment & hosting — local and cloud options](#5-deployment--hosting)
6. [Tools to interact with locally hosted LLMs](#6-tools-to-interact-with-local-llms)

---

## A note on terminology before we start

Almost everything people call "open source" in the LLM world is actually **open weight**: the trained model weights are downloadable, but the training data and pipeline stay private. A _truly_ open-source model would also publish its dataset and training code — very few do. This distinction matters less for running a model and a lot for reproducing or fully auditing one. Throughout this guide, "open model" means open-weight unless stated otherwise.

The second thing to internalise early: **license is often a bigger production decision than benchmark scores.** Apache 2.0 and MIT licenses allow unrestricted commercial use. Some models (notably DeepSeek's, and Meta's Llama Community License) carry custom terms you must read before shipping commercially.

---

## 1. The open model landscape

Open models cluster into a handful of "families" (lineages from the same lab), each with a recognisable personality. The table below lists representative current models. Sizes are approximate on-disk footprints at common 4-bit quantization (Q4) — full-precision (fp16) is roughly **4× larger**.

| Family (lab)             | Representative sizes                                   | Architecture            | License                        | Known for / usage area                                                                             |
| ------------------------ | ------------------------------------------------------ | ----------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------- |
| **Qwen** (Alibaba)       | 4B, 8B, 14B, 32B (dense); ~235B-A22B (MoE); 27B-class  | Dense + MoE             | Apache 2.0                     | The safe all-rounder: general assistant, coding, reasoning, strong multilingual (esp. CJK), agents |
| **DeepSeek** (DeepSeek)  | ~671–685B total / ~37B active (MoE); R1 reasoning line | MoE + sparse attention  | Custom (review for commercial) | Math & deep reasoning specialist; gold-medal-level olympiad math                                   |
| **GLM** (Z.ai / Zhipu)   | ~744–754B total / ~40B active (MoE)                    | MoE + sparse attention  | MIT                            | Agentic engineering, autonomous bug-fixing, long-horizon tasks, 1M-token context                   |
| **Kimi K2.x** (Moonshot) | ~1T total / ~32B active (MoE)                          | Multimodal MoE          | Modified MIT                   | Frontier code generation, agent swarms, multimodal coding at scale                                 |
| **gpt-oss** (OpenAI)     | 20B, 120B                                              | MoE reasoning           | Apache 2.0                     | Adjustable-reasoning models you run yourself (not served via OpenAI's API); 128K context           |
| **Llama** (Meta)         | Scout (long-context), Maverick (~400B+ MoE)            | Dense + MoE             | Llama Community License        | Widest tooling/ecosystem support, most fine-tunes; very long context (Scout)                       |
| **Gemma** (Google)       | ~3B (E4B), 12B, ~26B (MoE)                             | Dense + MoE, multimodal | Gemma license                  | Edge/laptop/phone champion; runs on tiny hardware; vision + audio + native tool calling            |
| **Phi** (Microsoft)      | ~14B (Reasoning), mini variants                        | Dense                   | MIT                            | Punches above its weight on reasoning at small size; great for constrained hardware                |
| **Mistral** (Mistral AI) | Small ~24B, Large                                      | Dense + MoE             | Apache 2.0 (Small)             | Efficient production models, low latency, vision in Small                                          |
| **Nemotron** (NVIDIA)    | Cascade / Ultra lines                                  | MoE                     | Open (NVIDIA)                  | Throughput-optimised, tuned for NVIDIA stacks                                                      |

**How to read this table:** the _family_ tells you the personality and license; the _size_ tells you whether it fits your hardware (Section 4); the _architecture_ (dense vs MoE — Section 3) tells you how memory and speed trade off. You almost never need to memorise version numbers — pick a family that fits your task and license, then grab its current release.

---

## 2. Which model for which task

The single most useful framing: **first decide whether you're running locally on consumer hardware or serving a heavyweight model** (on big GPUs or via a cloud API). Hardware is usually the real constraint, not capability.

### Runs on a single consumer GPU (≤24 GB VRAM)

| Task                                | Good picks                                | Notes                                             |
| ----------------------------------- | ----------------------------------------- | ------------------------------------------------- |
| General-purpose assistant / default | Qwen 27–32B class                         | Best all-round on a 24 GB card at Q4              |
| Coding on one GPU                   | Qwen coder variants, Devstral Small 24B   | Strong SWE-bench scores while fitting 16–24 GB    |
| Reasoning / step-by-step debugging  | DeepSeek-R1 distills, gpt-oss-20b         | gpt-oss-20b has adjustable reasoning, fits ~16 GB |
| Laptop / phone / edge               | Gemma small variants, Phi-4-mini, Qwen 4B | Some run in 3–8 GB; CPU-only is viable but slower |
| Vision + tool calling locally       | Gemma (multimodal), Mistral Small         | Native multimodal + function calling              |

### Heavyweight tier (multi-GPU, or rented/served via API)

| Task                                   | Good picks                          | Notes                                         |
| -------------------------------------- | ----------------------------------- | --------------------------------------------- |
| Agentic coding / autonomous bug-fixing | GLM-5.x, Kimi K2.x                  | Best open-weight agentic engineering          |
| Hardest math & deep reasoning          | DeepSeek V3.2 / V4                  | Olympiad-grade; needs 48 GB+ for full model   |
| Frontier vision, OCR, GUI automation   | Qwen VL large variants              | Multilingual OCR, screen/GUI understanding    |
| Cheapest hosted access                 | DeepSeek "Flash" tiers, GLM via API | Open-weight APIs undercut proprietary heavily |

### The rule that matters more than any pick

> **A well-tuned 7B model often beats a poorly-configured 70B one.** Prompt design, retrieval quality, quantization choice, and context handling usually move your results more than jumping to a bigger model.

Practical default: **start small** (e.g. Qwen 8B via Ollama), prove your pipeline end-to-end, and only scale up when you hit a concrete, measurable quality wall — not on day one because your VRAM "allows" something bigger.

---

## 3. Parameters

### What a parameter actually is

A neural network is a giant stack of matrix multiplications. The numbers _inside_ those matrices — the weights (and biases) that get multiplied with your input as it flows through the layers — are the **parameters**. During training, these numbers are nudged billions of times until the model reliably predicts the next token. After training, they're frozen; running the model ("inference") just means feeding your text through these fixed numbers.

When someone says a model is "7B," they mean it has **7 billion** of these learned numbers.

A helpful mental model: parameters are the model's _stored knowledge and skill_, baked into numbers. More parameters means more capacity to store patterns — but capacity is not the same as usable intelligence (see below).

### Why parameter count matters — four concrete reasons

1. **It directly sets your memory footprint.** This is the most practical consequence and it ties straight to hardware. Each parameter is a number that must be stored in some number of bytes:
    - fp16 (half precision): **2 bytes** per parameter
    - 8-bit quantization: **~1 byte** per parameter
    - 4-bit quantization (Q4): **~0.5 byte** per parameter

    So the memory just for the weights is roughly:

    > **memory ≈ parameters × bytes-per-parameter**

    A 7B model in fp16 ≈ 7B × 2 = **14 GB**. The same model at Q4 ≈ 7B × 0.5 = **~3.5 GB**. This single formula explains nearly every hardware requirement in Section 4.

2. **It correlates with capability — up to a point.** More parameters generally means broader knowledge and better reasoning, but with diminishing returns and heavy dependence on training quality. A carefully trained 14B can beat a sloppy 70B. Parameter count is a rough proxy for capability, not a guarantee.

3. **It affects speed.** More active parameters = more multiplications per token = slower generation and higher latency. This is where architecture enters.

4. **It interacts with quantization.** Quantization shrinks the bytes-per-parameter (and thus memory) by storing weights at lower precision. Q4 roughly halves memory versus 8-bit with usually minor quality loss — which is how a 70B model squeezes onto a 40 GB card instead of needing 140 GB.

### Total vs. active parameters (dense vs. Mixture-of-Experts)

This distinction is essential in 2026 because most frontier open models are **MoE**:

- **Dense model:** every parameter is used for every token. A 32B dense model does 32B params' worth of compute per token.
- **Mixture-of-Experts (MoE):** the model has many "expert" sub-networks but routes each token through only a few. A model can have **1 trillion total parameters but only ~32 billion active per token.**

The consequences are different for memory vs. speed:

| Resource             | Driven by             | Why                                                                      |
| -------------------- | --------------------- | ------------------------------------------------------------------------ |
| **Memory footprint** | **Total** parameters  | All experts must be loaded in memory, even if each token uses only a few |
| **Compute / speed**  | **Active** parameters | Each token only flows through the routed experts                         |

So a 1T MoE with 32B active is _fast like a ~32B model_ but _needs memory like a ~1T model_. This is why frontier MoE models give excellent quality-per-token-of-speed yet still demand enormous VRAM — a crucial nuance when budgeting hardware.

---

## 4. Hardware requirements

### Where the weights live (recap of the memory hierarchy)

The model's parameters must sit in the memory physically closest to whatever chip does the matrix multiplications:

- **GPU inference** → weights load into **VRAM** (the GPU's own high-bandwidth memory). This is the fast, default path. VRAM capacity is usually the binding constraint.
- **CPU inference** → weights load into **system RAM**. Works without a good GPU but is slower (lower bandwidth, less parallelism).
- **Apple Silicon** → **unified memory** shared by CPU and GPU, so a high-RAM Mac is a surprisingly capable local-inference box with no copy across a PCIe bus.
- **Hybrid / offloading** → when a model won't fit in VRAM, layers are split between VRAM and system RAM; the offloaded layers bottleneck on the slower path and throughput drops.

Beyond the weights, the **KV cache** (which holds attention state) also lives in this memory and **grows with context length and batch size** — at long contexts it can dominate the footprint. Always budget headroom on top of the raw weight size.

### Practical VRAM tiers

Using the `memory ≈ parameters × bytes-per-parameter` rule, with Q4 quantization and some headroom for the KV cache:

| Hardware                          | VRAM     | Comfortably runs (at Q4)       | Example use                          |
| --------------------------------- | -------- | ------------------------------ | ------------------------------------ |
| Entry laptop GPU / older card     | 8 GB     | 7–8B models                    | Lightweight chat, prototyping, edge  |
| Mid GPU (e.g. 16 GB)              | 16 GB    | ~14B models, gpt-oss-20b       | Solid local assistant, coding helper |
| High-end consumer (e.g. RTX 4090) | 24 GB    | 27–32B models                  | Best single-GPU general + coding     |
| Workstation / prosumer            | 40–48 GB | 70B at Q4; mid MoE             | Serious local work                   |
| Data-center GPU (e.g. H100)       | 80 GB    | gpt-oss-120b; large dense      | Production single-node               |
| Multi-GPU (e.g. 4× H100)          | 320 GB+  | Frontier MoE at full precision | DeepSeek / GLM / Kimi full models    |

Apple Silicon note: because unified memory is shared, a Mac with, say, 64–128 GB can run models that would otherwise need an expensive data-center GPU — one reason high-RAM Macs are popular local-inference machines.

### Why these requirements exist (the chain of reasoning)

Capability target → parameter count → bytes-per-parameter (set by quantization) → **memory needed** → must fit in VRAM/RAM closest to the compute. Every hardware spec in this section falls out of that chain. If you can't fit a model, your three levers are: **quantize harder** (fewer bytes/param), **pick a smaller model** (fewer params), or **offload to RAM** (accept slower speed).

---

## 5. Deployment & hosting

There's a spectrum from "runs on your laptop, fully private, free" to "managed cloud API, scales infinitely, pay-per-token." Pick based on privacy needs, usage volume, and how much infrastructure you want to own.

### Option A — Local / self-hosted on your own machine

Best for privacy, offline work, learning, and zero per-token cost. You own the hardware and the inference.

- **Ollama** — the default local runtime for most developers. Docker-like UX: `ollama pull <model>` then `ollama run <model>`. Exposes an OpenAI-compatible API at `localhost:11434`, so other tools plug into it unchanged. MIT licensed.
    ```bash
    # install (one line on macOS/Linux), then:
    ollama pull qwen3:8b
    ollama run qwen3:8b
    # the API is now live at http://localhost:11434
    ```
- **llama.cpp** — the low-level C/C++ engine underneath much of the ecosystem. Its `llama-server` is a production-capable OpenAI-compatible server. Choose it for maximum control, custom builds, or `mmap`-based weight loading.
- **LM Studio** — polished desktop GUI with a visual model browser; also runs a local API server. Great for non-CLI users and quick experimentation.

### Option B — Self-hosted on a server / your own cloud GPUs

Best when you need a private deployment that scales beyond one machine, or to serve a model you've fine-tuned.

- **vLLM** — the standard high-throughput production serving engine (paged attention, continuous batching). OpenAI-compatible.
- **SGLang** — another high-performance serving framework, strong for structured output and complex workflows.
- **GPU rental providers** (you manage the stack): **Lambda Labs**, **RunPod**, **CoreWeave**, **Modal**, **Spheron**. You rent raw GPUs by the hour (e.g. B200 on-demand roughly $3.50–$14/GPU/hr depending on provider and commitment) and run vLLM/SGLang yourself.

### Option C — Managed inference APIs (someone else hosts the open model)

Often the _genuinely cheap and easy_ option: providers amortise GPU and ops cost across many customers and bill you per token. No DevOps. This is usually better than self-hosting until you reach very high, sustained volume.

| Provider                             | Strength                                 | Notes                                             |
| ------------------------------------ | ---------------------------------------- | ------------------------------------------------- |
| **Together AI**                      | All-rounder, broad catalog               | Serverless → fine-tune → dedicated, same provider |
| **Fireworks AI**                     | Best all-rounder, fast TTFT, fine-tuning | Tiered per-size pricing                           |
| **Groq**                             | Raw speed (custom LPU silicon)           | Sub-300ms TTFT; great for real-time/voice UX      |
| **Baseten / DeepInfra**              | Managed endpoints                        | Replica-based and per-token options               |
| **OpenRouter**                       | One API routing to many providers/models | Easiest way to A/B many models                    |
| **Hugging Face Inference Endpoints** | Tight HF ecosystem integration           | Deploy from the Hub                               |

Ballpark economics: open-weight models served this way often run in the **~$0.20–$0.90 per 1M tokens** range — substantially below comparable proprietary APIs.

### Option D — Enterprise managed platforms

Best when governance, compliance (HIPAA/FedRAMP/SOC 2/GDPR), regional deployment, or private networking are the priority:

- **AWS Bedrock**, **Google Vertex AI**, **Azure AI Foundry** — managed model platforms inside the major clouds, with enterprise integration and compliance built in.

### How to choose (decision shortcut)

- **Learning / privacy / offline / small scale** → Local (Ollama).
- **Prototyping a product, low/spiky traffic** → Managed API (Together / Fireworks / Groq).
- **Real-time latency is the product** → Groq.
- **High sustained volume + want full control / custom model** → Self-host on rented GPUs with vLLM.
- **Regulated enterprise** → Bedrock / Vertex / Azure Foundry.

> **Cost reality check:** "free" self-hosting isn't actually free — the GPU is only about half the real cost once you add MLOps time and orchestration. Self-hosting typically only beats a hosted open-weight API at very large, sustained volumes. For most teams, a hosted open-weight API is the cheapest _and_ easiest path.

---

## 6. Tools to interact with local LLMs

A useful mental model: the local ecosystem is **layered**. Pick a runtime first, then add one or two layers on top. Because most tools speak the OpenAI-compatible API, they mix and match freely (e.g. Ollama as the engine, Open WebUI as the front-end).

```
┌─────────────────────────────────────────────────────────┐
│ Coding assistants · RAG apps · Agent frameworks          │  ← what you build
│ (Continue, Cline, Aider · AnythingLLM · LangChain)       │
├─────────────────────────────────────────────────────────┤
│ Chat interfaces (desktop apps & web UIs)                 │  ← how you talk to it
│ (LM Studio, Jan, GPT4All · Open WebUI, LibreChat)        │
├─────────────────────────────────────────────────────────┤
│ Runtime / inference engine                               │  ← what runs the model
│ (Ollama · llama.cpp · vLLM · LocalAI)                    │
└─────────────────────────────────────────────────────────┘
```

### Runtimes (run the model, expose an API)

- **Ollama** — CLI-first, one-command model pulls, reliable API on port 11434. The default for developers.
- **llama.cpp** (`llama-server`) — maximum control, broadest hardware support, direct Hugging Face downloads.
- **vLLM / SGLang** — when you graduate to production serving.
- **LocalAI** — a universal OpenAI-compatible hub that can route to multiple backends and handle multimodal.

### Desktop chat apps (GUI, bundle a runtime)

- **LM Studio** — visual model browser + local API server; the best balance of GUI and developer tooling.
- **Jan** — fully open-source (Apache 2.0), clean ChatGPT-style offline app; serves a local API on port 1337; telemetry off by default. Pick this if "open source end-to-end" is your filter.
- **GPT4All** — the simplest privacy-first desktop option.
- **Msty** — manages engines (bundles a renamed Ollama plus llama.cpp/MLX backends).

### Web UIs (browser front-ends, need a runtime behind them)

- **Open WebUI** — the leading browser interface for Ollama; multi-user, plugins, lighter footprint. Best for a self-hosted team chat experience.
- **LibreChat** — flexible multi-backend web UI.

### Document chat / RAG

- **AnythingLLM** — workspace-based RAG with an embedded vector store, agent mode, and MCP client support; runs as a desktop app or in Docker (MIT).
- **PrivateGPT** — point a local model at your documents, fully offline.

### Coding assistants (local model in your editor)

- **Continue.dev**, **Cline**, **Aider** — all can point at Ollama's OpenAI-compatible endpoint and work unchanged, giving you a private, free coding copilot.

### Quick-start recipe (the 90% path)

```bash
# 1. Install Ollama, pull a sensible default
ollama pull qwen3:8b

# 2. (Optional) add a nice UI on top
#    - Desktop GUI:  install LM Studio or Jan
#    - Team web UI:  run Open WebUI pointed at localhost:11434
#    - In your IDE:  install Continue/Cline, set base URL to Ollama

# 3. Call it from code (OpenAI-compatible)
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3:8b","messages":[{"role":"user","content":"Hello!"}]}'
```

---

## Key takeaways

1. "Open source" almost always means **open weight**; check the **license** before commercial use.
2. **Parameters** are the model's learned numbers; their count sets memory via `params × bytes-per-param`, which sets your hardware needs.
3. **MoE** models separate _total_ params (memory) from _active_ params (speed) — big and fast, but still memory-hungry.
4. **Quantization** (e.g. Q4 ≈ 0.5 byte/param) is the main lever to fit a model on smaller hardware.
5. Match **model → task → hardware**, and **start small**: a well-configured small model usually beats a misconfigured large one.
6. **Deployment** runs from local (Ollama) → managed APIs (Together/Fireworks/Groq) → enterprise clouds (Bedrock/Vertex/Foundry); hosted open-weight APIs are usually the cheapest _and_ easiest until very high volume.
7. The local tool stack is **layered**: pick a runtime (Ollama), then add a UI, RAG, or coding layer as needed.

_Versions and benchmark numbers in this guide reflect a mid-2026 snapshot and shift frequently. Always verify current model releases, licenses, and provider pricing before committing to an architecture._
