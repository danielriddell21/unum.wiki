# unum diff

Diff visualizer for text files, JSON, YAML, and Terraform plans — with static terminal output, an interactive TUI, and a browser-based viewer.

```
unum diff <file-a> <file-b> [flags]
```

Format is auto-detected from the file extension. Pass `--format` to override.

---

## Format detection

| Extension | Mode |
|---|---|
| `.json` | Semantic JSON diff — key-by-key tree comparison |
| `.yaml`, `.yml` | Semantic YAML diff — key-by-key tree comparison |
| `.tfplan` or `--format terraform` | Terraform plan diff — create/update/delete resource changes |
| Anything else | Generic line-by-line text diff |

Semantic modes compare structure rather than raw text — a reordered key or reformatted value does not appear as a change.

---

## Output modes

| Flag | Mode |
|---|---|
| *(none)* | Syntax-highlighted diff in the terminal |
| `--ui` | Interactive TUI with unified and split views |
| `--web` | Browser-based diff viewer — auto-opens on a free local port |

---

## Flags

### Output

| Flag | Default | Description |
|---|---|---|
| `--stat` | `false` | Print summary only (`+N -N ~N`) with no diff body |
| `--no-stat` | `false` | Suppress the stat line; output the diff body only |
| `--context <n>` | `3` | Lines of context around each change (text mode only) |
| `--no-color` | `false` | Plain text output, no ANSI codes |
| `--quiet` | `false` | Suppress the boot line |

### Format

| Flag | Description |
|---|---|
| `--format <name>` | Force format: `text`, `json`, `yaml`, `terraform` |

### Web

| Flag | Description |
|---|---|
| `--port <n>` | Port for `--web` (default: random free port) |

---

## Examples

```bash
# Text diff — two config files
unum diff config-staging.txt config-prod.txt

# Text diff with no context (changes only)
unum diff old.txt new.txt --context 0

# Semantic JSON diff
unum diff api-v1.json api-v2.json

# Semantic YAML diff
unum diff values-dev.yaml values-prod.yaml

# Terraform plan diff (single plan file; both args can be the same)
unum diff plan.json plan.json --format terraform

# Interactive TUI
unum diff old.json new.json --ui

# Web viewer
unum diff old.json new.json --web --port 4000

# Summary only — pipe-friendly
unum diff a.json b.json --stat --no-color
```

---

## Themes

Theme settings are configured via the config file — there is no runtime flag.

**Linux / macOS** — `~/.config/unum/config.json`

**Windows** — `%APPDATA%\unum\config.json`

```json
{
  "dark_theme":  "cyber",
  "light_theme": "clean"
}
```

### `dark_theme` — TUI and web dark mode

| Value | Description |
|---|---|
| `cyber` (default) | Dark background, cyan accents, neural-interface aesthetic |
| `matrix` | Black terminal, neon green, matrix rain vibes |
| `dracula` | Dracula palette — purple accents, soft greens and pinks |
| `nord` | Nord palette — muted blues, soft earth tones |

### `light_theme` — web light mode

| Value | Description |
|---|---|
| `clean` (default) | Off-white background, deep navy text, teal accent |
| `solarized` | Solarized Light palette |

### Web dark/light toggle

When using `--web`, a **☀ / ☾ toggle button** appears in the header. Clicking it switches between your configured dark and light themes and saves the choice to `localStorage` (default: dark).

The TUI (`--ui`) always uses `dark_theme` — it has no light mode.

---

## TUI key bindings

### Navigation

| Key | Action |
|---|---|
| `j` / `↓` | Scroll down one line |
| `k` / `↑` | Scroll up one line |
| `d` / `Ctrl+D` | Half-page down |
| `u` / `Ctrl+U` | Half-page up |
| `q` / `Esc` | Quit |

### Views

| Key | Action |
|---|---|
| `v` | Toggle between unified and split views |
| `Tab` | Cycle focus between left and right panes (split view only) |

### Search

| Key | Action |
|---|---|
| `/` | Enter search mode |
| `n` | Jump to next match |
| `N` | Jump to previous match |
| `Enter` | Confirm search and return to normal mode |
| `Esc` | Clear search and return to normal mode |

---

## Unified view

The default view renders the diff in classic unified format with line numbers in the gutter:

```
@@ -2,4 +2,5 @@
   port = 8080
-  host = localhost
+  host = prod.example.com
+  timeout = 30
   }
```

Added lines are green, removed lines are red, context lines are dim.

---

## Split view

Toggle with `v`. Old and new file contents appear side-by-side. Removed/added line pairs are aligned on the same row. Scrolling is synchronised between panes.

```
  ┌── OLD ──────────────────────────┬── NEW ──────────────────────────┐
  │   2   host = localhost          │   2   host = prod.example.com   │
  │   3   port = 8080               │   3   port = 8080               │
  │                                 │   4   timeout = 30              │
  └─────────────────────────────────┴─────────────────────────────────┘
```

---

## Semantic diff formats

### JSON

When both files have a `.json` extension (or `--format json`), unum performs a key-by-key structural comparison rather than a line diff. The result identifies:

- `+` Added keys — present in the new file but not the old
- `-` Removed keys — present in the old file but not the new
- `!` Modified values — same key, different value

Each changed node is shown with its full dot-notation path:

```
! .version          "1.0" → "2.0"
+ .features.tracing true
- .deprecated.api   "v1"
! .config.host      "localhost" → "prod.example.com"
```

Unchanged keys are omitted from the static output. The TUI and web UI show the full tree with unchanged nodes available for context.

### YAML

Same key-by-key comparison as JSON, using `gopkg.in/yaml.v3` for parsing. YAML anchors and aliases are resolved before comparison.

### Terraform plans

Pass a Terraform plan JSON (from `terraform show -json plan.tfplan > plan.json`):

```bash
unum diff plan.json plan.json --format terraform
```

unum extracts `resource_changes` and presents each resource with its action:

- `+` Created resources
- `-` Destroyed resources
- Updated resources — shown as a container with their changed attributes indented beneath:
  - `+` Attribute added
  - `-` Attribute removed
  - `!` Attribute value changed (`old → new`)

The web viewer renders changed resources as an expandable tree — click a resource to expand its attribute diff.

---

## Web viewer

`--web` opens a self-contained browser page served from a local HTTP server. No external network access — all assets are embedded in the binary.

**Features:**

- Unified and split views with a toggle button
- Inline search with highlighted matches and scroll-to-first-result
- Synchronised split-panel scrolling
- Theme picker with `localStorage` persistence
- For semantic formats: expandable/collapsible diff tree with `+/-/~` indicators

### Local mode (default)

Pass two file arguments and `--web` to pre-load the diff:

```bash
unum diff old.json new.json --web
```

The diff is computed at startup and served immediately.

### Server mode (no files)

Omit file arguments to start the viewer in server mode — a paste form is shown instead of a pre-loaded diff:

```bash
unum diff --web
```

Paste the two content blocks into the form, choose a format (or leave on auto-detect), and click **diff →** (or `Ctrl+Enter`). The diff is computed server-side and rendered in the same UI.

Useful for containerised deployments where files are not available at startup.

### Container deployment

Set the `PORT` environment variable to bind on all interfaces at a fixed port without opening a browser:

```bash
PORT=8080 unum diff --web
```

| Behaviour | Local mode | Container mode (`PORT` set) |
|---|---|---|
| Listen address | `localhost` | `0.0.0.0` |
| Port | random free port | `$PORT` |
| Browser auto-open | yes | no |

**Endpoints:**

| Path | Method | Description |
|---|---|---|
| `/` | `GET` | Web UI HTML |
| `/app.js` | `GET` | Frontend JavaScript |
| `/style.css` | `GET` | Styles |
| `/api/diff` | `GET` | Pre-loaded diff payload (local mode) or `204` (server mode) |
| `/api/diff` | `POST` | Compute diff from submitted content (server mode) |

POST body (JSON):

```json
{
  "nameA":    "before.json",
  "contentA": "...",
  "nameB":    "after.json",
  "contentB": "...",
  "format":   ""
}
```

`format` is optional — leave empty for auto-detect from the filenames.

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success (diff computed, changes may or may not exist) |
| `1` | File read error or parse error |
| `2` | Usage / flag error |
