# OBC - Obsidian Broken Link Checker

A standalone CLI tool for static analysis of Obsidian vaults. Part of the obsidian-llm-wiki project but can be used independently.

## Quick Start

```bash
# Install
pip install -e .

# Check broken links
obc check <vault>

# Find orphan notes
obc orphan <vault>

# Find stale notes (not updated in 90+ days)
obc stale <vault> --days 90
```

## Commands

### `obc check` - Broken Link Detection

Scans all wikilinks, embeds, and markdown links. Reports:
- Valid links (exact match, heading found, basename match)
- Broken links (target not found)
- Suggestions (fuzzy match, semantic match)

```bash
obc check D:/knowledge --format json
```

Output:
```
Found 2042 links in D:\knowledge
Summary:
  OK:       880
  Error:    585
  Warning:  577
```

### `obc orphan` - Orphan Note Detection

Finds notes with no incoming links from other notes.

```bash
obc orphan D:/knowledge
```

Output:
```
Found 23 orphan notes in D:\knowledge

  [  45d] old-note.md
  [  90d] draft-idea.md
```

### `obc stale` - Stale Note Detection

Finds notes not updated in N days.

```bash
obc stale D:/knowledge --days 90
```

Output:
```
Found 150 stale notes (>90 days)

By folder:
  04-Research: 45
  02-Archive: 30

  [ 120d] archived-research.md
  [ 110d] old-draft.md
```

### `obc plan` / `obc apply` - Fix Planning

```bash
# Generate fix plan
obc plan <vault> --out fix-plan.json

# Apply safe fixes only
obc apply --plan fix-plan.json

# Apply with review fixes (S2) + backups
obc apply --plan fix-plan.json --apply-review --backup
```

## Safety Levels

| Level | Meaning | Auto-apply |
|-------|---------|------------|
| S0 | No action needed | - |
| S1 | Safe auto-fix (case normalization) | Yes |
| S2 | Review recommended (fuzzy/semantic match) | No |
| S3 | Manual review required | No |

## Diagnostic Codes

| Code | Severity | Meaning |
|------|----------|---------|
| `OK_EXACT` | ok | Exact stem match |
| `OK_WITH_FRAGMENT` | ok | Heading or block ID found |
| `OK_UNIQUE_BY_BASENAME` | ok | Single match by filename |
| `FIXABLE_CASE_NORMALIZE` | ok | Case normalization needed |
| `BROKEN_CERTAIN` | error | Target definitely not found |
| `BROKEN_FRAGMENT_ONLY` | warning | File exists, heading missing |
| `AMBIGUOUS_TARGET` | warning | Multiple candidates match |
| `FUZZY_MATCH` | warning | Similar name found (typo) |
| `SEMANTIC_MATCH` | warning | Similar content found (TF-IDF) |

## Architecture

```
obc/
├── extract.py    # Link extraction (wikilinks, embeds, markdown)
├── index.py      # Vault index with headings/blocks
├── resolver.py   # Link resolution + diagnostic codes
├── semantic.py   # TF-IDF based semantic similarity
├── orphan.py     # Orphan note detection
├── stale.py      # Stale note detection
├── planner.py    # Fix planning and application
└── cli.py        # CLI interface
```

## Relationship to Compile Pipeline

The [[Compile-Pipeline]] includes orphan/stale detection via `evaluate.py`. OBC provides:

- **Standalone CLI** -- no MCP server needed
- **Semantic matching** -- TF-IDF based similarity (compile pipeline uses graph signals only)
- **Fix planning** -- generates actionable fix plans

Use OBC for quick CLI analysis. Use the compile pipeline when integrated with the agent workflow.

## Development

```bash
# Run tests
uv pip install pytest scikit-learn
uv run pytest tests/ -v

# Test against real vault
uv run python -m obc.cli check D:/knowledge
```
