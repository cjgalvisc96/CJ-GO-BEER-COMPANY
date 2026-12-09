# Claude Code Harness

Configures AI-assisted development for CJ-BEER-COMPANY: hard rules, reusable
skills, and runnable commands, so an agent contributes without re-deriving
the architecture each session. Entry point: the root `CLAUDE.md`.

```
.claude/
├── rules/
│   ├── architecture.md     # module isolation, layering, event sourcing, outbox, RBAC
│   ├── coding-style.md     # Go idioms, config/logging conventions, YAGNI as applied here
│   └── testing.md          # spec tests, e2e, 100% coverage gate, hermetic suite
├── skills/
│   ├── add-bounded-context/SKILL.md   # add a module (e.g. Payment, Shipping)
│   └── add-use-case/SKILL.md          # add a command or query to a module
└── commands/
    └── quality-gate.md     # the pre-merge gate, mirroring CI
```

## How it is used

- **Rules** are always-on constraints — read all three before changing
  code. They mirror what `tests/architecture_test.go`, `task cover`, and CI
  enforce.
- **Skills** are step-by-step procedures for recurring structural work;
  they point at the real files to copy from.
- **Commands** are runnable workflows. `quality-gate` is the pre-merge check.

## Relationship to the agent harness

The role-based team lives under `.agents/` (Lead, Developer, Architect,
Tester, DevOps, SRE). These rules are what those roles enforce: the
Architect owns `architecture.md` and the fitness functions, the Developer
follows the skills, the Tester owns `testing.md` and the coverage gate,
DevOps owns the CI that `quality-gate` mirrors.

## Source of truth

The design lives in `docs/` (architecture, event catalog) and the ADRs in
`docs/adr/`. If this directory and the docs/ADRs disagree, the docs win —
update these files in the same change.
