# Changelog

All notable changes to `jooservices/laravel-logging` will be documented in this file.

## [Unreleased]

### Security

- Update the development lockfile to clear 6 Composer security advisories in `egulias/email-validator`, `league/commonmark`, `nesbot/carbon`. Package constraints are unchanged.

## [v4.1.0] - 2026-12-17

### Changed

- Support `jooservices/dto` v4 alongside v3 without changing logging APIs. DTO v4 requires PHP `mbstring`; the Docker image and release job now enable it explicitly.
- Update Symfony and Guzzle in the lockfile to clear Composer security advisories.

## [v4.0.0] - 2026-09-06

### Added
- Bulk `recordMany` on store/manager/facade
- Query helpers `batchId`, `workflowId`, `wherePromoted`, `relatedTo`
- Optional TTL index config (`ttl.*`) for `activity-log:indexes`
- Opt-in HTTP middleware `LogHttpRequest`
- Artisan `make:log-adapter` with publishable stub
- Doctor checks for domain mappers, TTL, HTTP, retention disabled warning
- JOO governance docs, Docker/Makefile, workflows, docs tree `00–05`, cookbook
- Store-level sanitizer/limiter choke point (covers `recordMany`)
- Default value patterns for Bearer / JWT / PEM redaction
- `UPGRADE.md` for dto ^3 / repository ^4
- Internal request/correlation IDs; inbound headers stored as `external_*` only
- `pruneMatching` deleteMany on filtered query (no static Eloquent)
- `recordMany` uses `HasCrud::upsert` on `uuid`
- Domain mapper returns `DomainLogAdapterInterface` without `instanceof self`
- Adapter `resetAfterPersist()` after `save()` / `dispatch()`
- `LogStoreInterface::prepare()` for sanitize/limit before persist or queue

### Changed
- Require `jooservices/dto` `^3.0` and `jooservices/laravel-repository` `^4.0`
- Sanitize/limit only via store `prepare()`; `queue()->dispatch()` prepares before enqueue so queue payloads are redacted
- Adapter `toData()` remains raw (for `recordMany` callers that pass DTOs through the store)
- Export chunk empty check uses `$batch->count() > 0`
- Mongo integration tests fail (do not skip) when `MONGODB_URI` or `CI` is set
- CaptainHook: `format:sanity` on pre-commit; pre-push gitleaks hard-fails
- `lint:all` no longer double-runs phpmd/cs
- Pint preset `per`; PHPStan level `max` with baseline for legacy findings
- `ActivityLogRepository` uses repository v4 `HasCrud` + `HasRead` + `HasFilter` + `HasOrder` + `HasIteration`
- `ActivityLogQuery` applies `Filter`/`orderBy` on a fresh repository (no Builder leak)
- `ActivityLogData` uses `MapFrom`/`MapTo`/`Required`; persistence is `toArray()` / `from()`
- Safer `LogsActivity` / audit defaults (dirty-only, skip empty, except + `$hidden`)
- Aggregations use Mongo `$group`; prune deletes by `uuid` batch; `{type, occurred_at}` index
- TTL replaces the plain `occurred_at` index when enabled (no duplicate key pattern)
- Request-scoped request/correlation IDs; untrusted inbound headers ignored
- Queue job is encrypted, retried with backoff, and idempotent on `uuid`
- HTTP middleware defaults to queue; ignores auth/reset paths
- CSV export column renamed to `message`; formula-injection prefix applied
- `tenantId()` added to `LogAdapterInterface`
- Log actor/subject identity built via `LogIdentity` (no Eloquent on DTOs)

## [v1.3.0] - 2026-07-26

### Changed

- Require `jooservices/laravel-repository` `^1.7` and use its canonical `JOOservices\LaravelRepository\` namespace.
- Refresh the Composer lock from published packages and update Guzzle to a release without the current security advisories.
- Add standard CI, Codecov, OpenSSF Scorecard, PHP, license, and Packagist badges to the README.

## [v1.2.0] - 2026-07-03

### Added

- **Promoted fields** — config `laravel-logging.promoted_fields` copies nested `properties`/`context` paths to top-level document fields before persist; indexes created via `activity-log:indexes`
- **Granular retention rules** — `laravel-logging.retention.rules` match by `adapter`, `level`, and/or `action_prefix` plus `retention_days`
- **Query helpers** — `tenantId()`, `actionPrefix()`, `latestRecord()`, `previousRecord()`, `countByAction()`, `countByLevel()`
- **`tenant_id`** — optional top-level field on adapters via `tenantId()` with MongoDB indexes
- **`ActivityLogStoreFailed` event** — dispatched when `StoreActivityLogJob` fails permanently
- **Coverage gate** — CI enforces ≥90% line coverage via `scripts/check-coverage.php`
- **Docs** — ecosystem decision tree and adapter cookbook

### Changed

- Default `activity-log:prune` (no `--type`/`--days`/`--before`) now runs per-type retention passes from `retention.types`, then configured `retention.rules`
- `InstallActivityLogIndexesCommand` includes `tenant_id` and promoted-field compound indexes

### Migration notes

- Publish or merge config to add `promoted_fields` and `retention.rules` (both default to empty arrays)
- Re-run `php artisan activity-log:indexes` after configuring promoted fields or enabling `tenant_id` queries at scale
- Explicit prune flags (`--type`, `--days`, `--before`) behavior is unchanged

## [v1.1.0] - 2026-06-25

### Added

- Added Laravel 13 support alongside Laravel 12: `laravel/framework` now accepts `^12.0|^13.0`
- Added `orchestra/testbench:^11.0` to `require-dev` and a CI matrix testing both Laravel 12 and Laravel 13 against a real MongoDB service

### Changed

- Bumped the `jooservices/laravel-repository` floor to `^1.3` (the first release with Laravel 13 support) so consumers always pull a repository version verified against Laravel 13
- Updated docs and AI/agent guidance to state the Laravel 12/13 support range

### Notes

- `StoreActivityLogJob` carries a `dto`-package value object, not an Eloquent model, so no queue serialization API is touched directly by this change. Laravel 13 changed the queue job payload serialization format, so drain any pending queues before swapping a Laravel 12 worker for a Laravel 13 worker.

## [v1.0.0] - 2026-05-12

Initial stable release.

### Added

- MongoDB-backed structured logging for Laravel 12 applications on PHP 8.5.
- First-party activity, audit, security, domain, and system log adapters.
- Facade-based logging API with synchronous persistence and queued dispatch support.
- Query helpers for filtering records by log type, actor, subject, correlation, and time range.
- Console tooling for health checks, index installation, pruning, and export workflows.
- Opt-in model audit logging and domain event mapper support.
- Package quality gates covering formatting, static analysis, and automated test execution.

[Unreleased]: https://github.com/jooservices/laravel-logging/compare/v4.1.0...HEAD
[v4.1.0]: https://github.com/jooservices/laravel-logging/compare/v4.0.0...v4.1.0
[v4.0.0]: https://github.com/jooservices/laravel-logging/compare/v1.3.0...v4.0.0
[v1.3.0]: https://github.com/jooservices/laravel-logging/compare/v1.2.0...v1.3.0
[v1.2.0]: https://github.com/jooservices/laravel-logging/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/jooservices/laravel-logging/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/jooservices/laravel-logging/releases/tag/v1.0.0
