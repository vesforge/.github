# VesForge

Production-grade, zero-bloat **Go** modules and **Laravel Go** adapters for microservices, logistics, and distributed systems.

## Design Principles

- **Pure Go Core**: Business logic, concurrency primitives, and state machines depend on the Go standard library (`net/http`, `context`, `database/sql`) — no heavy framework lock-in.
- **Thin Framework Adapters**: Integrations with [Laravel Go](https://go.laravel.com) live in isolated `*/laravel` sub-modules so plain Go services never pull extra dependencies, and pre-1.0 framework updates only bump the adapter tag.
- **Multi-Module Broker Drivers**: Heavy SDKs (Kafka, NATS, RabbitMQ, Redis) are separated into independent sub-modules (`drivers/*`) so you only download what you use.
- **Concurrency & Crash-Safety First**: Designed around explicit leases, `SKIP LOCKED` polling, deterministic deduplication, exponential backoff, dead-letter queues, and race-tested middleware.

## Modules

| Repository | Import Path | Status | Description |
| --- | --- | --- | --- |
| [vesforge/outbox](https://github.com/vesforge/outbox) | `github.com/vesforge/outbox` | Active (pre-release) | Transactional Outbox, Inbox deduplication & HTTP Idempotency middleware with Postgres/MySQL stores, NATS JetStream driver & Laravel Go adapter |
| [vesforge/fsm](https://github.com/vesforge/fsm) | `github.com/vesforge/fsm` | Active (pre-release) | Stateless generic Finite State Machine with graph validation, optimistic locking, transition audit logs, Mermaid/DOT export & Laravel Go adapter |
| [vesforge/webhooks](https://github.com/vesforge/webhooks) | `github.com/vesforge/webhooks` | Active (pre-release) | Inbound signature verification (Standard Webhooks v1, Stripe, GitHub, Shopify) & SSRF-hardened outbound delivery with retries, DLQ, circuit breaker & Laravel Go adapter |
| [vesforge/resilience](https://github.com/vesforge/resilience) | `github.com/vesforge/resilience` | Active (pre-release) | Circuit breaker, bulkhead, adaptive retry & budget, Google SRE throttling, timeout budgets, hedged requests, composable `net/http.RoundTripper` & Laravel Go adapter |

## Quick Example (`vesforge/outbox`)

```bash
go get github.com/vesforge/outbox
```

```go
store := core.NewMemoryStore()

ob, err := core.NewOutbox(store)
_, err = ob.Publish(ctx, core.Message{
    Topic:        "shipment.created",
    AggregateKey: "shp-1001",
    Payload:      []byte(`{"id":"shp-1001"}`),
})
```

## Contributing & License

Maintained by [@vesviet](https://github.com/vesviet). Issues and pull requests are welcome across all repositories.

All modules are released under the **MIT License** unless noted otherwise in the repository.
