# FAQ

Questions people have actually asked, or questions I expect to hear within the first few weeks of v2.0.0.

---

## Installation & setup

### Do I need Obsidian installed?
No. The MCP server runs on the filesystem only. Obsidian is an optional adapter, not a dependency. See [[Design-Rationale]] §1.

### Do I need Python?
Only if you want to run the compile pipeline (`compiler/*.py`). The MCP server alone is pure TypeScript + Node 20. The filesystem adapter + AI-Output sediment + lint + graph all work without Python.

### Do I need a Postgres / vector DB?
No. Two semantic-search adapters ship:
- `memu` — Postgres + pgvector (use if you already run Curry-style memU).
- `vaultbrain` — **pglite** (in-process SQLite-like + bge-m3 embeddings), zero external dependencies.

You can skip both and use filesystem grep only. `query.unified` degrades gracefully with `unavailable: [...]`.

### Does it work on Windows?
Yes. Tested on Windows 11 Pro + Git Bash + Node 20. One caveat: the compile pipeline calls `ripgrep`; install via `scoop install ripgrep` or equivalent.

### What happens if I set `VAULT_MIND_VAULT_PATH` **and** have a `vault-mind.yaml` in cwd?
The **env var wins.** This changed in v2.0.0 (was the other way around in v1). See [[Design-Rationale]] §6 and `CHANGELOG.md`.

---

## Using with agents

### Which MCP clients work?
Any. The server speaks stdio JSON-RPC — the MCP standard. Tested with Claude Code, Codex CLI, OpenCode, Gemini CLI. Add via:

```bash
# Claude Code
claude mcp add obsidian-llm-wiki -- node /absolute/path/to/mcp-server/dist/index.js

# generic
# point your client at the built bundle: mcp-server/bundle.js
```

### Why are all mutating ops dry-run by default?
Because LLMs hallucinate paths, and `vault.*` writes to your irreplaceable notes. Dry-run is the first layer; protected dirs and realpath guard are the other two. See [[Design-Rationale]] §5.

### How do I make an agent actually write?
Pass `dryRun: false` in the tool arguments:

```jsonc
{"name": "vault.create", "arguments": {
  "path": "04-Research/new-note.md",
  "content": "# New note\n",
  "dryRun": false
}}
```

### What are the 7 `vault-*` personas?
Skills installed under `~/.claude/skills/` (or equivalent for your MCP client):

| Persona | Verb | When to invoke |
|---|---|---|
| `vault-librarian` | **search** | "what do I know about X" |
| `vault-architect` | **structure** | "is this vault well-organized" |
| `vault-curator` | **review** | "what needs cleaning" |
| `vault-gardener` | **seed** | "bootstrap a topic" |
| `vault-historian` | **chronicle** | "what happened when" |
| `vault-janitor` | **prune** | "delete with care" |
| `vault-teacher` | **explain** | "explain this topic using my notes" |

They are prompts + tool-selection policies, not MCP operations. See [[Design-Rationale]] §7.

---

## AI-Output sediment

### Why does my AI-written note have 8 frontmatter fields?
Provenance. `generated-by`, `agent`, `parent-query`, `source-nodes`, `status`, `scope`, `quarantine-state`, and `history[]` let you audit, trust-gate, and sweep agent-authored content. Full breakdown: [[Design-Rationale]] §3.

### What does `quarantine-state` do?
`new` → `reviewed` → `promoted` → `discarded` is the trust lifecycle. New agent output is untrusted. Human review flips to `reviewed`. Promotion to canonical knowledge flips to `promoted`. The sweep (`vault.sweepAIOutput`) uses state to decide staleness and supersede.

### Why is `review-status` not in the frontmatter?
Because it rides on an **Obsidian body tag** `#user-confirmed` instead. Body tags are cheaper to search, survive merge conflicts, and don't invalidate Obsidian's metadata cache on every edit. The `vault.writeAIOutput` op's `reviewStatus: "user-confirmed"` just appends the tag.

### What's the difference between scope values?
- `project` — stays in-vault.
- `global` — relevant across projects within this vault.
- `cross-project` — promoted up to a memU graph layer if you have one.
- `host-local` — never leaves this machine (e.g. contains machine-specific paths or credentials you wouldn't sync).

### Will the sweep auto-delete my drafts?
No. `vault.sweepAIOutput` flags **candidates** — stale drafts and supersede pairs. When `dry_run: false`, it flips `status: draft → stale` in place. **It never auto-deletes, never auto-supersedes.** Promotion to `discarded` is always manual.

---

## Compile pipeline

### What does `compile.py` actually do?
Lifts raw `.md` streams into structured concept graphs. Stages:

```
raw/*.md
  ─► kb_meta.py        (frontmatter + stats)
  ─► extractor.py      (concepts + proper nouns)
  ─► concept_graph.py  (wikilink graph + tag edges)
  ─► link_discovery.py (suggested backlinks)
  ─► evaluate.py       (contradiction / staleness)
  ─► .compile/graph.json
```

Output lives in `<vault>/.compile/graph.json`. The static graph viewer (`viewer/`) renders it.

### Do I have to run the pipeline?
No. The MCP server works without ever touching the compiler. Pipeline is opt-in for users who want the Karpathy-style "compound knowledge" thesis realised.

### How often should I run it?
Depends on your write rate. Rules of thumb:
- Heavy note-taker (50+ new/edited notes per day): nightly hook.
- Normal (10-20 per day): weekly hook.
- Experimenting: run `python compiler/compile.py <vault>` on demand.

---

## Comparison & positioning

### How is this different from Obsidian's native CLI?
Different layer. Native CLI proxies into a running Obsidian app; this MCP is filesystem-first and works headless. Full side-by-side: [[Obsidian-Native-CLI-Comparison]].

### How is this different from Obsidian Local REST API?
Local REST API is the plugin transport Obsidian uses. It's the layer **below** the `obsidian` adapter. This repo ships that as one adapter among several; it is not the whole story.

### How is this different from `mcp-obsidian` (other MCP servers)?
Most MCP servers for Obsidian are thin wrappers over Local REST API — they require Obsidian to be running. This one is headless-first: the filesystem adapter is the default path, and Obsidian is opt-in. It also ships the compile pipeline, persona skills, and the AI-Output sediment convention, which are not in plain Local-REST-API bridges.

### Why "LLM Wiki Bridge" as the brand but `obsidian-llm-wiki` as the slug?
Brand and slug serve different purposes. The slug (`obsidian-llm-wiki`) is the identity key — npm scope, repo URL, clone path, `serverInfo.name`. Identity keys want stability, searchability, and predictability; we registered npm first and the slug has to stay consistent everywhere for GEO and install copy-paste. The brand ("LLM Wiki Bridge") is the conversational name — it flexes with the product's positioning without breaking every URL.

---

## Troubleshooting

### `No vault-mind.yaml found and VAULT_MIND_VAULT_PATH not set`
Either point the env var at your vault, or drop a `vault-mind.yaml` next to the server (or one directory up). Env var wins. The `setup` / `setup.ps1` script walks you through this.

### `Extension bundle not found: .../vector.tar.gz`
Pre-v2.0.0 bug — the pglite `vector.tar.gz` extension path resolved wrong because esbuild inlined the module. Fixed by externalising `@electric-sql/pglite`. Rebuild: `cd mcp-server && npm run rebuild`. If you're on v2.0.0 and still seeing this, open an issue — should not be reachable.

### Tool call returns empty results but I know the note exists
Three checks:
1. Did you point the vault at the right root? Run `vault.stat` with `path: "."` — it prints the resolved root.
2. Is the file actually `.md`? The filesystem adapter indexes `.md` extensions only.
3. Is it inside a protected dir (`.obsidian`, `.trash`, `.git`, `node_modules`)? Those are hard-blocked by design.

### My commit got rejected by lint-python CI
The compiler uses `ruff` with `line-length=120` and `per-file-ignores = { "tests/*.py" = ["E501"] }`. Run `ruff check compiler/` locally before pushing.

---

## Contributing

### Where do I open an issue?
https://github.com/2233admin/obsidian-llm-wiki/issues — use labels. For design questions, prefer Discussions: https://github.com/2233admin/obsidian-llm-wiki/discussions

### Where do I read deferred work?
[`docs/ICEBOX.md`](https://github.com/2233admin/obsidian-llm-wiki/blob/main/docs/ICEBOX.md) — 2026-04-20 persona + MCP audit (11 items open, 1 closed), bridge v2 architecture (separate repo), and P2/P3 carry-forward.

### How do I propose a new persona?
Open a Discussion. A persona = a skill file under `skills/` with a clear verb, a tool-selection policy, and one example workflow. Server changes are not required for new personas.

### How do I propose a new adapter?
Open an issue first so we can talk about the contract (capability list, weight range, failure mode). Adapters register themselves in `mcp-server/src/adapters/registry.ts` and follow the `AdapterAPI` interface.
