---
name: add-bounded-context
description: Add a new BrewUp-style module (bounded context) to the CJ-BEER-COMPANY modular monolith — e.g. Payment or Shipping from the book's context map.
---

# Add a module (bounded context)

Mirror an existing module — `internal/warehouses` is the complete example
(aggregate + saga), `internal/sales` the simpler one with an inbound
`integration/` package. Follow `.claude/rules/architecture.md`. A new
module is a boundary decision: the Architect records it as an ADR in
`docs/adr/` (next free number) before code lands.

## 1. Shared kernel — `internal/<module>/sharedkernel/`

- `customtypes.go`: strongly named wrappers (`PaymentId{Value uuid.UUID}`)
  — see `internal/sales/sharedkernel/customtypes.go`.
- `commands/`: imperative structs embedding `muflone.CommandBase`, built
  with `muflone.NewCommandBase(id, commitId)` in a `New*` constructor,
  `MessageName()` = `"<module>.<verb_noun>"`.
- `events/`: past-tense structs embedding `muflone.DomainEventBase`.
- `integrationevents/`: separate types for anything other modules consume.

Imports allowed here: `muflone`, `internal/shared` only.

## 2. Domain — `internal/<module>/domain/`

- Event-sourced aggregate (copy `domain/availability.go`): `StreamName`
  const, `New<Aggregate>()` binding the router, a factory/method that
  validates the invariant (`muflone.ErrInvalid` constants) then
  `RaiseEvent`, and `Route` type-switching to apply methods — the ONLY
  place state is assigned.
- `commandhandlers/`: one handler per command — `GetByID` (create on
  `muflone.ErrAggregateNotFound`), call the aggregate,
  `repository.Save(ctx, aggregate, uuid.New())`. Handlers are idempotent;
  business refusals log/commit a fact and return nil, infrastructure
  errors propagate.
- Multi-aggregate process? Add a saga aggregate here and its handler in
  `sagas/` (see `warehouses/domain/order_allocation_saga.go`, ADR-0008).

## 3. Read model — `internal/<module>/readmodel/`

- `dtos/` (query shapes), `services/` with BOTH adapters: in-memory
  (`sync.RWMutex`) and Postgres (with `Reset(ctx)` for rebuilds) — see
  `warehouses/readmodel/services/`.
- `eventhandlers/`: project each domain event (idempotent upserts).

## 4. Facade, module, rebuild

- `facade.go`: inbound JSON shape → command, `bus.Send`, query
  pass-through; returns `muflone.ErrInvalid` for bad input.
- `module.go`: `NewEventRegistry()` registering every stored event;
  `Register(injector, bus)` choosing in-memory vs Postgres on
  `cfg.DBURL` (durable mode ⇒ `NewPostgresEventStore` + **nil publisher**,
  the outbox publishes); `muflone.RegisterCommandHandler`,
  `muflone.RegisterDomainEventHandler` (projections + integration
  publishers), `bus.SubscribeIntegrationEvent` (inbound reactions);
  `do.Provide` the Facade.
- `rebuild.go`: `RebuildReadModel(...)` replaying the module's streams
  through its projectors (skip saga streams).

## 5. Wire the edges

- `internal/app/app.go`: call `<module>.Register(injector, bus)` and pass
  the facade to `rest.NewRouter`.
- `internal/rest/endpoints.go`: a `/v1/<module>` group calling the facade
  only, each route behind `requireRole(...)`; new roles in
  `internal/rest/auth.go` AND `docker/keycloak/realm.json`.
- `cmd/rebuild/main.go`: `Reset` + `RebuildReadModel` for the new module.

## 6. Persist

New Atlas migration in `migrations/versions/` (projection tables, no FKs to
other modules), then `task migrate:hash`. The event store/outbox tables
are shared and need no change.

## 7. Test (100% coverage is gated)

- Specification tests per command (`*_specification_test.go`,
  Given/When/OnHandler/Expect) incl. refusal + redelivery paths.
- `sqlmock` tests for the Postgres read-model service; facade, module and
  rebuild tests (copy the `warehouses/*_test.go` set).
- An e2e scenario in `tests/e2e_flow_test.go` if it joins the choreography.
- Extend `tests/architecture_test.go`: isolation tests for the new module
  (both directions with existing modules), REST-only-through-facade, and
  add it to the `TestModuleLayeringIsCompliant` loop.

## 8. Document and verify

Update `docs/architecture/overview.md` and `docs/architecture/events.md`
(every new command/event/topic), then run `.claude/commands/quality-gate.md`.
