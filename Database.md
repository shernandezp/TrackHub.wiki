# Database

TrackHub runs on **PostgreSQL 14+** with the **PostGIS** extension. The platform uses **two databases** to keep identity and authorization apart from business data:

| Database | Purpose | Extensions |
|----------|---------|------------|
| **TrackHubSecurity** | Users, roles, policies, staff credentials, service-client grants, OpenIddict tables | — |
| **TrackHub** | Accounts, assets, positions, geofences, trips, documents, logs | PostGIS |

Related pages: [Architecture](Architecture#data-access) · [Deployment and Operations](Deployment-and-Operations#migrations)

---

## Schema ownership

Each service owns its schema. Other services read it only through **read-only mappings excluded from their migrations** — one owner per table.

| Database | Schema | Owner (DDL) | Contents |
|---|---|---|---|
| TrackHub | `app` | Manager | Accounts, users (replica), groups, transporters, devices, operators, credentials, staff, documents, alerts, notifications, announcements, public links, audit, background job runs, report catalog |
| TrackHub | `map` | Manager | Geocoding providers, points of interest |
| TrackHub | `telemetry` | **Manager** | Latest positions, position history, operator sync runs, operator health checks — served by the Telemetry service |
| TrackHub | `geofencing` | Geofencing | Geofences, visit events, detection cursors, visibility views |
| TrackHub | `trip` | TripManagement | Trips, stops, deliveries, proofs of delivery, route plans, toll catalog, visibility views |
| TrackHub | `geocoding` | `db-init` SQL scripts | Optional local reverse-geocoding reference data, queried by Geofencing |
| TrackHub | `ops` | `db-init` SQL scripts | Retention and partition-maintenance functions |
| TrackHub | `public` | Common.Infrastructure | `logs` (Serilog sink) and `dataprotection_keys` (data-protection key ring), both auto-created on first use |
| TrackHubSecurity | `security` | Security | Users, roles, policies, resources, actions, staff credentials and devices, service clients and grants, outbox |
| TrackHubSecurity | `public` | AuthorityServer | OpenIddict tables |

> **Telemetry has no migrations.** Its `telemetry`-schema tables are created by the **Manager** migrations, so the Telemetry service must point at the same `TrackHub` database.

> **AuthorityServer owns only the OpenIddict tables** (`AuthorityDbContext`). Its `SecurityDbContext` is a read-only projection of Security tables (`users`, `clients`, `roles`, `user_role`, `staff_credentials`, `service_client_permissions`) with every configuration `ExcludeFromMigrations()`.

### Read-only projections

A service that needs another owner's data for scoping maps a minimal read-only projection instead of calling the owner per request:

| Service | Reads |
|---|---|
| Telemetry | `app.users`, `app.groups`, `app.user_group`, `app.transporters`, `app.transporter_group`, `app.transporter_device_assignments`, `app.devices`, `app.operators`, `app.accounts`, `app.account_features` |
| Geofencing | `app.accounts`, `app.account_features`, `app.audit_events`; views over `app` and `telemetry`; `geocoding.*` |
| TripManagement | `app.accounts`, `app.account_features`, `app.audit_events`, `app.staff_members`, `app.transporters`, `map.points_of_interest`, `geofencing.geofences`, `geofencing.geofenceevents`; views over `app` |

Geofencing and TripManagement also write to `app.audit_events` through those mappings rather than over the network.

---

## TrackHub database — master data (`app`, `map`)

```mermaid
erDiagram
    Account ||--o{ User : has
    Account ||--o{ Operator : has
    Account ||--o{ Transporter : has
    Account ||--o{ Device : has
    Account ||--o{ Group : has
    Account ||--o{ StaffMember : employs
    Account ||--o| AccountSettings : configures
    Account ||--o| AccountBranding : "branded by"
    Account ||--o{ AccountFeature : enables
    Account ||--o{ AccountHoliday : observes

    Group ||--o{ UserGroup : "visible to"
    User ||--o{ UserGroup : "member of"
    Group ||--o{ TransporterGroup : contains
    Transporter ||--o{ TransporterGroup : "member of"
    Group ||--o{ StaffGroup : contains
    StaffMember ||--o{ StaffGroup : "member of"

    Transporter }o--|| TransporterType : "classified as"
    Transporter ||--o{ TransporterDeviceAssignment : carries
    Device ||--o{ TransporterDeviceAssignment : "assigned to"
    Operator ||--o{ Device : manages
    Operator ||--o{ Credential : "authenticates via"

    StaffMember ||--o{ StaffQualification : holds
    StaffMember ||--o{ StaffTransporterAssignment : "assigned to"
    Transporter ||--o{ StaffTransporterAssignment : "operated by"
```

**Groups are the single visibility concept.** A group holds units (`transporter_group`) and/or staff (`staff_group`), and groups are assigned to users (`user_group`). A non-privileged user sees exactly the units and staff in their **active** groups; Administrator and Manager read account-wide.

**Staff** (`app.staff_members`) is operational personnel of any type — driver, operator, driver assistant, mechanic, supervisor, administrative, other (`Common.Domain.Constants.StaffTypes`). Their mobile sign-in credentials live in the Security database (`security.staff_credentials`).

`app` also holds the **documents** module (`documents`, `document_versions`, `document_types`, `document_signatures`), **alerts and notifications** (`alert_events`, `alert_subscriptions`, `notification_rules`, `notification_deliveries`, `notification_templates`), `platform_announcements`, `public_link_grants`, `audit_events`, `background_job_runs`, `account_support_grants`, `operator_sync_backoffs`, `user_settings` and the report catalog (`reports`, including each report's filter definitions). See [Manager](Manager).

`map` holds `geocoding_providers` and `points_of_interest`.

---

## Telemetry schema

DDL owned by Manager, served by Telemetry.

| Table | Contents |
|---|---|
| `transporter_position` | One row per transporter — the latest fix (live map) |
| `transporter_position_history` | The track; optionally range-partitioned by time (`scripts/sql/partition-position-history.sql`) |
| `operator_sync_runs` | One row per sync attempt |
| `operator_health_checks` | Connectivity probe results |

Operator health and sync status are **derived at read time** from the last two tables — the operator row carries no rollup columns. See [Telemetry](Telemetry).

> **`attributes` is a PostgreSQL `json` column.** `json` has no equality operator, so `Distinct()`, `GroupBy()` or set operations over an entity or projection that includes it fail with error `42883`. EF InMemory will not catch this.

---

## Geofencing schema

PostGIS geometry at SRID 4326 with a GiST index on the geofence geometry.

- `geofences` — polygons and circles. A **circle is metadata plus geometry**: center and radius are stored alongside `geom`, which always holds a polygon (a buffer computed at write time). Detection, indexing, reporting and overlays are shape-agnostic; editors render the true circle from the metadata.
- `geofenceevents` — one row per **visit**: entry plus a nullable departure, carrying its own `accountid`.
- `transporter_detection_cursors` — per-transporter detection progress.

See [Geofencing](Geofencing).

---

## Trip schema

TripManagement owns the `trip` schema, PostGIS at SRID 4326. Trip execution is evaluated against stored geometry: a route `LineString`, a buffered corridor `Polygon`, and a per-stop arrival `Polygon` snapshotted from the linked geofence or radius, so editing a geofence cannot move a running trip's arrival area.

```mermaid
erDiagram
    Trip ||--o| RoutePlan : "planned by"
    Trip ||--o{ TripStop : has
    Trip ||--o{ TripAssignment : "assigned to"
    Trip ||--o{ TripEvent : records
    Trip ||--o{ TripShare : "shared via"
    Trip ||--o{ TripDocument : attaches
    TripStop ||--o{ TripDelivery : delivers
    TripStop ||--o{ TripPod : "proven by"
    TollStation ||--o{ TollTariff : "priced by"
    TollVehicleClass ||--o{ TollTariff : classifies
    TollVehicleClass ||--o{ TransporterTollClass : "mapped by"
```

Tables: `trips`, `trip_stops`, `trip_deliveries`, `trip_pods`, `trip_assignments`, `trip_events`, `trip_documents`, `trip_shares`, `route_plans`, the platform-level toll reference data `toll_stations`, `toll_tariffs`, `toll_vehicle_classes`, and the per-account `transporter_toll_classes`. Every account-scoped table carries an `accountid`-leading index; the toll catalog has no account column by design. See [Trip Management](Trip-Management).

---

## TrackHubSecurity database

```mermaid
erDiagram
    User ||--o{ UserRole : assigned
    User ||--o{ UserPolicy : granted
    Role ||--o{ UserRole : "assigned to"
    Role ||--o{ ResourceActionRole : grants
    Role }o--o| Role : "parent"
    Policy ||--o{ UserPolicy : "granted to"
    Policy ||--o{ ResourceActionPolicy : grants
    Resource ||--o{ ResourceAction : has
    Action ||--o{ ResourceAction : "applied to"
    ResourceAction ||--o{ ResourceActionRole : "granted by"
    ResourceAction ||--o{ ResourceActionPolicy : "granted by"
    Client ||--o{ ServiceClientPermission : granted
    StaffCredential ||--o{ StaffDeviceRegistration : "bound to"
```

| Table | Contents |
|---|---|
| `users` | Identity, BCrypt password, lockout counters, security stamp, account |
| `roles`, `user_role`, `policies`, `user_policy` | Role and policy assignment |
| `resources`, `actions`, `resource_action`, `resource_action_role`, `resource_action_policy` | The permission catalog and its grants |
| `clients`, `service_client_permissions` | Service identities and their allowlist (resource, action, scope, audience, account, `allowcrossaccount`) |
| `staff_credentials`, `staff_device_registrations` | Staff mobile sign-in and device binding (the staff member itself lives in `app.staff_members`) |
| `outbox_messages` | User-replica changes awaiting dispatch to Manager |

The OpenIddict tables (`OpenIddictApplications`, `OpenIddictAuthorizations`, `OpenIddictScopes`, `OpenIddictTokens`) sit in the same database's `public` schema. See [User Permissions Overview](User-Permissions-Overview) for how the grants resolve.

---

## Views

Group visibility is expressed once per consuming schema as a view, and reused:

| View | Schemas | Purpose |
|---|---|---|
| `vw_visible_transporter` | `geofencing`, `trip` | `app.transporters → app.transporter_group → app.groups (active) → app.user_group` — which user sees which transporter |
| `vw_users` | `geofencing`, `trip` | Active users and their account, resolved locally |
| `vw_transporter_position` | `geofencing` | `telemetry.transporter_position → app.transporters` |

The view DDL is carried by the owning service's migrations (SQL resources in its Infrastructure project).

---

## Multi-tenant isolation

Isolation is enforced in **two** places:

1. **In the request pipeline** — `AccountScopeBehavior` is fail-closed and denies any request that cannot resolve an account. This is the primary control. See [Architecture](Architecture#tenant-scoping-fail-closed).
2. **In the schema** — every tenant-owned table carries an `accountid` with an `accountid`-leading index, including child tables such as geofence events and every trip table.

Platform reference data (the toll catalog, transporter types, geocoding providers, the report catalog) carries no account column.

---

## Conventions

### Timestamps

All timestamps are **`DateTimeOffset` in UTC**, end to end. `System.DateTime` is banned in `src` and tests — use `DateTimeOffset.UtcNow` (or an injected `TimeProvider`). The exception is a third-party API that requires `DateTime`, converted with `value.UtcDateTime` at the call site.

- Columns are always `timestamp with time zone`.
- Every `DbContext` calls `configurationBuilder.UseUtcTimestamps()` in `ConfigureConventions`.
- **Ingestion** converts provider timestamps to UTC at the mapper boundary: epochs are UTC by definition; offset-carrying strings are normalized with `ToUniversalTime()`; naive timestamps are **assumed UTC**, never machine-local.
- **Presentation and day bucketing** use the account's IANA time zone (`app.accounts.timezoneid`, resolved through `IAccountTimeZoneResolver`) at query or display time — never pre-baked into storage.

### Index names

**Index names must fit PostgreSQL's 63-character identifier limit.** When a generated multi-column index name would exceed it, set `.HasDatabaseName(...)` explicitly. PostgreSQL silently truncates over-long names while EF applies its own truncation, so the same schema could otherwise end up with different index names depending on how it was applied.

### Pagination

Paged list queries return a `…PageVm { Items, TotalCount }` envelope, take `int? Skip` / `int? Take`, and clamp through `PageRequest.Clamp` — default 50, maximum 500. Order by a human column **then** the primary key, so tied values cannot lose or duplicate rows across pages.

Lookup endpoints (id + display-name sets that must be complete) fetch through `LookupLimits.FetchSize` and validate with `LookupLimits.EnsureWithinCeiling`, which fails loudly rather than truncating.

### Localized text

**Localized strings never live in the database.** Server-rendered text comes from `.resx` resources through `Common.Domain.Localization.ResourceLocalizer`. Account-authored content (notification template overrides, announcement text) is user content and is stored per language.
