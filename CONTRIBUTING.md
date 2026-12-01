# Contributing to promptweave

Thank you for helping out! Whether you want to fix a stale model ID, update Artificial Analysis scores, refine prompting rules, or improve `SKILL.md`, this guide walks you through how the repo is organized.

## Table of contents

- [Repo orientation](#repo-orientation)
- [Contribution guidelines](#contribution-guidelines)
- [Updating model and harness specs](#updating-model-and-harness-specs)
- [Git workflow and pull requests](#git-workflow-and-pull-requests)

## Repo orientation

| File | Purpose |
| :--- | :--- |
| `SKILL.md` | Main `promptweave` skill (clarifying questions, baseline rules, anti-slop checks, preference learning) |
| `models.md` | Proprietary + open-weight models, API IDs, AA Index scores, effort modes, context, pricing |
| `providers.md` | Public apps, subscription tiers, SDKs, endpoints, retired slugs |
| `harnesses.md` | Antigravity, Claude Code, Codex CLI, Cursor, Copilot, Windsurf defaults & quotas |
| `prompting.md` | Provider/model API params and harness repo rules (`CLAUDE.md`, `AGENTS.md`, `.mdc`) |
| `playbooks.md` | Domain playbooks (Personal, Engineering, Business, Research) & selection matrix |
| `context-engineering.md` | Context pillars, KV-prefix caching, loops, tiered sub-agents, MCP, `SKILL.md` |
| `refresh.md` | Self-refresh playbook (User Mode vs Maintainer Mode) |
| `preferences.example.md` | Template for personal voice, default models, and custom rules |

> [!WARNING]
> Do not commit personal `preferences.md`, `examples.md`, or `overrides.md` files. They are listed in `.gitignore` so personal settings stay local.

## Contribution guidelines

- **Verify, never guess:** Only add model names, API IDs, AA Index scores, context windows, prices, and deprecation dates confirmed from official docs or Artificial Analysis. Use `—` for unverified fields.
- **Keep files compact:** Use short tables and `key: value` bullets instead of long prose.
- **Follow the anti-slop rules:** Check prose edits against Section 3B of [SKILL.md](SKILL.md) (active voice, no em dashes in prose, no filler).
- **Keep `SKILL.md` generic:** Never hardcode personal voice or machine-specific paths in `SKILL.md`. Put personal examples in `preferences.example.md` only as commented placeholders.

## Updating model and harness specs

You can update specs manually or run [refresh.md](refresh.md) in **Maintainer Mode**:

1. Update the relevant markdown file(s) (`models.md`, `providers.md`, `harnesses.md`, `prompting.md`, `playbooks.md`, `context-engineering.md`).
2. Bump `Last verified: YYYY-MM-DD` in modified KB files and `README.md` (leave `SKILL.md` and `preferences.example.md` without it).
3. Check that all internal markdown links resolve and `git status` shows no personal gitignored files staged.

## Git workflow and pull requests

1. Fork the repository and create a branch from `main` (e.g., `fix/gemini-4-pricing` or `docs/add-codex-rules`).
2. Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
3. Open a pull request using the PR template with links to official docs or Artificial Analysis for any model/pricing changes.
