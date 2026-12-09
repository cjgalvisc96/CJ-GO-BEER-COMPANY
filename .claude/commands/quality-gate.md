# quality-gate

Run the pre-merge gate. It mirrors the `lint`, `architecture` and `test`
jobs of `.github/workflows/ci.yml` and must pass before any commit/PR.
Run in order, stopping at the first failure:

```bash
go mod tidy && git diff --exit-code go.mod go.sum   # deps tidy (CI fails if dirty)
task lint                                           # go vet + gofmt check
go run honnef.co/go/tools/cmd/staticcheck@latest ./...
task check:architecture                             # fitness functions
task test:race                                      # all tests, race detector
task cover                                          # HARD GATE: 100% (internal/app exempt)
```

## What each step checks

| Step | Checks |
|------|--------|
| tidy | `go.mod`/`go.sum` match the imports |
| `task lint` | `go vet ./...` + no file needs `gofmt` (fix with `task fmt`) |
| staticcheck | static analysis (needs network the first time) |
| `task check:architecture` | `tests/architecture_test.go`: Sales ⊥ Warehouses, REST → facades only, muflone generic, shared leaf, per-module layering |
| `task test:race` | spec, e2e and fitness tests under `-race` — hermetic, no services |
| `task cover` | `scripts/coverage_gate.sh`: every function in `internal/...` at 100% |

## Conditional checks

- **`migrations/` touched** (needs Docker — this is CI's `migrations` job):
  `task migrate:hash && git diff --exit-code migrations/versions/atlas.sum`.
  With the compose Postgres up, also `task migrate:apply` + `task migrate:status`.
- **Dependencies changed**:
  `go run golang.org/x/vuln/cmd/govulncheck@latest ./...` (CI's `security`
  job; it also runs Trivy).
- **Cross-module flow, auth, or compose changed**: CI's `e2e-smoke` job
  boots the full stack; locally that's `task docker:up`.

## If it fails

- **Lint/staticcheck** → fix the code; don't add `//nolint`-style escapes.
- **Architecture** → the violation is a real boundary break; fix the
  imports. Changing a fitness rule is the Architect's call and needs an ADR.
- **Coverage/tests** → add the missing test (a fake for the error branch);
  never `t.Skip`, build tags, or new exemptions in `coverage_gate.sh`.

Do not commit on a red gate.
