# Developer Agents & Coding Harnesses

Last verified: 2026-12-10

## Google Antigravity (`IDE`, `2.0 App`, `CLI`)
- **Pricing / Quotas:** Free $0/mo (weekly refresh); Google AI Plus $4.99/mo; Pro $19.99/mo (5-hour refresh); Ultra $99.99–$199.99/mo (5x/20x); Gemini Enterprise (custom/per-seat).
- **Google defaults:** `Gemini 4 Hydrogen` (Free/trial default), `Gemini 4 Neon` (Pro; variable thinking: `Low`, `Medium`, `High`, `Extra High`), `Gemini 4 Carbon` (Ultra/Enterprise), `Gemini 3.8 Flash`.
- **Third-party:** `Claude Opus 5.5 (Thinking)`, `Claude Sonnet 5.5 (Thinking)` on Pro/Ultra.
- **Architecture:** `Orchestrator` mode pairs a planner/reviewer model (e.g., Neon/Carbon) with an executor (e.g., Hydrogen); preview `/swarm` uses `Gemini 4 Carbon` for multi-agent workflows.
- **Removed (Nov 30, 2026):** `Gemini 4 Argon`, `Claude 4.6 (Opus/Sonnet Thinking)`, `GPT-OSS-120B` removed/deprecated from standard selectors.

## Claude Code (`CLI`, `VS Code`, `JetBrains`, `GitHub Actions`)
- **Pricing / Quotas:** No Free access; bundled in Pro $20/mo ($17 annual), Max $100/mo (~5x), Ultra $200/mo (10x weekly; removes 5-hour cap for verified accounts), Team $20–$25 or $100–$125/seat/mo, or pay-as-you-go API key. Governed by 5-hour and weekly rolling caps.
- **Models:** `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`.
- **Capabilities:** Repo-wide navigation, terminal/test execution, git workflows, long-running async sessions, MCP server integration.

## OpenAI Codex CLI (`CLI`, `IDE Extension`, `Cloud Sandbox`)
- **Pricing / Quotas:** Bundled in ChatGPT Free $0 (limited), Go $8/mo, Plus $20/mo (5-hour rolling), Pro $100/$200/$500/mo (5x/20x/Ultrafast), Business $20–$25/user/mo, or API key.
- **Models:** `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6-luna` via `/model` and Responses API.
- **Controls:** Scalable reasoning effort (`medium`, `high`, `max`, `ultra` subagent parallelism).
- **Local / multi-provider:** `--oss` and gateway support (`opencodex`) for `GPT-OSS-120B / 20B`, Ollama, Anthropic, Google.

## Grok Build / Cursor (`AI IDE`, `The X Subscription`)
- **Pricing / Quotas:** Free $0, Plus $8/mo, Premium $30/mo, Super $100/mo, Ultra $200/mo (legacy $20 Pro grandfathered). Native Grok/Composer models use a weekly pool; third-party models bill from request 1 at API list prices.
- **Defaults:** `Auto` router; `Grok 4.7 / 4.6`, `Composer 2.5`, fast internal Tab completion.
- **Third-party picker:** `Claude Sonnet/Opus`, `GPT-5/6 / Codex`, `Gemini Pro`.

## GitHub Copilot (`IDE / GitHub`)
- **Pricing / Quotas:** Free $0, Pro $10/mo, Pro+ $39/mo, Max $100/mo, Business $19/user/mo, Enterprise $39/user/mo. Uses **GitHub AI Credits** (token-metered for agent/chat/review; inline completions unlimited on paid tiers).
- **Multi-model picker:** `Claude Sonnet 5.5 / Haiku / Opus`, `GPT-5.6 / 6.1 Sol & Luna`, `Gemini Flash / Argon`, `Grok`.

## Devin Desktop / Windsurf (`Cognition`)
- **Pricing / Quotas:** Free $0, Pro $20/mo, Max $200/mo, Teams (~$80 base + per-seat), Enterprise (ACUs). Dynamic daily/weekly quotas for `Cascade` agent; Tab autocomplete unlimited.
- **In-house:** Custom SWE / code-completion models (`Cascade` agent).
- **Model-agnostic / BYOK:** `Claude`, `GPT`, `Gemini`, OpenRouter, `Ollama`.
