# unum hash

Deterministic deriver — maps any string to a stable set of useful values using SHA256. The same input always produces the same output, making it useful for generating consistent identifiers for named services, environments, or any repeatable string.

```
unum hash <text> [flags]
unum hash --ui
unum hash --web
```

---

## Derived values

| Field | Description |
|---|---|
| `port` | Port number in the range 1024–65535 |
| `uuid` | Deterministic UUID v5 (DNS namespace) |
| `color` | Hex color code — `#rrggbb` |
| `short` | 8-character lowercase hex ID |
| `emoji` | A single emoji |
| `phrase` | Three-word passphrase from the EFF large wordlist, hyphen-separated |

All values are derived from the SHA256 hash of the input string. Same input → same output, always, across platforms and versions.

---

## Output modes

| Flag | Mode |
|---|---|
| *(none)* | Full derivation table in the terminal |
| `--ui` | Interactive TUI with history sidebar |
| `--web` | Browser-based UI with history sidebar — auto-opens on a free local port |

---

## Single-field flags

For scripting and pipelines — prints only the requested value and exits:

| Flag | Output |
|---|---|
| `--port` | Port number only |
| `--uuid` | UUID only |
| `--color` | Hex color only |
| `--short` | Short ID only |
| `--emoji` | Emoji only |
| `--phrase` | Passphrase only |

---

## Flags

| Flag | Default | Description |
|---|---|---|
| `--no-color` | `false` | Plain text output, no ANSI codes |
| `--quiet` | `false` | Suppress the boot line |
| `--web-port <n>` | random | Port for `--web` |
| `--no-history` | `false` | Do not record this input in the local history file |
| `--clear-history` | `false` | Delete the local history file and exit |

---

## Examples

```bash
# Full derivation table
unum hash "my-api-service"

# Single-field output — pipe-friendly
unum hash "my-api-service" --port
unum hash "my-api-service" --uuid
unum hash "my-api-service" --color
unum hash "my-api-service" --phrase

# Use derived port directly
export PORT=$(unum hash "my-api-service" --port --no-color)

# Interactive TUI with history
unum hash --ui

# Browser UI
unum hash --web
unum hash --web --web-port 4000
```

---

## History

Both the TUI and web UI maintain a shared history of recent inputs, stored at:

**Linux / macOS** — `~/.config/unum/hash-history.json`

**Windows** — `%APPDATA%\unum\hash-history.json`

History is capped at 50 entries and deduplicated — re-deriving an existing input moves it to the top.

### Turning it off

The file records inputs **in plaintext**, and an input may be something you would rather not keep. It never leaves your machine — it is not telemetry — but it can be switched off or cleared:

```bash
unum hash mystring --no-history    # derive without recording this one
unum hash --clear-history          # delete the file and exit
export UNUM_NO_HASH_HISTORY=1      # never record
```

`UNUM_NO_HASH_HISTORY` accepts any non-empty value. For a permanent setting, put `"hash_history": false` in the config file. With history off the TUI and web sidebars simply start empty.

See [Telemetry](Telemetry) and [PRIVACY.md](https://github.com/danielriddell21/unum/blob/trunk/PRIVACY.md).

---

## TUI key bindings

| Key | Action |
|---|---|
| `Enter` | Derive the current input |
| `Tab` | Switch focus between input and history panels |
| `↑` / `k` | Move up in history (history panel focused) |
| `↓` / `j` | Move down in history (history panel focused) |
| `Enter` | Re-derive selected history entry (history panel focused) |
| `Esc` | Quit |
| `q` | Quit (history panel focused only — types normally in input) |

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
| `cyber` (default) | Dark background, cyan accents |
| `matrix` | Black terminal, neon green |
| `dracula` | Dracula palette — purple accents |
| `nord` | Nord palette — muted blues |

### `light_theme` — web light mode

| Value | Description |
|---|---|
| `clean` (default) | Off-white background, deep navy text, teal accent |
| `solarized` | Solarized Light palette |

### Web dark/light toggle

When using `--web`, a **☀ / ☾ toggle button** appears in the header. Clicking it switches between your configured dark and light themes and saves the choice to `localStorage` (default: dark).

The TUI (`--ui`) always uses `dark_theme` — it has no light mode.

---

## Web UI

`--web` opens a self-contained browser page served from a local HTTP server. No external network access — all assets are embedded in the binary.

**Features:**

- Text input with derive button (or press `Enter`)
- Full results table with color swatch for the hex color field
- History sidebar — click any entry to re-derive it
- History persists across sessions and is shared with the TUI

**Container deployment:**

Set the `PORT` environment variable to bind on all interfaces at a fixed port without opening a browser:

```bash
PORT=8080 unum hash --web
```

| Behaviour | Local mode | Container mode (`PORT` set) |
|---|---|---|
| Listen address | `localhost` | `0.0.0.0` |
| Port | random free port | `$PORT` |
| Browser auto-open | yes | no |

**Endpoints:**

| Path | Description |
|---|---|
| `GET /` | Web UI HTML |
| `GET /app.js` | Frontend JavaScript |
| `GET /style.css` | Styles |
| `GET /api/derive?input=<text>` | Derive values and append to history |
| `GET /api/history` | Return history as JSON array |

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Missing text argument (static mode) or flag error |
