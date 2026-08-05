# unum diagram

Diagram renderer — renders mermaid and d2 source files to images or to an editable draw.io document. Rendering is pure Go and needs no browser.

```
unum diagram <file> [flags]
unum diagram --ui
unum diagram --web
```

---

## Languages

Detected from the file extension, or forced with `--lang`:

| Extension | Language |
|---|---|
| `.mmd` / `.mermaid` | mermaid |
| `.d2` | d2 |

d2 draws via the terrastruct library; mermaid draws via go-mermaid.

---

## Output formats

| `--format` | Description |
|---|---|
| `svg` (default) | Scalable vector image |
| `png` | Rasterised image |
| `drawio` | diagrams.net document — an editable node graph for d2 and mermaid flowcharts, an embedded image for other mermaid diagram types |

---

## Output modes

| Flag | Mode |
|---|---|
| *(none)* | Write the rendered diagram to stdout, or to `--output` |
| `--ui` | Terminal viewer with source and render details |
| `--web` | Browser-based live preview |

Omit the file argument with `--web` to start empty and drop, paste, or browse a diagram in the browser.

---

## Flags

| Flag | Default | Description |
|---|---|---|
| `--lang <name>` | auto | Force the language: `mermaid`, `d2` |
| `--format <name>` | `svg` | Output format: `svg`, `png`, `drawio` |
| `-o`, `--output <file>` | stdout | Write to a file |
| `--theme <name>` | config `dark_theme` | `cyber`, `matrix`, `dracula`, `nord`, `clean`, `solarized` |
| `--ui` | `false` | Terminal viewer |
| `--web` | `false` | Browser live preview |
| `--web-port <n>` | random | Port for `--web` |
| `--no-color` | `false` | Plain text output, no ANSI codes |
| `--quiet` | `false` | Suppress the boot line |

---

## Examples

```bash
# Render to stdout as svg
unum diagram architecture.mmd

# Render to a file
unum diagram architecture.mmd -o architecture.svg
unum diagram architecture.mmd --format png -o architecture.png

# Editable draw.io document
unum diagram architecture.d2 --format drawio -o architecture.drawio

# Force the language for an unrecognised extension
unum diagram diagram.txt --lang mermaid

# Terminal viewer
unum diagram architecture.mmd --ui

# Browser live preview, starting empty
unum diagram --web
unum diagram --web --web-port 4000
```

---

## Supported mermaid diagram types

flowchart, sequence, class, state, er, pie, journey, quadrant, gitgraph, timeline, mindmap, gantt, c4, requirement, sankey, xychart, block, kanban, packet, radar.

---

## Limitations

Mermaid sources the native converter cannot map — for example flowcharts with hyphenated node IDs — still render to `svg` and `png`, but fall back to an embedded-image draw.io export and skip the `--ui` terminal preview.

---

## Themes

Themes are shared across the suite and configured in the config file rather than per-command. See [unum hash](unum-hash) for the full theme list and config file locations; `--theme` overrides the configured value for a single render.

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Render error or flag error |
