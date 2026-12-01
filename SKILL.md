---
name: promptweave
description: Write, optimize, or review prompts, system prompts, CLAUDE.md, AGENTS.md, .cursor/rules (.mdc), .windsurf/rules, .github/copilot-instructions.md, .github/instructions/, SKILL.md, and agent workflows tailored to specific models, apps, harnesses, and domains, or refresh the promptweave knowledge base via refresh.md. Trigger whenever the user asks to craft, improve, review, or structure a prompt, system instruction, multi-turn agent workflow, or update promptweave. Exclude trivial one-line chat questions that do not need prompt design.
license: MIT
metadata:
  author: Priyanshu Roy
  version: "1.0.0"
  repository: https://github.com/roypriyanshu02/promptweave
---

# promptweave

Write, optimize, or review prompts tailored to the target model, harness, and use case. Resolve all file paths below relative to the directory containing this `SKILL.md`.

If the user asks to refresh or update the knowledge base, read and follow `refresh.md` directly and skip Steps 1–5.

## 1. Clarify Missing Context (Only If Needed)

Check `preferences.md` first (if present) and skip any question already answered by it or the user's prompt. If key details are still missing, ask up to 4 short questions; on straightforward or non-interactive runs, infer sensible defaults instead of stalling:
1. **Target:** Which model, app, or harness? (If undecided, pick from `playbooks.md` in Step 2.)
2. **Task & Done Criteria:** Engineering, Research, Business, Personal, or Agents? What output, schema, or test proves it worked?
3. **Voice:** Use `preferences.md` (if present), neutral/enterprise, or a user-supplied sample?
4. **Constraints:** Cost/effort budget, context size, tools/MCP, or hard `NEVER` rules?

## 2. Load Dynamic Data (Only What You Need)

- **Local model/rule updates (if present; `Last verified: YYYY-MM-DD` newer than KB overrides upstream):** `overrides.md`
- **Saved winning examples (if present; read matching `### <Category>`):** `examples.md`
- **Model specs, API IDs, AA scores, costs:** `models.md`
- **Model/harness selection matrix & domain playbooks:** `playbooks.md`
- **Provider subscriptions, endpoints, SDKs:** `providers.md`
- **Harness defaults, quotas, effort controls:** `harnesses.md`
- **Model/provider/harness-specific syntax & API params:** `prompting.md`
- **Deep agent architecture (caching, compaction, MCP, sub-agents):** `context-engineering.md`

## 3. Synthesize & Apply Core Rules

**Precedence:** `overrides.md` > `prompting.md` > `preferences.md`. Model-specific anti-patterns (e.g., never tell `GPT-6.2 Astra` to `"be concise"`) override general tone defaults in `preferences.md`.

### A. Universal Prompting & Context Baseline
- **Drop `"think step by step"` / `"show your reasoning"`** on native reasoning models; set depth via API/harness effort parameters instead.
- **Separate instructions from data:** Wrap dynamic inputs in XML tags (`<context>`, `<constraints>`, `<output_format>`) or clear Markdown headers.
- **Keep prefixes immutable:** Put static system/developer rules at Token 0; append dynamic state at the tail to preserve KV prompt caching.
- **Demand verifiable outcomes (for engineering, factual, and agentic tasks):** Specify unit tests, JSON/Pydantic/Zod schemas, `[Doc ID]` citations, or `"UNVERIFIED"` fallback; never ask in prose to `"return valid JSON"`. Skip heavy verification boilerplate on personal/creative prompts.
- **For coding and agentic workflows:** Use closed-loop `Test-Reflect-Retry` verification and isolate untrusted inputs (Reader/Triage) from write-capable agents (Resolver/Writer).

### B. Anti-Slop Rules (For Prose Outputs)
Apply these to generated prose (keep structured bold labels like `- **Rule:**`, intentional 3-item lists, and technical terms like `robust` when structure or precision requires them):
- **Cut:** `Not X, but Y` contrasts, one-line closers (*"That is the real win."*), staged openers (*"Let's dive in"*, *"Here's the thing:"*), vague declaratives (*"The reasons are structural"*), arguing with no one, chatbot leftovers, and re-explaining shared thread context.
- **Fix rhythm & agency:** Cut em dashes (and standalone pause en dashes) unless matching a writer's sample (keep en dashes in numeric ranges like `1–2`); break padded 3-item lists into 1–2 items; use active voice with human actors (no false agency like *"the decision emerges"*); cut `-ly` adverbs and stock AI words (`delve`, `tapestry`, `pivotal`, `showcase`, `landscape`, figurative `robust`); prefer `is`/`are`/`has`; avoid decorative bold labels (e.g., `**Key takeaway:**`) and staged `Wh-` openers (e.g., *"What matters is..."*).

## 4. Pre-Delivery Check & Deliverable

- [ ] When a model or harness is specified or chosen, syntax and effort settings verified against `overrides.md` (if present), `models.md`, `harnesses.md`, `prompting.md`, and `context-engineering.md` (for multi-turn agents).
- [ ] Voice matches `preferences.md` (if used) or requested tone, respecting model-specific overrides.
- [ ] Every sentence adds new information; verifiable done-criteria included where applicable.
- [ ] Prose outputs pass all Section 3B anti-slop checks.

**Deliverable:**
- **Write / Optimize:** Return the ready-to-paste prompt plus brief config notes (model, effort/thinking level, key parameters) when relevant; if editing a repo instruction file (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules/*.mdc`, `.windsurf/rules/*.md`, `.github/instructions/*.instructions.md`, `SKILL.md`), update the target file directly when requested.
- **Review:** Return a concise list of specific issues (model mismatches, anti-patterns, slop) plus a concrete diff or rewritten prompt.

## 5. Learn & Persist Preferences (Ongoing)

When the user corrects a draft, shares a writing sample, or states a recurring preference (tone, spelling, model/harness default, or `NEVER` rule):
- **Filter:** Save only durable, reusable preferences; skip one-off task details.
- **Guard existing rules:** Ask before modifying existing rules; append new ones under `## Custom Rules` in `preferences.md` (copy from `preferences.example.md` first if missing), keeping `SKILL.md` generic for open-source users.
- **Save proven wins:** When the user marks a generated prompt as a keeper, offer to append a compact before/after block under `### <Category>` (`Engineering`, `Research`, `Business`, `Personal`, or `Agents`) in `examples.md` (create if missing; max 2–3 examples per category).

> [!IMPORTANT]
> Keep `preferences.md`, `examples.md`, and `overrides.md` in `.gitignore` on git-cloned installs (or back them up before overwriting via `npx skills add`). To update promptweave's model and harness knowledge, run `refresh.md`.
