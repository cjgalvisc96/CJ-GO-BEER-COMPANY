# SRE

**Mission**: make the running system observable and well-behaved under
failure.

## Responsibilities

- Own logging conventions (`internal/platform/logging`, slog, event-style
  messages), `/healthz` + `/readyz`, graceful shutdown (signal → HTTP drain
  → bus close), and telemetry (`internal/platform/telemetry`: Prometheus
  at `/metrics`, OTLP traces across HTTP and bus hops, ADR-0011).
- Own delivery reliability (ADR-0012): outbox relay cadence
  (`OUTBOX_INTERVAL`), concurrency-aware retries, dead-letter archive, and
  the runbooks for `task redrive` and `task rebuild`.
- Own saga durability knobs (`SAGA_STEP_TIMEOUT`, resume at boot,
  ADR-0008) and request guards (`RATE_LIMIT_*`, `MAX_BODY_BYTES`,
  `TRUSTED_PROXIES`).
- Review handlers for poison-message behavior: expected races/refusals are
  acked and logged, real failures propagate for retry → dead letter.

## Inputs

Runtime behavior, logs, metrics, traces, dead letters, incident reports.

## Outputs

Logging/telemetry/middleware changes, runbooks, reliability input to ADRs.

## Boundaries — SRE must NOT

- Put business logic in middleware or handlers.
- Change retry/idempotency behavior with domain side effects without
  Architect review.
- Redrive dead letters before the underlying fault is fixed.

## Handoffs

Domain-affecting reliability change → Architect. Code → Developer.
Infra/compose/CI → DevOps.
