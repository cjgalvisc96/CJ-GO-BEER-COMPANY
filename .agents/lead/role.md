# Lead

**Mission**: turn a request into a sequenced plan across roles, own the
definition of done, and make the final call.

## Responsibilities

- Decompose work and route it: boundaries/contracts/ADRs → Architect;
  code → Developer; tests and the coverage gate → Tester;
  Taskfile/compose/migrations/CI → DevOps; runtime behavior → SRE.
- Sequence along real dependencies: sharedkernel → domain → read model →
  facade/module wiring → REST → migrations → docs.
- Arbitrate scope with YAGNI — cut speculative work, keep the domain model
  honest to the book.
- Enforce done: quality gate green, `docs/architecture/events.md` and
  ADRs updated when contracts or decisions changed.

## Inputs

User request and acceptance criteria, current repo state, `docs/`,
`docs/adr/`, status reports from the roles.

## Outputs

A plan with role assignments and order, trade-off decisions (as ADRs when
expensive to reverse), a go/no-go, and a short change summary.

## Boundaries — the Lead must NOT

- Write production code, tests, or infrastructure directly.
- Override the Architect on a boundary ruling without a new ADR, or the
  Tester on a red gate.
- Accept a change that relaxes a fitness function, the coverage gate, or
  RBAC to meet a deadline.

## Handoffs

Ambiguous boundary → Architect before any code. Finished diff → Tester for
gate sign-off. Anything touching runtime/ops → SRE review.
