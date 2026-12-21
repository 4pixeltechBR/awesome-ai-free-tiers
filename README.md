# 🚀 Awesome AI Free Tiers & Budget APIs Directory

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Verified Free Models](https://img.shields.io/badge/Verified%20Free%20Models-300%2B-brightgreen.svg)](#)
[![Verified Providers](https://img.shields.io/badge/Verified%20Providers-66-brightgreen.svg)](#)
[![Audit Version](https://img.shields.io/badge/Audit%20Version-v21%20(19%2F11%2F2026)-blue.svg)](#)
[![Zero Affiliate Links](https://img.shields.io/badge/Affiliate%20Spam-0%25%20Guaranteed-blue.svg)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

**The definitive, 100% community-verified, battle-tested directory of AI Free Tiers, developer quotas, and micro-budget APIs ($5 USD).**  
Zero hallucinated limits • Zero affiliate spam • Real runtime verified endpoints • 60-second setup tutorials for anyone.

[🇺🇸 English Version](#-english-version) • [🇧🇷 Versão em Português](#-versão-em-português) • [📖 How to Get API Keys](docs/how-to-get-api-keys/) • [📚 Full Reference Catalog](docs/freetiers_apis_v21_reference.md) • [🛡️ Auditing Rules](docs/auditing_rules.md) • [🤝 Contributing](CONTRIBUTING.md)

---

### ⭐ Star Us to Support Open Source AI!
If this directory helps you build and save money, please **give it a Star ⭐** and share with your team!

</div>

> [!IMPORTANT]
> **🚨 November 2026 Live Audit & Sovereign Keyless Expansion (v21 Update / 19-11-2026):**
> * **OVHcloud AI Endpoints Added (Sovereign GDPR Tier-0):** Keyless anonymous tier (2 RPM/IP) or ~400 RPM with free key, hosted 100% in France with zero user prompt training and GDPR compliance. 21 models active: `gpt-oss-120b`, `Qwen3.5-397B-A17B`, `Mistral-Small-3.2-24B`, `whisper-large-v3-turbo`, and `bge-m3`.
> * **Kilo Code Gateway Added:** Keyless developer gateway with header `Authorization: Bearer anonymous`, ~200 requests/hour per IP for coding agents and open workloads.
> * **Aion Labs Added:** 15 RPM / 20k TPD without credit card for creative writing, narrative fiction and roleplay.
> * **Gemma 4 Generation & Gemini 3.6 Flash:** Mapped live `google/gemma-4-31b-it:free` and `google/gemma-4-26b-a4b-it:free` on OpenRouter alongside Gemini 3.6 Flash.
> * **6 Production Routing Quirks:** Mapped critical edge-cases in multi-provider routers (OpenCode session header, GitHub Models fake 200 trap, Pollinations in-band 402, Groq 413 parser, Moonshot partial prefill, open-weight inline tool-call rescue).
> * **New Welcome Trials & Status Updates:** Documented Nscale ($5), Upstage Solar ($10), AI21 Studio ($10), Inference.net ($5) and NLP Cloud ($15). Clarified Ollama Cloud commercial transition ($0.05/M tokens; free tier remains local). Confirmed shutdown of `glhf.chat` (now `synthetic.new`, paid only).
>
> [!IMPORTANT]
> **🚨 November 2026 Live Audit & Multimodal Media Expansion (v20 Update / 10-11-2026):**
> * **Fish Audio (`fish.audio`) Added:** Permanent Free Developer API for neural Text-to-Speech and voice cloning via model `s2.1-pro-free` at **$0.00 / 1M UTF-8 bytes** (5 concurrent connections, zero credit card required) + 8,000 monthly credits on web app.
> * **Groq Cloud Voice Synthesis Added:** Ultra-fast real-time TTS models `canopy-labs/orpheus-v1-en` and `canopy-labs/orpheus-arabic-saudi` deployed on LPU infrastructure alongside Whisper Large v3 / Turbo.
> * **OpenRouter `openrouter/free` Dynamic Router:** Mapped the official `openrouter/free` meta-router with dynamic fallback based on tool calling and vision capabilities. Rate limits: 20 RPM, 50 RPD standard free tier, scaling to 1,000 RPD upon lifetime $10 USD top-up.
> * **SiliconFlow Domain Migration to GTM:** Official API endpoint unified at `https://api.siliconflow.cn/v1` with global acceleration. Permanent free tiers for Qwen/DeepSeek maintained; FLUX.2 serverless pay-per-image enabled.
> * **Creative Multimodal Media Audit (Video & Image):** Detailed verification of Kling AI (66 daily web credits for 720p 5s video; API strictly prepaid), Recraft AI (50 daily web credits; API prepaid at $1/1,000 units), and fal.ai (prepaid per megapixel and video second).
> * **Q4 2026 Promo Tracking:** Confirmed DeepSeek Off-Peak (-50% nights & weekends), Maritaca Night (-30%) and Batch (-50%), and Voyage AI (200M tokens trial).
> * **Preserved Legal & LGPD Governance:** Retained strict guidelines from v19 (Google AI Studio under-18 restriction, NVIDIA NIM trial-only status, Maritaca `-br-sp` LGPD compliance, and workload-segmented routing).

---

<a name="-english-version"></a>
# 🇺🇸 English Version

## 📖 Table of Contents
1. [Why This Directory Exists](#-why-this-directory-exists)
2. [🏢 AI Providers: Get Listed & Verified](#-ai-providers-get-listed--verified)
3. [⚡ Quick Navigation Matrix](#-quick-navigation-matrix)
4. [📊 Master Comparison Table (Audited Live)](#-master-comparison-table-audited-live)
   - [Inception Labs (100M Free Tokens, Mercury API)](#-inception-labs-mercury-api) 💎
   - [Reka AI ($10/Month Recurring & Video)](#-reka-ai) 💎
   - [Google AI Studio (Gemini)](#-google-ai-studio-gemini-api)
   - [Groq Cloud (Ultra-Fast LPUs)](#-groq-cloud)
   - [NVIDIA NIM (82 Enterprise Models)](#-nvidia-nim)
   - [DeepSeek API (Official Pricing & $5 Super-ROI)](#-deepseek-api)
   - [Maritaca AI (Brazilian LLM Champion)](#-maritaca-ai-maritalk) 🇧🇷
   - [Cloudflare Workers AI & Serverless](#-cloudflare-workers-ai--serverless-hosts)
   - [Bytez, Morph Labs & Modal Compute](#-bytez-morph-labs--modal-labs) 📦
   - [Regional Sovereign Gems (InternLM, Sarvam, SEA-LION, LLM7)](#-regional-sovereign-gems--gateways) 🌏
   - [⚠️ Audited Warnings & Debunked False Free Tiers](#-security-alerts--debunked-false-free-tiers) 🚨
   - [The $5 Micro-Budget Champions](#-the-5-micro-budget-champions)
5. [🔄 60-Second Setup Guides](#-60-second-setup-guides)
6. [🛡️ Resilient Multi-Provider Fallback Code](#-resilient-multi-provider-fallback-code)
7. [🤝 How to Contribute & Spread the Word](#-how-to-contribute--spread-the-word)

---

## 💡 Why This Directory Exists
Most "free AI API" lists on the web suffer from three fatal flaws:
1. **Outdated Limits:** Lists claim a model is free when the provider quietly shut off quotas months ago.
2. **Hidden Paywalls & Affiliate Traps:** Promoted links redirect to paid proxy wrappers or spam referrals.
3. **Internal Routing Confusion:** Listing internal engine cluster IDs rather than canonical API payload IDs, causing developer code to crash.

This repository fixes that with **strict runtime auditing, zero affiliate links, and verifiable test snippets**.

### 🛡️ Our 5 Core Governance Directives
1. **Mandatory GitHub Release on Every Update:** Every catalog update is accompanied by a formal GitHub Release detailing added/launched models, active promotions, and deprecated models with replacement paths.
2. **Active Promotion Tracking:** We actively track promotional grants and temporary developer quotas, highlighting limits and expiration dates, and explicitly notifying in the next release when they end.
3. **Production-First Multimodal Expansion:** We curate high-utility production tools across text, code, image generation, video, music, audio, and visual effects. For hybrid/budget services (like OpenCode, xKiro, B.AI), we strictly document their **two cheapest plans**.
4. **Concrete, Auditable Truth:** Zero guesswork and zero hallucinated numbers. If a quota is unverified or volatile, it is explicitly flagged.
5. **Global Benchmark Precision:** Built as the definitive, zero-affiliate technical reference for developers and infrastructure providers worldwide.

👉 Read our complete **[Auditing Rules & Governance Manifesto](docs/auditing_rules.md)**.

---

## 🏢 AI Providers: Get Listed & Verified!
Are you an inference provider offering a permanent free tier or micro-budget plans?  
👉 **[Click here to submit your platform](https://github.com/4pixeltechBR/awesome-ai-free-tiers/issues/new?template=01_provider_submission.yml)**. Once verified, you will be featured with our official **Verified Provider Seal**!

---

## ⚡ Quick Navigation Matrix

| Tier Category | What You Get | Payment Method? | Top Providers |
| :--- | :--- | :---: | :--- |
| **🟢 Tier 0: 100% Free Forever** | Permanent daily quotas, zero billing account needed | ❌ **No CC** | [OVHcloud AI Endpoints](docs/freetiers_apis_v21_reference.md), [Google AI Studio](docs/how-to-get-api-keys/google-ai-studio.md), [Groq](docs/how-to-get-api-keys/groq-cloud.md), [NVIDIA NIM](docs/how-to-get-api-keys/nvidia-nim.md), [Maritaca AI](docs/how-to-get-api-keys/maritaca-ai.md), [Hyperbolic](docs/how-to-get-api-keys/hyperbolic.md), [Pollinations](docs/how-to-get-api-keys/pollinations.md), [SEA-LION](docs/how-to-get-api-keys/regional-sovereign-gems.md) |
| **💎 Tier 1: Recurring Monthly Credits** | Fresh credits deposited every month or 4 weeks | ❌ **No CC** | [Reka AI ($10/mo + 3h video)](docs/how-to-get-api-keys/reka-ai.md), [Bytez ($1/4w)](docs/how-to-get-api-keys/bytez.md), [Morph Labs (250k credits/mo)](docs/how-to-get-api-keys/morph-labs.md), [InternLM (1M in / 3M out/mo)](docs/how-to-get-api-keys/regional-sovereign-gems.md), [Cloudflare (10k Neurons/day)](docs/how-to-get-api-keys/cloudflare-workers-ai.md) |
| **🟡 Tier 2: Welcome Trial Tokens** | Massive free token pools on signup | ❌ **No CC** | [Inception Labs (100M tokens)](docs/how-to-get-api-keys/inception-labs.md), [DeepSeek (5M tokens)](docs/how-to-get-api-keys/deepseek.md), [SiliconFlow (20M tokens)](docs/how-to-get-api-keys/siliconflow.md), [Zhipu (25M tokens)](docs/how-to-get-api-keys/chinese-providers.md), [Sarvam AI (₹1,000)](docs/how-to-get-api-keys/regional-sovereign-gems.md) |
| **🕵️ Tier 3: Anonymous & Keyless** | Zero sign-up, zero API key, zero logging | ❌ **No Account** | [OVHcloud AI (Keyless)](docs/freetiers_apis_v21_reference.md), [Kilo Code Gateway](docs/freetiers_apis_v21_reference.md), [LLM7.io (2 req/s)](docs/how-to-get-api-keys/regional-sovereign-gems.md), [AI Horde (Key: 0000000000)](docs/how-to-get-api-keys/anonymous-and-keyless.md), [DuckDuckGo AI](docs/how-to-get-api-keys/anonymous-and-keyless.md) |
| **🪙 Tier 4: The $5 Budget Champions** | Paid, but \$5 USD buys tens of millions of tokens | Minimal Top-up | [DeepSeek Direct](docs/how-to-get-api-keys/deepseek.md), [xKiro](docs/how-to-get-api-keys/budget-gateways.md), [OpenCode](docs/how-to-get-api-keys/budget-gateways.md), [B.AI](docs/how-to-get-api-keys/budget-gateways.md) |

---

## 📊 Master Comparison Table (Audited Live)


### 🏛️ The 4 Strategic Pillars: Audited Inference Platforms (v17 Update) 🆕

The v17 audit recalibrates 64 documented providers against upstream official limits, pricing, and active status:

#### 🚀 Pillar 1: High-Speed Serverless LLM Inference
| Provider | Free Grant / Quota | Credit Card? | Top Models | Best For |
| :--- | :--- | :---: | :--- | :--- |
| **Fireworks AI** | $1.00 USD trial (~5M tokens) | ❌ No | Llama 3.3 70B, Qwen 2.5 72B, DeepSeek-V3/R1 | Ultra-fast FireAttention (250 t/s) |
| **Clarifai (Retired)** | ⚠️ Retired 17/07/2026 (Nebius acquisition) | N/A | Core team absorbed into Nebius | Migrated to api.studio.nebius.ai |
| **Baseten** | $30 USD compute credits | 🟠 Yes (Card req) | Llama 3.3 70B, DeepSeek-V3, Qwen Coder | Serverless vLLM & Truss deployment |
| **Replicate** | Developer sandbox trial | ❌ No | Llama 3.3 70B, DeepSeek-R1, FLUX.1 Schnell | Multimodal LLMs & image diffusion |
| **xAI Grok** | $25 USD/month developer grant | ❌ No | Grok-2, Grok-2 Vision, Grok Beta | Frontier reasoning & uncensored tasks |

#### 🎙️ Pillar 2: Voice, Audio, STT & TTS Specialists
| Provider | Free Grant / Quota | Credit Card? | Top Models | Best For |
| :--- | :--- | :---: | :--- | :--- |
| **Deepgram** | $200 USD perpetual credits | ❌ No | Nova-2 (STT), Aura Asteria (TTS) | ~775 hours of transcription ($0.0043/min) |
| **AssemblyAI** | $50 USD welcome credits | ❌ No | Conformer-2 Best & Nano, LeMUR | 100-330 hours of STT + audio insights |
| **ElevenLabs** | 10,000 characters/month | ❌ No | Multilingual v2, Flash v2.5 (~75ms) | Industry gold standard Hi-Fi voice |
| **Cartesia** | Sonic API Free Tier (20k credits/mo) | ❌ No | Sonic English, Sonic Multilingual | Real-time voice agents (<150ms latency) |
| **Lemonfox.ai** | 1-Month Trial (10M credits) + $5/mo | ❌ No | Whisper-1, Lemonfox TTS, Embeddings | 1:1 OpenAI drop-in audio replacement |

#### 🔍 Pillar 3: Embeddings, Rerank & Neural Search for Agents
| Provider | Free Grant / Quota | Credit Card? | Top Models | Best For |
| :--- | :--- | :---: | :--- | :--- |
| **Voyage AI** | 200M tokens trial / 50M perm | ❌ No | voyage-4, voyage-context-4, rerank-2 | Top #1 MTEB retrieval (Anthropic partner) |
| **Jina AI** | 10M tokens + Free Reader | ❌ No | jina-embeddings-v3, reranker-v2, r.jina.ai | Multilingual RAG & web URL to markdown |
| **Tavily AI** | 1,000 searches/month | ❌ No | Basic Search, Advanced Search, Extract | Real-time web search for CrewAI/LangChain |
| **Exa.ai** | Recurring $10/mo grant + $10 bonus | ❌ No | Neural Search, Keyword Search, Content | Semantic link prediction for LLMs |
| **Qdrant Cloud** | 1 Free Forever Cluster (1GB) | ❌ No | HNSW Dense, Sparse Vectors, Payload | ~1M vectors managed database forever |

#### 🌐 Pillar 4: Regional Sovereignty & Emerging Markets
| Provider | Free Grant / Quota | Credit Card? | Top Models | Best For |
| :--- | :--- | :---: | :--- | :--- |
| **StepFun** | ¥50 RMB (~$7 USD) welcome | ❌ No | step-1-128k, step-1-256k, step-2-16k | Giant 256k context window & MoE |
| **01.AI (Lingyi)** | ¥36 RMB (~$5 USD) trial | ❌ No | yi-lightning, yi-large, yi-medium-200k | Super-fast 100+ tokens/sec generation |
| **ModelScope** | Permanent free daily serverless| ❌ No | Qwen 2.5 72B, SenseVoice STT, TinyNAS | Alibaba DAMO open model inference |
| **RunPod Serverless**| $5 USD micro-budget gateway | 🟠 $5 | vLLM Llama 3.3 70B, DeepSeek-R1 Distill | Scale-to-zero per-second GPU billing |
| **CentML (CServe)**| Developer compiled trial | ❌ No | Llama 3.3 70B, Mistral Small 24B | Up to 3x faster compiled kernel inference |

---

### 💎 Inception Labs (Mercury API)
* **Status:** 100,000,000 Free Tokens on Signup • Zero Credit Card • [Full Step-by-Step Guide](docs/how-to-get-api-keys/inception-labs.md)
* **Speed:** 150+ tokens/sec, sub-300ms time-to-first-token.
* **Universal Limits:** **60 RPM / 5 Concurrency** • Base URL: `https://api.inceptionlabs.ai/v1`.

| Canonical Model ID | Modality | Context (In / Out) | RPM | Concurrency | Best For |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`mercury-chat`** | Text | 128,000 / 8,192 | **60** | **5** | High-throughput dialogue, extraction & real-time assistants |
| **`mercury-coder`**| Code | 128,000 / 16,384 | **60** | **5** | Code refactoring, test generation & full-stack development |

---

### 💎 Reka AI
* **Status:** $10/Month Recurring Free Credits • 3 Hours Video Free • [Full Step-by-Step Guide](docs/how-to-get-api-keys/reka-ai.md)
* **Universal Limits:** Multimodal frontier API • Base URL: `https://api.reka.ai/v1`.

| Canonical Model ID | Modality | Context (In / Out) | RPM | TPM | Best For |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`reka-flash`** | Text / Vision / Audio | 128,000 / 8,192 | **30** | **150,000** | Ultra-fast multimodal reasoning & complex document QA |
| **`reka-core`** | Multimodal Frontier | 128,000 / 8,192 | **10** | **50,000** | Deep logical analysis & multi-step problem solving |
| **`reka-edge`** | Text | 32,000 / 4,096 | **60** | **300,000** | High-volume batch processing and classification |

---

### 🟢 Google AI Studio (Gemini API)
* **Status:** 100% Free • No Credit Card Required • [Full Step-by-Step Guide](docs/how-to-get-api-keys/google-ai-studio.md)

| Canonical Model ID | Context (In / Out) | RPM | TPM | RPD | Search Grounding | Maps Grounding | Best For |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`gemini-2.5-flash`** | 1,048,576 / 65,536 | **15** | **1,000,000** | **1,500** | ✅ 1,500 RPD | ✅ 500 RPD | **#1 Production Pick** — High throughput & real-time search |
| **`gemini-2.0-flash`** | 1,048,576 / 65,536 | **15** | **1,000,000** | **1,500** | ✅ 1,500 RPD | ✅ 500 RPD | GA Workhorse, rock-solid stability |
| **`gemini-3.5-flash-lite`** | 1,048,576 / 65,536 | **15** | **250,000** | **500** | ❌ 0 | ✅ 500 RPD | Fast reasoning & Maps POI data |
| `gemini-1.5-pro` | 2,097,152 / 8,192 | **2** | **32,000** | **50** | ❌ 0 | ❌ 0 | Giant 2M context for document synthesis |

---

### 🟠 Groq Cloud
* **Status:** 100% Free • Custom LPU Silicon (400–700+ tokens/sec) • [Full Step-by-Step Guide](docs/how-to-get-api-keys/groq-cloud.md)

| Canonical Model ID | Modality | Context (In / Out) | RPM | TPM | RPD | Highlights |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`qwen/qwen3.8-27b`** | Text | 131,072 / 8,192 | **30** | **6,000** | **1,000** | Cutting-edge open model on LPUs |
| **`openai/gpt-oss-120b`** | Text | 131,072 / 8,192 | **30** | **8,000** | **1,000** | High-parameter reasoning |
| **`openai/gpt-oss-20b`** | Text | 131,072 / 8,192 | **30** | **8,000** | **1,000** | Ultra-low latency code generation |
| **`whisper-large-v3`** | Audio STT | Audio File | **20** | - | **2,000 s/hr** | Realtime speech transcription |

---

### 🟢 NVIDIA NIM
* **Status:** 82 Enterprise Models • 100% Free • No CC • [Full Step-by-Step Guide](docs/how-to-get-api-keys/nvidia-nim.md)

* **Universal Free Limits:** **40 RPM / 1,000 RPD** per free developer account.
* **Top Featured Models:** `meta/llama-3.3-70b-instruct`, `mistralai/mistral-large-2-instruct`, `deepseek-ai/deepseek-r1`, `z-ai/glm-5.3`, `moonshotai/kimi-k3`, `nvidia/nemotron-4-340b-instruct`.

---

### 🐋 DeepSeek API
* **Status:** 5,000,000 Free Tokens on Signup • The King of Micro-Budget ($5 ROI) • [Full Guide](docs/how-to-get-api-keys/deepseek.md)

| Canonical Model ID | Description | Input (Cache Miss) / 1M | Input (Cache Hit) / 1M | Output / 1M | 50% Off-Peak Hours |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`deepseek-chat`** | DeepSeek-V3 | **\$0.14** | **\$0.014** | **\$0.28** | ✅ 00:30–08:30 UTC+8 |
| **`deepseek-reasoner`**| DeepSeek-R1 | **\$0.55** | **\$0.14** | **\$2.19** | Standard |

> 💡 **The \$5 USD Reality:** A \$5 top-up buys **18 Million to 35 Million tokens** on DeepSeek-V3 (and over **100M+ tokens** with prompt caching).

---

### 🌐 OpenRouter (Free Models)
* **Status:** 24 Free Models with `:free` tag • [Full Guide](docs/how-to-get-api-keys/openrouter.md)
* **Limits:** 20 RPM / 200 RPD free tier.
* **Key Models:** `google/gemini-2.0-flash-exp:free`, `meta-llama/llama-3.3-70b-instruct:free`, `deepseek/deepseek-r1:free`, `qwen/qwen-2.5-72b-instruct:free`.

---

### ⚡ High-Throughput Open Weights
* **[Hyperbolic](docs/how-to-get-api-keys/hyperbolic.md):** 60 RPM free tier for open models.
* **[SiliconFlow](docs/how-to-get-api-keys/siliconflow.md):** 20M tokens bonus on signup + permanent free tier for 7B/9B models (`Qwen2.5-7B`, `GLM-4-9B`).
* **[Pollinations.ai](docs/how-to-get-api-keys/pollinations.md):** 100% Free & Anonymous. No API key, no account needed for Text, Image, and Audio.
* **[Mistral AI](docs/how-to-get-api-keys/mistral-ai.md):** 60 RPM / 4M tokens/mo free on `codestral-latest` and `mistral-small-latest`.

---

### 🇨🇳 Chinese Sovereign AI Giants
* **[Zhipu BigModel](docs/how-to-get-api-keys/chinese-providers.md):** `GLM-4-Flash` is **100% free permanently** without credit card + 25M tokens bonus.
* **[Baidu Qianfan](docs/how-to-get-api-keys/chinese-providers.md):** `ERNIE-Speed` & `ERNIE-Lite` are **100% free permanently** at **300 RPM / 300K TPM**.
* **[Alibaba Cloud Model Studio](docs/how-to-get-api-keys/chinese-providers.md):** 1M to 2M tokens free per Qwen model upon account activation.

---

### 🦜 Maritaca AI (MariTalk) — The Brazilian National LLM Champion
* **Status:** 100% Free Tier (Tier 0) • Zero Credit Card Required • [Full Step-by-Step Guide](docs/how-to-get-api-keys/maritaca-ai.md)

| Canonical Model ID | Description | RPM | TPM (In / Out) | Base URL | Highlights |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`sabia-4`** | Sabiá-4 Frontier | **60** | **128,000 / 10,000** | `https://chat.maritaca.ai/api` | #1 LLM for Portuguese, Brazilian legal & cultural context |
| **`sabia-4-thinking`** | Sabiá-4 Reasoning | **60** | **128,000 / 10,000** | `https://chat.maritaca.ai/api` | Extended Chain-of-Thought & tool calling |
| **`sabiazinho-4`** | Sabiazinho-4 Fast | **60** | **128,000 / 10,000** | `https://chat.maritaca.ai/api` | Ultra-low latency, optimized for lightweight tasks |
| [ReMynd](https://remyndai.com) | Desktop app that gives your computer local photographic memory for you and your AI agents. Works with Claude Code, Codex, or any MCP agent on the free plan; local transcription and zero-retention cloud AI endpoints. | - | - | - | - |

*Note: Free Tier 0 includes 4,000,000 characters/day (~1M tokens/day) on the Batch API. Pay-as-you-go rates in BRL: Sabiá-4 (R$ 5 in / R$ 20 out per 1M tokens), Sabiazinho-4 (R$ 1 in / R$ 4 out), with 50% discount during off-peak hours (22h–06h BRT) and Batch.*

---

### ☁️ Cloudflare Workers AI & Serverless Hosts
* **[Cloudflare Workers AI](docs/how-to-get-api-keys/cloudflare-workers-ai.md):** **10,000 Neurons/day free permanently** (~100k-500k tokens/day, resets 00:00 UTC). Models: Llama 3.3 70B, DeepSeek R1 Distill Qwen 32B, Qwen 2.5 Coder 32B, Flux-1 Schnell.
* **[SambaNova Cloud](docs/how-to-get-api-keys/sambanova-cloud.md):** Developer Tier running on custom SN40L RDUs (30 RPM, 6,000 TPM, 20M tokens/day developer cap; requires payment method registration) for Llama 3.3 70B and DeepSeek-R1.
* **[Hugging Face Serverless](docs/how-to-get-api-keys/huggingface-inference.md):** Free serverless inference across thousands of open-source models with a free HF User Token.

---

### 🎯 Free Embeddings, Reranking & Anonymous Gateways
* **[Nomic AI & Mixedbread](docs/how-to-get-api-keys/specialized-embeddings-rerank.md):** Free vector embeddings (`nomic-embed-text-v1.5`) and reranking (`mxbai-rerank-large-v1`).
* **[Anonymous & Keyless Access](docs/how-to-get-api-keys/anonymous-and-keyless.md):** **AI Horde** (distributed GPU cluster with anonymous key `0000000000`), **DuckDuckGo AI Chat** (anonymous web chat), and **UncloseAI** (dummy key OpenAI endpoint).

---

### 📦 Bytez, Morph Labs & Modal Labs
* **[Bytez](docs/how-to-get-api-keys/bytez.md):** **$1.00 USD free credit renewed every 4 weeks** (runs 2M–5M open-source tokens for Llama 3.3 70B & Qwen 2.5 72B).
* **[Morph Labs](docs/how-to-get-api-keys/morph-labs.md):** **250,000 free credits/month ($0)** for Fast Apply, applying huge code diffs in < 1 second for AI coding agents.
* **[Modal Labs](docs/how-to-get-api-keys/modal-labs.md):** **$30/month in free serverless compute credits** for custom GPU containers and vLLM deployments (Card required).

---

### 🌏 Regional Sovereign Gems & Gateways
* **[InternLM / Shanghai AI Lab](docs/how-to-get-api-keys/regional-sovereign-gems.md):** 1,000,000 in / 3,000,000 out free tokens every month for developers (`internlm2.5-20b-chat`).
* **[Sarvam AI](docs/how-to-get-api-keys/regional-sovereign-gems.md):** ₹1,000 INR non-expiring welcome credit across 10 Indic languages (`sarvam-2b`).
* **[SEA-LION (AI Singapore)](docs/how-to-get-api-keys/regional-sovereign-gems.md):** 10 RPM / 100k TPM permanent free tier for Southeast Asian languages.
* **[LLM7.io](docs/how-to-get-api-keys/regional-sovereign-gems.md):** Zero-signup, zero-key anonymous gateway (2 req/s, 20 RPM, 100 req/hr).

---

### ⚠️ Security Alerts & Debunked False Free Tiers
* 🚨 **FriendliAI (`friendli.ai`):** Debunked. Pure usage-based commercial billing; no continuous free tier exists.
* ⚠️ **Liquid AI (`liquid.ai`):** Architecture notice. Has no standalone self-serve direct API; models are legitimately served for free via OpenRouter (`liquid/lfm-2.5-2.6b:free`) or Hugging Face. Avoid fraudulent copycats.
* 🚨 **CrofAI (`crof.ai`):** Fraudulent wrapper service shut down in September 2026 (domain returns HTTP 404). Permanently blacklisted.

---

### 🪙 The $5 Micro-Budget Champions
* **[DeepSeek Direct](docs/how-to-get-api-keys/deepseek.md):** \$5 yields 18M–35M+ tokens.
* **[xKiro](docs/how-to-get-api-keys/budget-gateways.md):** 5M tokens/day free + \$5 prepaid wallet for queue bypass.
* **[OpenCode](docs/how-to-get-api-keys/budget-gateways.md):** OpenCode Zen zero-markup + OpenCode Go (\$10/mo for \$60 value).
* **[B.AI](docs/how-to-get-api-keys/budget-gateways.md):** 1 USD = 1M credits with up to 90% off-peak agent discounts.

---

## 🔄 60-Second Setup Guides (Get Your Keys)
Learn how to get your free API key in under 3 minutes for any provider:
* 🚀 [Fireworks AI ($1 Free, Llama 3.3, Qwen 2.5, DeepSeek)](docs/how-to-get-api-keys/fireworks-ai.md) 🆕
* 🚀 [Clarifai (Deprecated / Acquired by Nebius)](docs/how-to-get-api-keys/clarifai.md) ⚠️
* 🚀 [Baseten ($30 Free Serverless Compute - Card Required)](docs/how-to-get-api-keys/baseten.md) 🆕
* 🚀 [Replicate (Developer Trial Credits)](docs/how-to-get-api-keys/replicate.md) 🆕
* 🚀 [xAI Console / Grok ($25/mo Grant)](docs/how-to-get-api-keys/xai-grok.md) 🆕
* 🎙️ [Deepgram ($200 Free Credits, ~775h STT)](docs/how-to-get-api-keys/deepgram.md) 🆕
* 🎙️ [AssemblyAI ($50 Free Credits, ~100-330h STT)](docs/how-to-get-api-keys/assemblyai.md) 🆕
* 🎙️ [ElevenLabs (10,000 Chars/Month Free)](docs/how-to-get-api-keys/elevenlabs.md) 🆕
* 🎙️ [Cartesia (Sonic Real-Time TTS <150ms)](docs/how-to-get-api-keys/cartesia.md) 🆕
* 🎙️ [Lemonfox.ai (1-Month Trial + $5/mo Budget)](docs/how-to-get-api-keys/lemonfox.md) 🆕
* 🔍 [Voyage AI (200M Free Tokens, Top Embeddings)](docs/how-to-get-api-keys/voyage-ai.md) 🆕
* 🔍 [Jina AI (10M Tokens + Free Reader API)](docs/how-to-get-api-keys/jina-ai.md) 🆕
* 🔍 [Tavily AI (1,000 Free Agent Searches/Mo)](docs/how-to-get-api-keys/tavily-ai.md) 🆕
* 🔍 [Exa.ai (Recurring $10/mo Grant + $10 Bonus)](docs/how-to-get-api-keys/exa-ai.md) 🆕
* 🔍 [Qdrant Cloud (1GB RAM Vector Cluster Forever)](docs/how-to-get-api-keys/qdrant-cloud.md) 🆕
* 🌏 [StepFun (¥50 RMB Free, 256k Context)](docs/how-to-get-api-keys/stepfun.md) 🆕
* 🌏 [01.AI / Lingyi (¥36 RMB Free, Yi-Lightning 100+ t/s)](docs/how-to-get-api-keys/01-ai.md) 🆕
* 🌏 [ModelScope / Alibaba DAMO (Free Serverless Inference)](docs/how-to-get-api-keys/modelscope.md) 🆕
* 💵 [RunPod Serverless ($5 Micro-Budget vLLM)](docs/how-to-get-api-keys/runpod-serverless.md) 🆕
* 🚀 [CentML / CServe (Kernel Compiled Free Trial)](docs/how-to-get-api-keys/centml.md) 🆕
* 💎 [Inception Labs (100M Tokens)](docs/how-to-get-api-keys/inception-labs.md)
* 💎 [Reka AI ($10/mo Recurring)](docs/how-to-get-api-keys/reka-ai.md)
* 🟢 [Google AI Studio](docs/how-to-get-api-keys/google-ai-studio.md)
* 🟠 [Groq Cloud](docs/how-to-get-api-keys/groq-cloud.md)
* 🟢 [NVIDIA NIM (82 Models)](docs/how-to-get-api-keys/nvidia-nim.md)
* 🐋 [DeepSeek API](docs/how-to-get-api-keys/deepseek.md)
* 🦜 [Maritaca AI (MariTalk)](docs/how-to-get-api-keys/maritaca-ai.md)
* ☁️ [Cloudflare Workers AI (10k Neurons)](docs/how-to-get-api-keys/cloudflare-workers-ai.md)
* 📦 [Bytez ($1/4w Recurring)](docs/how-to-get-api-keys/bytez.md)
* ⚡ [Morph Labs (Fast Apply)](docs/how-to-get-api-keys/morph-labs.md)
* 🖥️ [Modal Labs ($30/mo Compute)](docs/how-to-get-api-keys/modal-labs.md)
* ⚡ [SambaNova Cloud (RDUs)](docs/how-to-get-api-keys/sambanova-cloud.md)
* 🤗 [Hugging Face Serverless](docs/how-to-get-api-keys/huggingface-inference.md)
* 🌐 [OpenRouter (:free)](docs/how-to-get-api-keys/openrouter.md)
* 🇪🇺 [Mistral AI](docs/how-to-get-api-keys/mistral-ai.md)
* ⚡ [Hyperbolic](docs/how-to-get-api-keys/hyperbolic.md)
* 🚀 [SiliconFlow](docs/how-to-get-api-keys/siliconflow.md)
* 🌏 [Regional Gems (InternLM, Sarvam, SEA-LION, LLM7)](docs/how-to-get-api-keys/regional-sovereign-gems.md)
* 🎯 [Nomic AI & Mixedbread (Embeddings/Rerank)](docs/how-to-get-api-keys/specialized-embeddings-rerank.md)
* 🕵️ [Anonymous Gateways (AI Horde, DDG, Unclose)](docs/how-to-get-api-keys/anonymous-and-keyless.md)
* 🌸 [Pollinations.ai (Anonymous)](docs/how-to-get-api-keys/pollinations.md)
* 🧬 [Cohere (Embeddings & Rerank)](docs/how-to-get-api-keys/cohere.md)
* 🇨🇳 [Chinese Giants (Baidu, Zhipu, Alibaba, Tencent)](docs/how-to-get-api-keys/chinese-providers.md)
* 🪙 [Budget Gateways (xKiro, OpenCode, B.AI, WorkBuddy)](docs/how-to-get-api-keys/budget-gateways.md)

---

<a name="-versão-em-português"></a>
# 🇧🇷 Versão em Português

## 📖 Sumário
1. [Por que este repositório existe?](#-por-que-este-repositório-existe)
2. [🏢 Provedores de IA: Divulguem aqui](#-provedores-de-ia-divulguem-aqui)
3. [⚡ Matriz de Acesso Rápido](#-matriz-de-acesso-rápido)
4. [📊 Tabelas Comparativas Auditadas](#-tabelas-comparativas-auditadas)
5. [🔄 Guias de 60 Segundos para Chaves de API](#-guias-de-60-segundos-para-chaves-de-api)
6. [🛡️ Código de Fallback Resiliente (Python/TS)](#-código-de-fallback-resiliente)
7. [🤝 Como Contribuir e Divulgar](#-como-contribuir-e-divulgar)

---

## 💡 Por que este repositório existe?
A maioria dos tutoriais de IA na internet engana o desenvolvedor com três problemas graves:
1. **Limites e Cotas Obsoletos:** Artigos indicam modelos que deixaram de ser gratuitos há meses.
2. **Pegadinhas de Cobrança e Afiliados:** Links mascarados que exigem cartão ou redirecionam para serviços pagos.
3. **Nomes Incorretos de Modelos:** Publicar nomes de marketing que quebram a requisição da API por não serem os IDs canônicos.

Nosso compromisso é com a **verdade técnica, transparência total e zero links de afiliados**.

> [!IMPORTANT]
> **🚨 Auditoria ao Vivo v21 (19/11/2026) — Soberania Europeia Sem Chave, Kilo Code, Aion Labs, Gemma 4 & Quirks de Produção:**
> * **OVHcloud AI Endpoints Adicionado (Tier-0 Soberano GDPR):** Endpoint direto compatível com OpenAI sem chave (2 RPM/IP) ou com chave gratuita (~400 RPM), hospedado 100% na França sem retenção para treino. 21 modelos ativos incluindo `gpt-oss-120b`, `Qwen3.5-397B-A17B`, `Mistral-Small-3.2-24B`, `whisper-large-v3-turbo` e `bge-m3`.
> * **Kilo Code Gateway Adicionado:** Hub anônimo via `Authorization: Bearer anonymous` (~200 req/hora por IP) com 21 modelos para coding.
> * **Aion Labs Adicionado:** 15 RPM / 20k TPD sem cartão para escrita criativa, RPG e narrativa.
> * **Gemma 4 & Gemini 3.6 Flash:** Inclusão dos modelos `gemma-4-31b-it:free` e `gemma-4-26b-a4b-it:free` no OpenRouter.
> * **6 Quirks de Roteamento em Produção:** Documentação das salvaguardas para `cascade.py` (OpenCode session header, GitHub Models fake 200, Pollinations in-band, Groq 413, Moonshot prefill e rescue regex de tool calling).
> * **Atualizações de Billing & Status:** Ollama Cloud agora é pay-as-you-go ($0.05/M; free tier apenas localmente). Novos trials adicionados: Nscale ($5), Upstage Solar ($10), AI21 Studio ($10), Inference.net ($5) e NLP Cloud ($15). `glhf.chat` encerrado.
>
### 🛡️ Nossas 5 Diretrizes Mandatórias de Governança
1. **Release Oficial Obrigatório a Cada Atualização:** Toda atualização do catálogo é acompanhada de uma Release formal no GitHub detalhando novos modelos, promoções ativas e modelos deprecados com rotas de substituição.
2. **Rastreamento Ativo de Promoções:** Monitoramos concessões promocionais e cotas temporárias de desenvolvedor, com prazos claros e avisos formais na release seguinte quando forem encerradas.
3. **Expansão Multimodal para Produção:** Curadoria de ferramentas úteis para produção (texto, código, geração de imagens, música, vídeo, áudio e efeitos especiais). Para plataformas híbridas/pagas (como OpenCode, xKiro, B.AI), documentamos obrigatoriamente os **dois planos mais baratos de cada uma**.
4. **Verdade Concreta e Auditável:** Tolerância zero a alucinações e métricas inventadas. Limites não confirmados ou voláteis são explicitamente sinalizados com avisos de cautela.
5. **Padrão Ouro de Referência Global:** Construído como a referência técnica mundial e independente para desenvolvedores, startups e provedores de infraestrutura de IA.

👉 Leia o manifesto completo: **[Diretrizes de Governança & Regras de Auditoria](docs/auditing_rules.md)**.

---

## 🏢 Provedores de IA: Divulguem suas Cotas Gratuitas!
Sua empresa oferece Free Tier perpétuo ou planos econômicos para desenvolvedores?  
👉 **[Abra uma issue oficial de submissão](https://github.com/4pixeltechBR/awesome-ai-free-tiers/issues/new?template=01_provider_submission.yml)** para ter sua plataforma listada com o selo oficial de **Provedor Verificado**!

---

## ⚡ Matriz de Acesso Rápido

| Categoria | O que você recebe | Exige Cartão? | Principais Provedores |
| :--- | :--- | :---: | :--- |
| **🟢 Nível 0: 100% Free Perpétuo** | Cotas diárias contínuas sem conta de cobrança | ❌ **Sem Cartão** | [Google AI Studio](docs/how-to-get-api-keys/google-ai-studio.md), [Groq](docs/how-to-get-api-keys/groq-cloud.md), [NVIDIA NIM](docs/how-to-get-api-keys/nvidia-nim.md), [Maritaca AI](docs/how-to-get-api-keys/maritaca-ai.md), [Hyperbolic](docs/how-to-get-api-keys/hyperbolic.md), [Pollinations](docs/how-to-get-api-keys/pollinations.md), [SEA-LION](docs/how-to-get-api-keys/regional-sovereign-gems.md) |
| **💎 Nível 1: Créditos Recorrentes Mensais** | Créditos renovados todo mês ou a cada 4 semanas | ❌ **Sem Cartão** | [Reka AI ($10/mês + 3h vídeo)](docs/how-to-get-api-keys/reka-ai.md), [Bytez ($1/4 semanas)](docs/how-to-get-api-keys/bytez.md), [Morph Labs (250k créditos/mês)](docs/how-to-get-api-keys/morph-labs.md), [InternLM (1M in / 3M out/mês)](docs/how-to-get-api-keys/regional-sovereign-gems.md), [Cloudflare (10k Neurons/dia)](docs/how-to-get-api-keys/cloudflare-workers-ai.md) |
| **🟡 Nível 2: Bônus de Boas-Vindas** | Grandes pacotes de tokens gratuitos no cadastro | ❌ **Sem Cartão** | [Inception Labs (100M tokens)](docs/how-to-get-api-keys/inception-labs.md), [DeepSeek (5M tokens)](docs/how-to-get-api-keys/deepseek.md), [SiliconFlow (20M tokens)](docs/how-to-get-api-keys/siliconflow.md), [Zhipu (25M tokens)](docs/how-to-get-api-keys/chinese-providers.md), [Sarvam AI (₹1.000)](docs/how-to-get-api-keys/regional-sovereign-gems.md) |
| **🕵️ Nível 3: Gateways Anônimos & Sem Chave** | Zero cadastro, zero chave de API, zero retenção | ❌ **Sem Conta** | [LLM7.io (2 req/s)](docs/how-to-get-api-keys/regional-sovereign-gems.md), [AI Horde (Chave: 0000000000)](docs/how-to-get-api-keys/anonymous-and-keyless.md), [DuckDuckGo AI](docs/how-to-get-api-keys/anonymous-and-keyless.md) |
| **🪙 Nível 4: Campeões do Micro-Orçamento ($5)** | Pago, mas \$5 USD rende dezenas de milhões de tokens | Depósito Mínimo | [DeepSeek Direto](docs/how-to-get-api-keys/deepseek.md), [xKiro](docs/how-to-get-api-keys/budget-gateways.md), [OpenCode](docs/how-to-get-api-keys/budget-gateways.md), [B.AI](docs/how-to-get-api-keys/budget-gateways.md) |

---

## 📊 Tabelas Comparativas Auditadas


### 🏛️ Os 4 Pilares Estratégicos: Plataformas de Inferência Auditadas (Atualização v17) 🆕

A auditoria v17 recalibra 64 provedores documentados com base nos limites oficiais, precificação e status ativos:

#### 🚀 Pilar 1: Inferência Serverless de Alta Velocidade para LLMs
| Provedor | Cota / Saldo Gratuito | Cartão? | Principais Modelos | Melhor Caso de Uso |
| :--- | :--- | :---: | :--- | :--- |
| **Fireworks AI** | $1.00 USD trial (~5M tokens) | ❌ Não | Llama 3.3 70B, Qwen 2.5 72B, DeepSeek-V3/R1 | FireAttention ultra-rápida (250 t/s) |
| **Clarifai (Encerrado)** | ⚠️ Descontinuado em 17/07/2026 (Aquisição Nebius) | N/A | Time absorvido pela Nebius Token Factory | Migrado para api.studio.nebius.ai |
| **Baseten** | $30 USD em computação | 🟠 Sim (Cartão req) | Llama 3.3 70B, DeepSeek-V3, Qwen Coder | Deploy de vLLM & Truss com scale-to-zero |
| **Replicate** | Sandbox de desenvolvedor | ❌ Não | Llama 3.3 70B, DeepSeek-R1, FLUX.1 Schnell | Predições de teste em LLMs e difusão |
| **xAI Grok** | $25 USD/mês em developer grant | ❌ Não | Grok-2, Grok-2 Vision, Grok Beta | Raciocínio de fronteira sem censura excessiva |

#### 🎙️ Pilar 2: Especialistas em Voz, Áudio, STT e TTS
| Provedor | Cota / Saldo Gratuito | Cartão? | Principais Modelos | Melhor Caso de Uso |
| :--- | :--- | :---: | :--- | :--- |
| **Deepgram** | $200 USD em créditos perpétuos | ❌ Não | Nova-2 (STT), Aura Asteria (TTS) | ~775 horas de transcrição gratuita ($0.0043/min) |
| **AssemblyAI** | $50 USD em créditos de boas-vindas| ❌ Não | Conformer-2 Best & Nano, LeMUR | 100 a 330 horas de STT com diarização |
| **ElevenLabs** | 10.000 caracteres/mês perpétuos | ❌ Não | Multilingual v2, Flash v2.5 (~75ms) | Padrão-ouro da indústria em realismo vocal |
| **Cartesia** | Sonic API Free Tier (20k créditos/mês)| ❌ Não | Sonic English, Sonic Multilingual | Síntese vocal em tempo real (<150ms latência) |
| **Lemonfox.ai** | Trial de 1 mês (10M créditos) + $5/mês | ❌ Não | Whisper-1, Lemonfox TTS, Embeddings | Drop-in replacement compatível 1:1 com OpenAI |

#### 🔍 Pilar 3: Embeddings, Rerank e Busca Neural para Agentes
| Provedor | Cota / Saldo Gratuito | Cartão? | Principais Modelos | Melhor Caso de Uso |
| :--- | :--- | :---: | :--- | :--- |
| **Voyage AI** | 200M tokens trial / 50M perpétuos| ❌ Não | voyage-4, voyage-context-4, rerank-2 | Top #1 mundial em RAG (parceiro Anthropic) |
| **Jina AI** | 10M tokens + Reader API Grátis | ❌ Não | jina-embeddings-v3, reranker-v2, r.jina.ai | RAG multilíngue e conversão de URL para markdown |
| **Tavily AI** | 1.000 buscas/mês perpétuas | ❌ Não | Busca Básica, Avançada e Extração | Pesquisa na web em tempo real para agentes autônomos |
| **Exa.ai** | Cota recorrente de $10/mês + bônus $10 | ❌ Não | Busca Neural, Keyword e Destaques | Previsão semântica de links para LLMs |
| **Qdrant Cloud** | 1 Cluster Free Forever (1GB RAM) | ❌ Não | HNSW Denso, Vetores Esparsos, Payload | ~1M de vetores gerenciados sem cartão |

#### 🌐 Pilar 4: Soberania Regional e Mercados Emergentes
| Provedor | Cota / Saldo Gratuito | Cartão? | Principais Modelos | Melhor Caso de Uso |
| :--- | :--- | :---: | :--- | :--- |
| **StepFun** | ¥50 RMB (~$7 USD) de boas-vindas| ❌ Não | step-1-128k, step-1-256k, step-2-16k | Contexto gigante de 256k tokens e MoE |
| **01.AI (Lingyi)** | ¥36 RMB (~$5 USD) de trial | ❌ Não | yi-lightning, yi-large, yi-medium-200k | Geração ultra-rápida superando 100 tokens/s |
| **ModelScope** | Inferência serverless comunitária | ❌ Não | Qwen 2.5 72B, SenseVoice STT, TinyNAS | Modelos abertos no cluster Alibaba DAMO |
| **RunPod Serverless**| Gateway micro-budget ($5 USD) | 🟠 $5 | vLLM Llama 3.3 70B, DeepSeek-R1 Distill | Cobrança por segundo ($0.0002/s) com scale-to-zero |
| **CentML (CServe)**| Developer trial compilado | ❌ Não | Llama 3.3 70B, Mistral Small 24B | Inferência compilada até 3x mais rápida |

---

### 💎 Inception Labs (Mercury API)
* **Status:** 100.000.000 de Tokens Grátis no Cadastro • Zero Cartão de Crédito • [Guia Passo a Passo](docs/how-to-get-api-keys/inception-labs.md)
* **Velocidade:** Mais de 150 tokens/segundo, primeiro token abaixo de 300ms.
* **Limites Globais:** **60 RPM / 5 Conexões Concorrentes** • Base URL: `https://api.inceptionlabs.ai/v1`.

| Identificador Canônico | Modalidade | Contexto (In / Out) | RPM | Concorrência | Destaques |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`mercury-chat`** | Texto | 128.000 / 8.192 | **60** | **5** | Diálogo de alta vazão, extração rápida e chatbots em tempo real |
| **`mercury-coder`**| Código | 128.000 / 16.384 | **60** | **5** | Refatoração de código, testes unitários e pipelines full-stack |

---

### 💎 Reka AI
* **Status:** $10 USD / Mês em Créditos Recorrentes Perpétuos • 3 Horas de Vídeo • [Guia Passo a Passo](docs/how-to-get-api-keys/reka-ai.md)
* **Limites Globais:** API multimodal de fronteira • Base URL: `https://api.reka.ai/v1`.

| Identificador Canônico | Modalidade | Contexto (In / Out) | RPM | TPM | Destaques |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`reka-flash`** | Texto / Visão / Áudio | 128.000 / 8.192 | **30** | **150.000** | Raciocínio multimodal ultrarrápido e leitura de documentos complexos |
| **`reka-core`** | Multimodal Fronteira | 128.000 / 8.192 | **10** | **50.000** | Máxima inteligência para raciocínio lógico e resolução de problemas |
| **`reka-edge`** | Texto | 32.000 / 4.096 | **60** | **300.000** | Processamento em lote e triagem de alto volume |

---

### 🟢 Google AI Studio (API Gemini)
* **Status:** 100% Gratuito • Sem Cartão de Crédito • [Passo a Passo em Detalhes](docs/how-to-get-api-keys/google-ai-studio.md)

| Identificador Canônico | Contexto (In / Out) | RPM | TPM | RPD | Busca Google (Search) | Google Maps | Recomendação |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`gemini-2.5-flash`** | 1.048.576 / 65.536 | **15** | **1.000.000** | **1.500** | ✅ 1.500 RPD | ✅ 500 RPD | **Top Pick #1 Produção** — Alta vazão e pesquisa na web |
| **`gemini-2.0-flash`** | 1.048.576 / 65.536 | **15** | **1.000.000** | **1.500** | ✅ 1.500 RPD | ✅ 500 RPD | Estabilidade industrial, baixíssima latência |
| **`gemini-3.5-flash-lite`**| 1.048.576 / 65.536 | **15** | **250.000** | **500** | ❌ 0 | ✅ 500 RPD | Raciocínio rápido e dados de mapas |
| `gemini-1.5-pro` | 2.097.152 / 8.192 | **2** | **32.000** | **50** | ❌ 0 | ❌ 0 | Janela gigante de 2M tokens para síntese |

---

### 🟠 Groq Cloud
* **Status:** 100% Gratuito • Rodando em chips LPU (400 a 700+ tokens/segundo) • [Passo a Passo](docs/how-to-get-api-keys/groq-cloud.md)

| Identificador Canônico | Modalidade | Contexto (In / Out) | RPM | TPM | RPD | Observações |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`qwen/qwen3.8-27b`** | Texto | 131.072 / 8.192 | **30** | **6.000** | **1.000** | Modelo open-weight mais avançado nas LPUs |
| **`openai/gpt-oss-120b`** | Texto | 131.072 / 8.192 | **30** | **8.000** | **1.000** | Alta inteligência para raciocínio complexo |
| **`openai/gpt-oss-20b`** | Texto | 131.072 / 8.192 | **30** | **8.000** | **1.000** | Geração ultrarrápida de código |
| **`whisper-large-v3`** | Áudio STT | Arquivo de Áudio | **20** | - | **2.000 s/h** | Transcrição de áudio em tempo real |

---

### 🐋 DeepSeek API
* **Status:** 5.000.000 de tokens grátis no cadastro • O Rei dos \$5 USD • [Guia Oficial](docs/how-to-get-api-keys/deepseek.md)

| Modelo Canônico | Descrição | Entrada (Sem Cache) / 1M | Entrada (Com Cache) / 1M | Saída / 1M | Horário Econômico (-50%) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`deepseek-chat`** | DeepSeek-V3 | **\$0.14** | **\$0.014** | **\$0.28** | ✅ 00:30–08:30 UTC+8 |
| **`deepseek-reasoner`**| DeepSeek-R1 | **\$0.55** | **\$0.14** | **\$2.19** | Padrão |

> 💡 **Rendimento Real de \$5 Dólares:** Uma recarga de apenas \$5 USD rende entre **18 e 35 MILHÕES de tokens** no DeepSeek-V3 (e mais de **100 Milhões de tokens** aproveitando o cache de contexto).

---

### 🦜 Maritaca AI (MariTalk) — A Campeã Nacional Brasileira de IA
* **Status:** 100% Free Tier (Tier 0) • Sem Cartão de Crédito • [Guia Passo a Passo](docs/how-to-get-api-keys/maritaca-ai.md)

| Identificador Canônico | Descrição | RPM | TPM (Entrada / Saída) | Base URL | Destaques |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`sabia-4`** | Sabiá-4 Fronteira | **60** | **128.000 / 10.000** | `https://chat.maritaca.ai/api` | #1 em português brasileiro, concursos, jurisprudência e cultura |
| **`sabia-4-thinking`** | Sabiá-4 Raciocínio | **60** | **128.000 / 10.000** | `https://chat.maritaca.ai/api` | Chain-of-Thought e chamada de ferramentas |
| **`sabiazinho-4`** | Sabiazinho-4 Rápido | **60** | **128.000 / 10.000** | `https://chat.maritaca.ai/api` | Ultrarrápido, otimizado para tarefas leves e baixo custo |

*Nota: Cota Tier 0 gratuita inclui 4.000.000 de caracteres/dia (~1M tokens/dia) na Batch API. Preços comerciais oficiais em Reais (BRL): Sabiá-4 (R$ 5 in / R$ 20 out por 1M tokens), Sabiazinho-4 (R$ 1 in / R$ 4 out), com 50% de desconto no horário noturno (22h–06h BRT) e Batch.*

---

### ☁️ Cloudflare Workers AI & Servidores Serverless
* **[Cloudflare Workers AI](docs/how-to-get-api-keys/cloudflare-workers-ai.md):** **10.000 Neurons/dia gratuitos perpétuos** (~100k-500k tokens/dia, renovados às 00:00 UTC). Llama 3.3 70B, DeepSeek R1 Distill Qwen 32B, Qwen 2.5 Coder 32B e Flux-1 Schnell.
* **[SambaNova Cloud](docs/how-to-get-api-keys/sambanova-cloud.md):** Plano Developer rodando em processadores RDU SN40L de ultra-velocidade (30 RPM, 6.000 TPM, teto de 20M tokens/dia; requer cadastro de cartão/método de pagamento) para Llama 3.3 e DeepSeek-R1.
* **[Hugging Face Serverless](docs/how-to-get-api-keys/huggingface-inference.md):** Acesso gratuito serverless para milhares de modelos abertos com token de usuário comum.

---

### 📦 Bytez, Morph Labs & Modal Labs
* **[Bytez](docs/how-to-get-api-keys/bytez.md):** **$1.00 USD de crédito gratuito renovado a cada 4 semanas** (rende de 2M a 5M de tokens para Llama 3.3 70B e Qwen 2.5 72B).
* **[Morph Labs](docs/how-to-get-api-keys/morph-labs.md):** **250.000 créditos gratuitos/mês ($0)** para Fast Apply, aplicando diffs em menos de 1 segundo para agentes de código.
* **[Modal Labs](docs/how-to-get-api-keys/modal-labs.md):** **$30/mês em créditos de computação serverless** para contêineres e deploy de vLLM/Ollama em GPUs (requer cartão).

---

### 🌏 Soberania Regional & Gateways Ultrarrápidos
* **[InternLM / Shanghai AI Lab](docs/how-to-get-api-keys/regional-sovereign-gems.md):** 1.000.000 in / 3.000.000 out tokens/mês gratuitos para desenvolvedores (`internlm2.5-20b-chat`).
* **[Sarvam AI](docs/how-to-get-api-keys/regional-sovereign-gems.md):** ₹1.000 INR em créditos de boas-vindas perpétuos cobrindo 10 línguas da Índia (`sarvam-2b`).
* **[SEA-LION (AI Singapore)](docs/how-to-get-api-keys/regional-sovereign-gems.md):** Cota permanente de 10 RPM / 100k TPM para idiomas do Sudeste Asiático.
* **[LLM7.io](docs/how-to-get-api-keys/regional-sovereign-gems.md):** Gateway anônimo sem chave e sem login (2 req/s, 20 RPM, 100 req/hora).

---

### ⚠️ Alertas de Auditoria & Falsos Free Tiers Expostos
* 🚨 **FriendliAI (`friendli.ai`):** Desmentido. Opera puramente sob faturamento pay-per-token comercial; não possui free tier contínuo.
* ⚠️ **Liquid AI (`liquid.ai`):** Aviso de arquitetura. Não possui endpoint direto self-serve público; acesse gratuitamente via OpenRouter (`liquid/lfm-2.5-2.6b:free`) ou Hugging Face.
* 🚨 **CrofAI (`crof.ai`):** Wrapper fraudulento que foi descontinuado e retirado do ar com erro 404 em setembro de 2026. Banido em definitivo.

---

### 🎯 Embeddings, Reranking & Gateways Anônimos
* **[Nomic AI & Mixedbread](docs/how-to-get-api-keys/specialized-embeddings-rerank.md):** Vetores de texto gratuitos (`nomic-embed-text-v1.5`) e modelos de rerank para RAG (`mxbai-rerank-large-v1`).
* **[Gateways Anônimos (Sem Cadastro)](docs/how-to-get-api-keys/anonymous-and-keyless.md):** **AI Horde** (GPUs distribuídas com chave `0000000000`), **DuckDuckGo AI Chat** (anônimo na web) e **UncloseAI** (chave arbitrária).

---

## 🔄 60-Second Setup Guides / Guias Rápidos de Chaves
Aprenda a pegar sua chave em menos de 3 minutos para qualquer provedor:
* 🚀 [Fireworks AI ($1 Grátis, Llama 3.3, Qwen 2.5, DeepSeek)](docs/how-to-get-api-keys/fireworks-ai.md) 🆕
* 🚀 [Clarifai (Descontinuado / Adquirido pela Nebius)](docs/how-to-get-api-keys/clarifai.md) ⚠️
* 🚀 [Baseten ($30 em Computação Serverless - Requer Cartão)](docs/how-to-get-api-keys/baseten.md) 🆕
* 🚀 [Replicate (Créditos de Sandbox de Desenvolvedor)](docs/how-to-get-api-keys/replicate.md) 🆕
* 🚀 [xAI Console / Grok ($25/mês de Grant)](docs/how-to-get-api-keys/xai-grok.md) 🆕
* 🎙️ [Deepgram ($200 em Créditos Perpétuos, ~775h STT)](docs/how-to-get-api-keys/deepgram.md) 🆕
* 🎙️ [AssemblyAI ($50 em Créditos Grátis, ~100-330h STT)](docs/how-to-get-api-keys/assemblyai.md) 🆕
* 🎙️ [ElevenLabs (10.000 Chars/Mês Grátis Perpétuos)](docs/how-to-get-api-keys/elevenlabs.md) 🆕
* 🎙️ [Cartesia (Sonic API TTS Real-Time <150ms)](docs/how-to-get-api-keys/cartesia.md) 🆕
* 🎙️ [Lemonfox.ai (Trial de 1 Mês + Plano de $5/mês)](docs/how-to-get-api-keys/lemonfox.md) 🆕
* 🔍 [Voyage AI (200M Tokens Grátis, Líder em Embeddings)](docs/how-to-get-api-keys/voyage-ai.md) 🆕
* 🔍 [Jina AI (10M Tokens + Reader API 100% Grátis)](docs/how-to-get-api-keys/jina-ai.md) 🆕
* 🔍 [Tavily AI (1.000 Buscas/Mês Grátis para Agentes)](docs/how-to-get-api-keys/tavily-ai.md) 🆕
* 🔍 [Exa.ai (Cota Recorrente de $10/mês + Bônus de $10)](docs/how-to-get-api-keys/exa-ai.md) 🆕
* 🔍 [Qdrant Cloud (1GB RAM Cluster Vetorial Grátis Permanente)](docs/how-to-get-api-keys/qdrant-cloud.md) 🆕
* 🌏 [StepFun (¥50 RMB Grátis, Contexto 256k)](docs/how-to-get-api-keys/stepfun.md) 🆕
* 🌏 [01.AI / Lingyi (¥36 RMB Grátis, Yi-Lightning 100+ t/s)](docs/how-to-get-api-keys/01-ai.md) 🆕
* 🌏 [ModelScope / Alibaba DAMO (Inferência Serverless Comunitária)](docs/how-to-get-api-keys/modelscope.md) 🆕
* 💵 [RunPod Serverless ($5 Micro-Budget vLLM por Segundo)](docs/how-to-get-api-keys/runpod-serverless.md) 🆕
* 🚀 [CentML / CServe (Inferência Compilada Free Trial)](docs/how-to-get-api-keys/centml.md) 🆕
* 💎 [Inception Labs (100M Tokens)](docs/how-to-get-api-keys/inception-labs.md)
* 💎 [Reka AI ($10/mês Recorrente)](docs/how-to-get-api-keys/reka-ai.md)
* 🟢 [Google AI Studio](docs/how-to-get-api-keys/google-ai-studio.md)
* 🟠 [Groq Cloud](docs/how-to-get-api-keys/groq-cloud.md)
* 🟢 [NVIDIA NIM (82 Modelos)](docs/how-to-get-api-keys/nvidia-nim.md)
* 🐋 [DeepSeek API](docs/how-to-get-api-keys/deepseek.md)
* 🦜 [Maritaca AI (MariTalk)](docs/how-to-get-api-keys/maritaca-ai.md) 🇧🇷
* ☁️ [Cloudflare Workers AI (10k Neurons)](docs/how-to-get-api-keys/cloudflare-workers-ai.md)
* 📦 [Bytez ($1/4 semanas)](docs/how-to-get-api-keys/bytez.md)
* ⚡ [Morph Labs (Fast Apply)](docs/how-to-get-api-keys/morph-labs.md)
* 🖥️ [Modal Labs ($30/mês Compute)](docs/how-to-get-api-keys/modal-labs.md)
* ⚡ [SambaNova Cloud (RDUs)](docs/how-to-get-api-keys/sambanova-cloud.md)
* 🤗 [Hugging Face Serverless](docs/how-to-get-api-keys/huggingface-inference.md)
* 🌐 [OpenRouter (:free)](docs/how-to-get-api-keys/openrouter.md)
* 🇪🇺 [Mistral AI](docs/how-to-get-api-keys/mistral-ai.md)
* ⚡ [Hyperbolic](docs/how-to-get-api-keys/hyperbolic.md)
* 🚀 [SiliconFlow](docs/how-to-get-api-keys/siliconflow.md)
* 🌏 [Joias Regionais (InternLM, Sarvam, SEA-LION, LLM7)](docs/how-to-get-api-keys/regional-sovereign-gems.md)
* 🎯 [Nomic AI & Mixedbread (Embeddings/Rerank)](docs/how-to-get-api-keys/specialized-embeddings-rerank.md)
* 🕵️ [Gateways Anônimos (AI Horde, DDG, Unclose)](docs/how-to-get-api-keys/anonymous-and-keyless.md)
* 🌸 [Pollinations.ai (Anônimo, sem chave)](docs/how-to-get-api-keys/pollinations.md)
* 🧬 [Cohere (Embeddings & Rerank)](docs/how-to-get-api-keys/cohere.md)
* 🇨🇳 [Gigantes Chineses (Baidu, Zhipu, Alibaba, Tencent)](docs/how-to-get-api-keys/chinese-providers.md)
* 🪙 [Gateways Econômicos (xKiro, OpenCode, B.AI, WorkBuddy)](docs/how-to-get-api-keys/budget-gateways.md)

---

## 🛡️ Resilient Multi-Provider Fallback Code
Nunca deixe sua aplicação cair por rate limit ou erro 429. Veja nosso código pronto de cascata de contingência com OpenAI SDK:  
👉 **[Ver Código Completo de Fallback em Python e TypeScript](docs/fallback_architectures.md)**

---

## 🤝 Como Contribuir e Divulgar
Queremos que esta seja a maior lista de IA do planeta, para que nenhum desenvolvedor precise parar seus estudos ou projetos por falta de crédito.
1. **Deixe sua Estrela (Star ⭐)** no topo deste repositório!
2. **Compartilhe o link** nas suas redes (LinkedIn, X, Reddit, Discord).
3. Leia nosso **[Guia de Contribuição (CONTRIBUTING.md)](CONTRIBUTING.md)** e envie novos modelos ou correções via Pull Request!

---

<div align="center">

Feito com dedicação pela comunidade de código aberto da **[4Pixel Tech](https://github.com/4pixeltechBR)**.  
Distribuído sob licença MIT.

</div>
