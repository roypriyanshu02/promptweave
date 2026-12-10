<h1 align="center">Promptweave</h1>
<p align="center">
  <em>Write the right prompt for any model, app, or task.</em>
</p>
<p align="center">
  <a href="https://github.com/roypriyanshu02/promptweave"><img src="https://img.shields.io/github/stars/roypriyanshu02/promptweave?style=flat-square&color=dfb317" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0284c7?style=flat-square" alt="License"></a>
  <a href="https://skills.sh/roypriyanshu02/promptweave"><img src="https://img.shields.io/badge/distributed_via-skills.sh-black?style=flat-square" alt="Distributed via skills.sh"></a>
</p>
<p align="center">
  <a href="#whats-inside">What's inside</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#faq">FAQ</a>
</p>

---

Promptweave is an agent skill and knowledge base for writing better prompts, system prompts, and agent instructions across any model, app, or workflow.

Ever reused an old `"think step by step"` prompt on a reasoning model, or guessed what system format ChatGPT, Claude, Gemini, or Grok expects? Every provider and app has different rules, effort flags, and context limits. Promptweave keeps those specs in small files so an agent reads only what it needs and writes a prompt that fits your task and voice.

## What's inside

| File | Purpose |
| :--- | :--- |
| [SKILL.md](SKILL.md) | `promptweave` skill (clarifies context, applies rules, learns preferences) |
| [models.md](models.md) | Proprietary + open-weight models, API IDs, AA scores, effort modes, pricing |
| [providers.md](providers.md) | Public apps, subscription tiers, SDKs, endpoints, retired slugs |
| [harnesses.md](harnesses.md) | Antigravity, Claude Code, Codex CLI, Cursor, Copilot, Windsurf defaults & quotas |
| [prompting.md](prompting.md) | Provider/model API params and repo rules (`CLAUDE.md`, `AGENTS.md`, `.mdc`) |
| [playbooks.md](playbooks.md) | Domain playbooks (Personal, Engineering, Business, Research) & selection matrix |
| [context-engineering.md](context-engineering.md) | Context pillars, KV-prefix caching, loops, sub-agents, MCP, `SKILL.md` |
| [refresh.md](refresh.md) | Self-refresh playbook to re-verify models, harnesses, and trends |
| [preferences.example.md](preferences.example.md) | Template for personal voice, default models, and custom rules |

## Quick start

Promptweave works with ChatGPT, Claude, Gemini, Claude Code, Codex CLI, Cursor, GitHub Copilot, Windsurf, Google Antigravity, and custom system prompts.

### 1. Installation

Install locally in your project:

```bash
npx skills add roypriyanshu02/promptweave
```

Or globally:

```bash
npx skills add roypriyanshu02/promptweave -g -y
```

### 2. Optional personal setup

Copy [preferences.example.md](preferences.example.md) to `preferences.md` to set your voice, preferred models, and custom rules.

> [!NOTE]
> `preferences.md`, `examples.md`, and `overrides.md` are gitignored by default, so personal settings and local updates stay local across `git pull`. If updating via `npx skills add`, back them up first so a folder overwrite does not wipe them.

### 3. Refreshing the knowledge base

Run [refresh.md](refresh.md) manually or on a schedule:

- **Manual:** `Use promptweave to run refresh.md.`
- **Scheduled:** Run via your harness scheduler (e.g., `/schedule every Monday at 9am: Use promptweave to run refresh.md.`).

## How it works

1. **Clarify:** `SKILL.md` checks `preferences.md` (if present) and asks up to 4 short questions only when key details are missing.
2. **Load:** It reads only the matching files (`models.md`, `prompting.md`, `playbooks.md`, `harnesses.md`, or `context-engineering.md`).
3. **Draft:** It writes the prompt with target-specific formatting and effort settings, then runs anti-slop checks.
4. **Learn and refresh:** Durable feedback updates `preferences.md` (asking before changing existing rules), keeper prompts save to `examples.md`, and `refresh.md` writes local updates to `overrides.md` (or updates tracked files directly if you maintain a fork).

## Conventions

- **AA Index:** Artificial Analysis Intelligence Index (`v5.0.2`, `0–100`, verified `2026-12-10`). `—` marks unverified fields.
- **Cost:** USD per 1M tokens (`Input / Cached / Output`).
- **Expansion rule:** Keep entries scannable (`key: value` and tables). Split a `<name>.md` file only when an entry exceeds ~50 lines.

## Contributing & License

To contribute model updates, prompting rules, or skill fixes, check out the [Contributing Guide](CONTRIBUTING.md).

Promptweave is licensed under the [MIT License](LICENSE).

## FAQ

### Why split the knowledge base into separate files?

Loading one huge guide wastes tokens and hurts instruction following. Splitting by topic lets an agent load only `models.md` to pick a model or `prompting.md` for API syntax.

### Why keep `preferences.md` separate from `SKILL.md`?

Keeping your voice and defaults in a gitignored `preferences.md` lets anyone fork or install `promptweave` without inheriting your persona.

### How does Promptweave stay current as new models release?

Run [refresh.md](refresh.md) manually or on a schedule. It checks active model lineups, Artificial Analysis scores, pricing, and prompting updates, then updates `Last verified` dates without touching your personal files.
