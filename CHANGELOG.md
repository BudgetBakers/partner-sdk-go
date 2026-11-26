# Changelog

All notable changes to this SDK are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
SDK adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `Connection.RefreshState`: the state of the newest data fetch (`running`,
  `succeeded` or `failed`), nil when none has been recorded.

## [0.3.0] - 2026-11-13

### Added

- `Connection.LastRefreshedAt` and `NextRefreshPossibleAt`: the last
  successful data fetch (create, reconnect or refresh) and the earliest time a
  manual refresh is accepted.
- `RefreshAccepted.ConnectionID`: the connection being refreshed.
- `EnrichmentCategory.CategoryKey` and `SubcategoryKey`: the stable technical
  keys of the category and subcategory (e.g. `food_and_drinks`,
  `food_and_drinks__groceries`). The names are now filled, in English.

### Changed

- `Connections.Create`, `Refresh` and `Reconnect`, `ConnectSessions.Create`
  and `Get`, and `Partner.GetConfig` read the `{"data": ...}` envelope the
  partner API now answers on `/v2`, and still accept the bare body, so this
  version works before and after the API change. Return types are unchanged.
- `RefreshAccepted.NextRefreshPossibleAt` is `nil` after a refresh is
  accepted: the cooldown is known only once the refresh finishes. Read the
  connection after `ConnectionRefreshSuccess`.
- A transaction that was not enriched when it was ingested (enrichment
  disabled for the partner at that time) now has a null enrichment instead of
  an UNKNOWN category.
- The connection lifecycle actions (`Connections.Create`, `Delete`, `Refresh`,
  `Reconnect`, `Revoke`) call their `/v2` paths. Request bodies are unchanged.

## [0.2.1] - 2026-10-08

### Added

- The Go server SDK, `github.com/budgetbakers/partner-sdk-go`: the whole
  Partner API v2 plus the connection lifecycle actions, client-scoped calls,
  iterator pagination, typed errors, retries with backoff, exact decimal
  money and webhook verification with typed events.
