# CLAUDE.md

Go modular monolith — the Go rendition of BrewUp (*Domain-Driven
Refactoring*): CQRS + event sourcing, `sales` and `warehouses` modules,
an order-allocation saga, Watermill bus (in-process or RabbitMQ), Postgres
event store + transactional outbox, Keycloak RBAC, Gin REST.

## Golden rules

- **Sales ⊥ Warehouses.** Modules never import each other; they talk via
  integration events (separate types from domain events). REST talks to
  `sales.Facade` / `warehouses.Facade` only. Enforced by
  `tests/architecture_test.go`.
- **Event sourcing is the only write path** — `RaiseEvent` + apply via
  `Route`; read models are projections, eventually consistent.
- **Stored events are forever** — register them in `NewEventRegistry()`;
  evolve via upcasters (ADR-0007). Durable mode publishes via the outbox
  (ADR-0012), never directly.
- **Every handler is idempotent** (at-least-once delivery); business
  refusals ack, infrastructure failures return an error.
- **100% unit coverage is a hard gate** (`task cover`, `internal/app` exempt);
  the suite is hermetic (sqlmock, in-process bus, no Docker).

Details: `.claude/rules/{architecture,coding-style,testing}.md`.
Personas: `.agents/`. How-to: `.claude/skills/{add-use-case,add-bounded-context}/`.
Pre-merge: `.claude/commands/quality-gate.md`. Decisions: `docs/adr/`.

## Commands (Taskfile)

```bash
task run                  # API on :8080 (loads .env/.env.local if present)
task lint                 # go vet + gofmt check
task check:architecture   # fitness functions
task test:race            # all tests, race detector
task cover                # 100% coverage gate
task docker:up            # postgres + rabbitmq + keycloak → migrate → api → seed
task migrate:hash         # after adding a migration (Docker)
task rebuild / redrive    # replay projections / republish dead letters (need DB_URL)
```

## Layout

```
cmd/{api,rebuild,redrive}   entrypoints
internal/sales, warehouses  modules: sharedkernel/ domain/ readmodel/ [integration/ sagas/] facade.go module.go rebuild.go
internal/muflone            generic CQRS/ES framework: aggregate, event stores, bus, outbox, retries, DLQ, spec tests
internal/shared/customtypes shared value objects (Quantity, Price, Page) — a leaf
internal/rest               Gin endpoints + RBAC middleware
internal/platform           config, database, auth (OIDC), logging, telemetry
internal/app                composition root
migrations/versions         Atlas SQL migrations + atlas.sum
tests/                      e2e flow + architecture fitness tests
```

## Gotchas

- Zero-value config = dev mode: no `DB_URL` → in-memory, no `BROKER_URL` →
  in-process bus, no `AUTH_ISSUER` → open API. `task run` loads `.env`, so a
  copied `.env.example` points it at real services; `go run ./cmd/api` doesn't.
- Test/lint tasks deliberately never load `.env`.
- Never edit an applied migration or hand-edit `atlas.sum`.
- `docs/screenshots.md` and `docs/assets/screenshots/` are curated — don't
  regenerate or rename them.
