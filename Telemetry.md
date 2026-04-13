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

### Web mode only

HTTP requests to the web UI also emit:
- Per-request latency histograms (via W3C Trace Context middleware)
- Request counts per endpoint
- Active connection count

Page views, referrers, and browser information are tracked by Umami (web analytics) via a JS snippet on the hosted site.

## What is NOT collected

- File paths or filenames
- File contents
- jq expressions (`--query` flag: only that `--query` was used is recorded)
- Hash input strings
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
- **Prometheus** — stores metrics (request latency, invocation counts)
- **Loki** — stores structured trace events (tool invocations with attributes)
- **Grafana** — internal dashboards (not publicly accessible)
- **Umami** — web page analytics for the hosted site only

The OTLP ingest endpoint (`otel.riddellious.dev`) is write-only and protected by bearer token + Cloudflare WAF rate limiting. No query interface is publicly accessible.

## Standards

- **W3C Trace Context** — `traceparent` / `tracestate` propagated on web requests
- **DO_NOT_TRACK** — honoured per [consoledonottrack.com](https://consoledonottrack.com)
- **OTel Semantic Conventions v1.26.0** — standard attribute names
