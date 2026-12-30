# cofiswarm-infer-sglang

Go sidecar that announces SGLang engine health and metadata to Cofiswarm (HTTP and optional NATS bus). It does not run SGLang or proxy inference traffic.

**Author:** Bret Kuhne, Coficube LLC  
**Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/)** — a self-supporting Go module of the larger Cofiswarm application.

## What it does

`cofiswarm-infer-sglang` fronts an already-running OpenAI-compatible SGLang server:

- Probes the engine with `GET {server}/v1/models` (3s timeout) and reports whether it is reachable.
- Exposes process liveness separately from engine availability (so a briefly-down model server does not look like the sidecar itself died).
- Runs in one of two modes:
  - **HTTP (default):** `GET /healthz` and `GET /v1/info` on a listen address you set.
  - **Bus (`-bus`):** connects to NATS, announces as component `infer-sglang`, and serves request/reply on `swarm.observer.infer.sglang.health` and `swarm.observer.infer.sglang.info`.
- Optionally posts carrier presence over `COFISWARM_BRIDGE_URL` in HTTP mode (no-op when unset).

It does **not** start SGLang, load models, or handle chat/completions.

## How it fits in Cofiswarm

Cofiswarm uses small Go modules as swarm components. This one is the `infer-sglang` role: other Cofiswarm pieces discover SGLang through the observer bus or HTTP metadata, while the real model server remains a separate process. See the desktop overview: [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).

## Requirements

- Go **1.25.0** or newer (module declares `go 1.25.0`)
- Network access to fetch `github.com/keepdevops/cofiswarm-observer-sdk` (and its NATS dependencies) on first build
- For bus mode: a reachable NATS server (default `nats://127.0.0.1:4222`)
- For a useful `available: true` info reply: an SGLang (or compatible) server answering `GET /v1/models`

## Install / build

From the repository root:

```bash
go build -o cofiswarm-infer-sglang ./cmd/cofiswarm-infer-sglang
```

Or install into `GOBIN` (defaults to `$(go env GOPATH)/bin`):

```bash
go install ./cmd/cofiswarm-infer-sglang
```

Tests:

```bash
go test ./...
make test   # asserts test/standalone/ XDG layout dirs exist
```

## Usage

HTTP mode requires a listen address via `-listen` or `COFISWARM_INFER_LISTEN` (no default port — avoids colliding with model servers):

```bash
./cofiswarm-infer-sglang -listen :9089
```

With an SGLang-compatible server on the default probe URL (`http://127.0.0.1:30000`):

```bash
curl -sS http://127.0.0.1:9089/healthz
# ok

curl -sS http://127.0.0.1:9089/v1/info
# {"schema_version":"1.0.0","ok":true,"engine":"sglang","server":"http://127.0.0.1:30000","available":true}
```

Same listen via env:

```bash
COFISWARM_INFER_LISTEN=:9089 ./cofiswarm-infer-sglang
```

Bus mode (needs NATS; without a broker this exits with a connect error):

```bash
./cofiswarm-infer-sglang -bus
# or: ./cofiswarm-infer-sglang -bus -nats nats://127.0.0.1:4222
```

SIGINT / SIGTERM shut the process down cleanly (HTTP drain; bus goodbye).

## Configuration

| Name | Mode | Meaning |
|------|------|---------|
| `-listen` / `COFISWARM_INFER_LISTEN` | HTTP | Bind address for `/healthz` and `/v1/info` (required in HTTP mode) |
| `-bus` | Bus | Use NATS observer bus instead of HTTP |
| `-nats` | Bus | NATS URL (default `nats://127.0.0.1:4222`) |
| `COFISWARM_SGLANG_SERVER_URL` | Both | Base URL of the engine to probe (wins over port) |
| `COFISWARM_INFER_PORT` | Both | Used when `COFISWARM_SGLANG_SERVER_URL` is unset; builds `http://127.0.0.1:<port>` (default port `30000`) |
| `COFISWARM_BRIDGE_URL` | HTTP | Optional zmq-bridge base for observer presence; blank disables it |

The binary does not read config, state, or log files. `test/standalone/` is an XDG-shaped sandbox used by layout tests only (`config/`, `share/`, `state/`, plus `opt/` and `run/` skeletons).

## Status / limitations

- **Metadata sidecar only** — no inference API, no process supervisor for SGLang.
- **Bus mode unverified end-to-end here** without a local NATS broker; connect failure without NATS is expected.
- **`Makefile` `test` target** only checks directory layout; unit coverage lives in `go test ./...` (`internal/bus`).
- **`internal/engine`** has no dedicated `_test.go`; behavior is covered through bus handler tests.
- Engine “available” means `GET /v1/models` returned 2xx within 3 seconds — not a guarantee of GPU readiness or model quality.

## License

Apache License 2.0. See [LICENSE](LICENSE).

Copyright 2026 Bret Kuhne, Coficube LLC.
