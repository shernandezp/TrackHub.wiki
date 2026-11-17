# Deployment and Operations

This is the **reference** half of deployment: topology, routes, configuration keys, schema ownership, health and the background job catalog.

The **procedures** live with the scripts they drive, in `TrackHub.Deployment/`:

| Document | Use it for |
|---|---|
| `QUICKSTART.md` | A first installation, end to end |
| `INSTALL.md` | The full guide: configuration reference, migrations, upgrades, SSL, partitioning, retention, rollback, troubleshooting |
| `LOCAL-DOCKER.md` | Running the backend in Docker Desktop for development, with the portal on the Vite dev server and any one service in the debugger |
| `README.md` | Script inventory and day-to-day commands |

Related pages: [Database](Database#schema-ownership) · [Technology](Technology) · [Frontend](Frontend#status-page)

---

## Topology

Everything runs in Docker behind one nginx reverse proxy that terminates SSL and routes by path. Images build from the **monorepo root** (`context: ..`), compiling `TrackHubCommon` from source alongside each service.

```mermaid
graph TB
    net["Internet"] --> nginx["nginx<br/><i>80 / 443, SSL termination</i>"]
    nginx -->|/| fe["Frontend<br/><i>static SPA</i>"]
    nginx -->|/Identity/| auth["Authority :8080"]
    nginx -->|/Security/| sec["Security :8080"]
    nginx -->|/Manager/| mgr["Manager :8080"]
    nginx -->|/Router/| rtr["Router :8080"]
    nginx -->|/Geofence/| geo["Geofencing :8080"]
    nginx -->|/Trip/| trip["TripManagement :8080"]
    nginx -->|/Reporting/| rpt["Reporting :8080"]
    nginx -->|/Telemetry/| tele["Telemetry :8080"]
    sync["SyncWorker<br/><i>no listener</i>"]
    dbinit["db-init<br/><i>one-shot seeder</i>"]
    pg[("PostgreSQL 14+<br/><i>external, PostGIS</i>")]

    auth & sec & mgr & rtr & geo & trip & rpt & tele & sync --> pg
    dbinit --> pg
```

| Service | Path | Notes |
|---|---|---|
| Frontend | `/` | React SPA, including the anonymous `/status` and `/track` pages |
| Authority | `/Identity/` | OpenIddict identity server |
| Security | `/Security/` | Users and permissions (GraphQL) |
| Manager | `/Manager/` | Master data (GraphQL) + REST for documents, public links and the anonymous `api/PlatformStatus/announcements` |
| Router | `/Router/` | GPS provider integration (GraphQL + REST) |
| Geofencing | `/Geofence/` | Geofences, detection, local reverse geocoding (GraphQL) |
| TripManagement | `/Trip/` | Trips, routes, tolls (GraphQL) + anonymous public tracking REST. Requires an OpenRouteService key |
| Reporting | `/Reporting/` | Report generation (REST) |
| Telemetry | `/Telemetry/` | Position and telemetry store (GraphQL) |
| SyncWorker | — | Background sync, built from `TrackHubRouter`; **no HTTP listener** |
| nginx | — | Reverse proxy; also exposes `/health/<service>` |
| db-init | — | One-shot **seeder** — data, retention functions, optional geocoding data; never EF schema |

Every backend container listens on 8080 inside the network.

### Compose files and deployment shapes

| File | Use |
|---|---|
| `docker-compose.yml` | Frontend + backend on one host |
| `docker-compose.backend.yml` / `docker-compose.frontend.yml` | Split deployments |
| `docker-compose.local.yml` | Overrides for local Docker Desktop (`trackhub.local:8443`, services published on 6001–6008) |

| Command | Result |
|---|---|
| `./scripts/deploy.sh full` | Frontend + all backend services (default) |
| `./scripts/deploy.sh frontend` | Frontend only |
| `./scripts/deploy.sh backend` | Backend services only |
| `./scripts/update-service.sh <service>` | Rebuild and recreate one service |

Builds use the Docker layer cache and detect source changes, so `--no-cache` is not needed. Containers start with `--force-recreate`, and the frontend refreshes its static assets on every start.

---

## Configuration

Backend `appsettings.json` files are generated from a central `.env` by `generate-appsettings.sh` into `generated/` and bind-mounted read-only over each container's `/app/appsettings.json`; `deploy.sh` regenerates them before every backend or full deploy. **Environment variables set in compose take precedence over the mounted file.** `.env.example`, `.env.backend.example` and `.env.frontend.example` list every variable.

| Key | Purpose |
|---|---|
| `ConnectionStrings:DefaultConnection` | The service's PostgreSQL connection |
| `DB_CONNECTION_TELEMETRY` | **Must point at the same `TrackHub` database as Manager** — Telemetry does not own its schema |
| `ConnectionStrings:Logging` (`DB_CONNECTION_LOGGING`) | Serilog `logs` table and the data-protection key ring — the `TrackHub` database by default |
| `AuthorityServer:*` | `Authority` URL (JWT issuer, discovery and client-credentials token endpoint), validation flags, the service's own `ClientId` / `ClientSecret` / `Scope` |
| `OpenIddict:*` | Signing/encryption certificate (`LoadCertFromFile`, `Path`, `Password` or `Thumbprint`) |
| `AppSettings:GraphQL{Service}Service` | Each downstream GraphQL endpoint (`Identity`, `Security`, `Manager`, `Router`, `Telemetry`, `Geofence`, `TripManagement`) |
| `AppSettings:AuthorizationCacheSeconds` | Authorization decision cache (default 30; `0` disables) |
| `AppSettings:EncryptionKey` | Provider-credential encryption |
| `AppSettings:Protocols` | GPS provider protocols to register — Router **and** SyncWorker |
| `AppSettings:MaxConcurrentOperatorSyncs` | Global operator concurrency gate (default 10) |
| `AppSettings:DeviceCatalogCacheSeconds` | Device catalog cache (default 60) |
| `AppSettings:AllowPrivateCredentialHosts` | Permit provider URIs on private networks |
| `AppSettings:KnownProxyNetworks` | Trusted reverse-proxy networks for forwarded headers |
| `AppSettings:Reporting` | `MaxExportRows` 100 000, `MaxPdfRows` 500, `PreviewRows` 100 |
| `AppSettings:Routing` | OpenRouteService provider, base URL, API key, profile, rate limits, timeouts, max waypoints |
| `AppSettings:Smtp` / `AppSettings:WhatsApp` | Notification channels; empty values disable sends |
| `AppSettings:PortalBaseUrl`, `AppSettings:NotificationSendingReclaimMinutes` | Links in notifications; reclaiming deliveries stuck in *Sending* (default 10 min) |
| `DocumentStorage:*` | `LocalFileSystem` (default, the `manager-documents` volume), `S3` or `AzureBlob`; retention days |
| `AllowedCorsOrigins` | Browser origins permitted per service |
| `LOCAL_GEOCODING` | `true` lets db-init download and load the local reverse-geocoding data when the tables are empty (about 30 minutes) |
| `REACT_APP_*` | Frontend endpoints — see [Frontend](Frontend#environment-variables) |

Committed development secrets are intentional; production overrides them through environment variables. See [Security and Identity](Security-and-Identity#committed-development-credentials).

---

## Migrations

**EF Core migrations are the source of truth for schema**, applied with `dotnet ef database update` from the monorepo root (exact commands in `INSTALL.md`). `db-init` never creates EF schema. Apply migrations for new installations *and* updates, before deploying the updated services.

| Migrations project | Database | Creates |
|---|---|---|
| `TrackHubSecurity/src/Infrastructure/SecurityDB` | `TrackHubSecurity` | `security` |
| `TrackHub.AuthorityServer/src/Infrastructure` (`AuthorityDbContext`) | `TrackHubSecurity` | OpenIddict tables |
| `TrackHub.Manager/src/Infrastructure/ManagerDB` | `TrackHub` | `app`, `map` **and `telemetry`** |
| `TrackHub.Geofencing/src/Infrastructure/ManagerDB` | `TrackHub` | `geofencing` (PostGIS) |
| `TrackHub.TripManagement/src/Infrastructure/TripDB` | `TrackHub` | `trip` (PostGIS) |

> **PostgreSQL needs PostGIS** for the Geofencing and TripManagement schemas. One `CREATE EXTENSION postgis` covers both — they share the `TrackHub` database.

> Migrations rewrite tables and build indexes; run them with `Database__CommandTimeoutSeconds=0`, because services default to a 30 s command timeout.

### After adding a service or module, re-run `db-init`

A migration creates the schema but seeds nothing. Without the new service-client registration and resource/role seeding, **every call to the new module returns `FORBIDDEN` while the service reports healthy.**

`db-init` runs, in order: the AuthorityServer `ClientSeeder`, the Security and Manager `DBInitializer`s, the UTC time-zone pin, the `ops` retention functions (`scripts/sql/purge-functions.sql`) and, when enabled, the local geocoding schema and data. Every step is idempotent.

---

## Health and status

| Surface | What it tells you |
|---|---|
| `GET {service}/health` | Anonymous per-service probe, mapped by every backend (nginx also exposes `/health/<service>`) |
| `/status` in the portal | Service tiles, announcements, and (for privileged users) sync activity and the background-jobs table |
| `./scripts/health-check.sh <domain>` | Scripted rollup |

The status page probes each service **from the browser**, so it works when nobody can sign in. If nginx or the frontend is down, nothing can self-report — that is accepted. See [Frontend](Frontend#status-page).

**Publish a maintenance announcement *before* taking Manager down.** Announcements are served by Manager, so a Manager outage removes the banner while the tiles keep working.

---

## Background jobs

Every recurring job is an `IScheduledJob` hosted inside its own service (`AddScheduledJob<T>()`); the SyncWorker is the only standalone worker process. Run history is recorded in `app.background_job_runs` under the keys in `Common.Domain.Constants.BackgroundJobKeys`.

| Job | Key | Host | Interval |
|---|---|---|---|
| Alert evaluation | `alert-evaluation` | Manager | 5 min |
| Notification dispatch | `notification-dispatch` | Manager | 30 s |
| Notification digest | `notification-digest` | Manager | 1 h |
| Document scan | `document-scan` | Manager | 30 s |
| Document expiration | `document-expiration` | Manager | 12 h |
| Document retention cleanup | `document-retention-cleanup` | Manager | 24 h |
| Workforce expiration scan | `workforce-expiration-scan` | Manager | 24 h |
| Trial expiration | `trial-expiration` | Manager | 6 h |
| Geofence dwell evaluation | `geofence-dwell-evaluation` | Geofencing | 60 s |
| Trip ETA refresh | `trip-eta-refresh` | TripManagement | 5 min |
| Trip schedule reminder | `trip-schedule-reminder` | TripManagement | 15 min |
| Outbox dispatch (user replica) | — | Security | 30 s |
| Position sync | — | SyncWorker | 10 s |
| Device sync | — | SyncWorker | checked every minute, per operator's own interval |
| Operator health | — | SyncWorker | 5 min |
| Worker heartbeat | `router-sync-worker` | SyncWorker | 5 min |

> **Staleness is only meaningful for jobs that record every cycle.** Most jobs record a run only when they actually did work, so an old timestamp is the healthy steady state and the status page renders it neutrally as "idle". Do not "fix" that as a bug.

The SyncWorker is **single-instance by design**: its operator sync lock, interval manager and provider session store are in-process. Scaling it out would need a cross-instance claim (a PostgreSQL advisory lock or `SKIP LOCKED`).

### Retention

Retention is **not** a hosted job. `db-init` installs the `ops` functions; the operator schedules `CALL ops.run_purge();` (for example from cron). It purges position history (or maintains its partitions when the table is partitioned), job runs, alert events, audit events, notification deliveries, trip events, operator sync runs and health checks, and logs — each task in its own transaction. Windows and partitioning are described in `INSTALL.md`.

---

## Updates and rollback

Updates rebuild `<compose-project>-<service>:latest` in place. Both update paths (`deploy.sh --build`, `update-service.sh`) first tag the image they are about to overwrite as **`:previous`**. `:previous` holds only the last update; use `rollback.sh tag` for a named version you want to keep.

Rollback is **image-level only**: it re-points `:latest` at an older image and recreates the container. It does not touch the database (migrations are forward-only), the generated `appsettings`, or seeded data.

**Only the portal reports a version.** It is served as static files from the `trackhub-frontend` volume, so its image tag says nothing about what a browser loaded; the build stamp (`package.json` version + `vite build` timestamp) is rendered in the footer and on `/status`. Backend services are identified by their image tags.

---

## State outside PostgreSQL

**Uploaded documents are not in the database.** With the default provider they live on the `manager-documents` volume (or in S3 / Azure Blob), capped at 50 MB per upload by nginx.

- `backup-database.sh` does **not** cover them — back the volume up separately.
- **Never run `docker compose down -v`** — it deletes them.

---

## Logging

Every service writes to a shared `logs` table through the Serilog PostgreSQL sink (`ConnectionStrings:Logging`); the table is auto-created on first write.

`x-correlation-id` propagates across every inter-service hop, so one user action can be traced end to end. When a GraphQL call returns the masked *"Unexpected Execution Error"*, the real exception is in the **producing** service's log — or run that binary with `ASPNETCORE_ENVIRONMENT=Development` on a spare port to unmask it.

---

## Requirements

- Docker 24.0+ and Docker Compose v2.20+
- PostgreSQL 14+ (external), with PostGIS
- An SSL certificate and a domain name
- An OpenRouteService API key, if TripManagement is deployed
