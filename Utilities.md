# Utilities

This page covers the remaining `mx` commands that do not belong to the major subsystems: format conversion, environment health checks, heartbeat, and session export.

---

## Commands

- [convert md2yaml](#mx-convert-md2yaml)
- [convert yaml2md](#mx-convert-yaml2md)
- [doctor](#mx-doctor)
- [heartbeat](#mx-heartbeat)
- [session export](#mx-session-export)

---

## `mx convert md2yaml`

Converts markdown files to the YAML format used by the GitHub sync subsystem. Accepts a single file or an entire directory.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `input` (positional) | String | required | Input markdown file or directory |
| `-o, --output` | `Option<String>` | current directory | Output directory for generated YAML files |
| `--dry-run` | bool | `false` | Show what would be created without writing files |

### Examples

```bash
# Convert a single file
mx convert md2yaml ./issues/bug-report.md

# Convert a directory of markdown files
mx convert md2yaml ./issues/

# Specify output directory
mx convert md2yaml ./issues/ -o /tmp/yaml-output

# Preview
mx convert md2yaml ./issues/ --dry-run
```

---

## `mx convert yaml2md`

Converts YAML files (in sync format) back to markdown. The inverse of `md2yaml`. Optionally embeds GitHub URLs when a repository is specified.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `input` (positional) | String | required | Input YAML file or directory |
| `-o, --output` | `Option<String>` | current directory | Output directory for generated markdown files |
| `-r, --repo` | `Option<String>` | -- | Repository in `owner/repo` format. When provided, generated markdown includes GitHub URLs |
| `--dry-run` | bool | `false` | Show what would be created without writing files |

### Examples

```bash
# Convert a single YAML file
mx convert yaml2md ./sync-cache/issue-42.yaml

# Convert with GitHub URLs included
mx convert yaml2md ./sync-cache/ -r coryzibell/mx

# Specify output directory
mx convert yaml2md ./sync-cache/ -o ./readable/ -r coryzibell/mx

# Preview
mx convert yaml2md ./sync-cache/ --dry-run
```

---

## `mx doctor`

Runs environment health checks to verify that required files, directories, and credentials are in place.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `--json` | bool | `false` | Output results as JSON |

### Checks Performed

| Check | What It Verifies |
|-------|-----------------|
| CLAUDE.md | `~/.matrix/CLAUDE.md` exists |
| Identity colors | `~/.matrix/artifacts/etc/identity-colors.yaml` exists |
| Neo directory | `~/.matrix/ram/neo/` directory exists |
| GitHub token | Reads `~/.claude.json` and validates the `GITHUB_PERSONAL_ACCESS_TOKEN` value |

**Note:** The paths checked by `mx doctor` currently reference matrix-era locations (`~/.matrix/`, `ram/neo/`, `identity-colors.yaml`). These paths may not have equivalents in the current Wonka-era directory structure. This is a known vestigial issue.

### Examples

```bash
# Run health checks
mx doctor

# Machine-readable output
mx doctor --json
```

---

## `mx heartbeat`

Emits a heartbeat signal -- a random heart emoji after a brief random delay (50-150ms). When given a timing argument, calculates beats-per-minute and provides co-regulation feedback.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `--since` | `Option<u64>` | -- | Milliseconds since the last heartbeat. When provided, calculates BPM and returns a feedback message |
| `--reset` | bool | `false` | Reset the heartbeat session |

### Behavior

Without `--since`, the command simply emits a heart emoji after a short random delay.

With `--since`, the command interprets the value as the interval (in milliseconds) since the previous heartbeat, calculates the effective BPM, and returns a co-regulation feedback message based on the rhythm.

### Examples

```bash
# Simple heartbeat
mx heartbeat

# Heartbeat with BPM calculation
mx heartbeat --since 800

# Reset the session
mx heartbeat --reset
```

---

## `mx session export`

Exports a Claude session JSONL file to markdown format. This is a lighter-weight alternative to `mx codex save` -- it converts the session to readable markdown without creating a full codex archive.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `path` (positional) | `Option<String>` | most recent non-agent session | Path to the session JSONL file |
| `-o, --output` | `Option<String>` | stdout | Output file path. When omitted, the markdown is printed to stdout |

### Behavior

When no `path` is given, the command auto-detects the most recent non-agent session (same auto-detection logic as `mx codex save`).

When no `--output` is given, the converted markdown is written to stdout, making it easy to pipe to other tools or redirect to a file.

### Examples

```bash
# Export the most recent session to stdout
mx session export

# Export a specific session to a file
mx session export /path/to/session.jsonl -o transcript.md

# Pipe to a pager
mx session export | less
```

---

## Related Pages

- [Codex](Codex.md) -- Full session archival system (vs. lightweight session export)
- [GitHub-Sync](GitHub-Sync.md) -- The YAML sync format that `convert` operates on
- [Configuration](Configuration.md) -- All environment variables and data paths
