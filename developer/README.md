# ops — developer guide

Status: draft. Generated for org-wide developer automation; review before turning this into a PR.

## Purpose

Operations surface for applications: readiness/liveness probes and Prometheus metrics exposed over HTTP via OpenAPI and srv-http transport. The module provides zero-config registration through a single blank-import that wires the entire ops platform into `unique.Global`, including probe actuators, metrics aggregator, and an HTTP server exposing `/livez`, `/readyz`, and `/metrics` endpoints.

## Core types

| Entity | Role |
| --- | --- |
| `probe.Prober` | stable interface: `ProbeLive(ctx) error`, `ProbeReady(ctx) error` |
| `probe.ProbeReadiness` / `probe.ProbeLiveness` | domain ports implemented by shared infrastructure resources; aggregated sequentially, first error surfaces |
| `probe.Actuator` | implements `Prober`; collects all `ProbeReadiness`/`ProbeLiveness` via SDI many-deps |
| `metrics.Metricer` | interface: `MetricsMetrics(ctx) ([]byte, error)` for Prometheus text format |
| `metrics.MetricsContributor` | domain/transport port: `RegisterMetrics(reg *prometheus.Registry) error` |
| `metrics.Actuator` | implements `Metricer`; gathers from registry + contributors (two-pass injection) |
| `ophttp.Config` | server spec from proto leaves (`Label`/`Host`/`Port`); `DefaultConfig()` → "ops", "0.0.0.0", 8080 |
| `ophttp.Server` | ops HTTP resource; wraps inner `srvhttp.Server[*Handler]`, calls `DisableGate()` on own /readyz; `LastStart()` makes it the last starter |
| `ophttp.Handler` | HTTP handler: chi mux + oapi-codegen strict handler mapping GET /livez, /readyz, /metrics |
| `ophttp.DefaultServer` | default `*ophttp.Server` instance registered by `transport/http/use` |

## Usage

Composition root — register the full ops platform with one blank-import:

```go
import _ "github.com/omcrgnt/ops/transport/http/use"
```

This transitively imports `probe/use` and `metrics/use`, registering:
- `*prometheus.Registry` (Fixed)
- `*metrics.Actuator` (Replaceable)
- `*probe.Actuator` (Replaceable)
- `*ophttp.Handler` (Fixed)
- `ophttp.DefaultServer()` (Replaceable)

Override the default ops server from the catalog with an `ecfg`-tagged field:

```go
type AppResources struct {
    ServerHTTPOps *ophttp.Server `ecfg:"OPS_HTTP"`
}
```

Environment variables: `<PREFIX>_OPS_HTTP_LABEL`, `<PREFIX>_OPS_HTTP_HOST`, `<PREFIX>_OPS_HTTP_PORT` (prefix from `app.Pipeline.EnvPrefix`).

Domain resources implement the readiness/liveness ports and contribute metrics:

```go
func (r *Resource) ProbeReady(ctx context.Context) error {
    // readiness check
    return nil
}

func (r *Resource) ProbeLive(ctx context.Context) error {
    // liveness check
    return nil
}

func (r *Resource) RegisterMetrics(reg *prometheus.Registry) error {
    prometheus.MustRegister(r.myCounter, r.myGauge)
    return nil
}
```

## Rules

1. Import `github.com/omcrgnt/ops/transport/http/use` once at the composition root; this transitively pulls `probe/use` and `metrics/use`.
2. Actuators are replaced through the unique registry `Add` (replaces by type); `AppResources` fields cannot replace them because Actuator types implement neither `ResourceFactory` nor `Configurable`.
3. Override `DefaultServer` via an `AppResources` field (`ServerHTTPOps *ophttp.Server`) with `ecfg` tag; the catalog builder calls `BuildConfig()` and deduplication removes the default.
4. Redefine the ops port (default 8080) when the domain API occupies :8080.
5. Probe checks run sequentially; the first error from `ProbeReadiness` or `ProbeLiveness` surfaces.
6. The ops `/readyz` endpoint is never gated by other resources' readiness (the call to `DisableGate()` in `Server.ensureBuilt()`).
7. `Server.LastStart()` ensures the ops HTTP server is the last resource to start.

## Integration

- Registration: all resources enter `unique.Global()` via `MustAddFixed` / `MustAddReplaceable` from `res/unique`.
- DI resolution: `sdi.Resolve` lazily binds (not at init); ops server inner built on first `Deps`/`Inject` call, before `runner.Start`.
- Pipeline: `app.Run(&appResources, app.Pipeline{Registry: unique.Global(), ...})`; `AppResources` fields with `Configurable` (e.g. `ophttp.Server`) build from catalog and deduplicate against registered defaults.
- Transport: wraps `srvhttp.Server[*Handler]`; `HTTPMetrics` singleton registered separately in `srv-http` init; ops aggregator calls its `RegisterMetrics`.
- Dependencies (direct, go.mod): `go-chi/chi/v5`, `omcrgnt/app`, `omcrgnt/proto/gen/go`, `omcrgnt/res`, `omcrgnt/sdi`, `omcrgnt/srv-http`, `prometheus/client_golang`, `prometheus/common`. Indirect: `omcrgnt/ecfg`, `omcrgnt/runner` (via app/srv-http), `slok/go-http-metrics` (via srv-http).
