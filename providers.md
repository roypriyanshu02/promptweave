# Providers & Public Apps

Last verified: 2026-12-10

For model specs, API IDs, AA scores, and token costs, see [models.md](models.md).

## OpenAI (`ChatGPT`)
- **Subscriptions:** Free ($0), Go ($8/mo), Plus ($20/mo), Pro ($100/$200/$500/mo), Business ($20–$25/user/mo).
- **API / Platform:** Responses API; multimodal text/image input; long-context surcharges above ~272K tokens on Astra.
- **Retired in primary ChatGPT:** `gpt-4o`, `o3`, `o4-mini`, early `gpt-5` series.

## Anthropic (`Claude`)
- **Subscriptions:** Free ($0), Pro ($20/mo; $17 annual), Max ($100/mo), Ultra ($200/mo), Team ($20–$25 or $100–$125/seat/mo).
- **API / Platform:** Native vision, tool use, adaptive thinking, prompt caching, MCP ecosystem.

## Google (`Gemini`)
- **Subscriptions:** Free ($0), Google AI Plus ($4.99/mo), Pro ($19.99/mo), Ultra ($99.99–$199.99/mo), Gemini Enterprise.
- **App Integrations:** Personal Intelligence (Gmail, Photos, YouTube, Search), Gemini in Chrome (auto browse, Nano Banana).
- **SDK / Endpoints:** `google-genai` SDK; Google AI Studio & Vertex AI; specialized `antigravity-preview`, `deep-research-preview`, `gemini-decision-1`, `gemini-embedding-2`, `genie-4` (Interactions API).

## xAI (`Grok`)
- **Platform:** Real-time X/web search integration; co-developed checkpoints with Cursor.
- **Retired API slugs:** `Grok 3`, original `Grok 4` (auto-routed to `Grok 4.3`).

## Other Public Apps & APIs
- **Perplexity AI:** Conversational answer engine + Sonar API (`Sonar Small`, `Large`, `Pro`, `Reasoning Pro`) for live web-grounded search with inline citations, plus Agent/Orchestrator API.
- **Mistral (`Le Chat`):** Web assistant + La Plateforme API (`Mistral Large 4` preview, `Medium 3.5`, `Large 3`, `Small 4`); EU compliance focus, Apache 2.0 open-weight releases.
- **Cohere (`Coral` / API):** Enterprise RAG (`Command A+`, `Command R`, `Command R7B`), `Embed 5` / `Rerank 5` / `Parse 5`, multi-step tool use, secure deployments.
