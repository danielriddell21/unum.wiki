# unum json

JSON viewer, validator, and analyzer with three output modes and six analysis lenses.

```
unum json [file] [flags]
```

Omitting `[file]` with `--ui` or `--web` opens an interactive file picker.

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
| `--theme <name>` | Color theme: `cyber`, `matrix`, `dracula`, `nord` (default: `cyber`) |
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

### Container deployment

Set the `PORT` environment variable to bind on all interfaces at a fixed port without opening a browser:

```bash
PORT=8080 unum json --web
```

| Behaviour | Local mode | Container mode (`PORT` set) |
|---|---|---|
| Listen address | `localhost` | `0.0.0.0` |
| Port | random free port | `$PORT` |
| Browser auto-open | yes | no |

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

# Interactive TUI (with file picker if no file given)
unum json --ui
unum json large-file.json --ui

# Web explorer on a specific port
unum json large-file.json --web --port 4242

# Use the Dracula theme
unum json data.json --ui --theme dracula
```

---

## Themes

Four themes are available across all output modes. The TUI applies the theme to all panels and borders. The web UI applies the theme client-side and persists the choice in `localStorage`.

| Theme | Description |
|---|---|
| `cyber` | Default — dark background, cyan accents, neural-interface aesthetic |
| `matrix` | Black terminal, neon green, matrix rain vibes |
| `dracula` | Dracula palette — purple accents, soft greens and pinks |
| `nord` | Nord palette — muted blues, soft earth tones |

### Config file

Set a persistent default theme (and future options) via a config file:

**Linux / macOS** — `$XDG_CONFIG_HOME/unum/config.json` (usually `~/.config/unum/config.json`)

**Windows** — `%APPDATA%\unum\config.json`

```json
{
  "theme": "dracula"
}
```

The `--theme` flag always takes precedence over the config file.

### Web theme switcher

When using `--web`, a theme picker appears in the top-right corner of the header. Clicking a theme name applies it immediately and saves the choice to `localStorage` — it persists across refreshes and future sessions.

---

## TUI key bindings

### Global

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Cycle focus between panels |
| `1` – `6` | Switch active lens |
| `o` | Open a different file (file picker) |
| `y` | Yank jq path to clipboard |
| `/` | Search |
| `?` | Toggle help overlay |
| `q` | Quit |

### Tree panel (focused)

| Key | Action |
|---|---|
| `j` / `k` | Move cursor down / up |
| `l` / `→` / `enter` | Expand node |
| `h` / `←` | Collapse node (or jump to parent) |

### Lens panel (focused)

| Key | Action |
|---|---|
| `j` / `k` | Scroll lens output |
| `d` / `u` | Half-page down / up |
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
