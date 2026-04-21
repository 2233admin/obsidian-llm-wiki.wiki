# Obsidian Native CLI Comparison

Obsidian [ships a native CLI](https://obsidian.md/cli) (opt-in via Settings → About → CLI). Binary `obsidian` exposes commands like `daily`, `search`, `create`, `tasks`, `read`, `write`, `plugin:reload`, `devtools`, `eval`, `sync`. This raises a reasonable question: **what does `obsidian-llm-wiki` MCP add that `obsidian` alone doesn't?**

Short answer: different layer, different constraints.

## When to use Obsidian native CLI

- You want to execute a **plugin command** (Templater render, Dataview query, Importer conversion, custom plugin button).
- You want **one-shot** vault ops from a shell / script — no MCP client.
- The **user is present** — Obsidian app must be running; the CLI is a thin RPC into that running process.
- You're comfortable calling plugins via `obsidian eval "app.commands.executeCommandById(...)"`.

**Example:**
```bash
obsidian daily              # create today's daily note via Templater
obsidian eval "app.commands.executeCommandById('obsidian-importer:open-modal')"
obsidian search "query"     # Obsidian's own search with fulltext + cache
```

## When to use obsidian-llm-wiki MCP

- You want an **LLM agent** to read / write / graph the vault.
- You want **headless** operation — cron job, CI, server without display.
- You want **dry-run + protected-dirs + realpath safety** baked into the transport (the native CLI has no such safety; `eval` gives the agent unrestricted JS access to the whole Obsidian API, including plugins you didn't vet).
- You want **multi-adapter search** — filesystem + memU graph + code graph + local vaultbrain semantic, weighted merge. Obsidian CLI's `search` is single-backend.
- You want **wikilink graph / orphan detection / concept extraction** — the compile pipeline. Obsidian's Graph view is visualisation only; it doesn't emit a machine-readable graph for LLMs.

**Example:**
```jsonc
// MCP call from any agent
{"method": "tools/call", "params": {
  "name": "vault.graph",
  "arguments": {"type": "both"}
}}
```

## Side-by-side

| Capability | Native CLI | obsidian-llm-wiki MCP |
|---|---|---|
| **Runs when Obsidian closed** | ❌ | ✅ |
| **Dry-run default** | ❌ | ✅ (all mutating ops) |
| **Protected dirs (`.obsidian`, `.trash`, `.git`)** | ❌ | ✅ |
| **Realpath traversal guard** | ❌ | ✅ |
| **Plugin commands (Templater / Dataview / Importer)** | ✅ | ❌ (by design — see [[Design-Rationale]] §2) |
| **Wikilink graph dump** | ❌ (viz only) | ✅ (`vault.graph`) |
| **Orphan / broken-link detection** | ❌ | ✅ (`vault.lint`) |
| **Multi-adapter weighted search** | ❌ (single backend) | ✅ (`query.unified`) |
| **Semantic search (vectors)** | ❌ | ✅ (via `memu` or `vaultbrain` adapter) |
| **Agent-authored note conventions (AI-Output sediment)** | ❌ | ✅ |
| **Persona skills (7 `vault-*`)** | ❌ | ✅ (ships in `skills/`) |
| **Compile pipeline (concept graph + link discovery)** | ❌ | ✅ (`compiler/`) |
| **Non-stdio transports** | (N/A) | stdio only currently |
| **Works from MCP-native clients (Claude Code / Codex / OpenCode / Gemini)** | via shell-out | ✅ native |

## Can I use both?

Yes. They compose. Common pattern:

1. **Obsidian-llm-wiki MCP** handles daily agent workflow — read, write AI-Output, search, graph.
2. **Native CLI** is called **from** the MCP server (via shell-out) when the agent actually needs plugin rendering — e.g. an agent composing a daily note then wanting Templater to process it.

The native CLI is a surgical instrument for plugin-dependent ops. The MCP is the everyday driver for everything else.

## Why the MCP does not absorb plugin commands

The `obsidian` adapter (opt-in) is the hook point. It connects to a running Obsidian via WebSocket (Obsidian Local REST API plugin or equivalent) and can proxy plugin commands.

We deliberately did **not** make this the default because:

1. **The "Obsidian must be running" constraint is identical** for plugin commands whether via native CLI or our adapter — same failure mode.
2. **Native CLI exists now** (opt-in feature released 2026-04), which means the plugin-command use case is covered upstream. See [[Design-Rationale]] §2 (adapt over build).
3. **Headless-first** is a hard boundary; making plugin-command proxying a core op would erode that.

If you enable the `obsidian` adapter, you get the plugin-command capability as `query.unified` contributors (weighted search with Obsidian's index) — but **not** as mutating `vault.*` ops. Write-side plugin commands go through the native CLI or user hands.

## Pragmatic recipe

```bash
# Install both
brew install obsidian  # or your platform's installer; enable CLI in Settings
git clone https://github.com/2233admin/obsidian-llm-wiki.git && cd obsidian-llm-wiki && ./setup

# Use obsidian-llm-wiki MCP for 95% of agent workflow
# (it's headless, safe, works when Obsidian is closed)

# Use `obsidian eval ...` for the 5% that genuinely needs plugin runtime
# (Templater rendering, Dataview queries, Importer conversions)
```
