# Geofencing

The Geofencing service owns geographic zones and the visit events transporters generate against them. It evaluates positions fed by the [Router](Router) and emits alerts through the [Manager](Manager). It also serves the **Local** reverse-geocoding provider.

Gated by the `geofencing` account feature.

Related pages: [Database](Database#geofencing-schema) · [Router](Router) · [Manager](Manager#alerts-and-notifications)

---

## Geometry model

A geofence always stores a **polygon** in `Geom`, whatever shape the user drew:

| Shape | Stored as |
|---|---|
| Polygon | The polygon itself |
| Circle | `CircleCenter` (Point) + `CircleRadiusMeters` as metadata, **plus** a 64-segment buffered polygon in `Geom`, computed in `GeofenceWriter` at write time |

Because `Geom` is always a polygon, `ST_Contains` detection, the GiST index, reporting and map overlays are all **shape-agnostic**. Editors render the true circle from the metadata rather than the buffered approximation.

Geofences carry an `editversion` concurrency token: a stale update fails instead of overwriting a newer edit.

### Validation

Create and update DTOs enforce **polygon coordinates XOR circle** (radius 10 m – 100 km), validated with NetTopologySuite's `IsValidOp` — a self-intersecting polygon is rejected with details. `DwellThresholdMinutes` is 1 – 10 080.

Geometry inputs are **validated, never silently degraded**. All of these are 400s from `GeofenceDtoValidator`:

- circle centres beyond ±85° latitude;
- circle rings crossing the ±180° meridian (planar PostGIS plus normalized positions would misdetect);
- polygon coordinates outside valid latitude/longitude ranges.

---

## Visit-pair event model

One `geofenceevents` row represents **one visit**: an entry timestamp plus a nullable departure. The row carries `AccountId` directly and the alert markers `EntryAlertedAt`, `ExitAlertedAt` and `DwellAlertedAt`.

| Concern | Mechanism |
|---|---|
| One open visit | Unique partial index `ux_geofenceevent_open_visit` (`departuretimestamp IS NULL`); a losing concurrent insert adopts the winner's row and is neither counted nor re-alerted |
| Out-of-order fixes | `transporter_detection_cursors` keeps each transporter's last processed fix; anything at or before it is skipped |
| Exit debounce | 30 s, measured from the **first fix outside** (`OutsideSinceAt`), and the departure is stamped at that first outside fix so dwell is not inflated. Re-entering clears the clock |
| Dwell | The dwell job scans open visits every 60 s against each geofence's `DwellThresholdMinutes` |

> **Visit history is permanent.** A geofence with recorded visits **cannot be deleted** — the attempt returns `ConflictException` → `CONFLICT`. Deactivation is the supported way to retire a zone, and a deactivated geofence keeps its history readable.

---

## Detection and alert emission

```mermaid
sequenceDiagram
    participant Router
    participant Geo as Geofencing
    participant DB as geofencing schema
    participant Mgr as Manager

    Router->>Geo: processPositions(batch, accountId)
    Geo->>DB: detection cursors + open visits
    Geo->>DB: ST_Contains for the whole batch (one query)
    Geo->>DB: open / close visits, advance cursors
    Geo->>Mgr: recordAlertEvent (geofence_client identity)
    Note over Geo,Mgr: post-commit, best-effort; unstamped visits are retried
```

`processPositions` is called by the Router only when the account has `geofencing` enabled, and only after the latest-position write succeeded. Containment for every position in the batch is resolved in one round trip.

Alert emission goes through `TrackHub.Geofencing.Infrastructure.ManagerApi` (`AlertEmitter`, `BackgroundJobRunRecorder`), calling Manager's `recordAlertEvent` and `createBackgroundJobRun` under the service's **own `geofence_client` identity** — `CreateClient(Clients.Manager, asService: true)`, never the propagated caller token.

| Event | Raised by | Severity | Dedup key |
|---|---|---|---|
| `GeofenceEntered` | `GeofenceDetectionService`, per-geofence `AlertOnEntry` opt-in | Info | `geofence-enter:{eventId:N}` |
| `GeofenceExited` | Same, per-geofence `AlertOnExit` opt-in | Info | `geofence-exit:{eventId:N}` |
| `GeofenceDwellExceeded` | `DwellEvaluationService` (60 s) | Warning | `geofence-dwell:{eventId:N}` |

A visit is stamped (`EntryAlertedAt` / `ExitAlertedAt` / `DwellAlertedAt`) **only after successful emission**. `VisitAlertRetryService`, run by the same 60 s job (`GeofenceDwellEvaluationJob`, key `geofence-dwell-evaluation`), re-emits entry/exit alerts for unstamped visits; Manager's dedup keys make the retry safe. A visit whose geofence has since stopped alerting on that edge is stamped without emitting, so it never queues again.

> **Emission is best-effort.** A failure logs and never fails position processing — a Manager outage must not stop geofence detection or lose positions.

---

## Queries

| Query | Shape |
|---|---|
| `geofence` | One geofence |
| `geofencesByAccount` | `GeofencesPageVm { items, totalCount }` — paged, with type / active / name-ILike filters |
| `geofenceEvents` | `GeofenceEventsPageVm` — required From/To (≤ 92 days), `geofenceId` and `openOnly` filters, take clamped 1..500, returns `dwellSeconds` and `totalTime` |
| `transportersInGeofence(geofenceId, type)` | Optional arguments |
| `localReverseGeocode` | Service clients only, `[PlatformScoped]` — see below |


Geofence event history is consumed by the Reports screen's *Geofence Events* report ([Reporting](Reporting) drains it at 500 per page with a 100 000-row cap); the portal ships no `geofenceEvents` document of its own. Full-set portal surfaces (editor map, dashboard overlay) drain `geofencesByAccount` pages client-side with a 10 000-row cap.

---

## Local reverse geocoding

`localReverseGeocode` (`GeocodingProviders/Read`, `ServiceClient` only) resolves an address with the SQL function `geocoding.reverse_geocode(lat, lng)` over imported reference data (Overture Maps, Geofabrik OSM and local neighbourhood layers). It backs the `Local` geocoding provider type: the Router's `LocalReverseGeocoder` calls it under its service identity. The `geocoding` schema and data are installed by `TrackHub.Deployment/scripts/import-geocoding.sh` (see INSTALL.md); without the import the provider simply resolves nothing.

---

## Schema access

Geofencing owns the `geofencing` schema (`geofences`, `geofenceevents`, `transporter_detection_cursors`) and maps `app.accounts`, `app.account_features` and `app.audit_events` read-only, excluded from its migrations. It also uses these views, created by its own migrations:

| View | Purpose |
|---|---|
| `vw_transporter_position` | Latest positions from `telemetry.transporter_position`, account-scoped |
| `vw_visible_transporter` | Group visibility through `transporter_group` / `user_group`, counting only **active** groups. Applied per caller: Administrator/Manager read account-wide, other users only their groups' transporters |
| `vw_user` | User projection |

PostGIS is required. One `CREATE EXTENSION postgis` covers both this schema and `trip` — they share the `TrackHub` database.
