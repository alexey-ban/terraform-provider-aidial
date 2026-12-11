# Design

## Context

Probing DIAL Core 0.51.0 showed: the `platform` bucket works and the path is always `global`; GET returns 404 after DELETE; and Core fills in a default for everything it is not sent (`globalInterceptors` and `retriableErrorCodes` as `[]`, schedule `00:00` `UTC` `Mon`, spending mode `off` with cost object `ORG`, automatic budget selection on, budget not mandatory, `analytics.securedSubject` as `[]`). A rule needs `function` and `source`, and `targets` for `EQUAL`, `CONTAIN` and `REGEX`. Core refuses `enforce` with 409 while a key has no budget. The file endpoint returns the same document.

## Goals / Non-Goals

**Goals:**
- Match what Core 0.51.0 accepts and returns, as observed.

**Non-Goals:**
- No client-side check of rule targets, the 409 on `enforce`, or the timezone: Core answers with a clear error.
- No settings the OpenAPI document does not list.

## Decisions

- **Singleton identity.** `bucket` only; `path` is fixed to `global`, `id` is `<bucket>/global`, import takes the bucket name. This departs from the `bucket` and `path` rule because a user-supplied path could only have one value.
- **Everything optional and computed**, with `UseStateForUnknown`, because of Core's defaults. A first version that left them optional only failed with "inconsistent result after apply" against a real Core.
- **Rule `function` and `source` required** in the schema; `targets` optional.
- **Both data sources** share the computed attribute set and the mapping with the resource. The file data source takes no arguments.
- **Delete calls DELETE**, which resets Core to its static configuration; 404 is success.

## Risks / Trade-offs

- A PUT replaces the whole document, so a setting the provider does not model is dropped on the next apply. The docs say so.
- Two `aidial_global_settings` overwrite each other. The docs say to declare one.
- The preview API may change.
