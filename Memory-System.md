# Memory System

The mx memory system is a SurrealDB-backed knowledge base for storing, searching, and surfacing entries across agents and sessions. It supports keyword and semantic search, wake rituals for session bootstrapping, resonance tracking, privacy controls, and a rich metadata graph of categories, tags, agents, projects, relationships, and applicability contexts.

**Database:** SurrealDB (embedded by default, network mode optional).
**Default path:** `~/.crystal-tokyo/memory/knowledge.db.surreal` (override with `MX_MEMORY_PATH`).

---

## Table of Contents

1. [Categories](#categories)
2. [Core CRUD](#core-crud) -- add, show, update, edit, append, prepend, delete
3. [Search](#search) -- keyword and semantic
4. [List](#list) -- filtered listing
5. [Wake System](#wake-system) -- wake, rituals, engage mode
6. [Recent Entries](#recent-entries)
7. [Reinforce (Resonance)](#reinforce-resonance)
8. [Session-Linked Queries](#session-linked-queries) -- for-session, fact-session
9. [Metadata Management](#metadata-management) -- categories, tags, agents, projects, sessions, applicability, relationships, source-types, entry-types, session-types, relationship-types, content-types
10. [Utilities](#utilities) -- stats, rebuild, import, export, embed, auto-anchor, migrate
11. [Visibility and Privacy](#visibility-and-privacy)
12. [Shared EntryFilter Flags](#shared-entryfilter-flags)
13. [Environment Variables](#environment-variables)

---

## Categories

Every memory entry belongs to a category. Categories are **customizable per-deployment** -- each mx instance can define its own set via `mx memory categories add` and `mx memory categories remove`.

The schema seeds 8 default categories on first initialization:

| Category | Purpose |
|----------|---------|
| `pattern` | Reusable patterns |
| `technique` | Techniques and approaches |
| `insight` | Learnings and insights |
| `gotcha` | Pitfalls and things that went wrong |
| `decision` | Decisions and rulings |
| `reference` | Reference material |
| `session` | Session logs |
| `bloom` | Active threads and ongoing work |

Deployments may replace these defaults entirely. For example, one deployment uses `recipe`, `method`, `discovery`, `pipe-dream`, `decree`, `ingredient`, `shift`, and `conveyor` instead.

**Always run `mx memory categories list` to see the categories available in your connected instance.** Category names are validated against the database -- using a category that does not exist in your instance will produce an error.

---

## Core CRUD

### mx memory add

Create a new knowledge entry.

```
mx memory add [OPTIONS]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--category` | String | required (unless `--type`) | Entry category (see [Categories](#categories)) |
| `-t, --title` | String | required (unless `--type`) | Entry title |
| `--content` | String | -- | Content body inline. Conflicts with `--file` |
| `-f, --file` (alias: `--content-file`) | String | -- | Read content from file. Conflicts with `--content` |
| `--tags` | String | -- | Comma-separated tags |
| `-a, --applicability` | String | -- | Applicability contexts (comma-separated) |
| `-p, --project` | String | -- | Source project ID |
| `--source-agent` | String | `MX_CURRENT_AGENT` | Source agent ID |
| `--source-type` | String | `"manual"` | Source type |
| `--entry-type` | String | `"primary"` | Entry type |
| `--session-id` | String | -- | Session ID to link |
| `--ephemeral` | bool | `false` | Mark as ephemeral |
| `-d, --domain` | String | -- | Domain/subdomain path |
| `--content-type` | String | `"text"` | Content type |
| `--private` | bool | `false` | Mark as private (shorthand for `--visibility private`) |
| `--visibility` | String | -- | Set visibility: `public` or `private` |
| `--owner` | String | -- | Explicit owner |
| `--resonance` | i32 | -- | Resonance level |
| `--resonance-type` | String | -- | Resonance type |
| `--wake-phrase` | String | -- | Single wake phrase |
| `--wake-phrases` | String | -- | Multiple wake phrases (comma-separated) |
| `--wake-order` | i32 | -- | Custom wake order |
| `--anchors` | String | -- | Anchors (comma-separated bloom IDs) |
| `--type` | String | -- | Fact type for ephemeral knowledge. Routes to category automatically |
| `--session` | String | -- | Session to link via EXTRACTED_FROM (requires `--type`) |
| `--thread-id` | String | -- | Thread ID for thread_closed (requires `--type`) |
| `--json` | bool | `false` | Output as JSON |

If `--source-agent` is not provided, `MX_CURRENT_AGENT` is used as a fallback. At least one of the two must be set.

#### Examples

```bash
# Add a pattern
mx memory add \
  --category pattern \
  --title "SurrealDB batch upsert pattern" \
  --content "Use INSERT ... ON DUPLICATE KEY UPDATE for idempotent batch writes." \
  --tags "surrealdb,patterns,database" \
  --source-agent inkwell

# Add an insight from a file
mx memory add \
  --category insight \
  --title "fastembed model loading is slow on first call" \
  -f /tmp/findings.md \
  --tags "performance,embeddings"

# Add a private gotcha
mx memory add \
  --category gotcha \
  --title "Do not trust default timeout on network SurrealDB" \
  --content "Network mode with default timeout causes silent drops under load." \
  --private
```

---

### mx memory show

Display a single knowledge entry. Activates the entry (updates `last_activated`, increments `activation_count`).

```
mx memory show <ID> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required | Entry ID (accepts `kn-abc` or `abc`, normalizes to `kn-abc`) |
| `--json` | bool | `false` | Output as JSON |
| `--content-only` | bool | `false` | Output only the body content (for piping) |

#### Examples

```bash
# Show an entry
mx memory show kn-a1b2c3

# Short ID also works
mx memory show a1b2c3

# Pipe content to another tool
mx memory show kn-a1b2c3 --content-only | wc -w
```

---

### mx memory update

Modify an existing knowledge entry. Supports full replacement, append, prepend, find/replace, and metadata changes.

```
mx memory update <ID> [OPTIONS]
```

#### Content Modification Flags

These flags are mutually exclusive with each other:

| Flag | Type | Description |
|------|------|-------------|
| `--content` | String | Replace content entirely (inline) |
| `-f, --file` | String | Replace content entirely (from file) |
| `--append-content` | String | Append text to end of content |
| `--append-file` | String | Append text from file to end of content |
| `--prepend-content` | String | Prepend text to start of content |
| `--prepend-file` | String | Prepend text from file to start of content |
| `--find` | String | Find text (requires `--replace`) |

#### Find/Replace Flags

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--find` | String | -- | Text to search for |
| `--replace` | String | -- | Replacement text. Required when `--find` is used |
| `--replace-all` | bool | `false` | Replace all occurrences (default: first only) |
| `--nth` | usize | -- | Replace only the Nth occurrence (1-indexed) |

#### Metadata Flags

| Flag | Type | Description |
|------|------|-------------|
| `-t, --title` | String | Update title |
| `--category` | String | Update category |
| `--tags` | String | Replace all tags |
| `--add-tag` | String | Add a single tag |
| `--remove-tag` | String | Remove a specific tag |
| `-a, --applicability` | String | Update applicability |
| `--content-type` | String | Update content type |
| `--resonance` | i32 | Update resonance level |
| `--resonance-type` | String | Update resonance type |
| `--anchors` | String | Replace all anchors |
| `--add-anchor` | String | Add a single anchor |
| `--remove-anchor` | String | Remove a specific anchor |
| `--wake-phrase` | String | Update wake phrase |
| `--wake-phrases` | String | Replace all wake phrases |
| `--add-wake-phrase` | String | Add a single wake phrase |
| `--remove-wake-phrase` | String | Remove a specific wake phrase |
| `--wake-order` | String | Update wake order (use `"-"` to clear) |
| `--private` | bool | Mark as private |
| `--visibility` | String | Change visibility (`public` or `private`) |
| `--owner` | String | Update owner |
| `--force` | bool | Force dangerous visibility changes |
| `--json` | bool | Output as JSON |

#### Examples

```bash
# Replace content entirely
mx memory update kn-a1b2c3 --content "Updated content here"

# Append a note
mx memory update kn-a1b2c3 --append-content "\n\nUpdate 2026-03-23: confirmed on latest version."

# Find and replace first occurrence
mx memory update kn-a1b2c3 --find "old pattern" --replace "new pattern"

# Find and replace all occurrences
mx memory update kn-a1b2c3 --find "foo" --replace "bar" --replace-all

# Add a tag
mx memory update kn-a1b2c3 --add-tag "verified"

# Change category
mx memory update kn-a1b2c3 --category technique
```

---

### mx memory edit

Shortcut for `update <id> --find ... --replace ...`.

```
mx memory edit <ID> --find <TEXT> --replace <TEXT> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required | Entry ID |
| `--find` (alias: `--old`) | String | required | Text to find |
| `--replace` (alias: `--new`) | String | required | Replacement text |
| `--replace-all` | bool | `false` | Replace all occurrences |
| `--nth` | usize | -- | Replace Nth occurrence (1-indexed) |
| `--json` | bool | `false` | Output as JSON |

#### Example

```bash
mx memory edit kn-a1b2c3 --old "SQLite" --new "SurrealDB" --replace-all
```

---

### mx memory append

Shortcut for `update <id> --append-content ...`.

```
mx memory append <ID> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required | Entry ID |
| `--content` | String | -- | Content to append. Omit to read from stdin |
| `-f, --file` (alias: `--content-file`) | String | -- | Read content from file |
| `--json` | bool | `false` | Output as JSON |

---

### mx memory prepend

Shortcut for `update <id> --prepend-content ...`. Same flags as `append`, but inserts content at the start.

```
mx memory prepend <ID> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required | Entry ID |
| `--content` | String | -- | Content to prepend. Omit to read from stdin |
| `-f, --file` (alias: `--content-file`) | String | -- | Read content from file |
| `--json` | bool | `false` | Output as JSON |

---

### mx memory delete

Delete a knowledge entry.

```
mx memory delete <ID> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required | Entry ID to delete |
| `--json` | bool | `false` | Output as JSON |

---

## Search

### mx memory search

Search the knowledge base by keyword or semantic similarity.

```
mx memory search <QUERY> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `query` (positional) | String | required | Search query |
| `--semantic` | bool | `false` | Use semantic (vector) search instead of keyword |
| + [EntryFilter flags](#shared-entryfilter-flags) | | | See shared filter table below |

**Keyword search** (default) matches against entry titles and content.

**Semantic search** (`--semantic`) uses fastembed to generate a query embedding and performs cosine similarity against stored entry embeddings. Entries must have been embedded first (see `mx memory embed`). When `--tags` is set, semantic search over-fetches 5x results for better tag-filtered coverage.

Searching does not activate entries (viewing via `show` does).

#### Examples

```bash
# Keyword search
mx memory search "surrealdb migration"

# Semantic search
mx memory search "how to handle authentication" --semantic

# Keyword search filtered to a category
mx memory search "timeout" -c pattern

# Search with minimum resonance
mx memory search "deployment" --min-resonance 5
```

---

## List

### mx memory list

List knowledge entries with optional filters.

```
mx memory list [OPTIONS]
```

Uses [EntryFilter flags](#shared-entryfilter-flags) exclusively. If no `--category` is specified, entries from all categories are listed. Category names are validated against the database.

#### Examples

```bash
# List all entries
mx memory list

# List patterns only
mx memory list -c pattern

# List entries with wake phrases, as JSON
mx memory list --has-wake-phrase --json

# List entries missing anchors in the insight category
mx memory list -c insight --missing-anchors

# List your private entries
mx memory list --mine
```

---

## Wake System

The wake system surfaces important memories at session start. It is designed for agent bootstrapping: loading foundational knowledge, recent context, and bridge entries that connect them.

All wake commands require `MX_CURRENT_AGENT` to be set.

### mx memory wake

Run the wake cascade and surface relevant memories.

```
mx memory wake [OPTIONS]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-l, --limit` | usize | `20` | Number of blooms to return |
| `--min-resonance` | i32 | -- | Minimum resonance threshold (overrides `--limit`) |
| `-d, --days` | i64 | `7` | Include memories activated in last N days |
| `--json` | bool | `false` | Output as JSON |
| `--ritual` | bool | `false` | Output as bash ritual script |
| `--index` | bool | `false` | Output as compact markdown index |
| `--no-activate` | bool | `false` | Do not update activation counts |
| `-e, --engage` | bool | `false` | Interactive engage mode |
| `-s, --set-missing` | bool | `false` | Prompt to set missing wake phrases. Requires `--engage` |
| `--begin` | bool | `false` | Start token-based wake ritual |
| `--bloom-id` | String | -- | Bloom ID for `--respond` or `--skip` |
| `--respond` | String | -- | Submit wake phrase response for a bloom |
| `--skip` | bool | `false` | Skip a bloom in the ritual |
| `--session` | String | -- | Session token for chained ritual steps |

#### Wake Cascade

The wake command runs a 3-layer cascade:

1. **Core** -- Foundational entries with resonance 8 or higher
2. **Recent** -- Entries activated in the last N days (controlled by `--days`)
3. **Bridges** -- Entries anchored to core or recent entries, with resonance 5 or higher

Wake increments `activation_count` but does not reset `last_activated`, preventing feedback loops where waking an entry causes it to appear as "recent."

#### Output Modes

- **Default:** Human-readable list of surfaced blooms
- **`--json`:** JSON array of bloom objects
- **`--ritual`:** Bash script for automated ritual execution
- **`--index`:** Compact markdown index for quick reference

#### Wake Rituals

Token-based wake rituals provide a structured, multi-step bootstrapping flow:

```bash
# Start a ritual (returns a session token and first bloom)
mx memory wake --begin

# Respond to a bloom with its wake phrase
mx memory wake --bloom-id kn-abc123 --respond "the wake phrase" --session <token>

# Skip a bloom
mx memory wake --bloom-id kn-abc123 --skip --session <token>
```

Ritual sessions are HMAC-signed tokens that chain multiple bloom interactions into a single coherent wake sequence.

#### Engage Mode

Interactive mode for working through wake blooms one at a time:

```bash
# Enter engage mode
mx memory wake --engage

# Engage mode with prompts to set missing wake phrases
mx memory wake --engage --set-missing
```

---

## Recent Entries

### mx memory recent

Show recently activated or created entries.

```
mx memory recent [OPTIONS]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--days` | i32 | `10` | Days to look back |
| `--json` | bool | `false` | Output as JSON |
| `--resonance-type` | String | -- | Filter by resonance type |
| `--all-types` | bool | `false` | Surface all resonance types (not just ephemeral) |
| `--sort` | String | `chronological` | Sort order: `chronological` or `resonance` |
| `--limit` | usize | `100` | Maximum results |

When `--resonance-type` is set, `--all-types` is automatically enabled.

#### Examples

```bash
# Recent entries from last 10 days
mx memory recent

# Last 30 days, sorted by resonance
mx memory recent --days 30 --sort resonance

# Recent entries as JSON, limited to 20
mx memory recent --json --limit 20
```

---

## Reinforce (Resonance)

### mx memory reinforce

Increment the resonance level of an entry. Resonance indicates how important or frequently referenced an entry is.

```
mx memory reinforce <ID> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required | Entry ID |
| `--amount` | i32 | `1` | Resonance increment |
| `--cap` | i32 | `10` | Maximum resonance cap |
| `--json` | bool | `false` | Output as JSON |

#### Example

```bash
# Reinforce an entry by 1 (default)
mx memory reinforce kn-a1b2c3

# Reinforce by 3, with a cap of 15
mx memory reinforce kn-a1b2c3 --amount 3 --cap 15
```

---

## Session-Linked Queries

### mx memory for-session

Show all entries linked to a specific session.

```
mx memory for-session <SESSION_ID> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `session_id` (positional) | String | required | Session ID |
| `--json` | bool | `false` | Output as JSON |

### mx memory fact-session

Show session details for a specific fact entry.

```
mx memory fact-session <FACT_ID> [OPTIONS]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `fact_id` (positional) | String | required | Fact ID |
| `--json` | bool | `false` | Output as JSON |

---

## Metadata Management

These subcommands manage the metadata graph that structures the knowledge base.

### mx memory categories

```bash
mx memory categories list [--json]          # List all categories
mx memory categories add <id> <description> # Add a new category
mx memory categories remove <id>            # Remove a category (only if unused)
```

### mx memory tags

```bash
mx memory tags list [--category <name>] [--json]  # List all tags, optionally filtered by category
```

### mx memory agents

```bash
mx memory agents list [--json]                              # List all agents
mx memory agents add <id> [-d <description>] [-D <domain>]  # Add a new agent
mx memory agents show <id>                                  # Show agent details
mx memory agents seed [-p <path>]                           # Seed agents from markdown files with YAML frontmatter
```

The `seed` command defaults to reading from `~/.matrix/agents/`.

### mx memory projects

```bash
mx memory projects list [--json]                                                    # List all projects
mx memory projects add --id <id> --name <name> --path <path> [--repo-url <url>] [--description <desc>]  # Add a project
```

### mx memory sessions

```bash
mx memory sessions list [--project <id>] [--json]   # List sessions
mx memory sessions create --session-type <type> --project <id>  # Create a new session
mx memory sessions close --id <id>                   # Close a session
```

### mx memory applicability

```bash
mx memory applicability list                                   # List all applicability types
mx memory applicability add --id <id> --description <desc> --scope <scope>  # Add a type
```

### mx memory relationships

```bash
mx memory relationships list <id> [--json]              # List relationships for an entry
mx memory relationships add --from <id> --to <id> --type <type>  # Add a relationship
mx memory relationships delete <id>                     # Delete a relationship
```

### mx memory source-types

```bash
mx memory source-types list [--json]    # List all source types
```

### mx memory entry-types

```bash
mx memory entry-types list [--json]     # List all entry types
```

### mx memory session-types

```bash
mx memory session-types list [--json]   # List all session types
```

### mx memory relationship-types

```bash
mx memory relationship-types list [--json]  # List all relationship types
```

### mx memory content-types

```bash
mx memory content-types list [--json]   # List all content types
```

---

## Utilities

### mx memory stats

Display statistics about the knowledge base.

```
mx memory stats [--json]
```

### mx memory rebuild

Rebuild the index from memory markdown files in the `MX_MEMORY_PATH/memory/` directory. Takes no arguments.

```
mx memory rebuild
```

### mx memory import

Import entries from a JSONL file.

```
mx memory import [PATH]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `path` (positional) | String | `<MX_MEMORY_PATH>/memory/index.jsonl` | Path to JSONL file |

### mx memory export

Export the knowledge base in various formats.

```
mx memory export [OPTIONS]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-f, --format` | String | `"md"` | Output format: `md`, `jsonl`, `csv` |
| `-o, --output` | String | `./memory-export` (for md), stdout (for jsonl/csv) | Output path |

#### Examples

```bash
# Export as markdown files to a directory
mx memory export -f md -o /tmp/memory-docs

# Export as JSONL to stdout
mx memory export -f jsonl

# Export as CSV to a file
mx memory export -f csv -o /tmp/entries.csv
```

### mx memory embed

Generate vector embeddings for entries using fastembed. Required for semantic search.

```
mx memory embed [OPTIONS] [ID]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | required unless `--all` | Entry ID to embed |
| `-a, --all` | bool | `false` | Embed all knowledge entries |

#### Examples

```bash
# Embed a single entry
mx memory embed kn-a1b2c3

# Embed all entries
mx memory embed --all
```

### mx memory auto-anchor

Automatically create anchor relationships between entries based on embedding similarity.

```
mx memory auto-anchor [OPTIONS] [ID]
```

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `id` (positional) | String | -- | Entry ID. Omit to process all entries with embeddings |
| `--threshold` | f32 | `0.75` | Minimum cosine similarity |
| `--max-anchors` | usize | `5` | Maximum anchors per entry |
| `--dry-run` | bool | `false` | Preview without writing |
| `--verbose` | bool | `false` | Show similarity scores in output |

#### Examples

```bash
# Auto-anchor all entries (dry run)
mx memory auto-anchor --dry-run

# Auto-anchor with lower threshold
mx memory auto-anchor --threshold 0.6 --max-anchors 10

# Auto-anchor a single entry, showing scores
mx memory auto-anchor kn-a1b2c3 --verbose
```

### mx memory migrate

Display SurrealDB backend information and list tables. Despite the name, this command is diagnostic only and does not perform any data migration.

```
mx memory migrate
```

---

## Visibility and Privacy

The memory system supports entry-level visibility controls scoped by agent identity.

### Setting Visibility

When creating an entry:

```bash
# Mark as private (shorthand)
mx memory add --category pattern --title "..." --content "..." --private

# Explicit visibility
mx memory add --category pattern --title "..." --content "..." --visibility private
```

When updating an entry:

```bash
mx memory update kn-a1b2c3 --private
mx memory update kn-a1b2c3 --visibility public --force
```

The `--force` flag is required for visibility changes that could expose previously private content.

### Querying with Visibility

| Flag | Effect |
|------|--------|
| `--mine` | Show only your private entries (scoped to `MX_CURRENT_AGENT`) |
| `--include-private` | Include private entries in results (requires matching owner) |

By default, listing and searching return only public entries. Private entries are only visible to the owning agent.

### Agent Scoping

The current agent identity is set via `MX_CURRENT_AGENT`. This variable determines:

- The default `--source-agent` when adding entries
- Which private entries are visible with `--mine` and `--include-private`
- Access control for wake operations

---

## Shared EntryFilter Flags

The following flags are available on both `mx memory search` and `mx memory list`:

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `-c, --category` | String (comma-delimited for multiple) | -- | Filter by category |
| `--json` | bool | `false` | Output as JSON |
| `--mine` | bool | `false` | Show only your private entries |
| `--include-private` | bool | `false` | Include private entries in results |
| `--min-resonance` | i32 | -- | Minimum resonance level |
| `--max-resonance` | i32 | -- | Maximum resonance level |
| `--has-wake-phrase` | bool | `false` | Filter to entries with a wake phrase |
| `--missing-wake-phrase` | bool | `false` | Filter to entries without a wake phrase |
| `--has-anchors` | bool | `false` | Filter to entries with anchors |
| `--missing-anchors` | bool | `false` | Filter to entries without anchors |
| `--has-resonance-type` | bool | `false` | Filter to entries with a resonance type |
| `--missing-resonance-type` | bool | `false` | Filter to entries without a resonance type |
| `--limit` | usize | -- | Limit number of results |
| `--tags` | String (comma-delimited for multiple) | -- | Filter by tags (matches any) |

#### Filter Examples

```bash
# High-resonance patterns
mx memory list -c pattern --min-resonance 7

# Entries missing wake phrases in technique category
mx memory list -c technique --missing-wake-phrase

# Search insights tagged with "surrealdb"
mx memory search "migration" -c insight --tags surrealdb

# All entries with anchors, as JSON
mx memory list --has-anchors --json
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_MEMORY_PATH` | `~/.crystal-tokyo` | Base directory for memory storage |
| `MX_CURRENT_AGENT` | (none) | Current agent identity. Required for wake, add (fallback for `--source-agent`), and privacy operations |
| `MX_MEMORY_BACKEND` | `surrealdb` | Database backend. Only `surrealdb` is supported |
| `MX_SURREAL_MODE` | `embedded` | `embedded` or `network` |
| `MX_SURREAL_URL` | `ws://localhost:8000` | Network mode connection URL |
| `MX_SURREAL_USER` | `root` | Authentication username |
| `MX_SURREAL_PASS` | (none) | Authentication password |
| `MX_SURREAL_PASS_FILE` | (none) | Path to file containing password |
| `MX_SURREAL_NS` | `memory` | SurrealDB namespace |
| `MX_SURREAL_DB` | `knowledge` | SurrealDB database name |
| `MX_SURREAL_AUTH_LEVEL` | `root` | Authentication level |

---

## See Also

- [Home](Home) -- Overview of all mx subsystems and configuration
- [Git-Operations](Git-Operations) -- Encoded commits, decoded log, PR merge
