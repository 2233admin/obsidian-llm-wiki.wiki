# LLM Wiki Bridge — Wiki

> The official wiki for `2233admin/obsidian-llm-wiki` — an MCP server + compile pipeline that lets any LLM agent read, write, and build on an Obsidian vault.

Inspired by Andrej Karpathy's LLM Wiki concept: a personal knowledge base that compounds across sessions, readable by both humans and language models.

Repo: https://github.com/2233admin/obsidian-llm-wiki

## Pages

- **Architecture** — four layers, adapter registry, compile pipeline, scheduler
- **Design-Rationale** — headless-first, adapt-over-build, AI-Output sediment, safety gradient
- **Obsidian-Native-CLI-Comparison** — when to reach for each (coming)
- **FAQ** — common questions (coming)

## Repo-hosted docs (authoritative)

For user guides, migration notes, and release notes, read in the repo itself:

- README.md
- docs/GUIDE.md (English)
- docs/GUIDE.zh-CN.md (Simplified Chinese)
- CHANGELOG.md
- docs/ICEBOX.md -- deferred work

## Quick orientation

```
Your agent (Claude Code / Codex / OpenCode / Gemini / custom MCP client)
        |
        v MCP stdio (JSON-RPC)
        |
obsidian-llm-wiki MCP server (headless, filesystem-first)
  vault.*   query.*   compile.*   recipe.*   agent.*
        |
        v adapters (optional)
filesystem / obsidian / memU / gitnexus / vaultbrain
```

Default path: filesystem-only. No Obsidian required, no server required, no vector DB required. Everything else is opt-in.

## Quick links

- Install: `git clone https://github.com/2233admin/obsidian-llm-wiki.git && cd obsidian-llm-wiki && ./setup`
- Latest release: v2.0.0
- Issues: https://github.com/2233admin/obsidian-llm-wiki/issues
- Discussions: https://github.com/2233admin/obsidian-llm-wiki/discussions
