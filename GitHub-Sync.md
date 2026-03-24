# GitHub Sync

The GitHub Sync subsystem provides bidirectional synchronization between GitHub repositories and a local YAML cache. Issues, discussions, and labels are pulled to local YAML files, edited with standard tools, and pushed back. Wiki pages can be synced from local markdown files.

**Default cache path:** `~/.matrix/cache/sync/<owner>-<repo>/`

**Authentication.** Sync commands that go beyond public read access require GitHub App authentication via the following environment variables:

| Variable | Description |
|----------|-------------|
| `DOTMATRIX_APP_ID` | GitHub App ID |
| `DOTMATRIX_INSTALLATION_ID` | GitHub App installation ID |
| `DOTMATRIX_PRIVATE_KEY` | GitHub App private key (PEM content, not a file path) |

---

## The YAML Sync Model

The sync subsystem uses a pull-edit-push workflow:

1. **Pull** -- `mx sync pull` downloads issues and discussions from GitHub and writes them as YAML files to the local cache directory.
2. **Edit** -- Modify the YAML files locally using any text editor or script. The YAML structure mirrors the GitHub data model (title, body, labels, state, etc.).
3. **Push** -- `mx sync push` reads the local YAML files and applies changes back to GitHub.

This model allows batch editing, scripted transformations, and offline review of repository state before pushing changes.

---

## Commands

- [sync pull](#mx-sync-pull)
- [sync push](#mx-sync-push)
- [sync labels](#mx-sync-labels)
- [sync issues](#mx-sync-issues)
- [github cleanup](#mx-github-cleanup)
- [github comment issue](#mx-github-comment-issue)
- [github comment discussion](#mx-github-comment-discussion)
- [wiki sync](#mx-wiki-sync)

---

## `mx sync pull`

Pulls issues and discussions from a GitHub repository into local YAML files.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `-o, --output` | `Option<String>` | `~/.matrix/cache/sync/<repo>` | Output directory for YAML files |
| `--dry-run` | bool | `false` | Show what would be pulled without writing files |

### Examples

```bash
# Pull to default cache location
mx sync pull coryzibell/mx

# Pull to a custom directory
mx sync pull coryzibell/mx -o /tmp/mx-sync

# Preview what would be pulled
mx sync pull coryzibell/mx --dry-run
```

---

## `mx sync push`

Pushes local YAML changes back to GitHub. Reads the YAML files from the cache directory and applies any modifications to the corresponding GitHub resources.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `-i, --input` | `Option<String>` | `~/.matrix/cache/sync/<repo>` | Input directory containing YAML files |
| `--dry-run` | bool | `false` | Show what would be pushed without making changes |

### Examples

```bash
# Push from default cache location
mx sync push coryzibell/mx

# Push from a custom directory
mx sync push coryzibell/mx -i /tmp/mx-sync

# Preview what would change on GitHub
mx sync push coryzibell/mx --dry-run
```

---

## `mx sync labels`

Synchronizes repository labels. Pulls the current label set from GitHub and reconciles with local state.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `--dry-run` | bool | `false` | Show what would be synced without making changes |

### Examples

```bash
mx sync labels coryzibell/mx
mx sync labels coryzibell/mx --dry-run
```

---

## `mx sync issues`

Synchronizes issues specifically. This is a focused variant of the sync operation targeting only the issues resource.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `--dry-run` | bool | `false` | Show what would be synced without making changes |

### Examples

```bash
mx sync issues coryzibell/mx
mx sync issues coryzibell/mx --dry-run
```

---

## `mx github cleanup`

Closes issues and/or deletes discussions in bulk. Useful for housekeeping after a batch triage.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `--issues` | `Option<String>` | -- | Comma-separated issue numbers to close |
| `--discussions` | `Option<String>` | -- | Comma-separated discussion numbers to delete |
| `--dry-run` | bool | `false` | Show what would be done without making changes |

### Examples

```bash
# Close specific issues
mx github cleanup coryzibell/mx --issues "42,43,44"

# Delete specific discussions
mx github cleanup coryzibell/mx --discussions "10,11"

# Both at once
mx github cleanup coryzibell/mx --issues "42,43" --discussions "10"

# Preview
mx github cleanup coryzibell/mx --issues "42,43" --dry-run
```

---

## `mx github comment issue`

Posts a comment on a GitHub issue.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `number` (positional) | u64 | required | Issue number |
| `message` (positional) | String | required | Comment body text |
| `--identity` | `Option<String>` | -- | Identity signature to include in the comment |

### Examples

```bash
# Post a comment
mx github comment issue coryzibell/mx 42 "This is fixed in v0.1.89."

# Post with identity signature
mx github comment issue coryzibell/mx 42 "Acknowledged." --identity inkwell
```

---

## `mx github comment discussion`

Posts a comment on a GitHub discussion. Identical interface to `comment issue`, but targets discussions.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `number` (positional) | u64 | required | Discussion number |
| `message` (positional) | String | required | Comment body text |
| `--identity` | `Option<String>` | -- | Identity signature to include in the comment |

### Examples

```bash
mx github comment discussion coryzibell/mx 7 "Good point. Adding to the backlog."
```

---

## `mx wiki sync`

Syncs local markdown files to the GitHub wiki for a repository. Can sync a single file or an entire directory of markdown files.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `repo` (positional) | String | required | Repository in `owner/repo` format |
| `source` (positional) | String | required | Path to a markdown file or directory of markdown files |
| `--page-name` | `Option<String>` | -- | Custom wiki page name (only valid when syncing a single file) |
| `--dry-run` | bool | `false` | Show what would be synced without making changes |

### Examples

```bash
# Sync a single file
mx wiki sync coryzibell/mx ./docs/setup.md

# Sync with a custom page name
mx wiki sync coryzibell/mx ./docs/setup.md --page-name "Getting-Started"

# Sync an entire directory
mx wiki sync coryzibell/mx ./wiki/

# Preview
mx wiki sync coryzibell/mx ./wiki/ --dry-run
```

---

## Related Pages

- [Configuration](Configuration.md) -- GitHub App auth environment variables and cache paths
- [Utilities](Utilities.md) -- `mx convert` for markdown/YAML format conversion
