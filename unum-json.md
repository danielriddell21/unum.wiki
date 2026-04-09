# unum json

JSON viewer, validator, and analyzer with three output modes and six analysis lenses.

```
unum json <file> [flags]
```

---

## Output modes

| Flag | Mode |
|---|---|
| *(none)* | Syntax-highlighted pretty-print with line numbers |
| `--ui` | Interactive TUI navigator (lazygit-style, three-panel layout) |
| `--web` | Browser-based explorer — auto-opens on a free local port |

---

## Flags

### Output

| Flag | Description |
|---|---|
| `--validate-only` | Exit 0 if valid JSON, 1 if not. No output. |
| `--compact` | Minified single-line output |
| `--theme cyber\|matrix` | Color theme (default: `cyber`) |
| `--quiet` | Suppress the boot line |
| `--no-color` | Plain text output, no ANSI codes |

### Analysis lenses

| Flag | Description |
|---|---|
| `--stats` | Annotates numeric arrays with min, max, mean, std dev, p50/p95/p99 |
| `--merkle` | SHA256 hashes every node; changes propagate to root (like git trees) |
| `--merkle --hash-only` | Prints the root hash only — pipe-friendly |
| `--transform` | Converts the document to YAML |
| `--typegen go` | Generates Go structs from the JSON shape |
| `--typegen ts` | Generates TypeScript interfaces |
| `--typegen jsonschema` | Generates a JSON Schema |
| `--query '<jq>'` | Runs any jq expression against the document |

### typegen options

| Flag | Description |
|---|---|
| `--pkg <name>` | Go package name (used with `--typegen go`) |
| `--type <name>` | Root type name (used with `--typegen`) |

### Web options

| Flag | Description |
|---|---|
| `--port <n>` | Port for `--web` (default: random free port) |

---

## Examples

```bash
# Validate a file
unum json config.json --validate-only && echo "valid"

# Pretty-print with stats on numeric arrays
unum json metrics.json --stats

# Generate Go structs from an API response
curl https://api.example.com/users | unum json /dev/stdin --typegen go --type User --pkg models

# Root hash — useful for change detection in CI
unum json config.json --merkle --hash-only

# jq query
unum json data.json --query '.users[] | select(.active == true) | .email'

# Convert to YAML
unum json config.json --transform > config.yaml

# Interactive TUI
unum json large-file.json --ui

# Web explorer on a specific port
unum json large-file.json --web --port 4242
```

---

## TUI key bindings

### Global

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Cycle focus between panels |
| `1` – `6` | Switch active lens |
| `q` | Quit |
| `?` | Toggle help overlay |

### Tree panel (focused)

| Key | Action |
|---|---|
| `j` / `k` | Move cursor down / up |
| `l` / `→` | Expand node |
| `h` / `←` | Collapse node |
| `/` | Search |
| `y` | Yank path to clipboard |

### Lens panel (focused)

| Key | Action |
|---|---|
| `j` / `k` | Scroll lens output |
| `1` – `6` | Switch lens |
| `g` / `t` / `j` | TypeGen sub-mode: Go / TypeScript / JSON Schema (lens 1 only) |

### Lenses

| Key | Lens |
|---|---|
| `1` | TypeGen (Go structs, TypeScript interfaces, JSON Schema) |
| `2` | JSON Schema |
| `3` | YAML |
| `4` | Merkle hashes |
| `5` | Stats (auto-activates when cursor is on a numeric array) |
| `6` | jq query — type an expression at the bottom of the panel |

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Invalid JSON |
| `2` | Query error |
| `3` | Usage / flag error |
