# unum image

Image optimizer — make a file smaller while keeping it looking right. Two levers do the work: **quality** controls how much detail the encoder keeps, and **scale** controls how many pixels there are to encode in the first place.

```
unum image <file> [flags]
unum image <file> --ui
unum image --web
```

Run without `--output` to see the tradeoff rather than guess at it: unum prints the source details and a ladder of what each quality level would cost.

---

## Formats

| | Formats |
|---|---|
| Reads | jpeg, png, gif, webp, tiff, bmp |
| Writes | jpeg, png, gif, webp |

WebP output is lossless only — for photographs, jpeg is still smaller.

### What quality means per format

| Format | Meaning of `--quality` |
|---|---|
| `jpeg` | The encoder's own quality knob, 1–100 |
| `png` | The palette size. 100 stays lossless truecolor; below that the image is reduced to roughly that percentage of 256 colors. A file is never written larger than its lossless version |
| `gif` | Always palettized; quality sets the number of colors |
| `webp` | Lossless, and usually the smallest of the four. Quality drives the same palette reduction as png |

---

## Output modes

| Flag | Mode |
|---|---|
| *(none)* | Analysis report and quality/size ladder |
| `-o`, `--output` | Write the optimized image (use `-o -` for stdout) |
| `--ui` | Interactive terminal viewer with live preview |
| `--web` | Browser UI with before/after preview |

Omit the file argument with `--web` to start empty and load one in the browser. Without a file and without `--web`, the command errors.

---

## Flags

| Flag | Default | Description |
|---|---|---|
| `-o`, `--output <file>` | *(report only)* | Write the optimized image; `-` for stdout |
| `-q`, `--quality <n>` | `80` | Encoder quality, 1–100 |
| `--scale <factor>` | *(none)* | Resize by a factor or percentage, e.g. `50%` or `0.5` |
| `--max-width <n>` | *(none)* | Shrink so the width is at most this many pixels |
| `--max-height <n>` | *(none)* | Shrink so the height is at most this many pixels |
| `--to <format>` | match the source | Output format: `jpeg`, `png`, `gif`, `webp` |
| `--target <size>` | *(none)* | Target file size, e.g. `200kb` — picks the best quality that fits |
| `--theme <name>` | config `dark_theme` | `cyber`, `matrix`, `dracula`, `nord`, `clean`, `solarized` |
| `--ui` | `false` | Terminal viewer |
| `--web` | `false` | Browser UI |
| `--web-port <n>` | random | Port for `--web` |
| `--no-color` | `false` | Plain text output, no ANSI codes |
| `--quiet` | `false` | Suppress the boot line |

---

## Examples

```bash
# See the tradeoff without writing anything
unum image photo.jpg

# Write an optimized copy
unum image photo.jpg -o small.jpg -q 70

# Constrain the dimensions
unum image photo.jpg -o thumb.jpg --max-width 400

# Hit a file size, letting unum pick the quality
unum image photo.jpg -o web.jpg --target 200kb

# Convert format
unum image shot.png -o shot.webp --to webp
unum image shot.png -o shot.jpg --to jpeg --scale 50%

# Interactive
unum image photo.jpg --ui
unum image --web
```

---

## Metadata

EXIF orientation is applied to the pixels, so rotated photos stay upright. **All other metadata is dropped** — which is usually wanted, and shrinks the file. That includes GPS coordinates, camera serial numbers and timestamps; see [PRIVACY.md](https://github.com/danielriddell21/unum/blob/trunk/PRIVACY.md).

---

## Themes

Themes are shared across the suite and configured in the config file rather than per-command. See [unum hash](unum-hash) for the full theme list and config file locations; `--theme` overrides the configured value for a single run.

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Read, encode, or flag error |
