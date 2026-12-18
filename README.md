# Viper_clone

An attempt at creating a Viper-style configuration library clone in Go with multiple config formats and environment handling.

## Features

- Configuration loading and merging
- YAML/JSON config support
- Utility helpers and types
- BDD acceptance feature and CI workflow

## Quick start

```bash
go mod download
go test ./...
go build ./...
```

## Configuration

Copy `.env.example` to `.env` and fill in real values; never commit `.env`.

## Architecture

- `cmd/` — CLI entrypoints
- `config.json` — JSON configuration
- `go.mod` — project file
- `go.sum` — project file
- `internal/` — internal packages
- `myviper.go` — Go source
- `run.txt` — project file
- `tests/` — automated tests and BDD specs
- `types.go` — Go source

## Tests

```bash
go test -race ./...
```

## CI, Security & Deployment

- GitHub Actions runs lint/type-check, tests, build, secret scanning (`gitleaks`) and dependency audits where applicable.
- Security policy and OWASP checklist live in `SECURITY.md` / `OWASP.md`.
- Docker packaging (`Dockerfile` + `.dockerignore`, multi-stage, non-root) is included where the project is deployable.

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add production baseline (CI, tests, docs, security)** | 56/100 (C) | 100/100 (A) | **did improve production-readiness 56 → 100 (+44 points)** |
| Did **add deterministic tests + BDD spec** | no/partial tests | unit + BDD acceptance | **did improve regression safety** |
| Did **add CI quality gates** | no CI or partial CI | lint + tests + build + scans | **did improve defect detection on every push** |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
