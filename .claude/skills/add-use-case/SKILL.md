---
name: add-use-case
description: Add a command (write) or query (read) to an existing module, BrewUp-style.
---

# Add a use case

Works inside `internal/sales` or `internal/warehouses`. Follow
`.claude/rules/architecture.md`; copy from the nearest existing use case
(e.g. `CreateSalesOrder` end to end).

## Command (write side)

1. **Command** in `sharedkernel/commands/`: struct embedding
   `muflone.CommandBase`, imperative `MessageName()`
   (`"<module>.<verb_noun>"`), `New*` constructor taking the typed
   aggregate id + `commitId uuid.UUID`.
2. **Domain event(s)** in `sharedkernel/events/`: past tense, embedding
   `muflone.DomainEventBase`; carry the resulting state (the availability
   events carry the NEW cumulative quantity, so projections are upserts).
   **Register each in the module's `NewEventRegistry()`** (`module.go`) —
   unregistered events can't be rehydrated from Postgres.
   Changing an existing event incompatibly? Keep the old shape readable via
   `registry.RegisterUpcaster` (ADR-0007).
3. **Aggregate method** in `domain/`: validate the invariant
   (`muflone.ErrInvalid`), then `RaiseEvent(...)`. Add the event to the
   `Route` type-switch and write its apply method — state is assigned only
   there. Make it idempotent for redelivered commands.
4. **Command handler** in `domain/commandhandlers/`: load (or create on
   `muflone.ErrAggregateNotFound`) the aggregate, call the method,
   `Save(ctx, aggregate, uuid.New())`. Register it in `module.go` with
   `muflone.RegisterCommandHandler`. Never publish from the handler — the
   repository (in-memory) or outbox (durable) does it.
5. **Projection**: extend/add a read-model event handler + dto + BOTH
   service adapters (in-memory and Postgres), register with
   `muflone.RegisterDomainEventHandler`, and add the event to the
   `switch` in the module's `rebuild.go`. New columns/tables → a new
   migration in `migrations/versions/` + `task migrate:hash`.
6. **Integration**: if other modules must react, add a SEPARATE type in
   `sharedkernel/integrationevents/` and a publisher handler in
   `module.go` — never publish the domain event outward. The consumer
   declares its own contract struct + topic constant.
7. **Facade + endpoint** if user-facing: facade method building the
   command; route in `internal/rest/endpoints.go` behind
   `requireRole(verifier, Role…)`, returning the aggregate id (reads are
   eventually consistent).
8. **Tests**: specification test (Given/When/OnHandler/Expect) including
   the refusal path (`ExpectedError`, or ack-with-fact-committed) and
   redelivery; projection + `sqlmock` Postgres tests; facade/endpoint
   tests incl. 401/403; an e2e test in `tests/e2e_flow_test.go` if it joins
   a flow. Every new branch must be covered (`task cover`).
9. **Docs**: add the message to `docs/architecture/events.md`.

## Query (read side)

1. Add the method to the read-model service — both in-memory and Postgres
   adapters — and to the facade's query interface. Lists take a
   `customtypes.Page` and the endpoint answers `{items, limit, offset}`
   (`pageOf` / `paged` in `internal/rest/endpoints.go`).
2. Expose it in `internal/rest` behind the `viewer` role; a miss returns
   `muflone.ErrNotFound` (→ 404).
3. Queries never touch the event store or the aggregate — read models only.
4. Test both adapters and the endpoint.

## Verify

Run `.claude/commands/quality-gate.md`.
