# Testing Rules

Full strategy: `docs/development/testing.md`. Gates: `task test:race` and
`task cover` (both run in CI).

## Coverage gate — 100%, enforced

- `task cover` (`scripts/coverage_gate.sh`) fails unless **every function**
  in `internal/...` is at 100% (`-coverpkg`, so spec, e2e and fitness tests
  all count). Only `internal/app` and `cmd/` are exempt.
- New error branches must be made reachable with a fake (failing store,
  closed bus, failing projection writer, `sqlmock` error) — never leave
  them uncovered, never add exemptions or lower the bar.

## The pyramid

- **Specification tests for every aggregate behavior** —
  `muflone.CommandSpecification` in
  `internal/<module>/domain/commandhandlers/*_specification_test.go`:
  Given past events, When a command, OnHandler, Expect the committed events
  (or `ExpectedError` + nothing committed). Run through the real command
  handler and in-memory event store; never mock the aggregate.
- **Business refusals ack, failures nack** — a domain refusal (e.g. not
  enough stock → `QuantityNotFound`) commits/logs and returns nil to the
  bus; only infrastructure failures propagate for retry. Test both, plus
  redelivery (idempotency).
- **Cross-module behavior is proven end-to-end** in `tests/e2e_flow_test.go`
  through the HTTP endpoints (`app.New` + `httptest`, in-memory, no
  services), asserting on read models with `require.Eventually` — never
  bare sleeps as assertions.
- **Fitness functions guard the structure** (`tests/architecture_test.go`,
  `task check:architecture`); extend them when adding a module or layer.

## Hermetic by default

- The suite needs no Docker, Postgres, RabbitMQ, or Keycloak: Postgres
  adapters are tested with `go-sqlmock`, the bus runs on the in-process
  transport, and RBAC against a fake `TokenVerifier`
  (`internal/rest/auth_test.go`) or locally signed keys
  (`internal/platform/auth/auth_test.go`). Don't add tests that
  require a live service — those paths are covered by CI's migrations and
  compose smoke jobs.
- Test tasks never load `.env` (see `Taskfile.yml`); don't make tests
  depend on environment variables being set.

## Conventions

- **`task test:race` must pass** — read-model services and the event store
  are shared by HTTP readers and bus handlers.
- Prefer black-box `package x_test`; white-box tests (in-package, or
  `*_internal_test.go`) only to reach unexported fault paths.
- testify style: `require` for preconditions, `assert` for verdicts.
- Tests ship in the same change as the code. Don't weaken assertions or
  stretch timeouts to make a flaky test pass — fix the cause.
