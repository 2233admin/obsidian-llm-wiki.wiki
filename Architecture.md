# Architecture

Four layers, each answering a different question about the vault:

| Layer | Question | Code |
|-------|----------|------|
| MCP server | "How does my agent talk to the vault?" | `mcp-server/src/index.ts` |
| Adapter registry | "Where does the answer come from?" | `mcp-server/src/adapters/` |
| Compile pipeline | "What concepts live in the raw notes?" | `compiler/*.py` |
| Agent scheduler | "When should the vault do background work?" | `compiler/scheduler.py` |

They compose. Each layer is independently usable and independently skippable. The filesystem adapter alone, with no compile pipeline and no scheduler, is a fully functional install.

## Layer 1 — MCP server

Single `stdio` JSON-RPC server that exposes **40 operations** across **5 namespaces**:

- `vault.*` (23) — filesystem CRUD + search + graph + AI-Output sediment
- `query.*` (4) — cross-adapter weighted search
- `compile.*` (4) — trigger compile pipeline
- `recipe.*` (n) — ingest connectors (Voile, Feishu, AstrBot, X/Twitter, ...)
- `agent.*` (n) — scheduler introspection

Full list with schemas: [`docs/mcp-tools-reference.md`](https://github.com/2233admin/obsidian-llm-wiki/blob/main/docs/mcp-tools-reference.md) (auto-generated from source; drift-guarded by test).

Key design properties:

1. **Headless-first.** `vault.*` never touches Obsidian runtime. Works without Obsidian open, without Obsidian installed, without a WebSocket server running. The filesystem is the source of truth.
2. **Dry-run by default.** Mutating ops (`vault.create`, `vault.modify`, `vault.delete`, `vault.rename`, `vault.mkdir`, `vault.append`, `vault.writeAIOutput`, `vault.sweepAIOutput`, `vault.enforceDiscipline`) default to `dryRun: true`. Agents must pass `dryRun: false` to actually write. Prevents a confused LLM from trashing the vault.
3. **Protected dirs.** `.obsidian`, `.trash`, `.git`, `node_modules` are hard-blocked at the transport layer (`mcp-server/src/connector/fs-transport.ts`). No tool can reach them regardless of dry-run state.
4. **Realpath traversal guard.** Every path resolves through `realpath` before the vault-root containment check. Symlink escapes fail even when the symlink target is outside the vault.

## Layer 2 — Adapter registry

Adapters are **optional** sources of search results. Each adapter answers the same question (`query(text, params) -> results`) with different backends and different latencies. `query.unified` fans out to all active adapters, weights results, and merges.

Shipped adapters:

| Adapter | Backend | Latency | Use when |
|---------|---------|---------|----------|
| `filesystem` | `ripgrep` over `.md` | <50ms | Always (default). Grep-speed fulltext. |
| `obsidian` | Obsidian metadata cache via WebSocket | ~100ms | You want Dataview / Templater / plugin-rendered content. Obsidian must be running. |
| `memu` | pgvector (Postgres) | ~200ms | Semantic recall across older sessions; long-term "do I remember X?". |
| `gitnexus` | Code graph (for repos that are partly vaults) | ~500ms | Call-chain / impact analysis on code inside the vault. |
| `vaultbrain` | pglite + bge-m3 embeddings | ~300ms | Local semantic search without Postgres. Runs in-process via pglite. |

Adapter weights are configurable via `vault-mind.yaml` (`adapter_weights:`) or env var `VAULT_MIND_ADAPTER_WEIGHTS` (JSON). An adapter failing does not block the other adapters — `query.unified` returns what it can with `unavailable: [...]` metadata.

**Why not just one adapter?** Because "search" isn't one thing. Users asking "what did I write about Kolmogorov" want semantic (→ memu / vaultbrain). Users asking for the literal string `"canonical_types"` want grep (→ filesystem). Users asking "what did I edit yesterday" want Obsidian's mtime index (→ obsidian). Weighted merge lets the client care about relevance, not adapter choice.

## Layer 3 — Compile pipeline

Raw notes in `.md` are streams of text. The compile pipeline **lifts** them into structured concepts:

```
raw/*.md  ─►  kb_meta.py (frontmatter + stats)
          ─►  extractor.py (concepts + proper nouns)
          ─►  concept_graph.py (wikilink graph + tag edges)
          ─►  link_discovery.py (suggested backlinks)
          ─►  evaluate.py (contradiction / staleness)
          ─►  compile.py (orchestrator, writes .compile/graph.json)
```

Pipeline output lives in `<vault>/.compile/graph.json`. The [graph viewer](https://github.com/2233admin/obsidian-llm-wiki/tree/main/viewer) (pure static HTML) renders it as an interactive concept graph.

Pipeline is **optional** — you can run the MCP server without ever running the compiler. It exists for the Karpathy-style "compound knowledge" thesis: raw notes rot; compiled concepts survive.

## Layer 4 — Agent scheduler

`compiler/scheduler.py` + `compiler/evaluate.py` run a state machine over the vault:

```
VaultState
  dirty_count         raw notes newer than their last compile
  dirty_topics        which topics are behind
  days_since_emerge   how long since a new concept was minted
  orphan_count        notes with no inbound wikilinks
  stale_count         notes > 90 days untouched
  contradiction_count unresolved contradictions flagged by evaluate
  scheduler_state     IDLE / COMPILING / EMERGING / CHALLENGING
  mode                day (read-mostly) / night (compile-heavy)
```

`evaluate_actions(state, settings)` returns a priority-sorted action list (`compile`, `emerge`, `reconcile`, `prune`, `challenge`). The scheduler picks the top action and dispatches; actions are idempotent and deterministic for a given state.

Day mode is read-mostly (no compile), night mode runs the heavy actions. The default hooks (`hooks/vault-morning.sh`, `vault-nightly.sh`, `vault-weekly.sh`) are shell wrappers that spawn headless Claude to execute the action list.

## What ties it together

The compile pipeline and scheduler are "batch side". The MCP server is "interactive side". They share only the vault filesystem — no IPC, no shared memory, no message queue. The filesystem is the API.

This is deliberate. See [[Design-Rationale]] for the discussion of why the pipeline is out-of-process and why adapters are opt-in.
