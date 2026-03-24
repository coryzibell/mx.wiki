# State Tensors

The State Tensor subsystem encodes multi-dimensional emotional states as compact tensor strings. A state tensor captures multiple simultaneous dimensions of feeling (temperature, entropy, clarity, etc.) in a single encoded representation that can be stored, transmitted, and decoded back to human-readable form.

**Schema directory:** `~/.crewu/schemas/`

**Environment variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `MX_STATE_SCHEMA` | `"crewu"` | Default schema ID, or a path to a schema file |

---

## Concepts

### What Is a State Tensor?

A state tensor is a fixed-length vector of floating-point values, each representing one dimension of an emotional or cognitive state. The dimensions are defined by a schema. For example, a schema might define dimensions like `temperature`, `entropy`, `clarity`, and `gravity`, each ranging from 0.0 to 1.0. An encoded tensor compresses these values into a compact string representation.

### Schemas

Schemas define the dimensions, value ranges, display labels, and named moods for a tensor encoding. They are stored as TOML or JSON files in `~/.crewu/schemas/`. Each schema has a unique ID (e.g., `crewu`).

A schema specifies:
- The list of dimensions (name, range, description)
- Named moods -- preset dimension combinations with human-readable labels
- Runes -- optional symbolic representations

The default schema is `crewu`, which can be overridden per-command with `-s/--schema` or globally with the `MX_STATE_SCHEMA` environment variable.

---

## Commands

- [state encode](#mx-state-encode)
- [state decode](#mx-state-decode)
- [state schemas](#mx-state-schemas)
- [state moods](#mx-state-moods)
- [state info](#mx-state-info)

---

## `mx state encode`

Encodes a set of dimension values into a state tensor string.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `values` (positional) | `Option<String>` | -- | Pipe-separated positional values (e.g., `"0.3\|0.2\|0.7"`) |
| `-d, --dimensions` | `Option<String>` | -- | Named dimension values (e.g., `"temp=0.8 entropy=0.75"`) |
| `-f, --file` | `Option<String>` | -- | Read dimension values from a file |
| `-s, --schema` | `Option<String>` | `MX_STATE_SCHEMA` or `"crewu"` | Schema ID or path to schema file |
| `-g, --guided` | bool | `false` | Interactive guided mode -- prompts for each dimension |
| `-F, --format` | String | `"tensor"` | Output format (see below) |
| `--runes` | bool | `false` | Include rune symbols in output |

**Input modes** (mutually exclusive):

| Mode | Description |
|------|-------------|
| Positional values | Provide all dimension values in schema order, separated by pipes |
| Named dimensions | Specify dimensions by name with `key=value` pairs |
| File input | Read values from a file |
| Guided mode | Interactive prompts walk through each dimension |

**Output formats:**

| Format | Description |
|--------|-------------|
| `tensor` | Compact encoded tensor string (default) |
| `json` | JSON object with all dimension values |
| `human` | Human-readable text with dimension names and values |
| `bootstrap` | Bootstrap format for session initialization |

### Examples

```bash
# Positional values (pipe-separated, in schema order)
mx state encode "0.8|0.6|0.3|0.5"

# Named dimensions
mx state encode -d "temperature=0.8 entropy=0.6 clarity=0.3"

# From a file
mx state encode -f /path/to/state-values.txt

# Interactive guided mode
mx state encode -g

# JSON output
mx state encode "0.8|0.6|0.3|0.5" -F json

# With a specific schema
mx state encode -s myschema "0.5|0.5|0.5"

# Include rune symbols
mx state encode "0.8|0.6|0.3|0.5" --runes
```

---

## `mx state decode`

Decodes an encoded tensor string back into its dimension values.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `input` (positional) | `Option<String>` | stdin | The encoded tensor string to decode |
| `-s, --schema` | `Option<String>` | inferred from input | Schema ID or path (often inferred automatically from the tensor) |
| `-F, --format` | String | `"human"` | Output format (see below) |

**Output formats:**

| Format | Description |
|--------|-------------|
| `human` | Human-readable dimension breakdown (default) |
| `json` | JSON object with dimension values |
| `tensor` | Re-encoded tensor (round-trip validation) |
| `mood` | Closest named mood from the schema |

### Examples

```bash
# Decode a tensor to human-readable output
mx state decode "abc123tensor"

# Decode from stdin
echo "abc123tensor" | mx state decode

# JSON output
mx state decode "abc123tensor" -F json

# Find the closest named mood
mx state decode "abc123tensor" -F mood

# Specify schema explicitly
mx state decode "abc123tensor" -s crewu
```

---

## `mx state schemas`

Lists all available state tensor schemas found in the schema directory.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `--json` | bool | `false` | Output as JSON |

### Examples

```bash
mx state schemas
mx state schemas --json
```

---

## `mx state moods`

Lists named moods defined in a schema, or shows details for a specific mood.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `mood` (positional) | `Option<String>` | -- | Show details for a specific mood |
| `-s, --schema` | `Option<String>` | default schema | Schema ID or path |
| `--json` | bool | `false` | Output as JSON |

### Behavior

Without a positional argument, lists all moods defined in the schema. With a mood name, shows its full dimension values and description.

### Examples

```bash
# List all moods in the default schema
mx state moods

# Show details for a specific mood
mx state moods focused

# List moods from a specific schema
mx state moods -s myschema

# JSON output
mx state moods --json
```

---

## `mx state info`

Shows detailed information about a schema: its dimensions, value ranges, and configuration.

### Arguments and Flags

| Arg/Flag | Type | Default | Description |
|----------|------|---------|-------------|
| `-s, --schema` | `Option<String>` | default schema | Schema ID or path |
| `--json` | bool | `false` | Output as JSON |

### Examples

```bash
mx state info
mx state info -s crewu
mx state info --json
```

---

## Hidden Legacy Commands

The following commands exist for backward compatibility but are not recommended for new use:

| Command | Description |
|---------|-------------|
| `mx state legacy-encode` | Legacy encoding with discrete modes, interactive input, and `stele` output format |
| `mx state parse` | Parses raw preference strings or `session-bootstrap.md` files into state representations |

These commands have different flag conventions and output formats from the current tensor system. They are hidden from `--help` output.

---

## Related Pages

- [Configuration](Configuration.md) -- `MX_STATE_SCHEMA` and schema directory paths
