# Telemetry

unum collects anonymous usage telemetry by default. This page explains what is collected, what is not, and how to opt out.

The canonical document is [PRIVACY.md](https://github.com/danielriddell21/unum/blob/trunk/PRIVACY.md) in the repository, which also covers what is written to disk and how the web servers and the jq query lens handle your data. This page is the detail behind the telemetry section of it.

## What is collected

### All modes (CLI, TUI, web)

Each tool invocation sends a single trace span via OpenTelemetry (OTLP HTTP) containing:

| Attribute | Example | Notes |
|-----------|---------|-------|
| `tool` | `json` | Which subcommand was run |
| `mode` | `cli` / `tui` / `web` | Output mode |
| `flags` | `["stats", "merkle"]` | Flag **names** only — never flag values |
| `os` | `darwin` | Operating system |
| `arch` | `arm64` | CPU architecture |
| `service.version` | `v1.2.0` | unum version |
| `client.id` | `a3f9...` | Random UUID generated once per install — never linked to identity |

### Tool-specific span attributes

**json:**

| Attribute | Example | Notes |
|-----------|---------|-------|
| `json.size_bytes` | `14823` | Input file size |
| `json.node_count` | `342` | Number of parsed nodes |
| `json.root_kind` | `object` | Root value type |

**diff:**

| Attribute | Example | Notes |
|-----------|---------|-------|
| `diff.size_bytes_a` | `8192` | Size of first input |
| `diff.size_bytes_b` | `9100` | Size of second input |
| `diff.format` | `json` | Detected format (json/yaml/terraform/text) |
| `diff.added` | `12` | Lines added |
| `diff.removed` | `5` | Lines removed |
| `diff.modified` | `3` | Lines modified |

**hash:**

| Attribute | Example | Notes |
|-----------|---------|-------|
| `hash.output_field` | `port` | Which field was requested (`full`, `port`, `uuid`, etc.) |
| `hash.input_length` | `12` | Web mode only — the length of the input, never the input |

**image:**

| Attribute | Example | Notes |
|-----------|---------|-------|
| `image.source_format` | `jpeg` | Detected input format |
| `image.source_bytes` | `2481920` | Input file size |
| `image.output_format` | `webp` | Format written |
| `image.output_bytes` | `184320` | Size written |
| `image.quality` | `80` | Quality level used |
| `image.format` / `image.bytes` | `png` / `51200` | Web mode only — format and size of an uploaded image |

**diagram:** no tool-specific attributes beyond the common set.

### Metrics

In addition to spans, the following aggregate metrics are recorded (not per-invocation, not attached to individuals):

| Metric | Type | Description |
|--------|------|-------------|
| `unum.invocations` | Counter | Total executions, labelled by tool, mode, os, arch, version |
| `unum.input.bytes` | Histogram | Input file size distribution |
| `unum.duration.seconds` | Histogram | Processing time distribution |
| `unum.errors` | Counter | Failed executions, labelled by tool and error category |
| `unum.json.nodes` | Histogram | Distribution of JSON document complexity |
| `unum.diff.changes` | Counter | Total lines added/removed/modified |
| `unum.web.uploads` | Counter | File uploads to the hosted web UI |

### Web mode only

HTTP requests to the web UI also emit:
- Per-request latency histograms (via W3C Trace Context middleware)
- Request counts per endpoint
- Child spans for compute-heavy operations (upload, diff compute, hash derive)

Page views, referrers, and browser information are tracked by Umami (web analytics) via a JS snippet on the hosted site. Server-side upload and compute events are also sent to Umami.

## What is NOT collected

- File paths or filenames
- File contents
- jq expressions (`--query` flag: only that `--query` was used is recorded)
- Hash input strings (only input length is recorded in web mode)
- Clipboard contents
- IP addresses
- Personally identifiable information of any kind

## Checking and changing it

```bash
unum telemetry status   # whether it is on, why, and where it would be sent
unum telemetry off      # disable and persist the choice
unum telemetry on       # re-enable
```

`unum telemetry off` also deletes the stored client id.

On the first run that would send anything, unum prints a one-time notice disclosing the client id, what it is for, and that turning telemetry off deletes it.

## How to opt out

In order of precedence:

```bash
# 1. Per-invocation flag
unum json --no-telemetry file.json

# 2. Environment variable (consoledonottrack.com standard)
export DO_NOT_TRACK=1

# 3. unum-specific environment variable
export UNUM_NO_TELEMETRY=1

# 4. Persistent config (~/.config/unum/config.json)
unum telemetry off
```

Both environment variables accept **any non-empty value**, following the `NO_COLOR` convention — `DO_NOT_TRACK=0` still opts out. Any of the above is sufficient to fully disable telemetry; no data is sent when disabled.

Telemetry starts early enough in the run that `--no-telemetry` is known before a client id is generated or an endpoint contacted. **Opting out before the first run leaves nothing on disk.**

## Hash history is separate

`unum hash` keeps a local history file of inputs so the TUI can offer them again. That file never leaves your machine and is not telemetry, but it is plaintext on disk — inputs may be things you would rather not keep.

```bash
unum hash mystring --no-history    # derive without recording this input
unum hash --clear-history          # delete the history file
export UNUM_NO_HASH_HISTORY=1      # never record
```

It can also be turned off permanently with `"hash_history": false` in the config file. See [unum hash](unum-hash).

## Web servers

The `--web` modes bind to loopback. Binding beyond it is opt-in, because unrelated dev tooling exports `PORT` and a stray value must never publish your data to the network:

| Condition | Bind |
|---|---|
| *(default)* | `127.0.0.1` |
| `UNUM_BIND` set | The named interface |
| `PORT` **and** `UNUM_ENV` set | `0.0.0.0` |

`PORT` alone changes the port but not the interface. A non-loopback bind warns on stderr and disables auto-opening the browser.

The Prometheus `/metrics` endpoint registers only where something actually scrapes it — a public bind, or `UNUM_METRICS` set explicitly. A loopback dev server does not expose it.

## Infrastructure

Telemetry data is stored on a self-hosted server (Hetzner, EU) and is never shared with third parties. The stack:

- **OTel Collector** — receives telemetry from all sources
- **Prometheus** — stores metrics (request latency, invocation counts, error rates)
- **Tempo** — stores distributed traces (tool invocations with attributes, child spans)
- **Loki** — log aggregation (reserved for future use)
- **Grafana** — internal dashboards (not publicly accessible)
- **Umami** — web page analytics for the hosted site only

The OTLP ingest endpoint (`otel.riddellious.dev`) is write-only and protected by bearer token + Cloudflare WAF rate limiting. No query interface is publicly accessible.

## Standards

- **W3C Trace Context** — `traceparent` / `tracestate` propagated on web requests
- **DO_NOT_TRACK** — honoured per [consoledonottrack.com](https://consoledonottrack.com)
- **OTel Semantic Conventions v1.26.0** — standard attribute names
