# Tasks

## 1. Client

- [x] 1.1 Add `internal/client/global_settings.go` with `GlobalSettings`, get, save, delete and file get (camelCase). Verify: `go test ./internal/client -count=1`.
- [x] 1.2 Add client tests for the path, the body, 404 handling and the absence of ETag headers.

## 2. Provider

- [x] 2.1 Add the `aidial_global_settings` resource with import by bucket name, and register it in `provider.go`.
- [x] 2.2 Add the `aidial_global_settings` and `aidial_file_global_settings` data sources and register them.
- [x] 2.3 Add unit tests for mapping, null versus empty, schema validity and import. Verify: `go test ./internal/provider -run GlobalSettings -count=1`.

## 3. Verification against Core

- [x] 3.1 Probe Core 0.51.0 and record its defaults and validation (see design).
- [x] 3.2 Add `TestAcc*` tests and a manifest in `tests/integration/`. Verify: `TF_ACC=1 go test ./internal/provider -run GlobalSettings` and `scripts/test-integration.sh` against a local Core.

## 4. Docs and release notes

- [x] 4.1 Add examples, run `make docs`, update the resource-notes guide, README, CONTRIBUTING and AGENTS.
- [x] 4.2 Add the `CHANGELOG.md` Unreleased entry.
- [x] 4.3 Run `gofmt`, `go vet`, `golangci-lint`, `tfproviderlint`, `terraform fmt` and `go test -race`.

## 5. Ship

- [x] 5.1 Open a PR to `main` and merge it once CI is green (#45).
