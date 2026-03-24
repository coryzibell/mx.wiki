# Git Operations

mx provides encoded git operations: commits whose messages are transformed through base-d encoding, a log viewer that decodes them back to readable text, and PR merge integration.

**Why do commits look like hieroglyphs?** mx encodes commit messages using base-d, a system that hashes the diff to produce the title and compresses the human-readable message into the body, selecting a random dictionary for each (CJK characters, chess pieces, emoji, and other Unicode ranges). The encoding is deterministic given the same input and dictionary. The footer of each encoded commit contains the dictionary identifiers needed for decoding, in the format `[algo:dict|algo:dict]`.

This means `git log` output looks like encoded symbols, while `mx log` decodes it back to the original messages.

---

## mx commit

Create an encoded git commit.

```
mx commit [OPTIONS] [MESSAGE]
```

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `message` (positional) | String | required (unless `--title` or `--encode-only`) | Human-readable commit message. Will be encoded before committing. |
| `-a, --all` | bool | `false` | Stage all changes before committing |
| `-p, --push` | bool | `false` | Pull with rebase, then push after committing |
| `--encode-only` | bool | `false` | Generate and print the encoded message without committing. Conflicts with `--all` and `--push` |
| `-t, --title` | String | -- | Title text for PR-style encoding. Requires `--encode-only` and `--body` |
| `-b, --body` | String | -- | Body text for PR-style encoding. Requires `--encode-only` and `--title` |

### Behaviors

**Staging is not automatic.** To stage all changes before committing, you must pass `-a`. Without it, only previously staged changes are committed.

```bash
# Stage all and commit
mx commit -a "add validation to user endpoint"

# Commit only what is already staged
mx commit "add validation to user endpoint"
```

**Push includes pull-rebase.** When `-p` is used, mx runs `git pull --rebase` before pushing. If no upstream branch is configured, it automatically sets one with `git push -u origin <branch>`.

```bash
# Stage all, commit, pull-rebase, and push
mx commit -a -p "fix session timeout handling"
```

**Encode-only mode.** Generate an encoded commit message without touching the repository. Useful for previewing the encoding or integrating with other tools.

```bash
mx commit --encode-only -t "PR title" -b "PR body description"
```

**Dejavu footer.** If the title and body randomly select the same base-d dictionary during encoding, mx appends "whoa." to the commit footer.

**Validation.** Encoded messages are checked for control characters and NUL bytes before committing.

### Examples

```bash
# Typical workflow: stage everything, commit, push
mx commit -a -p "refactor memory search to use fastembed"

# Commit staged changes only, no push
mx commit "update README with new examples"

# Preview what the encoded message looks like
mx commit --encode-only -t "Add wake ritual" -b "Implements token-based wake ritual with HMAC sessions"
```

---

## mx log

View git history with encoded commit messages decoded back to human-readable text.

```
mx log [OPTIONS] [-- ARGS...]
```

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `-n, --count` | usize | `10` | Number of commits to show |
| `--full` | bool | `false` | Show full commit details (hash, author, date, subject, decoded body) |
| trailing args | passthrough | -- | Additional arguments forwarded to `git log` |

### Behaviors

**Decoding.** mx parses each commit and looks for the base-d footer pattern `[algo:dict|algo:dict]`. When found, it decompresses the body back to the original message. If decoding fails, the original subject line is displayed as-is.

**Compact mode** (default) truncates each line to 72 characters using safe Unicode truncation.

**Full mode** (`--full`) shows the complete commit hash, author, date, subject line, and fully decoded body.

### Examples

```bash
# Show last 10 commits, decoded
mx log

# Show last 30 commits
mx log -n 30

# Full details for recent commits
mx log --full

# Pass additional arguments to git log
mx log -- --since="2026-03-01"
```

---

## mx pr merge

Merge a pull request with an encoded commit message.

```
mx pr merge <NUMBER> [OPTIONS]
```

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `number` (positional) | u32 | required | PR number to merge |
| `--rebase` | bool | `false` | Use rebase merge strategy. Conflicts with `--merge-commit` |
| `--merge-commit` | bool | `false` | Use standard merge commit. Conflicts with `--rebase` |

### Behaviors

**Default strategy is squash.** Without flags, the PR is squash-merged.

The merge flow:
1. Fetches the PR diff via `gh pr diff`
2. Fetches the PR title and body via `gh pr view`
3. Encodes the commit message (diff hashed to title, PR title+body compressed to body)
4. Merges via `gh pr merge`

### Examples

```bash
# Squash merge (default)
mx pr merge 42

# Rebase merge
mx pr merge 42 --rebase

# Standard merge commit
mx pr merge 42 --merge-commit
```

---

## mx encode-commit (Deprecated)

**This command is deprecated.** Use `mx commit --encode-only -t ... -b ...` instead.

`mx encode-commit` is hidden from help output and prints a deprecation warning to stderr when invoked. It accepts `-t, --title` (required) and `-b, --body` (required) and produces the same output as `mx commit --encode-only`.

---

## Base-d Encoding Reference

Base-d is the encoding system that transforms commit messages into Unicode sequences. Each encoding operation selects a random dictionary from a pool of available character ranges. The dictionary selection is recorded in the commit footer so that `mx log` can reverse the process.

| Component | Encoding Method |
|-----------|----------------|
| Title | Hash of the diff content, rendered through the selected dictionary |
| Body | Compressed human-readable message, rendered through the selected dictionary |
| Footer | `[algo:dict\|algo:dict]` -- identifies the algorithms and dictionaries used |

The title and body may use different dictionaries. When they happen to select the same one (dejavu), the footer includes "whoa." as a marker.

---

## See Also

- [Home](Home) -- Overview of all mx subsystems
- [Memory-System](Memory-System) -- Knowledge base operations
