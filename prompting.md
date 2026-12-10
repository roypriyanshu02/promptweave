# Prompting & Harness Guidelines

Actionable rules for writing prompts, API payloads, and repo instruction files for 2026 reasoning models and coding harnesses.

Last verified: 2026-12-10

## Universal Rules (All 2026 Reasoning Models)
- **Drop `"think step by step"` / `"show your reasoning"`:** Native reasoning models (`GPT-6`, `Claude 5.5`, `Gemini 4`, `Grok 4.7`, `DeepSeek V4`, `Qwen 3+`) reason internally; CoT prose bloats tokens, adds latency, or triggers fallback loops.
- **Set depth via parameters, not prose:** Use `reasoning.effort`, `output_config.effort`, `thinking_level`, or `/think`; never `"think really hard"`.
- **Prompt for verifiable outcomes:** State exact success criteria (tests, schemas, edge cases) instead of micromanaging intermediate reasoning steps.

---

## 1. By Provider & Model

### OpenAI (`GPT-6.2 Astra`, `Sol`, `Luna`)
- **API:** Use **Responses API** (`client.responses.create`) with a `developer` role message (replaces `system`).
- **Effort:** Set `reasoning={"effort": "low"|"medium"|"high"|"max"}` per task (Codex CLI also exposes `ultra` for subagent parallelism).
- **Avoid `"be concise"` on Astra:** `GPT-6.2 Astra` is natively terse and initiative-taking; `"be concise"` makes it overly brief.
- **Protect prompt/reasoning cache:** Keep the `developer` prefix and early history immutable; editing or truncating history flushes the saved reasoning cache and spikes cost/latency.
- **Formatting:** Pass a strict **JSON Schema** via Structured Outputs instead of asking in prose for valid JSON.

### Anthropic (`Claude Fable 5.2`, `Opus 5.5`, `Sonnet 5.5`, `Haiku 5.5`)
- **Effort & Thinking:** Use `thinking: {"type": "adaptive"}` + `output_config: {"effort": "low"|"medium"|"high"|"xhigh"|"max"}` instead of static `budget_tokens`.
- **Convey complexity clearly:** Adaptive thinking scales depth from prompt difficulty; vague prompts cause shallow reasoning.
- **Less is more:** Strip rigid `always`/`never` micro-rules; provide rich context, goal, boundaries, and verification criteria (e.g., *"write failing tests for edge cases, then make them pass"*).

### Google (`Gemini 4 Carbon`, `Neon`, `Hydrogen`)
- **Thinking budget (`google-genai`):** Tune `thinking_level` (`MINIMAL`, `LOW`, `MEDIUM`, `HIGH`, `XHIGH`; labeled `Extra` / `Extra High` in Antigravity UI):
  ```python
  config=types.GenerateContentConfig(
      thinking_config=types.ThinkingConfig(thinking_level=types.ThinkingLevel.HIGH),
      max_output_tokens=8192,
  )
  ```
- **Front-load context (single-turn/static analysis):** Pass full modules, logs, or docs into the 1M+ window using XML tags or Markdown headers (`<codebase>`, `<logs>`, `<constraints>`). For multi-turn agent loops, use progressive disclosure instead (`context-engineering.md`).
- **Hypothesis-driven prompts:** Ask the model to formulate hypotheses, trace edge cases internally, implement, and verify with a test.

### xAI (`Grok 4.7`)
- **System prompt structure:** Use **second-person** (`You are...`) with **Markdown H2 headers** in order:
  1. `## Role & Persona`
  2. `## Objective`
  3. `## Conversation Flow`
  4. `## Guardrails & Escalation`
  5. `## Voice & Communication Style`
- **Hard rules:** Capitalize boolean operators (`ALWAYS`, `NEVER`, `EVERY`) and write plain `IF ... THEN ...` English rules (avoid symbolic logic).
- **Code/Data:** Pass real schemas/snippets (no abstract placeholders) and explicit output skeletons (e.g., `"complete runnable script"`).

### Open-Weight Reasoning (`DeepSeek`, `Qwen`, `Kimi`, `GLM`)
- **Output headroom:** Set `max_tokens` / `max_output_tokens` high (8K–32K+) so hidden `<think>` blocks don't truncate the final answer.
- **DeepSeek (`V4`):** Ignores `temperature`, `top_p`, `presence_penalty`, `frequency_penalty` in reasoning mode; use `deepseek-v4-pro` / `deepseek-v4-flash` (not deprecated `deepseek-chat`/`reasoner`).
- **Qwen (`3+`):** Toggle reasoning via `enable_thinking=False` or inline `/think` vs `/no_think`; check local `chat_template.jinja` for injected defaults.
- **Kimi (`K2/K3`):** Wrap 1M+ context in `<spec>`/`<context>` tags; explicitly require *"full implementations without placeholder comments"* (defaults to concise code).
- **GLM (`GLM-5/5.3`):** Provide rigid JSON tool schemas and explicit `when/how` tool-trigger guardrails.

---

## 2. By Harness (Repo Rules & Workflows)

### Google Antigravity (`IDE`, `2.0 App`, `CLI`)
- **Orchestrator pairing:** Set `Gemini 4 Carbon (High)` as planner/reviewer + `Gemini 4 Hydrogen (High/Extra)` as executor (`Settings > Models > Orchestrator Settings`) to save ~20–24% quota at near-Carbon accuracy.
- **Migration:** Use `"Import my setup"` (`v2.34.0+`) to bring in custom instructions, subagents, and MCP servers.

### Claude Code (`CLAUDE.md`)
- Keep `CLAUDE.md` minimalist:
  - **Surgical changes:** Touch only what the task requires; no unsolicited refactors.
  - **Goal-driven execution:** Run tests/checks before declaring done.
  - **Approval gates:** Ask before deleting files or external mutations.
  - **No filler:** Direct output, surface tradeoffs/assumptions up front.

### OpenAI Codex CLI (`AGENTS.md`)
- **Keep `AGENTS.md` lean:** Treat it as a ToC linking lazy-loaded `SKILL.md` or secondary docs; scaffold with `codex init`.
- **Directory scoping:** Codex walks `$CODEX_HOME` → repo root → `cwd`, concatenating one file per directory (`AGENTS.override.md` overrides `AGENTS.md` in the same folder; combined cap is 32 KiB via `project_doc_max_bytes`; restart CLI to reload edits).
- **Suppress preambles/status updates:** Instruct Codex not to emit upfront plans or mid-run status chatter (high-effort models can stop early if distracted). Use **Plan Mode** before edits on large tasks.

### Grok Build (Cursor), Devin Desktop (Windsurf) & GitHub Copilot
- **File paths:**
  - Grok Build (Cursor): `.cursor/rules/*.mdc` (glob-scoped) or `.cursorrules`.
  - Devin Desktop (Windsurf): `.windsurf/rules/*.md` or `.windsurfrules` (also supports `AGENTS.md`).
  - GitHub Copilot: `.github/copilot-instructions.md` + `.github/instructions/*.instructions.md` (with `applyTo:` glob frontmatter).
- **Keep rules ≤150–200 lines per scope** to prevent instruction-following fatigue.
- **4-part layout:** Stack Declaration (exact versions) → Architecture/Layout → Code Style/Patterns → `NEVER` Anti-patterns.
- **Single source of truth:** Maintain one canonical rule set (e.g., `AGENTS.md` or `.github/instructions/`) and symlink or sync to other editors (`ln -s AGENTS.md CLAUDE.md`) to avoid drift.
