# Codex -- Session Conversation Archival

The Codex subsystem archives Claude session JSONL files into permanent, searchable storage. Each archive contains the raw session data, a manifest, extracted images, and (optionally) a clean markdown transcript.

**Default archive path:** `~/.codex/`

**Environment variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_CODEX_PATH` | `~/.codex` | Root directory for all codex archives |
| `MX_USER_NAME` | git `user.name`, or `"User"` | Display name for the human speaker in transcripts |
| `MX_ASSISTANT_NAME` | `"Orchestrator"` | Display name for the assistant speaker in transcripts |

---

## Commands

- [codex save](#mx-codex-save)
- [codex list](#mx-codex-list)
- [codex read](#mx-codex-read)
- [codex search](#mx-codex-search)
- [codex migrate](#mx-codex-migrate)

---

## `mx codex save`

Archives a Claude session JSONL file to the codex. Produces an archive directory containing the raw JSONL, a `manifest.json`, extracted images, and (in clean mode) a `conversation.md` transcript.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `path` (positional) | `Option<String>` | most recent non-agent session | Path to the session JSONL file to archive |
| `--all` | bool | `false` | Archive all unarchived sessions at once |
| `--clean` | bool | `false` | Save only `conversation.md`, `manifest.json`, and images (omits raw JSONL) |
| `--include-agents` | bool | `false` | Include agent sub-sessions in the clean transcript. **Requires `--clean`** |

### Behavior

**Auto-detection.** When no `path` argument is provided (and `--all` is not set), `codex save` automatically detects and archives the most recent non-agent session. Agent sub-sessions are excluded from auto-detection so you always archive the top-level conversation.

**Clean mode.** The `--clean` flag produces a lightweight archive containing only:
- `conversation.md` -- a human-readable markdown transcript
- `manifest.json` -- archive metadata
- Extracted images

The raw JSONL file is omitted. This is useful when you want a permanent record of the conversation without the bulk of the raw session data.

**Agent inclusion.** The `--include-agents` flag folds agent sub-session transcripts into the clean markdown output. This flag requires `--clean` -- it has no effect (and is invalid) without it.

**Batch archival.** The `--all` flag iterates over all sessions that have not yet been archived and archives each one. This is useful for catching up after a period of unarchived work.

### Examples

```bash
# Archive the most recent session (auto-detected)
mx codex save

# Archive a specific session file
mx codex save /path/to/session.jsonl

# Clean archive with only the transcript and metadata
mx codex save --clean

# Clean archive including agent sub-sessions
mx codex save --clean --include-agents

# Archive everything that hasn't been archived yet
mx codex save --all
```

---

## `mx codex list`

Lists archived sessions in the codex.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `--all` | bool | `false` | Show all archives, including incremental saves |
| `--json` | bool | `false` | Output as JSON |

### Behavior

By default, `codex list` shows only primary archives. The `--all` flag includes incremental saves (re-archives of the same session at different points in time).

Each entry in the list includes a short UUID that serves as the archive ID for use with `codex read` and other commands.

### Examples

```bash
# List primary archives
mx codex list

# List everything including incremental saves
mx codex list --all

# Machine-readable output
mx codex list --json
```

---

## `mx codex read`

Reads and displays a specific archived session.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required | Archive ID (short UUID from `codex list`) |
| `--human` | bool | `false` | Display in human-readable format |
| `--agents` | bool | `false` | Include agent transcripts in output |
| `--grep` | `Option<String>` | -- | Filter output to lines matching this pattern |
| `--json` | bool | `false` | Output as JSON |
| `--clean` | bool | `false` | Read the clean markdown transcript (`conversation.md`). **Conflicts with `--human`** |

### Behavior

**`--human` vs `--clean`.** These are mutually exclusive display modes:

- `--human` renders the raw session data in a human-readable format at read time.
- `--clean` reads the pre-generated `conversation.md` file from the archive (only available if the archive was saved with `--clean`, or if `codex migrate --clean` has been run against it).

You cannot use both flags simultaneously.

**Filtering.** The `--grep` flag filters the output to lines matching a given pattern. This works with any output mode and is useful for finding specific exchanges within a long session.

### Examples

```bash
# Read an archive in its default format
mx codex read abc123

# Human-readable display
mx codex read abc123 --human

# Read the clean markdown transcript
mx codex read abc123 --clean

# Include agent sub-session transcripts
mx codex read abc123 --human --agents

# Search within an archive
mx codex read abc123 --grep "error handling"

# Machine-readable output
mx codex read abc123 --json
```

---

## `mx codex search`

Searches across all archived sessions for a given pattern.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `pattern` (positional) | String | required | The text pattern to search for |
| `--json` | bool | `false` | Output as JSON |

### Behavior

The search runs across every archive in the codex directory, not just a single session. This is useful for finding when a topic was discussed, what decisions were made across sessions, or locating a specific exchange you remember but cannot place.

### Examples

```bash
# Search all archives for a pattern
mx codex search "database migration"

# Machine-readable results
mx codex search "deployment" --json
```

---

## `mx codex migrate`

Performs maintenance operations on existing archives.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `--dry-run` | bool | `false` | Show what would be migrated without making changes |
| `--verbose` | bool | `false` | Show detailed progress during migration |
| `--clean` | bool | `false` | Generate `conversation.md` for archives that are missing it |
| `--include-agents` | bool | `false` | Include agent sub-sessions when generating clean transcripts. **Requires `--clean`** |

### Behavior

**Clean transcript generation.** The primary use of `codex migrate` is with the `--clean` flag. This scans all existing archives and generates a `conversation.md` file for any archive that does not already have one. This retroactively enables `codex read --clean` on older archives that were saved before the clean mode existed.

**`--verbose` semantics.** Note that `--verbose` on this command means "show detailed progress" (which archives are being processed, what files are being generated). This is distinct from the global `-v/--verbose` flag, which controls connection logging. The `codex migrate --verbose` flag does not have a `-v` short alias.

### Examples

```bash
# Preview what would be migrated
mx codex migrate --dry-run

# Generate clean transcripts for all archives missing them
mx codex migrate --clean

# Generate clean transcripts including agent sub-sessions
mx codex migrate --clean --include-agents

# Verbose progress output
mx codex migrate --clean --verbose
```

---

## Related Pages

- [Configuration](Configuration.md) -- Environment variables and data paths
- [Utilities](Utilities.md) -- `mx session export` for JSONL-to-markdown conversion
