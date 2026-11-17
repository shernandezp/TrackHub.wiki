# Telemetry

The Telemetry service owns TrackHub's **high-volume, append-heavy** data: position fixes, position history, operator sync runs and operator health checks. It stores and serves this data; it **never talks to GPS providers** — that is the [Router](Router)'s job.

Related pages: [Database](Database#telemetry-schema) · [Router](Router) · [Reporting](Reporting)

---

## Schema boundary

Telemetry serves the `telemetry` schema but does **not** migrate it. The tables are created by the [Manager](Manager) migrations, which is why `DB_CONNECTION_TELEMETRY` must point at the same `TrackHub` database.

| Access | Tables |
|---|---|
| **Read/write** (`telemetry`) | `transporter_position`, `transporter_position_history`, `operator_sync_runs`, `operator_health_checks` |
| **Read-only** (`app`) | `users`, `groups`, `user_group`, `transporters`, `transporter_group`, `transporter_device_assignments`, `devices`, `operators`, `accounts`, `account_features` |

The read-only `app` projections exist so the service can enforce account scoping and group visibility **without a network hop per request**. In production, connect with a role that has read/write on `telemetry` and read-only on those `app` tables.

---

## Entities

| Entity | Purpose |
|---|---|
| **TransporterPosition** | The latest-position projection — the freshest fix per transporter. This is what backs the live map. |
| **TransporterPositionHistory** | The append-only track store, deduplicated by an idempotency key. Used for replay and reporting. |
| **OperatorSyncRun** | One row per device or position sync attempt, with device and position counts, result and error. |
| **OperatorHealthCheck** | Operator connectivity and health probe results. |

> **Operator health is derived, not stored as a rollup.** The operator row carries no health columns. Health status and sync summaries are computed at read time from these two tables — which is why every device-sync attempt records an observation, so accounts that only sync manually still get a meaningful Health status.

---

## GraphQL operations

### Queries

| Operation | Purpose |
|---|---|
| `transporterPositionByOperator` | Latest positions for an operator, scoped to the caller's visibility |
| `transporterPositionsByOperators` | Batched variant — the live-map hot path |
| `positionHistoryFeed` | Stored history filtered by account / transporter / device, cursor-paged (`hasMore` + cursor). `positionHistory` is the deprecated unpaged form |
| `positionHistoryRange` | Replay read over a time range (≤ 31 days, ordered, `maxPoints` ≤ 10 000) — the Router's `STORED` history source |
| `operatorSyncRuns` / `operatorSyncRunFeed` | Recorded sync-run telemetry; the feed is paged and is what [Reporting](Reporting) reads |
| `operatorHealth` | Current operator health snapshot, derived from the health-check and sync-run tables |
| `operatorHealthHistory` | Recent health-check records for an operator |
| `operatorHealthSummary` | Aggregated uptime, latency and failure counts over a lookback window |
| `platformSyncActivity` | Platform-wide latest sync/health timestamps and counts for the status page |

### Mutations

| Operation | Purpose |
|---|---|
| `bulkTransporterPosition` | Upsert the latest-position projection (freshest fix per transporter) |
| `appendPositionHistory` / `appendPositionHistoryBatch` | Append history rows — service clients only, idempotent; a no-op when the account's history policy is off |
| `persistResolvedAddress` | Write a reverse-geocoded address back onto stored position rows |
| `recordOperatorSyncRun` | Record a sync attempt |
| `recordOperatorHealth` | Record an operator health check |

---

## Visibility and gating

Visibility mirrors the rest of the platform: **Administrator and Manager roles read account-wide; other users are scoped to their group membership**, resolved through the transporter–group / user–group chain. Service clients read on behalf of already-authorized users.

| Surface | Gate |
|---|---|
| Latest-position writes, health writes, sync runs | Core — authorization only |
| History writes and reads | `gps.positionHistory` |

---

## Retention and partitioning

Telemetry runs **no background jobs**. Retention is SQL, installed by db-init from `TrackHub.Deployment/scripts/sql/purge-functions.sql`:

- `ops.purge_position_history()` deletes history older than each account's `retentionDays` (from the `gps.positionHistory` feature configuration, 1–3650, default 30);
- `ops.purge_operator_sync_runs()` / `ops.purge_operator_health_checks()` trim the run tables but keep each operator's newest row of every kind the readers look up.

All run through `CALL ops.run_purge();`, which **must be scheduled externally** (cron, pgAgent, …) or the tables grow forever — see [Deployment and Operations](Deployment-and-Operations).

`transporter_position_history` can optionally be converted to monthly partitions (`scripts/sql/partition-position-history.sql`); `ops.maintain_position_partitions()` then creates the upcoming months. Unique keys must carry the partition key, so idempotency is **per partition**, and the writer's duplicate probe only looks back `DeduplicationWindow` (2 days).

---

## Platform sync activity

`PlatformSyncActivityReader` supports the [status page](Frontend#status-page)'s SyncWorker tile. It is a deliberately **unscoped** read (`[PlatformScoped]`, `OperatorSyncRuns/Read`, SVD-10) returning timestamps and counts only, never an account id.

SyncWorker liveness is **derived from data recency** in the portal (`deriveSyncWorkerState`), because the worker is a plain Generic Host with no HTTP listener:

| Signal | State |
|---|---|
| A sync run or health check within 5 minutes | Up |
| No account with `gps.integration` enabled has an operator | **Unknown** — "nothing to sync" is not a failure |
| Otherwise | Down |

Telemetry sees account-level enablement only, never per-operator `Enabled` — that lives in Manager, and adding an inter-service call for it was deliberately rejected.

---

## Gotchas

- **`attributes` is a PostgreSQL `json` column.** `json` has no equality operator, so `Distinct()`, `GroupBy()` or set operations over an entity or projection including it fail at runtime with `42883`. De-duplicate with `EXISTS` or key-based predicates. **EF InMemory does not catch this — only real PostgreSQL does.**
- **The `extra` attribute field is additive and schemaless.** New provider signals flow through it with no migration and no cross-service schema change. See [Router](Router#position-attributes).
- Telemetry has **no migrations of its own**. Do not add any — the schema belongs to Manager.
