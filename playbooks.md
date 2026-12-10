# Domain Prompting Playbooks & Selection Matrix

How to structure system prompts and pick the right model/harness for Personal, Engineering, Business, and Research tasks.

Last verified: 2026-12-10

## 1. System Prompt Anatomy (2026 Baseline)
- **Separate instructions from data:** Wrap dynamic inputs in XML tags (`<context>`, `<constraints>`, `<output_format>`) or clear Markdown sections.
- **Enforce schemas in code:** Use API-native Structured Outputs (JSON Schema / Pydantic / Zod) rather than prose (`"return valid JSON"`).
- **Version & eval:** Store system prompts in Git/registries and test changes against golden datasets (e.g., 50–500 representative cases), not ad-hoc playground tests.

---

## 2. Prompting by Domain

### Personal / Everyday
- **Goal:** Fast, direct answers without over-engineered scaffolding.
- **Rules:** State the exact output shape (table, 3 bullets, checklist), give relevant constraints upfront (budget, audience, time), and skip persona fluff.
- **Pitfall:** Avoid `"be concise"` on `GPT-6.2 Astra` (already terse) or vague prompts on adaptive-thinking Claude models (`Fable 5.2`, `Opus 5.5`, `Sonnet 5.5`) (triggers shallow reasoning).

### Engineering & Coding
- **Stack declaration:** Pin exact versions upfront (e.g., `Python 3.12, FastAPI, Pydantic v2; no v1 syntax`).
- **Incremental edits:** Require unified diffs or targeted blocks rather than full-file rewrites.
- **Defensive defaults:** Mandate input validation, parameterized queries, and explicit handling of `None` / empty / error paths.
- **Closed-loop proof:** Require the model to write/run tests or linters before declaring done (*"write failing test for edge case X, then fix"*).
- **No placeholders:** Explicitly forbid `# TODO: implement rest` when generating full modules (especially on `Kimi K2/K3`).

### Business & Enterprise
- **Negative constraints first:** State what the model must *never* do (e.g., *"Do not speculate on financials; if missing, output `UNVERIFIED`"*).
- **Role & audience anchoring:** Lock domain + tone (e.g., *"Senior risk-compliance officer advising retail executives; no colloquialisms"*).
- **Mandatory grounding:** Require inline source IDs (`[Doc ID]`) for every factual claim in RAG workflows.

### Research & Deep Analysis
- **Conflicting sources:** Instruct the model to list conflicting claims, weigh authority/sample size, and synthesize conclusions instead of averaging them out.
- **Handle uncertainty:** Include few-shot examples where the right answer is `"inconclusive"` so the model does not force a false narrative.
- **Prompt chaining:** Split `Research -> Critique gaps -> Format brief` across separate steps/agents instead of a single prompt.

---

## 3. Best Model / Provider / Harness Matrix

For full specs, API IDs, and prices, see [models.md](models.md) and [harnesses.md](harnesses.md).

| Use Case | Top Proprietary Pick | Top Open-Weight Pick | Best Harness / App |
| :--- | :--- | :--- | :--- |
| **Hard Architecture / Deep Reasoning** | `Claude Fable 5.2` (AA ~65), `GPT-6.2 Astra` (AA ~62), `Gemini 4 Carbon` (AA ~60) | `DeepSeek R2 / V4`, `Kimi K3.1 Pro` | **Antigravity** (Carbon planner) / **Claude Code** |
| **Daily Production Coding** | `Gemini 4 Neon` (AA ~61–62), `Claude Sonnet 5.5`, `GPT-6.2 / 6.1 Sol`, `Grok 4.7` | `Qwen3 Coder / Qwen 3.8 / Qwen4-35B-A3B`, `GLM-5.2` | **Antigravity** (Neon/Hydrogen Orchestrator), **Claude Code**, **Codex CLI**, **Grok Build (Cursor)** |
| **High-Volume / Low-Cost Automation** | `GPT-6 Luna` ($0.10 / — / $0.50), `Claude Haiku 5.5` ($0.10 / $0.01 / $0.50), `Gemini 3.8 Flash` | `DeepSeek V4.1 Flash`, `Gemma 4` (local) | Direct API (`Responses` / `google-genai`) / `Ollama` |
| **Live Web Research & Citations** | `Perplexity Sonar Pro`, `Gemini` (Search grounding) | `Kimi K3` (1M+ doc synthesis) | **Perplexity AI** / **Gemini** Deep Research |
| **Enterprise RAG & Compliance** | `Cohere Command A+`, `Claude Opus 5.5` | `Mistral Large 4 / Small 4` (Small 4: Apache 2.0) | **Le Chat** / **Cohere** / self-hosted `vLLM` |
