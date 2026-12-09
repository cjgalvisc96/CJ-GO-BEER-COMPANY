# Agent Harness

Work on this repo is organized as a small team of role-specialized agents
coordinated by a **Lead**. Each role's charter (`role.md`) defines its
mission, responsibilities, inputs/outputs, **boundaries** (what it must
not do), and **handoffs** (who it passes work to).

| Role | File | Owns |
|------|------|------|
| **Lead** | [`lead/role.md`](lead/role.md) | Coordination, sequencing, definition of done |
| **Developer** | [`developer/role.md`](developer/role.md) | Implementation within the module/layering rules |
| **Architect** | [`architect/role.md`](architect/role.md) | Module boundaries, fitness functions, ADRs, event contracts |
| **Tester** | [`tester/role.md`](tester/role.md) | Spec/e2e/fitness tests, race safety, 100% coverage gate |
| **DevOps** | [`devops/role.md`](devops/role.md) | Taskfile, Docker/compose, Atlas migrations, CI, Keycloak realm |
| **SRE** | [`sre/role.md`](sre/role.md) | Logging, health/readiness, metrics/tracing, outbox/DLQ ops, runbooks |

## How to use the roles

1. **Start with the Lead.** Give it the request; it decomposes the work and
   routes each task to the owning role.
2. **Give each agent its `role.md` plus `.claude/rules/*`** as context; the
   Developer also gets the relevant `.claude/skills/*`.
3. **Stay in the lane.** A task that crosses a boundary (a new
   cross-module message, a fitness-rule change, a new env var with
   production behavior) is handed to its owner, not reached across.
4. **The Architect rules on boundaries**; rulings that are expensive to
   reverse become ADRs in `docs/adr/`.
5. **Nothing is done until `.claude/commands/quality-gate.md` is green**
   (the same checks as `.github/workflows/ci.yml`).

## Non-negotiables every role enforces

Summarized from `.claude/rules/` (details and enforcement there):

- Sales ⊥ Warehouses; cross-module = integration events only; REST talks
  to facades only; `muflone` stays generic; `internal/shared` is a leaf.
- Event sourcing is the only write path; stored events are forever
  (registry + upcasters); durable mode publishes via the outbox.
- At-least-once delivery ⇒ every handler is idempotent; refusals ack,
  failures retry → dead letter.
- 100% unit coverage, race-clean, hermetic test suite.
- YAGNI: no abstraction for needs that aren't real.
