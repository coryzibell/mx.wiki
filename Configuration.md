# Configuration

This page is a comprehensive reference for all environment variables, data paths, and backend configuration used by the `mx` CLI.

---

## Environment Variables

There are 22 environment variables that control `mx` behavior. They are organized below by subsystem.

### Core

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_MEMORY_PATH` | `~/.crystal-tokyo` | Base directory for the knowledge/memory storage system. The SurrealDB file is stored at `<MX_MEMORY_PATH>/memory/knowledge.db.surreal` |
| `MX_CURRENT_AGENT` | (none) | Current agent identity. Required for `memory wake`, `memory add` (as fallback for `--source-agent`), and all privacy-scoped operations. Commands that need it will fail if it is unset |
| `MX_MEMORY_BACKEND` | `"surrealdb"` | Storage backend. Only `surrealdb` (or `surreal`) is supported. Setting this to any other value produces a warning. The SQLite backend has been removed |

### SurrealDB

These variables configure the SurrealDB connection. See [SurrealDB Setup](#surrealdb-setup) below for details on embedded vs. network mode.

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_SURREAL_MODE` | `"embedded"` | Connection mode: `"embedded"` (local file) or `"network"` (remote server) |
| `MX_SURREAL_URL` | `ws://localhost:8000` | Server URL for network mode. Ignored in embedded mode |
| `MX_SURREAL_USER` | `"root"` | Authentication username |
| `MX_SURREAL_PASS` | (none) | Authentication password |
| `MX_SURREAL_PASS_FILE` | (none) | Path to a file containing the password (e.g., an agenix-managed secret). Used instead of `MX_SURREAL_PASS` when set |
| `MX_SURREAL_NS` | `"memory"` | SurrealDB namespace |
| `MX_SURREAL_DB` | `"knowledge"` | SurrealDB database name |
| `MX_SURREAL_AUTH_LEVEL` | `"root"` | Authentication level (string value) |

### Codex

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_CODEX_PATH` | `~/.codex` | Root directory for session conversation archives |
| `MX_USER_NAME` | git `user.name`, or `"User"` | Display name for the human speaker in codex transcripts |
| `MX_ASSISTANT_NAME` | `"Orchestrator"` | Display name for the assistant speaker in codex transcripts |

### State Tensors

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_STATE_SCHEMA` | `"crewu"` | Default schema ID for state tensor encoding/decoding. Can also be a path to a schema file |

### GitHub Sync (App Auth)

These variables provide GitHub App authentication credentials for sync operations that require elevated access.

| Variable | Default | Description |
|----------|---------|-------------|
| `DOTMATRIX_APP_ID` | (none) | GitHub App ID |
| `DOTMATRIX_INSTALLATION_ID` | (none) | GitHub App installation ID |
| `DOTMATRIX_PRIVATE_KEY` | (none) | GitHub App private key in PEM format (the key content itself, not a file path) |

---

## Data Paths

All data paths below show their defaults and the environment variable that overrides them.

| Purpose | Default Path | Override |
|---------|-------------|----------|
| Knowledge store (SurrealDB) | `~/.crystal-tokyo/memory/knowledge.db.surreal` | `MX_MEMORY_PATH` changes the base directory |
| Codex archives | `~/.codex/` | `MX_CODEX_PATH` |
| Sync cache | `~/.matrix/cache/sync/<owner>-<repo>/` | `-o/--output` flag on `mx sync pull`, `-i/--input` flag on `mx sync push` |
| State tensor schemas | `~/.crewu/schemas/` | `MX_STATE_SCHEMA` can point to a specific file |

### Path Resolution Details

**Knowledge store.** The `MX_MEMORY_PATH` variable sets the base directory (default: `~/.crystal-tokyo`). The SurrealDB embedded database file is stored at `<base>/memory/knowledge.db.surreal`. In network mode, no local file is used.

**Sync cache.** The default cache path is derived from the repository argument. For example, `mx sync pull coryzibell/mx` caches to `~/.matrix/cache/sync/coryzibell-mx/`. The owner and repo name are joined with a hyphen.

**State schemas.** Schema files (TOML or JSON) are loaded from `~/.crewu/schemas/`. The schema ID corresponds to the filename stem (e.g., `crewu.toml` has ID `crewu`). `MX_STATE_SCHEMA` can be set to either a schema ID (resolved from the schemas directory) or a full file path.

---

## SurrealDB Setup

The knowledge/memory system is backed by SurrealDB. Two connection modes are available.

### Embedded Mode (Default)

In embedded mode, SurrealDB runs in-process using a local file for storage. No separate server process is needed.

```bash
# These are the defaults -- no configuration required for embedded mode
export MX_SURREAL_MODE="embedded"
```

The database file is created automatically at `<MX_MEMORY_PATH>/memory/knowledge.db.surreal`.

### Network Mode

Network mode connects to a remote SurrealDB server over WebSocket. This is useful for shared or centralized knowledge stores.

```bash
export MX_SURREAL_MODE="network"
export MX_SURREAL_URL="ws://localhost:8000"
export MX_SURREAL_USER="root"
export MX_SURREAL_PASS="your-password"
export MX_SURREAL_NS="memory"
export MX_SURREAL_DB="knowledge"
```

**Password from file.** For secure environments (e.g., NixOS with agenix), use `MX_SURREAL_PASS_FILE` to point to a file containing the password instead of storing it in an environment variable:

```bash
export MX_SURREAL_PASS_FILE="/run/agenix/surreal-password"
```

When `MX_SURREAL_PASS_FILE` is set, it takes precedence over `MX_SURREAL_PASS`.

### Authentication Levels

The `MX_SURREAL_AUTH_LEVEL` variable controls the authentication level used when connecting. The default is `"root"`. This is currently a free-form string value.

---

## Related Pages

- [Codex](Codex.md) -- Session archival commands and codex-specific behavior
- [State-Tensors](State-Tensors.md) -- Tensor encoding/decoding and schema system
- [GitHub-Sync](GitHub-Sync.md) -- Sync commands and GitHub App authentication
- [Utilities](Utilities.md) -- Doctor, heartbeat, conversion, and session export
