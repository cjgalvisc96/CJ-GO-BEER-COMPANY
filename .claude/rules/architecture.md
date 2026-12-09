# Architecture Rules (non-negotiable)

This repo is the Go rendition of the book's BrewUp application (modular
monolith + CQRS + event sourcing). Keep it that way. Rules 1, 2, 6 and 7
are enforced by the fitness functions in `tests/architecture_test.go`
(`task check:architecture`) — never weaken a test to make a change pass;
fix the change. The rationale for each rule lives in `docs/adr/`.

## Boundaries

1. **Module isolation** — `internal/sales` and `internal/warehouses` never
   import each other, `internal/app`, or `internal/rest`. Cross-module
   communication is integration events on the service bus; consumers own
   their contract structs (e.g. `sales/integration` declares the topics it
   listens to).
2. **Module shape and layering** — every module keeps the BrewUp split,
   with dependencies pointing one way (`TestModuleLayeringIsCompliant`):
   - `sharedkernel/` (customtypes, `commands/`, `events/`,
     `integrationevents/`) → only `muflone` and `internal/shared`; it IS
     the published language.
   - `domain/` (event-sourced aggregates + `commandhandlers/`) → sharedkernel;
     never readmodel, integration, or sagas.
   - `readmodel/` (`dtos/`, `eventhandlers/`, `services/`) → sharedkernel;
     never domain.
   - optional `integration/` (inbound reactions — sends commands only, never
     touches domain or readmodel) and `sagas/` (drives saga aggregates +
     commands, never the read model).
   - `facade.go`, `module.go` (wiring), `rebuild.go` (projection replay).
3. **`internal/shared` is a leaf** — true cross-module value objects only
   (`customtypes`: `Quantity`, `Price`, `Page`); it imports nothing inside
   the repo. Don't grow it with module concepts.
4. **`internal/muflone` stays generic** — it imports no business module and
   not `internal/shared`, `rest`, or `app`.

## Write side

5. **Event sourcing is the only write path** — aggregates change state
   exclusively via `RaiseEvent` + apply methods dispatched by `Route`; no
   setters, no field writes outside apply. Repositories are
   `muflone.Repository` (GetByID/Save) — the write model runs no queries.
6. **Commands vs events** — commands imperative (`CreateSalesOrder`), one
   handler, producer-consumer; events past tense (`SalesOrderCreated`),
   pub/sub. Both carry `aggregateId` + `commitId`. Message names are
   `"<module>.<snake_case>"` and are public contracts.
7. **Domain events stay home; integration events are separate types** even
   when the shape matches — never publish a domain event across modules.
8. **Stored events are forever** (ADR-0007) — every persisted event is
   registered in the module's `NewEventRegistry()`. An incompatible shape
   change keeps the old payload and registers an upcaster
   (`EventRegistry.RegisterUpcaster`); never migrate or rewrite stored
   events.
9. **Publishing goes through the outbox in durable mode** (ADR-0012) — with
   `DB_URL` set, `PostgresEventStore.Append` writes the outbox in the same
   transaction and the `OutboxRelay` publishes; repositories get a `nil`
   publisher. Never add a direct publish next to a `Save` (that is the
   dual-write the outbox removed). In-memory mode publishes directly.
10. **At-least-once delivery ⇒ idempotent handlers** — every command,
    projection, and saga handler must tolerate redelivery (ADR-0008/0009/0012).
    Business refusals are recorded/logged and **acked** (return nil);
    only infrastructure failures return an error for retry → dead letter.
11. **Cross-aggregate processes are sagas with compensation** (ADR-0008) —
    no distributed transactions, no process manager.

## Read side and edges

12. **REST depends only on facades** (`internal/rest` →
    `sales.Facade` / `warehouses.Facade`). No business logic in endpoints;
    facades build commands and query read models.
13. **Reads are eventually consistent** — writes return the (optionally
    client-supplied) aggregate id; callers poll projections. Never make a
    command handler feed a response synchronously.
14. **RBAC at the edge** (ADR-0010) — every `/v1` route is gated by
    `requireRole` with the roles in `internal/rest/auth.go`
    (`viewer`, `sales-manager`, `warehouse-operator`); new roles also go in
    `docker/keycloak/realm.json`. Health/readiness/metrics stay open.
15. **Composition root only in `internal/app` + `module.go`** — the
    `samber/do` injector is never passed into domain/readmodel code.
16. **Migrations** (Atlas, `migrations/versions/`): event store, outbox,
    dead letters, projection tables — no FKs across modules; never edit an
    applied migration — add a new one, then `task migrate:hash`.
