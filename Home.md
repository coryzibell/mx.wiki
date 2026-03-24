# mx

A Swiss army knife for Claude Code and multi-agent toolkits.

**mx** is a Rust CLI providing encoded git operations, a SurrealDB-backed knowledge graph, session archival, GitHub sync, and emotional state tensors. Designed for use with Claude Code, but works with any multi-agent workflow that needs persistent memory, encoded commits, or session management.

**Version:** 0.1.89

---

## Subsystems

| Subsystem | Description | Wiki Page |
|-----------|-------------|-----------|
| Git Operations | Encoded commits, decoded log, PR merge | [Git-Operations](Git-Operations) |
| Memory System | Knowledge CRUD, search, wake rituals, resonance, embeddings | [Memory-System](Memory-System) |
| Codex | Session conversation archival and retrieval | [Codex](Codex) |
| GitHub Sync | Pull/push issues and discussions as YAML, label sync, wiki sync | [GitHub-Sync](GitHub-Sync) |
| State Tensors | Encode and decode multi-dimensional emotional state | [State-Tensors](State-Tensors) |
| Configuration | Environment variables, SurrealDB, data paths | [Configuration](Configuration) |
| Utilities | Format conversion, environment doctor, heartbeat | [Utilities](Utilities) |

---

## Command Reference

### Top-Level Commands

| Command | Description | Notes |
|---------|-------------|-------|
| `mx memory` | Knowledge base operations (CRUD, search, wake, metadata) | [Memory-System](Memory-System) |
| `mx commit` | Create an encoded git commit | [Git-Operations](Git-Operations) |
| `mx log` | Decoded git log (renders encoded commits as human-readable text) | [Git-Operations](Git-Operations) |
| `mx pr` | Pull request operations (merge) | [Git-Operations](Git-Operations) |
| `mx sync` | GitHub sync (pull/push issues, discussions, labels) | [GitHub-Sync](GitHub-Sync) |
| `mx github` | GitHub operations (cleanup, commenting) | [GitHub-Sync](GitHub-Sync) |
| `mx wiki` | Wiki sync operations | [GitHub-Sync](GitHub-Sync) |
| `mx session` | Session JSONL export to markdown | [Utilities](Utilities) |
| `mx codex` | Session conversation archival | [Codex](Codex) |
| `mx convert` | Conversion utilities (Markdown/YAML) | [Utilities](Utilities) |
| `mx doctor` | Environment health check | [Utilities](Utilities) |
| `mx heartbeat` | Heartbeat co-regulation | [Utilities](Utilities) |
| `mx state` | Emotional state tensor operations | [State-Tensors](State-Tensors) |

There are also hidden deprecated commands (`encode-commit`, `state legacy-encode`, `state parse`) that remain callable but should not be used in new workflows. See [Git-Operations](Git-Operations) for the `encode-commit` deprecation path.

### Global Flags

| Flag | Description |
|------|-------------|
| `-v, --verbose` | Enable verbose output (show database connection logs) |
| `--version` | Print version and exit |
| `--help` | Print help and exit |

Note: Some subcommands define their own `--verbose` flag with different semantics (e.g., showing similarity scores or migration progress). These subcommand-level flags do not use the `-v` short alias.

---

## Configuration

### Data Paths

| Path | Default | Override | Purpose |
|------|---------|----------|---------|
| Knowledge store | `~/.crystal-tokyo/memory/knowledge.db.surreal` | `MX_MEMORY_PATH` (changes base directory) | SurrealDB embedded database |
| Codex archives | `~/.codex/` | `MX_CODEX_PATH` | Archived session transcripts |
| Sync cache | `~/.matrix/cache/sync/<owner>-<repo>/` | -- | GitHub sync working directory |
| State schemas | `~/.crewu/schemas/` | `MX_STATE_SCHEMA` | Tensor schema definitions |

### Core Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_MEMORY_PATH` | `~/.crystal-tokyo` | Base directory for memory storage |
| `MX_CURRENT_AGENT` | (none) | Current agent identity. Required for wake, add, and privacy-scoped operations |
| `MX_MEMORY_BACKEND` | `surrealdb` | Database backend. Only `surrealdb` is supported |
| `MX_CODEX_PATH` | `~/.codex` | Codex archive directory |
| `MX_USER_NAME` | git `user.name` or `"User"` | User display name in codex transcripts |
| `MX_ASSISTANT_NAME` | `"Orchestrator"` | Assistant display name in codex transcripts |
| `MX_STATE_SCHEMA` | `crewu` | Default state tensor schema ID |

### SurrealDB Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_SURREAL_MODE` | `embedded` | `embedded` or `network` |
| `MX_SURREAL_URL` | `ws://localhost:8000` | Network mode connection URL |
| `MX_SURREAL_USER` | `root` | Authentication username |
| `MX_SURREAL_PASS` | (none) | Authentication password |
| `MX_SURREAL_PASS_FILE` | (none) | Path to file containing password |
| `MX_SURREAL_NS` | `memory` | SurrealDB namespace |
| `MX_SURREAL_DB` | `knowledge` | SurrealDB database name |
| `MX_SURREAL_AUTH_LEVEL` | `root` | Authentication level |

### GitHub App Authentication

| Variable | Description |
|----------|-------------|
| `DOTMATRIX_APP_ID` | GitHub App ID |
| `DOTMATRIX_INSTALLATION_ID` | GitHub App installation ID |
| `DOTMATRIX_PRIVATE_KEY` | GitHub App private key (PEM content) |

---

## Quick Navigation

- [Git Operations](Git-Operations) -- `mx commit`, `mx log`, `mx pr merge`, encoded commits
- [Memory System](Memory-System) -- `mx memory` and all subcommands
- [Codex](Codex) -- `mx codex save`, `mx codex list`, `mx codex read`, session archival
- [GitHub Sync](GitHub-Sync) -- `mx sync`, `mx github`, `mx wiki sync`
- [State Tensors](State-Tensors) -- `mx state encode`, `mx state decode`, schemas
- [Configuration](Configuration) -- All environment variables, data paths, SurrealDB setup
- [Utilities](Utilities) -- `mx convert`, `mx doctor`, `mx heartbeat`, `mx session export`
