# AI Models (Proprietary & Open-Weight)

Last verified: 2026-11-28

## Proprietary Models

### OpenAI
| Model | API ID | AA Index | Effort / Mode | Context | Cost / 1M (In / Cached / Out) | Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GPT-6.2 Astra** | `gpt-6.2-astra` / `gpt-6-astra` | ~62 (Max) | Adjustable (`low`/`med`/`high`/`max`) | ~1.05M–1.1M | $10 ($20 >272K) / $1.00 / $50 ($75 >272K) | Flagship reasoning, deep research, computer use |
| **GPT-6.2 / 6.1 Sol** | `gpt-6.2-sol` / `gpt-6.1-sol` | ~50 | Adjustable | ~1.05M | $2.00 / — / $10.00 | Paid ChatGPT default; balanced coding & speed |
| **GPT-6.1 Terra** | — | — | Standard | — | $1.00 / — / $5.00 | Everyday office productivity & computer use |
| **GPT-6 Luna** | `gpt-6-luna` | — | Fast | — | $0.10 / — / $0.50 | High-volume, lightweight/free tier |
| **GPT-6 Cyber** | `gpt-6-cyber` | — | Specialized | — | — | Authorized cybersecurity defense & verification |

### Anthropic
| Model | API ID | AA Index | Effort / Mode | Context / Max Out | Cost / 1M (In / Cached / Out) | Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Claude Fable 5.2** | `claude-fable-5-2` | ~65 (Max/High) | Adaptive (`low`/`med`/`high`/`xhigh`/`max`) | 1M / 128K | $8.00 / $0.20 / $40.00 | Frontier reasoning, science, finance, long agents |
| **Claude Opus 5.5** | `claude-opus-5-5` | ~52–59 | Adaptive / Thinking | 1M / 128K | $4.00 / $0.20 / $20.00 | Long-running agentic coding & enterprise work |
| **Claude Sonnet 5.5** | `claude-sonnet-5-5` | — | Adaptive / Thinking | 1M / 128K | $2.00 / $0.10 / $10.00 | Everyday balance of speed, code, intelligence |
| **Claude Haiku 5.5** | `claude-haiku-5-5` | — | Fast | 1M / 128K | From $0.10 / — / $0.50 | High-volume routing, extraction, classification |

### Google
| Model | API ID | AA Index | Effort / Mode | Context | Cost / 1M (In / Cached / Out) | Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Gemini 4 Carbon** | `gemini-4-carbon` | ~60 (High) | High / xHigh | 1M | $2.00 ($4.00 Dec 1) / $0.10–$0.20 / $10 ($20 Dec 1) | Heavyweight architecture, math/science, security |
| **Gemini 4 Neon** | `gemini-4-neon` | ~61–62 (xHigh) | Low / Med / High / xHigh | 1M | $3.00 / $0.15 / $15.00 | Fast frontier reasoning & production coding |
| **Gemini 4 Hydrogen** | `gemini-4-hydrogen` | ~54 (xHigh) | Low / Med / High / xHigh | 1M (up to 1M out) | $1.50 / — / $7.50 | Everyday coding & lightweight agent workflows |
| **Gemini 4 Argon** | `gemini-4-argon` | — | Efficient reasoning | 1M | — | Lower token/turn footprint |
| **Gemini 3.8 Flash** | `gemini-3.8-flash` | — | Fast | 1M | — | Low-latency everyday routing & multimodal |

### xAI
| Model | API ID | AA Index | Effort / Mode | Context | Cost / 1M (In / Cached / Out) | Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Grok 4.7** | — | ~35 (xHigh) | low / med / high / xhigh | 500K | $2.00 ($4 >200K) / $0.50 ($1 >200K) / $6.00 | Flagship coding/debugging (strong on CursorBench/DeepSWE) |
| **Grok 4.5 / 4.6** | — | — | Agentic | 500K | — | Mid-2026 coding/agent checkpoints (co-developed with Cursor) |
| **Grok 4.3** | — | — | Standard | 1M | — | High-volume workhorse & legacy fallback |
| **Grok 4.20** | — | — | Multi-agent | — | — | Parallel multi-step agent workflows |
| **grok-build / grok-imagine** | `grok-build`, `grok-imagine` | — | Domain-specific | — | — | Persistent coding / image & video generation |

### Other Proprietary (Search, RAG, Regional)
- **Perplexity:** `sonar`, `sonar-pro`, Sonar reasoning variants (live web-grounded search + inline citations).
- **Mistral:** `Mistral Large 3`, `Mistral Small 4`, `Codestral` (multimodal & coding).
- **Cohere:** `Command R`, `Command R+` (enterprise RAG & tool use).

---

## Open-Weight Models

Hosted serverless inference (Together AI, DeepInfra, Groq, first-party APIs) typically ranges ~$0.10–$0.50 / 1M tokens for budget tiers up to a few dollars for flagship MoE models.

| Family | Provider | Key Variants | Context | Primary Strengths | Notes / Licensing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Kimi** | Moonshot AI | `Kimi K3.1 Pro`, `K3`, `K2.6` | Up to 1M+ | Top-tier open-weight intelligence on AA, long-form document/code retrieval | Built for dense legal/financial/code ingestion |
| **DeepSeek** | DeepSeek | `DeepSeek V3 / V4 / V4 Pro / V4.1 Flash`, `DeepSeek R2 / R-series` | Up to 1M+ | Frontier math/reasoning, backend coding, low-latency MoE cost-efficiency | Sparse MoE; strong for self-hosted clusters |
| **Qwen** | Alibaba | `Qwen 3 / 3.5 / 3.8`, `Qwen 4`, `Qwen3 Coder` (incl. 27B/32B dense) | 262K–1M+ | Strong all-rounder, coding, math, multilingual, native tool use | Single-GPU friendly dense sizes |
| **GLM** | Zhipu AI (`Z.ai`) | `GLM-5`, `GLM-5.3`, `GLM-5.4` | Up to 1M+ | Long-horizon software engineering, autonomous agent loops | Built for multi-step repo/workspace tasks |
| **Llama 4** | Meta | `Llama 4 Scout`, `Llama 4 Maverick` | Long context | General versatility, widest tooling/fine-tuning support (`Ollama`, `vLLM`) | Custom Llama license (check commercial/geo terms) |
| **Mistral** | Mistral AI | `Mistral Large 3`, `Mistral Small 4`, `Devstral` | — | Instruction following, lean multimodal, local coding agents | `Mistral Small 4` commonly Apache 2.0 |
| **Gemma** | Google | `Gemma 3`, `Gemma 4` (2B–31B) | — | Local laptop/edge execution, small-footprint efficiency | Apache 2.0 |
| **GPT-OSS** | OpenAI | `GPT-OSS-120B`, `GPT-OSS-20B` | — | Open-weight reasoning & coding | Integrated in Codex CLI (`--oss`) and Antigravity (until Nov 30, 2026) |
