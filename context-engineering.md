# Context, Loop & Agent Engineering (Beyond Prompting)

Production architecture patterns for multi-turn agents: context windows, prompt caching, loops, sub-agents, MCP, and `SKILL.md`.

Last verified: 2026-12-10

## 1. Context Engineering (The 4 Pillars)
Dumping everything into a 1M-token window causes **context rot** (attention degradation), latency spikes, and high cost. Manage context via four operations:
1. **Write:** Persist intermediate state in external scratchpads/files instead of keeping everything in chat history.
2. **Select:** Pull data just-in-time via targeted file reads, grep, hybrid RAG, or MCP resources (**Progressive Disclosure**: index/metadata first, raw content on demand).
3. **Compress (Compaction):** Trigger compression only when hitting window/cost thresholds, not every turn. Truncate/offload large tool outputs (JSON/logs) to scratchpads before they enter history.
4. **Isolate:** Run noisy sub-tasks in isolated sub-agent contexts so errors/logs don't pollute the main coordinator.

### Prompt Caching (Economic Backbone)
- Agentic loops often hit **100:1 input-to-output token ratios**; KV-prefix caching cuts input cost up to ~90% and lowers TTFT.
- **Immutable Prefix Rule:** Keep system prompts, `AGENTS.md`/`CLAUDE.md`, and tool definitions static at **Token 0**. Never inject per-turn memory/timestamps at the top or middle of history; append dynamic state only at the **tail** (or external files) so the prefix cache stays warm.

---

## 2. Loop Engineering
- **Closed-Loop Verification (`Test-Reflect-Retry`):** Never trust first-pass output. Every edit/generation loop must run a deterministic verifier (test suite, linter, typechecker, schema validator) and feed failures back to fix.
- **Stateless Task Isolation:** Use ephemeral Git worktrees or fresh sub-agent contexts per independent task to prevent context clutter.
- **Bounded Execution:** Cap retries and require typed handoff payloads between stages rather than open-ended prose.

---

## 3. Orchestration & Sub-Agent Topologies
Avoid the **Naive Monolithic Agent** (one prompt with search + write + DB access). Use a **Tiered Topology**:
- **Reader / Triage Agent:** Processes untrusted external input (web pages, emails, tickets). *Constraint:* zero write access and zero internal MCP tools (contains prompt-injection blast radius).
- **Orchestrator:** Owns the task graph, splits work, and passes typed handoffs to workers.
- **Resolver / Writer Agent:** Executes code/file/API mutations. *Constraint:* isolated from raw untrusted external text.

---

## 4. MCP (Model Context Protocol)
- **Centralize config:** Define servers once in a shared config (e.g., `.mcp.json`) for easier auditing and credential rotation.
- **Skills over MCP:** Pair MCP servers with `SKILL.md` guides so agents learn idiomatic queries and guardrails on first connect.
- **Least privilege at transport layer:** Enforce read-only DB/API scopes in the MCP server itself; never rely solely on prompt rules to block destructive calls.

---

## 5. Agent Skills (`SKILL.md` / `agentskills.io`)
Skills (standardized alongside `AGENTS.md` under the Linux Foundation's Agentic AI Foundation) use **progressive disclosure**: only `name` + `description` load at startup; the full body and assets load only when triggered (or dynamically via MCP).
- **Folder layout:** `SKILL.md` (required) + optional `scripts/` (deterministic scripts), `references/` (on-demand docs/schemas), `assets/` (templates), or flat sibling `.md` files for standalone KB repos.
- **Frontmatter precision:** Keep `name` ≤64 chars (lowercase, digits, hyphens) and `description` ≤1024 chars, specific enough that the orchestrator can route solely on it.
- **Procedural, not conversational:** Write deterministic checklists/decision trees.
- **Offload mechanical work to `scripts/`:** Run bundled Python/shell scripts for linting, validation, or formatting instead of having the LLM reinvent them.
