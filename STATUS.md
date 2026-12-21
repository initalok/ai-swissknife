[Home](README.md) / System Status

# System Status & Upstream Momentum Ledger

Snapshot date: **2026-12-21** · Tracked entries: **68** (68 eligible for `llms.txt`) · Workflow slots: **13** · Active decisions: **10**.

This ledger is maintained automatically by the rolling link and upstream release verifier. Healthy handbook pages stay quiet; release updates, stale links, and flagged decisions collect here.

## Health & Momentum Summary

| Signal | Count | Meaning |
| :--- | :---: | :--- |
| Upstream release updates | 10 | Tracked anchor shipped a newer GitHub release than last reviewed. |
| Decision records to review | 8 | An accepted ADR's anchor degraded, went stale, or had a breaking release. |
| Upstream dependency alerts | 0 | A base model or harness adapted by a LoRA has changed or degraded. |
| Needs re-verification | 16 | Past review window; automatically omitted from `llms.txt`. |
| Approaching review window | 0 | Past 75% of scheduled review interval; still active. |
| Degraded / retirement queue | 0 | Upstream archived or unreachable for 3+ checks. |

## Queued Upstream Release Updates

| Anchor | Last Reviewed | Latest Upstream | Breaking Keyword? |
| :--- | :--- | :--- | :---: |
| [OpenCode CLI & Desktop](https://github.com/anomalyco/opencode) | `v2.4.2` | `v2.6.6` | No |
| [Pi Coding Agent (+ @earendil-works/pi-durable)](https://github.com/earendil-works/pi) | `v1.7.0` | `v1.10.0` | Yes |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | `v0.23.5` | `v1.0.8` | No |
| [llama.cpp (Mainline GGUF Server & Router)](https://github.com/ggml-org/llama.cpp) | `v1.1.0` | `v1.2.0` | Yes |
| [WanGP v20.21 (One-Stop Low-VRAM Media Studio)](https://github.com/deepbeepmeep/WanGP) | `manager-v0.1.21` | `manager-v0.1.25` | No |
| [ComfyUI (Comfy-Org Programmable Node Graph)](https://github.com/Comfy-Org/ComfyUI) | `v0.46.0` | `v0.49.0` | No |
| [Comfy-Org Official comfy-mcp (Local & Cloud)](https://github.com/Comfy-Org/comfy-mcp) | `v0.11.0` | `v0.13.0` | No |
| [Obsidian Official Agent Skills (1.2.3 + defuddle + obsidian-headless)](https://github.com/obsidianmd/obsidian-skills) | `1.2.3` | `1.2.4` | No |
| [Laya 0.5 (Multimodal System-1 Decision Model)](https://github.com/NandhaKishorM/laya) | `v0.5.6` | `v0.6.0` | No |
| [nolabs-ai/nono v0.82 (macOS Seatbelt & Linux Landlock Sandbox)](https://github.com/nolabs-ai/nono) | `v0.82.0` | `v0.84.0` | No |

## Decision Records Flagged for Review

- **[Pair OpenCode (Newcomer Anchor) with Pi (Flagship Developer Kernel)](docs/why-this-stack.md#adr-why-pi-and-opencode)** — Reversal trigger: *Another MIT-licensed harness matches Pi's transparency, built-in llama.cpp/LoRA ecosystem, and modular durability with lower operational friction.*
- **[Use llama.cpp (NVIDIA/Cross-Platform) & MLX (Apple Silicon) Over Ollama Defaults](docs/why-this-stack.md#adr-why-llama-cpp-and-mlx)** — Reversal trigger: *Ollama defaults to agent-safe context sizes (>=32K) and resolves /v1 tool-calling stability, or a unified engine surpasses both llama.cpp and MLX.*
- **[Split Local Media Into Turnkey Low-VRAM (WanGP) vs. Programmable Agent Engine (ComfyUI + MCP)](docs/why-this-stack.md#adr-why-wangp-and-comfyui)** — Reversal trigger: *ComfyUI matches WanGP's out-of-the-box 6-8GB VRAM memory management, or a newer permissive open video model supersedes Wan 2.2 on 16GB cards.*
- **[Anchor Zero-Card Cloud on Google AI Studio (Gemini 4 Hydrogen) & Antigravity](docs/why-this-stack.md#adr-why-google-cloud)** — Reversal trigger: *Google requires a credit card on AI Studio Free Tier or reduces free token throughput below multi-step coding agent viability.*
- **[Treat Mobile Strictly as Human Communicator & HITL Steering Surface](docs/why-this-stack.md#adr-why-mobile-hitl)** — Reversal trigger: *Mobile NPUs and unified RAM sustain 16GB+ workstation-class memory bandwidth without thermal throttling.*
- **[Connect Compute Worlds via Loopback + Tailscale Serve (Dev) & LM Link (Zero-Config)](docs/why-this-stack.md#adr-why-tailscale-and-lm-link)** — Reversal trigger: *LM Link leaves free preview with restrictive pricing (affecting newcomers), or an open zero-trust mesh standard supersedes Tailscale.*
- **[Layer OS/VM Isolation (gondolin / nono) with Tool-Call Auditing (safeagents / Laya)](docs/why-this-stack.md#adr-why-sandboxes-and-safety)** — Reversal trigger: *OS vendors ship native, zero-config capability sandboxes with built-in HTTP secret injection directly in macOS and Linux shells.*
- **[Keep Long-Term Agent Memory in Plain Markdown Vaults with KV-Cache-Stable Injection](docs/why-this-stack.md#adr-why-markdown-memory)** — Reversal trigger: *Local inference runtimes support arbitrary non-prefix KV-cache reuse without prefill latency penalties.*

## Core Registry Entries

| Entry | Kind | Status | Verified | Window | Upstream Activity / Release |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Google AI Studio (Gemini 4 Hydrogen & 3.8 Flash)](https://aistudio.google.com/) | `gateway` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [Z.ai BigModel (GLM-4.7-Flash)](https://open.bigmodel.cn/) | `gateway` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [NVIDIA NIM Developer Catalog](https://docs.api.nvidia.com/nim/docs/introduction) | `gateway` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [OpenRouter (:free Routes)](https://openrouter.ai/) | `gateway` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [Groq Cloud LPU](https://console.groq.com/) | `gateway` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [Cloudflare Workers AI (Clef & Clairic)](https://developers.cloudflare.com/workers-ai/) | `gateway` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [Firecrawl](https://www.firecrawl.dev/) | `tool` | `fresh` | 2026-11-28 | 60d | Not yet probed |
| [Jina Reader (r.jina.ai / s.jina.ai)](https://jina.ai/reader/) | `tool` | `fresh` | 2026-11-28 | 120d | Not yet probed |
| [Exa 3.0 Neural Search](https://exa.ai/) | `tool` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [OpenAlex Academic Graph](https://docs.openalex.org/) | `tool` | `fresh` | 2026-11-28 | 120d | Not yet probed |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | `tool` | `fresh` | 2026-11-28 | 60d | 2026-12-19 |
| [Tailscale Serve (Loopback-to-Tailnet HTTPS Mesh)](https://tailscale.com/kb/1312/serve) | `fabric` | `fresh` | 2026-11-28 | 120d | Not yet probed |
| [LM Link (Tailscale tsnet Zero-VPN GPU Sharing)](https://lmstudio.ai/docs/lmlink) | `fabric` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [pi-mobile (Multi-Box Tailscale HTTPS & Voice Mode)](https://pi.dev/packages/pi-mobile) | `mobile` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [ayagmar/pi-mobile (Native Android Compose Client)](https://github.com/ayagmar/pi-mobile) | `mobile` | `fresh` | 2026-11-28 | 60d | 2026-10-03 |
| [smixs/pi-durable-telegram (Durable Async Telegram Bot)](https://github.com/smixs/pi-durable-telegram) | `mobile` | `fresh` | 2026-11-28 | 60d | 2026-12-10 |
| [dzianisv/opencode-mobile (Android HITL Client)](https://github.com/dzianisv/opencode-mobile) | `mobile` | `fresh` | 2026-11-28 | 60d | 2026-12-17 |
| [ntfy (One-Way HOOTL Awareness Pings)](https://github.com/binwiederhier/ntfy) | `mobile` | `fresh` | 2026-11-28 | 120d | 2026-12-21 |
| [Google Antigravity ($0 Individual Tier)](https://antigravity.google/) | `harness` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [OpenCode CLI & Desktop](https://github.com/anomalyco/opencode) | `harness` | `fresh` | 2026-11-28 | 120d | `v2.6.6` |
| [Pi Coding Agent (+ @earendil-works/pi-durable)](https://github.com/earendil-works/pi) | `harness` | `fresh` | 2026-11-28 | 120d | `v1.10.0` |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | `harness` | `fresh` | 2026-11-28 | 60d | `v1.0.8` |
| [llama.cpp (Mainline GGUF Server & Router)](https://github.com/ggml-org/llama.cpp) | `runtime` | `fresh` | 2026-11-28 | 120d | `v1.2.0` |
| [Apple MLX (mlx-lm)](https://github.com/ml-explore/mlx-lm) | `runtime` | `fresh` | 2026-11-28 | 120d | `v0.32.2` |
| [Unsloth Runtime & Studio](https://github.com/unslothai/unsloth) | `runtime` | `fresh` | 2026-11-28 | 60d | 2026-12-21 |
| [Rex Terminal & Persistent Session Server (Superlogical)](https://www.superlogical.com/rex/docs/installation) | `tool` | `stale` | 2026-11-28 | 21d | Not yet probed |
| [WanGP v20.21 (One-Stop Low-VRAM Media Studio)](https://github.com/deepbeepmeep/WanGP) | `runtime` | `stale` | 2026-11-28 | 21d | `manager-v0.1.25` |
| [ComfyUI (Comfy-Org Programmable Node Graph)](https://github.com/Comfy-Org/ComfyUI) | `runtime` | `fresh` | 2026-11-28 | 60d | `v0.49.0` |
| [Comfy-Org Official comfy-mcp (Local & Cloud)](https://github.com/Comfy-Org/comfy-mcp) | `mcp` | `stale` | 2026-11-28 | 21d | `v0.13.0` |
| [artokun/comfyui-mcp (Power-User Control Plane)](https://github.com/artokun/comfyui-mcp) | `mcp` | `stale` | 2026-11-28 | 21d | 2026-12-21 |
| [Wan 2.2 (5B & A14B Apache-2.0 Video)](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) | `model` | `fresh` | 2026-11-28 | 120d | 2025-08-07 |
| [Qwen-Image-2.1 (7B DiT Native RGBA)](https://huggingface.co/Qwen/Qwen-Image-2.1) | `model` | `fresh` | 2026-11-28 | 120d | 2026-09-30 |
| [HeyGen Hyperframes](https://github.com/heygen-com/hyperframes) | `tool` | `fresh` | 2026-11-28 | 60d | 2026-12-21 |
| [Gradium Phonon 31M WebGPU TTS](https://github.com/blixt/phonon) | `tool` | `fresh` | 2026-11-28 | 120d | 2026-12-20 |
| [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp) | `mcp` | `fresh` | 2026-11-28 | 60d | 2026-12-21 |
| [Upstash Context7 (ctx7 & @upstash/context7-pi)](https://github.com/upstash/context7) | `mcp` | `fresh` | 2026-11-28 | 60d | 2026-12-21 |
| [Sentry MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) | `mcp` | `fresh` | 2026-11-28 | 60d | 2026-12-17 |
| [obra/superpowers (15-Skill Engineering Pack)](https://github.com/obra/superpowers) | `tool` | `fresh` | 2026-11-28 | 60d | 2026-12-18 |
| [nicobailon/pi-mcp-adapter (Lazy & Semantic MCP)](https://github.com/nicobailon/pi-mcp-adapter) | `mcp` | `fresh` | 2026-11-28 | 60d | 2026-11-21 |
| [Obsidian Official Agent Skills (1.2.3 + defuddle + obsidian-headless)](https://github.com/obsidianmd/obsidian-skills) | `memory` | `fresh` | 2026-11-28 | 60d | `1.2.4` |
| [tobi/qmd (Local BM25 + Vector Markdown Search & MCP)](https://github.com/tobi/qmd) | `memory` | `fresh` | 2026-11-28 | 60d | 2026-12-19 |
| [pi-obsidian-memory (KV-Cache-Stable Vault Memory for Pi)](https://github.com/the-matt-moo/pi-obsidian-memory) | `memory` | `stale` | 2026-11-28 | 21d | 2026-09-20 |
| [Qwen3.8-27B (Dense Vision + Text)](https://huggingface.co/Qwen/Qwen3.8-27B) | `model` | `fresh` | 2026-11-28 | 120d | 2026-11-07 |
| [Qwen3-Coder-Next (80B-A3B Sparse MoE)](https://huggingface.co/unsloth/Qwen3-Coder-Next-GGUF) | `model` | `fresh` | 2026-11-28 | 120d | 2026-03-06 |
| [Gemma 4 Family (12B Tri-Modal & 26B-A4B Vision)](https://ai.google.dev/gemma) | `model` | `fresh` | 2026-11-28 | 120d | Not yet probed |
| [NousResearch Hermes 4 (14B / 4.3-36B Neutral)](https://huggingface.co/NousResearch/Hermes-4-14B) | `model` | `fresh` | 2026-11-28 | 120d | 2026-01-09 |
| [Inkling 2 Mini (26.4B Looped Transformer MoE)](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | `model` | `fresh` | 2026-11-28 | 60d | 2026-11-23 |
| [Laya 0.5 (Multimodal System-1 Decision Model)](https://github.com/NandhaKishorM/laya) | `model` | `fresh` | 2026-11-28 | 120d | `v0.6.0` |
| [Qwen3.8-27B Pi Specialist LoRA (~319 MB)](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted-GGUF) | `adapter` | `fresh` | 2026-11-28 | 120d | 2026-11-27 |
| [Qwen3.8-27B Rank-96 Super-Adapter (HF Harness Hub)](https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter) | `adapter` | `fresh` | 2026-11-28 | 120d | 2026-11-27 |
| [Qwen3.8-27B 26MB Uncensored LoRA (Rank-3)](https://huggingface.co/Securelayer7/Qwen3.8-27B-Uncensored-Abliterated) | `adapter` | `fresh` | 2026-11-28 | 60d | 2026-08-21 |
| [In-Harness RL Recipe & HF Collection (OpenEnv + Harbor + TRL AsyncGRPO)](https://huggingface.co/collections/harness-hub/qwen38-27b-harness-adapters) | `tool` | `fresh` | 2026-11-28 | 60d | `items:11` |
| [Qwen3.5-9B (Multimodal Hybrid DeltaNet)](https://huggingface.co/Qwen/Qwen3.5-9B) | `model` | `fresh` | 2026-11-28 | 120d | 2026-03-02 |
| [OpenAI gpt-oss-20b (Native MXFP4 MoE)](https://huggingface.co/openai/gpt-oss-20b) | `model` | `fresh` | 2026-11-28 | 120d | 2025-08-26 |
| [Meta Muse Glimmer 30B (+ DFlash 16-Token Drafter)](https://huggingface.co/meta-models/Muse-Glimmer-30B) | `model` | `fresh` | 2026-11-28 | 60d | 2026-12-16 |
| [Google DiffusionGemma 26B-A4B (Block-Diffusion LLM)](https://huggingface.co/google/diffusiongemma-26B-A4B-it) | `model` | `fresh` | 2026-11-28 | 60d | 2026-11-16 |
| [Qwen3.8-Flash-Next (180B / 6B Active + 51B N-Gram)](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) | `model` | `fresh` | 2026-11-28 | 60d | 2026-11-07 |
| [OpenAI gpt-oss-120b (Single-80GB MXFP4 Reasoning)](https://huggingface.co/openai/gpt-oss-120b) | `model` | `fresh` | 2026-11-28 | 120d | 2025-08-26 |
| [NVIDIA Nemotron 3.5 Super VL (120B-A12B Mamba-2 Hybrid)](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16) | `model` | `fresh` | 2026-11-28 | 60d | 2026-10-22 |
| [DeepSeek-V4.1-Flash-1017 (552B · 4x KV Compression)](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) | `model` | `fresh` | 2026-11-28 | 60d | 2026-11-10 |
| [Mistral Large 4 (1T-A52B + Embedded DSpark Drafter)](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B) | `model` | `fresh` | 2026-11-28 | 60d | 2026-11-24 |
| [Moonshot Kimi-K3 (2.8T-A104B · First Open 3T-Class)](https://huggingface.co/moonshotai/Kimi-K3) | `model` | `fresh` | 2026-11-28 | 60d | 2026-12-01 |
| [DeepSeek-OCR-2 (3B Visual Causal Flow)](https://huggingface.co/deepseek-ai/DeepSeek-OCR-2) | `model` | `fresh` | 2026-11-28 | 120d | 2026-02-03 |
| [Fish Audio Drama 3 (35B-A3B Multi-Speaker TTS)](https://huggingface.co/fishaudio/drama-3) | `model` | `fresh` | 2026-11-28 | 60d | 2026-10-29 |
| [Lightricks LTX-2.5 (22B Distilled Video + Synchronized Audio)](https://huggingface.co/Lightricks/LTX-2.5) | `model` | `fresh` | 2026-11-28 | 60d | 2026-11-26 |
| [Hugging Face safeagents Proxy](https://github.com/huggingface/safeagents) | `tool` | `fresh` | 2026-11-28 | 60d | 2026-12-21 |
| [earendil-works/gondolin (libkrun Micro-VM + Secret Proxy)](https://github.com/earendil-works/gondolin) | `tool` | `stale` | 2026-11-28 | 21d | 2026-12-21 |
| [nolabs-ai/nono v0.82 (macOS Seatbelt & Linux Landlock Sandbox)](https://github.com/nolabs-ai/nono) | `tool` | `fresh` | 2026-11-28 | 60d | `v0.84.0` |

## Specialist Tools & Upstream Directories

| Resource | Scope | Status | Verified | Upstream Activity |
| :--- | :--- | :--- | :--- | :--- |
| [LaurieWired GhidraMCP](https://github.com/LaurieWired/GhidraMCP) | `specialist:reverse-engineering` | `fresh` | 2026-11-28 | 2026-10-10 |
| [LLNL OGhidra](https://github.com/LLNL/OGhidra) | `specialist:reverse-engineering` | `fresh` | 2026-11-28 | 2026-12-14 |
| [zhuyansen/awesome-ai-reverse-engineering](https://github.com/zhuyansen/awesome-ai-reverse-engineering) | `specialist:reverse-engineering:upstream` | `fresh` | 2026-11-28 | 2026-12-20 |
| [CoplayDev Unity MCP](https://github.com/CoplayDev/unity-mcp) | `specialist:game-dev-3d` | `fresh` | 2026-11-28 | 2026-12-15 |
| [ahujasid Blender MCP](https://github.com/ahujasid/blender-mcp) | `specialist:game-dev-3d` | `fresh` | 2026-11-28 | 2026-12-21 |
| [Microsoft TRELLIS v1 (MIT 16GB 3D)](https://github.com/microsoft/TRELLIS) | `specialist:game-dev-3d:upstream` | `fresh` | 2026-11-28 | 2026-10-27 |
| [Postiz](https://github.com/gitroomhq/postiz-app) | `specialist:growth-and-social` | `fresh` | 2026-11-28 | 2026-12-21 |
| [blader/humanizer](https://github.com/blader/humanizer) | `specialist:growth-and-social` | `fresh` | 2026-11-28 | 2026-12-19 |
| [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills) | `specialist:growth-and-social:upstream` | `fresh` | 2026-11-28 | 2026-12-13 |
| [NousResearch Hermes 4 (Neutral Alignment)](https://huggingface.co/NousResearch/Hermes-4-14B) | `specialist:unfiltered-sovereign` | `fresh` | 2026-11-28 | 2026-01-09 |
| [Securelayer7 Qwen3.8-27B 26MB Uncensored LoRA](https://huggingface.co/Securelayer7/Qwen3.8-27B-Uncensored-Abliterated) | `specialist:unfiltered-sovereign` | `fresh` | 2026-11-28 | 2026-08-21 |
| [huihui-ai/Huihui-Qwen3.8-27B-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated) | `specialist:unfiltered-sovereign:upstream` | `fresh` | 2026-11-28 | 2026-08-24 |
