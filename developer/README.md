# actuator — developer guide

Status: draft. Generated for org-wide developer automation; review before converting the PR.

## Purpose

Stable ops facade (Prober) between domain resources and transports (HTTP). Aggregates multiple implementations through type interfaces and exposes a narrow API (Ready/Health). The package is not a lifecycle runner, not an HTTP server, and not a wiring container.

## Core types

| Entity | Role |
| --- | --- |
| `Module[T]` | phantom kind marker (`struct{}`); registered through `RegisterModule[T]()` |
| `Actor[T]` | kind actor wrapping `Module[T]`; does not implement T itself |
| `RegisterModule[T]()` | adds `*Actor[T]` to defaultPool |
| `NewActor[T]()` | creates an `Actor[T]` wrapping `Module[T]` |
| `Add(v any)` | adds a domain implementation to the pool (MVP stand-in for `res.Add`) |
| `Collect[T]() ([]T, error)` | collects all pool elements assignable to T in registration order; requires prior kind registration |
| `KindRegistered[T]() bool` | checks if kind T is registered |
| `Reset()` | clears the pool for testing |
| `ErrKindNotRegistered` | returned when `Collect[T]` is called without registering kind T |

## Usage

Register kinds at package initialization (the `ops/http` package registers `Readiness` and `Health` through `init()`; blank-import is not needed):

```go
// Package-level handler snippet (actual package: http in ops/http)

func init() {
    actuator.RegisterModule[Readiness]()
    actuator.RegisterModule[Health]()
}
```

Add domain implementations to the pool manually (MVP path):

```go
actuator.Add(myDBProbe)
actuator.Add(myHTTPProbe)
```

Collect all implementations of a kind (requires prior `RegisterModule[T]()`):

```go
probes, err := actuator.Collect[opshttp.Readiness]()
```

Consumer declares dependencies as many-stubs and implements `Inject`:

```go
func (h *HTTP) Deps() []any {
    return []any{([]opshttp.Readiness)(nil), ([]opshttp.Health)(nil)}
}

func (h *HTTP) Inject(args []any) {
    h.readiness = args[0].([]opshttp.Readiness)
    h.health = args[1].([]opshttp.Health)
}
```

Run health checks on demand (fail-fast on first error):

```go
func (h *HTTP) RunHealth(ctx context.Context) error {
    for _, p := range h.health {
        if err := p.Health(ctx); err != nil {
            return err
        }
    }
    return nil
}
```

## Rules

1. Register each probe kind through `RegisterModule[T]()` in `init()` at package initialization.
2. Add domain implementations to the pool through `Add(v any)` before collecting them.
3. Call `Collect[T]()` only after registering kind T; otherwise it returns `ErrKindNotRegistered`.
4. In consumers, declare dependencies as many-stubs in `Deps() []any{([]Kind)(nil)}` and process them in `Inject`.
5. Call `Reset()` at the start of each test to clear the global pool.
6. Implement the `Readiness` or `Health` interface on each domain probe; `Collect[T]` filters by type assertion and skips kind actors.
7. Check probes on demand (HTTP handlers) rather than at startup; graceful shutdown is out of scope for this package.

## Integration

- No external dependencies; `go.mod` requires only stdlib (`context`, `errors`).
- Pipeline position: target path is `ecfg` → `builder` → `sdi.Resolve` → `runner.Run/Stop`; consumers declare `Deps()`, `sdi.Resolve` wires and calls `Inject`. The `sdi` package does not import `actuator`.
- MVP state: `defaultPool` and `Collect` are used manually; target architecture replaces this with `Prober` and `res.Registry`.