---
name: adi-memory
description: >-
  Search and manage ADI knowledge bases, fact graphs, code indexes, shared
  SQLite databases, embedding backends, and encrypted secrets via adi-mono.
  Use when storing or querying notes, facts, code symbols, SQLite tables, or
  managing project/global secrets in ADI.
compatibility: Requires the adi-mono CLI installed locally.
---

# ADI Memory, Search, Database & Secrets

Use `adi-mono <area> llm` for exact flags and schema details in each area.

## Knowledge Bases (Semantic Notes)

Scoped globally, per-project, or per-agent:

```bash
adi-mono knowledge bases
adi-mono knowledge list --help
adi-mono knowledge search "<query>"         # searches all readable bases unless --base is set
adi-mono knowledge similar <base> <id>      # notes closest to one note by stored embeddings
adi-mono knowledge pairs --min-score 0.55   # scan pairwise similarity / near-duplicates
adi-mono knowledge clusters --min-score 0.55 # semantic clusters and 2D PCA similarity map (alias: map)
adi-mono knowledge get <base> <id> --json

# Add a note via --body or stdin
cat notes.md | adi-mono knowledge add --base <base> -t "Title"
adi-mono knowledge reembed --help
```

## Facts (Plain Sentences + Staleness Graph)

```bash
adi-mono facts llm
adi-mono facts --help
```

## Code Indexer (Tree-Sitter Symbols & Semantic Search)

```bash
adi-mono indexer llm
adi-mono indexer --help
```

Use `adi-mono embeddings --help` to inspect or configure which embedding backend serves `indexer`, `knowledge`, and `facts`.

## Shared SQLite Database

Global (`~/.adi/mono/db/global.db`) and per-project SQLite databases:

```bash
adi-mono db list
adi-mono db tables                          # inspect tables, columns, and row counts
adi-mono db schema                          # read CREATE statements before querying
adi-mono db query "SELECT ..."              # read-only / RETURNING queries
adi-mono db exec "CREATE TABLE ..."         # DDL / DML statements
adi-mono db backup --help                   # take a consistent snapshot before destructive migrations
adi-mono db path                            # print raw .db path
```

## Encrypted Secrets

Secrets are encrypted at rest under `~/.adi/mono/secrets/` and scoped globally or per-project:

```bash
# List secret metadata (never prints values)
adi-mono secrets list

# Read raw decrypted value for piping into a command or variable (NEVER print to chat or logs)
TOKEN="$(adi-mono secrets read GITHUB_TOKEN)"

# Set a secret — pass VALUE positionally or via stdin (do NOT pass --value)
adi-mono secrets set MY_SECRET "secret-value"
```

Trap: `secrets get NAME` returns metadata unless `--reveal` is passed; `secrets read NAME` prints the raw value for scripting.
