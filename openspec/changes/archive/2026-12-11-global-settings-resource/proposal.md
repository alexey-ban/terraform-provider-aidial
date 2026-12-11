# Proposal

## Why

DIAL Core keeps Core-wide settings (global interceptors, retriable error codes, rate-limit schedule, spending limits, analytics) in a singleton document at `/v1/settings/{bucket}/global`. The provider cannot manage or read it, so these settings have to be changed outside Terraform.

## What Changes

- Add resource `aidial_global_settings`. It takes only `bucket` (`platform`), because Core accepts only the path `global`, and is imported by bucket name. Delete removes the document.
- Add data sources `aidial_global_settings` (by `bucket`) and `aidial_file_global_settings` (static configuration, `/v1/admin/config/file/settings/global`, no arguments).
- Manage `global_interceptors`, `retriable_error_codes`, `rate_limit_schedule`, `spending_limits` and `analytics.secured_subject`. All are optional and computed.
- Add examples, unit, acceptance and integration tests, regenerated `docs/` and a `CHANGELOG.md` entry.

## Capabilities

### New Capabilities
- `global-settings-resource`: the `aidial_global_settings` resource, its client methods and data source.
- `file-global-settings-data-source`: the `aidial_file_global_settings` data source.

### Modified Capabilities
None.

## Impact

- New: `internal/client/global_settings.go`, `internal/provider/global_settings_resource.go`, `global_settings_data_source.go`, tests, `examples/`, `tests/integration/`.
- Touched: `internal/provider/provider.go`, `CHANGELOG.md`, `AGENTS.md`, `README.md`, `CONTRIBUTING.md`, `docs/`.
- The API is a preview and may change. Needs DIAL Core 0.51.0 or newer.
