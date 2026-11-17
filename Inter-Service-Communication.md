# Inter-Service Communication

Every service-to-service call in TrackHub is **GraphQL over HTTPS**. There is no message bus, no gRPC and no direct cross-service database writes — a service that needs another service's data either calls it, or maps a small read-only projection of its tables (see [Database](Database#read-only-projections)).

Related pages: [Architecture](Architecture) · [Security and Identity](Security-and-Identity) · [Testing Strategy](Testing-Strategy)

---

## The call graph

```mermaid
graph LR
    sync["SyncWorker"]
    rtr["Router"]
    mgr["Manager"]
    tele["Telemetry"]
    geo["Geofencing"]
    trip["TripManagement"]
    rpt["Reporting"]
    sec["Security"]

    sync --> mgr
    sync --> tele
    sync --> geo
    sync --> trip
    rtr --> mgr
    rtr --> tele
    rtr --> geo
    rtr --> trip
    mgr --> sec
    mgr --> rtr
    sec --> mgr
    geo --> mgr
    trip --> mgr
    trip --> tele
    rpt --> mgr
    rpt --> rtr
    rpt --> tele
    rpt --> geo
    rpt --> trip
```

| From | To | Purpose |
|---|---|---|
| SyncWorker | Manager, Telemetry, Geofencing, TripManagement | The background sync loops. The SyncWorker embeds the Router's application and provider layers and calls the same downstream services directly — it never calls the Router API |
| Router | Manager | Operators, devices, credentials, account features, alert events, sync backoff, job runs |
| Router | Telemetry | Latest-position and history writes, health-check and sync-run records |
| Router | Geofencing | `processPositions` (the geofence detection feed) and local reverse geocoding |
| Router | TripManagement | `processTripPositions` — the trip detection feed |
| Manager | Security | User and manager-user creation/update/deletion, staff credential revocation |
| Manager | Router | Manual device-sync dispatch, under `manager_client` — accepted and queued, not awaited |
| Security | Manager | User replica (create/update/delete, dispatched from Security's outbox), audit events, staff account validation, account status and features |
| Geofencing | Manager | Alert events, background job runs |
| TripManagement | Manager | Alert events, job runs, staff/transporter/group validation, document metadata, public-link grants |
| TripManagement | Telemetry | Position history for route replay |
| Reporting | Manager, Router, Telemetry, Geofencing, TripManagement | Report datasets on the caller's token; account time zone and status under `reporting_client` |

Telemetry calls no other service. TripManagement makes **no call to Geofencing** — it reads `geofencing.geofences` and `geofencing.geofenceevents` as read-only EF projections.

---

## Client registration

Clients are created through `IGraphQLClientFactory.CreateClient(Clients.X[, asService])`. `Clients` is the shared constant catalog (`Hub`, `Geofence`, `Identity`, `Manager`, `Router`, `Security`, `Telemetry`, `TripManagement`); the endpoint comes from `AppSettings:GraphQL{Name}Service`.

**Registration is centralized.** Every named client is registered through `services.AddGraphQLClient(name, …)` or `AddGraphQLServiceClient(name, …)` in `Common.Infrastructure` — never a raw `AddHttpClient`. The extension applies:

- a timeout (default **30 s**) bound to the resilience pipeline's `AttemptTimeout`, with `TotalRequestTimeout` at three times that and the circuit-breaker sampling window moved in step;
- `Authorization` and `x-correlation-id` header propagation (propagating variant only);
- an explicit resilience policy.

> **`HttpClient.Timeout` alone is not the timeout.** `AddStandardResilienceHandler` governs from inside the pipeline, whose defaults (10 s per attempt, 30 s total) would otherwise override any declared timeout. `GraphQLClientTimeoutTests` pins the binding.

| Policy | When | Clients using it |
|---|---|---|
| `NoRetry` | **Default.** Timeout + circuit breaker only. GraphQL is always `POST`, so a retried mutation is a duplicated mutation. | Everything not listed below |
| `WithRetry` | Query-only clients, where a retry is safe | Identity (Common); Reporting → Geofence, Telemetry, TripManagement; TripManagement → Telemetry |

> **An unregistered client name silently yields a default `HttpClient`** — 100 s timeout, no header propagation, no resilience. Always register through the extension.

---

## Caller identity vs service identity

> **Tenant scope follows the CALLER; provider credentials and platform work use the SERVICE identity.**

A service registers **both** variants (`AddGraphQLClient` + `AddGraphQLServiceClient`, the latter named `{name}AsService`) and picks per call:

- the **propagating** client for reads whose scope must follow the caller — the caller's bearer token is forwarded, so the producer applies that user's account and group visibility;
- the **service** client (`asService: true`) for work the platform performs, using the host's own client-credentials identity.

The Router keeps GPS provider credentials out of user permissions entirely. Every interactive provider-touching surface — live map, per-transporter position, history, device listing, ping — resolves the operator through `IOperatorReader` (propagating, so Manager applies the caller's visibility), then reads the decrypted credential through `IOperatorSystemReader` (service identity). **A user's permissions are never widened to obtain credential material.**

### Choosing the client: match the target's `[Authorize]`, not the trigger

Pick the variant from the grant the **producer** requires. If the required `Resource/Action` is one no portal role holds — `OperatorSyncRuns/Write`, `OperatorHealth/Write`, `Alerts/Write`, `SynchronizedDevices/Write`, `Positions/Custom` — the propagating client can only ever be refused, so the writer must be `asService: true`. A call that works for a Manager but propagates a grant the `User` role lacks is a latent bug.

### Manual sync and ping

| Operation | Path | Grant |
|---|---|---|
| Manual device sync | Portal → Manager `TriggerOperatorDeviceSync` (checks the user's grant and the per-operator throttle) → Router `triggerOperatorSync` under `manager_client` | User: `SynchronizedDevices/Execute`. Router side: `ServiceClient` only (`manager_client` grant) |
| Connectivity ping | Portal → Router `pingOperator` | `Operators/Custom` |

No user principal reaches the Router's sync trigger directly. The Router validates the operator, then enqueues the sync on an in-process dispatch queue (`ISyncDispatchQueue`, drained by the hosted `SyncDispatchService`) and returns immediately; the provider fetch, device write-back, run record and alerts happen in the background. `telemetry.operator_sync_runs` is where the caller reads the outcome.

### Naming convention

The `*SystemReader` / `*SystemWriter` suffix marks the client-credentials counterpart of a propagating client: `PositionSystemWriter`, `PositionHistorySystemWriter`, `OperatorSystemReader`. The SyncWorker registers every client with `headerPropagation: false` — it has no user to propagate.

---

## Service-side setup for a service identity

Every service-identity call needs two things on the Security side, or it is denied:

1. the client **name** registered in `security.clients`;
2. a matching row in `security.service_client_permissions` — client, resource, action, scope and audience.

Both are seeded by the Security DBInitializer from `IRbacSeedContribution` files. A missing registration or grant produces a clean `FORBIDDEN` naming the required `Resource.Action`.

| Identity | Grants |
|---|---|
| `router_client` / `syncworker_client` | Telemetry surface (`Positions/Custom`, `PositionHistory` R/W, `OperatorHealth/Write`, `OperatorSyncRuns/Write`); Manager master data (`Accounts`, `AccountsMaster`, `AccountFeatures`, `AccountFeaturesMaster`, `Operators`, `OperatorsMaster`, `TransporterType`, `GeocodingProviders` — Read; `SynchronizedDevices` R/W; `Devices/Delete`; `Credentials/Write`; `Alerts/Write`); `Geofencing/Custom`; `TripTracking/Custom` |
| `manager_client` | `SynchronizedDevices/Execute` (sync relay), `Staff/Custom` (credential revocation) |
| `security_client` | `Audit/Write`, `Accounts/Read`, `AccountFeatures/Read`, `Staff/Read`, `Users` W/E/D (user replica) |
| `geofence_client` | `Alerts/Write`, `BackgroundJobs/Write` |
| `trip_client` | `Alerts/Write`, `BackgroundJobs/Write`, `Staff/Read`, `Transporters/Read`, `Groups/Read`, `Documents/Read`, `PublicLinks` R/W/D, `PositionHistory/Read`, `AccountFeatures/Read` |
| `reporting_client` | `Accounts/Read`, `AccountFeatures/Read` |

**Re-run `db-init` after changing a grant** — existing deployments otherwise keep returning `FORBIDDEN`.

---

## Query documents are single-source-of-truth constants

Each client class holds its GraphQL documents as `internal const string` fields, exposed to the contract suite via `[assembly: InternalsVisibleTo("TrackHub.ServiceContracts.Tests")]`.

**Never re-type a query string in a test.** Reference the production constant, so a drifted document fails the test instead of passing against a stale copy. See [Testing Strategy](Testing-Strategy).

> **Enum values travel in GraphQL *variables*, invisible to document validation.** Every enum-typed literal a client sends needs a round-trip (Layer B) test asserting it coerces into the producer's enum.

---

## Caching and token handling

- **Authorization decisions are cached for 30 s** in `Common.Infrastructure.IdentityService` — both `authorizeUser` and `isValidServiceForResource`. Configurable via `AppSettings:AuthorizationCacheSeconds`; `0` disables it.
- **The client-credentials token is cached process-wide** with a 60 s expiry margin.
- **Provider sessions and tokens are cached across sync cycles** — see [Router](Router).

---

## Batched cross-service reads

Hot paths are batched to avoid an N+1 across the network:

| Call | Consumer |
|---|---|
| Manager `allAccountFeaturesMaster` | SyncWorker, feature-matrix report |
| Manager `operatorsMaster` | SyncWorker — carries credentials for service principals |
| Manager `transporterDocumentCompliance` | Documents report |
| Telemetry `transporterPositionsByOperators` | Live map |

> **Keyless service-called surfaces are invisible to the account-scope coverage gate.** `AccountScopeCoverage` only sees wire keys, so a batched `…Master` query is checked only by enumerating the consumers' `internal const` documents and each client's identity mode.

---

## Wire conventions

- **Attribute naming is `hourmeter` everywhere.** CommandTrack's `hobbsMeter` is remapped only at that provider's model, with `[JsonPropertyName("hobbsMeter")]`.
- **Timestamps are `DateTimeOffset` in UTC**, end to end. See [Database](Database#timestamps).
- **Delete mutations return the deleted entity's identifier**, not a boolean.
- **`x-correlation-id` propagates** across every hop, so one user action can be traced through the centralized logs.
