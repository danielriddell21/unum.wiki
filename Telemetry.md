# Telemetry

unum collects anonymous usage telemetry by default. This page explains what is collected, what is not, and how to opt out.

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
echo '{"telemetry": false}' > ~/.config/unum/config.json
```

Any of the above is sufficient to fully disable telemetry. No data is sent when disabled.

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
