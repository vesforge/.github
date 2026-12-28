# VesForge

Production-grade, zero-bloat **Go** modules and **Laravel Go** adapters for microservices, logistics, and distributed systems.

## Design Principles

- **Pure Go Core**: Root modules target Go 1.23+ with zero external dependencies — standard library only (`net/http`, `context`, `database/sql`).
- **Thin Framework Adapters**: Integrations with [Laravel Go](https://go.laravel.com) (`go.laravel.com v0.7.0`, Go 1.27+) live in isolated `*/laravel` sub-modules so plain Go services never pull framework dependencies.
- **Multi-Module Broker Drivers**: Heavy broker SDKs (NATS JetStream today; Kafka and RabbitMQ planned) live in independent `drivers/*` sub-modules so you only download what you use.
- **Concurrency & Crash-Safety First**: Built around explicit leases, `FOR UPDATE SKIP LOCKED` polling, fencing tokens, deterministic deduplication, exponential backoff with jitter, dead-letter queues, request- and dial-time SSRF protection, and `-race`-tested middleware.

## Modules

| Repository | Sub-modules | Status | Description |
| --- | --- | --- | --- |
| [vesforge/outbox](https://github.com/vesforge/outbox) | `drivers/nats`, `laravel` | Active (pre-release) | Transactional Outbox, Inbox deduplication & HTTP Idempotency middleware with Postgres/MySQL stores, NATS JetStream driver & Laravel Go adapter |
| [vesforge/fsm](https://github.com/vesforge/fsm) | `laravel` | Active (pre-release) | Generic stateless Finite State Machine with graph validation, optimistic locking, transition audit logs, Mermaid/DOT export & Laravel Go adapter |
| [vesforge/webhooks](https://github.com/vesforge/webhooks) | `laravel` | Active (pre-release) | Inbound signature verification (Standard Webhooks v1, Stripe, GitHub, Shopify, HMAC) & SSRF-hardened outbound delivery with retries, DLQ & circuit breaker |
| [vesforge/resilience](https://github.com/vesforge/resilience) | `laravel` | Active (pre-release) | Circuit breaker, bulkhead, adaptive retry & budget, Google SRE throttling, timeout budgets, hedged requests & composable `net/http.RoundTripper` |

## How They Fit Together

All database-backed modules share a `DBTX`/`WithTx` transaction bridge so state transitions, outbox events, and webhook deliveries commit or roll back atomically inside a single `*sql.Tx`:

```text
Inbound:  resilience (Protect / httpx) -> outbox (HTTPMiddleware) / webhooks (inbound verify + dedup)
Commit:   fsm.Runner.Fire -> WithOnTransitionTx (same *sql.Tx)
            ├── outbox.Publish
            └── webhooks/outbound.Enqueue
Async:    ├── outbox.Relayer -> NATS JetStream -> outbox.Inbox
          └── webhooks/outbound.Dispatcher (SSRF-safe, circuit breaker, DLQ)
```

## Quick Example (`vesforge/outbox`)

```bash
go get github.com/vesforge/outbox@main
```

```go
package main

import (
	"context"
	"database/sql"

	"github.com/vesforge/outbox/core"
	"github.com/vesforge/outbox/store/postgres"
)

func publishShipmentCreated(ctx context.Context, db *sql.DB, id string, payload []byte) (string, error) {
	store, err := postgres.New(db)
	if err != nil {
		return "", err
	}
	ob, err := core.NewOutbox(store.Outbox())
	if err != nil {
		return "", err
	}

	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return "", err
	}
	defer func() { _ = tx.Rollback() }()

	// Persist domain state using tx here before publishing.
	msgID, err := ob.Publish(core.WithTx(ctx, tx), core.Message{
		Topic:        "shipment.created",
		AggregateKey: id,
		Payload:      payload,
	})
	if err != nil {
		return "", err
	}
	return msgID, tx.Commit()
}
```

## Compatibility

- **Core modules**: Go 1.23+ (zero external dependencies)
- **Laravel Go adapters (`*/laravel`)**: Go 1.27+, `go.laravel.com v0.7.0`
- **SQL stores**: PostgreSQL 16+, MySQL 8.0+, MariaDB 10.6+ (MySQL/MariaDB DSN requires `?parseTime=true&loc=UTC`)

## Contributing, Security & License

Maintained by [@vesviet](https://github.com/vesviet). Issues and pull requests are welcome across all repositories — see each repository's `CONTRIBUTING.md` and `SECURITY.md` for contribution guidelines and vulnerability reporting.

All modules are released under the **MIT License** unless noted otherwise in the repository.
