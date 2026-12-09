# Coding Style

Floor: `task lint` (go vet + gofmt) must pass; CI also runs `staticcheck`
and fails on an untidy `go.mod`/`go.sum`. No custom formatting.

- **Go proverbs first**: accept interfaces, return structs; small interfaces
  declared at the consumer (e.g. `availabilityReadModel` in
  `warehouses/module.go`, `RebuildableStore` in `rebuild.go`); errors are
  values — wrap with `%w`, compare with `errors.Is` (`muflone.ErrAggregateNotFound`,
  `muflone.ErrConcurrency`, `muflone.ErrNotFound` → 404); invariant
  violations are `muflone.ErrInvalid` constants.
- **Constructor injection only** — `New*` constructors take their
  dependencies (repository, bus, logger). No globals; the `samber/do`
  injector is used only in `module.go` and `internal/app`.
- **Custom types mirror the book's records** — strongly named wrappers with
  a `Value` field (`SalesOrderId{Value uuid.UUID}`, `BeerName{Value string}`)
  in each module's `sharedkernel/customtypes.go`, so ids of different
  aggregates can't be mixed. Shared value objects (`Quantity`, `Price`,
  `Page`) live in `internal/shared/customtypes`. `Price` is
  `float64` + currency, as in the book — don't introduce a parallel money
  type; changing the representation is an ADR.
- **Names = ubiquitous language of the book**: commands/events keep
  BrewUp's names (`UpdateAvailabilityDueToSalesOrder`, `QuantityNotFound`,
  `AvailabilityCompensated`) — never `Update`, `Process`, `HandleStuff`.
- **Configuration**: every knob is an env var read in
  `internal/platform/config`; its zero value means disabled/dev default
  (in-memory, in-process bus, open API) and setting it turns on production
  behavior (ADR-0011). Document new vars in `.env.example`.
- **SOLID/DRY/KISS/YAGNI as applied here**: prefer duplication over a shared
  abstraction across modules (DRY stops at the module boundary); don't add
  configuration, generics, or indirection for needs that aren't real (no
  repository base classes, no process manager for a linear saga). Reliability
  machinery that exists — outbox, retries, dead letters, upcasters — was
  added by ADR for a concrete failure mode; extend it, don't duplicate it.
- **Comments state constraints**, not narration: why an invariant exists,
  what a race means, which ADR/book chapter a choice comes from — not what
  the next line does.
- **Logging**: the injected `*slog.Logger`, event-style messages
  (`warehouses.compensation_applied`, `sales.allocation_completed`), typed
  attrs (`slog.String("sales_order_id", …)`), ids as strings. No
  `fmt.Println` / `log.Printf`.
