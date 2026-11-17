# Trip Management

The TripManagement service plans, dispatches and tracks trips: ordered stops, deliveries, route geometry with a deviation corridor, toll estimation, proof of delivery, and shareable public tracking links.

It owns the **`trip`** schema inside the shared `TrackHub` database, with PostGIS geometry at SRID 4326. In development it listens on `https://localhost:5006` / `http://localhost:5007`; behind nginx it sits at `/Trip/`.

Related pages: [Database](Database#trip-schema) · [Router](Router) · [Geofencing](Geofencing) · [Reporting](Reporting)

---

## Feature gating

The **`trip-management`** feature key gates the whole tenant surface: the portal `/tripManager` dispatch board, every `Trips` and `TripTracking` command and query, both background jobs, the position feed and public-link resolution.

`Resources.TollCatalog` is deliberately **not** gated. The toll catalog is Administrator-maintained platform reference data with no `AccountId` (SVD-12), so gating it on a tenant feature would misclassify it.

> The service registers its **own** `IFeatureFlagService` in `Infrastructure/TripDB/DependencyInjection.cs`. `Common`'s default is fail-**open** (`AlwaysEnabledFeatureFlagService`, registered with `TryAddScoped`), so a service that does not override it silently ignores every `[RequireFeature]` attribute.

---

## Trip lifecycle

**The lifecycle is zero-touch.** Users plan; the system measures; dispatchers handle exceptions.
Nobody clicks Start per trip and nobody watches a screen to know when to close one. The manual verbs
below all still exist, but as **overrides** — for dead GPS, indoor docks and dispatcher corrections —
and the timeline's `Source` (`Detection` / `Portal` / `ServiceClient`) is the permanent record of
which path a transition took.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> InProgress: arrives at origin zone (auto) · startTrip / declareTripInTransit (override)
    Created --> Cancelled: cancelTrip
    InProgress --> Paused: pauseTrip
    Paused --> InProgress: resumeTrip
    InProgress --> Completed: last stop closes (auto) · completeTrip (override)
    Paused --> Completed: completeTrip
    InProgress --> Aborted: abortTrip
    Paused --> Aborted: abortTrip
    Completed --> [*]
    Cancelled --> [*]
    Aborted --> [*]
```

A single **transition matrix** is the source of truth; every lifecycle mutation validates against it
rather than checking statuses ad hoc. **Automation gets no private back door** — an auto-start and a
dispatcher's Start go through the same writer funnel and share the same idempotency key, so the two
can race and exactly one wins. `trips` and `trip_stops` map PostgreSQL's `xmin` as an optimistic
concurrency token (a mapping, no DDL).

Stops progress independently: `Pending → Arrived → Departed`, or `Skipped`. Each stop carries an
`Activity` (`Load`, `Unload`, `Other`). Deliveries close out as `Pending`, `Delivered`,
`PartiallyDelivered` or `Rejected`.

### One vehicle, one trip

`ux_trips_transporterid_inprogress` — a partial unique index over `status IN ('InProgress','Paused')`
— makes this a database fact. **Paused counts as occupied**: pausing is not releasing, the load is
still on the truck. A second trip starting on a busy unit is refused with `TRIP_TRANSPORTER_BUSY`.

The per-vehicle queue follows from it: at most one `Created` trip per idle vehicle is ever armed, in
planned order, and only inside its activation window. Trip N+1 cannot arm while trip N is still
`Created` — including when trip N is overdue and nobody has cancelled it. Running Thursday's trip
before anyone noticed Monday's never left is a dispatcher's decision, not the system's.

### Phase, not status

`TripVm` carries a **derived** phase — `Scheduled | Armed | AtOrigin | InTransit | AtStop | Overdue |
Paused | Completed | Cancelled | Aborted` — computed on every read by `TripPhaseResolver` and never
stored (a persisted phase is one more thing that can disagree with the timestamps it came from).

`AtOrigin` requires a **measured** origin arrival, not merely the absence of a departure — otherwise
every trip on an account running the manual flow would read "Loading at …" for its entire run.

---

## Planning inputs

| Input | Surface | Notes |
|---|---|---|
| Portal create | `createTrip` + stop/delivery mutations | Origin and stops come from a geofence, a point of interest or a map point |
| Bulk upload | `importTripsCsv` (`Trips/Write`) | Portal user's command, ≤ 2 000 rows, subject to the caller's group visibility. Place names resolve against the account's active geofences and points of interest (`PlaceReader`). **No batch failure**: every row reports its own outcome and the good ones land |
| Partner import | `importTrips`, `updateTripStatus` | `ServiceClient` only |
| Already under way | `declareTripInTransit(tripId, startedAt?)` | Called last by every planning input. Backfills the start from Geofencing's recorded departure from the origin zone within `backfillLookbackHours`; only when there is no such evidence does the declared `startedAt` apply, labelled `Portal` on the timeline. A future start is rejected |

The origin zone is the linked geofence's polygon (`OriginGeofenceId`) or `OriginPoint` buffered by
`OriginRadiusMeters`; each stop likewise uses its `GeofenceId` or its point plus `ArrivalRadiusMeters`.

---

## Detection

`TripDetectionService` handles `ProcessTripPositionsCommand` (`Resources.TripTracking` / `Custom`),
fed by the Router after each stored position batch when the account has `trip-management` enabled.
Its working set is the account's `InProgress` trips for the batch's transporters, **plus at most one
armable `Created` trip per otherwise-idle vehicle** — so the set grows by one row per vehicle, never
by the backlog.

Per position, in this order:

| Step | Rule |
|---|---|
| **Arm** (`Created`, once) | Freeze `OriginGeom` and every stop's `ArrivalGeom`, stamp `ArmedAt`. Writes **no** event, so an armed-but-never-run trip stays deletable. |
| **Auto-start** (`Created`) | The unit is inside its origin zone → `InProgress`, with `ActualStartAt = OriginArrivedAt =` the fix's `DeviceDateTime`. The trigger is **positional evidence, never a clock**. |
| **Odometer** | Distance from the previous fix; rejects out-of-order and replayed fixes, and the caller skips the whole fix when it does. |
| **Origin departure** | 30 s debounce out of `OriginGeom` (`Trip.OriginOutsideSinceAt`) — loading ends, transit begins. |
| **Arrival** | Containment against the snapshotted `ArrivalGeom`. Suppressed while the vehicle still sits in its origin zone, or a round trip's return stop would register on the fix that started it. |
| **Departure** | 30 s debounce, tracked in `TripStop.OutsideSinceAt` |
| **Corridor deviation** | 3 consecutive outside fixes (`Trip.ConsecutiveOutsideFixes`); episode identity is `Trip.DeviationOpenedAt` |
| **Auto-complete** | Last stop closed → `Completed` at the measured departure; or the final stop `Arrived` for `finalStopCompletionMinutes` (the depot case — a truck that parks never "departs"). |

Arming comes **first** because it creates the geometry the containment test needs. The odometer comes
**after** auto-start, so a queued trip accrues no distance baseline before its measured start.
`autoLifecycle = false` disables arming, auto-start and auto-completion for the account.

> **Detection state is persisted, never held in memory.** The Router pushes **one position per transporter per call**, so any debounce or run length kept in memory could never elapse. A test that feeds a whole scenario in a single call proves nothing about deployed behaviour — write tests that mirror the one-position-per-call reality.

Idempotency comes from `TripEvent.IdempotencyKey` (unique) plus `(TripStopId, ClientEventId)` on proofs of delivery. **It is always checked before any state guard** — a guard must never reject an event the server has already accepted, or an offline device retries it forever.

### The working set is a unit of work

`ITripDetectionUnitOfWork` loads the batch **once** as tracked rows and commits **once per fix**, so
everything a fix measures lands together or not at all.

The commit boundary is the **idempotency boundary**: event-producing writes still commit
individually, so one duplicate event cannot roll back a valid measurement beside it. A transition
that loses its race reverts its own fields rather than detaching the row, because that row carries
other pending measurements from the same fix.

Origin and stop containment are evaluated **in memory** against geometry the load already
materialised. A **corridor** buffers an entire route, is too large to load per batch, and is still
tested in PostGIS.

### Zone geometry is snapshotted at arming

Zones are read **once, at arming** — origin arrival is what *causes* the start, so the geometry has
to be frozen before it. Editing a geofence mid-flight therefore cannot move a watched trip's zones.
Editing a still-`Created` armed trip's vehicle or origin **disarms** it, so the next cycle re-arms
against the new plan.

These reads go straight to `geofencing.geofences` (and, for backfill, `geofencing.geofenceevents`)
as read-only EF projections — **there is no TripManagement → Geofencing service call.**

---

## Route planning and tolls

Route geometry comes from **OpenRouteService** over plain REST (`Infrastructure/RoutingApi`, `AppSettings:Routing`, throttled with bounded retry). `planTripRoute` stores the route `LineString`, a buffered corridor `Polygon`, planned distance and duration, and the toll estimate.

> **ORS failure degrades to `RoutePlan.Status = Failed` — it never blocks a trip command.**

### Toll estimates are explainable, never silently understated

| Situation | Result |
|---|---|
| A matched station has no tariff for the trip's vehicle class | Contributes **0** and sets `TollStatus = PartialNoTariff` |
| The catalog is empty | `TollStatus = NoStations` and a **null** estimate — never a fabricated number |

Stations are matched within `tollMatchToleranceMeters` (default 100) of the route. Tariffs are **temporal**: a price change closes the current row and inserts a new one, so a historical trip's estimate stays explainable.

The catalog is platform reference data — `toll_stations`, `toll_tariffs`, `toll_vehicle_classes` carry no `AccountId`; stations and classes are deactivated/reactivated rather than deleted. `transporter_toll_classes` is the per-account mapping from a transporter (or transporter type) to a vehicle class.

> **Performance note:** the `ST_DWithin(..., TRUE)` geography predicate used for station matching cannot use the geometry GiST index.

---

## Public tracking

`GET ~/public/trips/{publicLinkGrantId:guid}` — an `EndpointGroupBase` endpoint marked `AllowAnonymous`, rate-limited per client IP, behind `UseForwardedHeaders`.

It **bypasses the mediator** (the pipeline's behaviours assume a principal) and resolves the link through Manager's shared `ResolvePublicLinkGrantCommand`.

- **It is not output-cached.** A cache hit would never reach Manager's resolver, so it would neither count the access nor write the `PublicLinkAccessed` audit event — and it would keep serving a revoked link.
- **Disclosure is driven by the `trip_shares` field flags** (e.g. `IncludeStaffName`), not by client-side filtering. Every flag defaults to false; a disclosure flag fails closed.
- **A disabled feature returns 404, not `FEATURE_DISABLED`** — non-disclosure. The page must not reveal that a trip exists.

---

## Background jobs

Both run as scheduled jobs (`AddScheduledJob<T>`) inside the web host — there is no separate worker process.

| Job | Job key | Interval | Purpose |
|---|---|---|---|
| `TripEtaRefreshJob` | `trip-eta-refresh` | 5 min | Recomputes the ORS ETA to the next pending stop; raises `TripDelayed` once per stop |
| `TripScheduleReminderJob` | `trip-schedule-reminder` | 15 min | Raises `TripStartDue`; it never changes trip status |

Both are **on-work-only recorders**: an old `BackgroundJobRun` timestamp is the healthy steady state and renders neutrally on the status page. Do not "fix" that as a stuck job.

---

## Outbound dependencies

| Target | Protocol | Identity | Purpose |
|---|---|---|---|
| Manager | GraphQL | `trip_client` | Alert emission, job runs, staff/transporter/group validation, document metadata, public-link grants |
| Telemetry | GraphQL | `trip_client` | `positionHistoryRange` for route replay |
| OpenRouteService | REST | API key | Route geometry, corridors, ETAs |

`trip_client` holds `Alerts/Write`, `BackgroundJobs/Write`, `Staff/Read`, `Transporters/Read`, `Groups/Read`, `Documents/Read`, `PublicLinks/Write|Delete|Read`, `PositionHistory/Read` and `AccountFeatures/Read` (seeded in Security's `CoreRbacSeedContribution`; re-run db-init after changing it).

The Router and SyncWorker identities hold `TripTracking/Custom` **and nothing else** in this module, so they can call `processTripPositions` only.

---

## GraphQL surface

### Mutations

| Group | Operations |
|---|---|
| Trip CRUD | `createTrip`, `updateTrip`, `deleteTrip` |
| Assignment | `assignTrip` |
| Routing | `planTripRoute` |
| Lifecycle | `startTrip`, `declareTripInTransit`, `pauseTrip`, `resumeTrip`, `completeTrip`, `cancelTrip`, `abortTrip` |
| Stop planning | `addTripStop`, `updateTripStop`, `removeTripStop`, `reorderTripStops` |
| Stop progression | `recordStopArrival`, `recordStopDeparture`, `skipStop` |
| Deliveries | `createDelivery`, `updateDelivery`, `updateDeliveryOutcome`, `deleteDelivery` |
| Proof of delivery | `recordProofOfDelivery` |
| Sharing | `shareTrip`, `revokeTripShare` |
| Bulk planning | `importTripsCsv` |
| Detection feed | `processTripPositions` |
| External integration | `importTrips`, `updateTripStatus` |
| Toll catalog | `create/update/deactivate/reactivateTollVehicleClass`, `create/update/deactivate/reactivateTollStation`, `create/update/deleteTollTariff`, `importTollCatalog`, `setTransporterTollClass` |

### Queries

| Query | Purpose |
|---|---|
| `trips` | Paged trip list for the caller's account, with filtering |
| `tripDetail` | One trip with its stops, deliveries, assignment and route plan |
| `activeTrips` | Trips currently in progress, for the live map |
| `tripTimelineFeed` | Cursor-paged event log for a trip (`tripTimeline` is the deprecated offset form) |
| `tripRouteReplay` | Planned route plus recorded positions |
| `tripReportData`, `tripStopReportData`, `tripTollReportData`, `tripPodReportData` | Paged report datasets consumed by Reporting |
| `tollStations`, `tollStationDetail`, `tollVehicleClasses`, `transporterTollClasses` | Toll catalog reads |
| `estimateTolls` | Toll cost over a route for a given vehicle class |

### REST

| Endpoint | Purpose |
|---|---|
| `GET ~/public/trips/{publicLinkGrantId}` | Anonymous public tracking (see above) |
| `GET /health` | Health probe, including a database context check |

---

## Reporting integration

Reporting drains four paged feeds (500 per page, 100 000-row defensive cap) through `Infrastructure/GraphQLApi/TripReportReader.cs`, backing six catalog reports: `trip-summary`, `trip-detail`, `trip-on-time-performance`, `trip-stop-dwell`, `trip-toll-cost` and `trip-pod-export`. Only on-time-performance and toll-cost support PDF.

`trip-summary` carries the **measured durations** — `OriginArrivedAt`, `OriginDepartedAt`, `LoadingMinutes`, `TransitMinutes`, `TotalMinutes` — alongside the planned columns, and `trip-detail` / `trip-stop-dwell` carry each stop's `Activity`, so a dwell reads as loading or unloading time rather than an anonymous gap.

> These columns are read off **TripManagement's SDL by a separate service**: republish TripManagement, Reporting and the portal together after changing them (the portal reads `phase`, `phaseDelayed` and `pendingStopCount` too).

---

## Views and read-only mappings

| View | Purpose |
|---|---|
| `trip.vw_visible_transporter` | The single source of portal group visibility — joins `app.transporters → app.transporter_group → app.user_group` over **active** groups, so a `User` principal only sees trips for transporters in their groups |
| `trip.vw_users` | Resolves the acting user's account locally from `app.users`, avoiding a cross-service call per request |

TripManagement additionally reads — but never owns or migrates (`ExcludeFromMigrations`) — `geofencing.geofences`, `geofencing.geofenceevents`, and the `app` accounts, account features, transporters, staff members, points of interest and audit events.

Schema changes ship as EF migrations in `Infrastructure/TripDB/Migrations`, applied like every other service's (see [Deployment and Operations](Deployment-and-Operations)). Adding the one-vehicle-one-trip index to an old database fails while any vehicle holds two open trips — resolve those (complete, cancel or abort) first.

---

## Configuration

| Key | Purpose |
|---|---|
| `ConnectionStrings:DefaultConnection` | PostgreSQL connection for the `trip` schema |
| `AuthorityServer:ClientId` (`trip_client`) | Service client for service-to-service calls |
| `AppSettings:GraphQLIdentityService` | Security API endpoint |
| `AppSettings:GraphQLManagerService` | Manager API endpoint |
| `AppSettings:GraphQLTelemetryService` | Telemetry API endpoint |
| `AppSettings:Routing` | Routing provider settings: provider, base URL, API key, profile, rate limit, timeout, max waypoints |
| `AllowedCorsOrigins` | Origins allowed to call the API from the browser |

The portal reaches this service through `REACT_APP_TRIPMANAGEMENT_ENDPOINT`; other backend services reach it through `AppSettings:GraphQLTripManagementService`.

### Per-account tuning (`trip-management` feature `ConfigurationJson`)

Edited in the system-administration account-features panel. The service falls back to the default when a key is absent or malformed (`TripAccountConfigVm`).

| Key | Default | Meaning |
|---|---|---|
| `autoLifecycle` | `true` | Account kill switch. `false` = no arming, no auto-start, no auto-completion — the manual flow. For fleets without reliable GPS. |
| `activationLeadMinutes` | 60 | How long before `PlannedStartAt` a trip becomes armable |
| `overdueGraceMinutes` | 120 | How long past a planned start before the phase reads `Overdue` |
| `finalStopCompletionMinutes` | 30 | Dwell at an `Arrived` final stop before dwell-based completion |
| `backfillLookbackHours` | 24 | How far back `declareTripInTransit` searches Geofencing's visit history |
| `delayThresholdMinutes` | 15 | Past a stop's planned window before `TripDelayed` |
| `scheduleLeadMinutes` | 60 | Lead window for the `TripStartDue` reminder |
| `tollMatchToleranceMeters` | 100 | Distance from the route within which a toll station matches |
