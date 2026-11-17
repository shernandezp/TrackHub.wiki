# User Permissions Overview

How the platform decides whether a request is allowed, and which resource/action pairs each role and screen needs.

Related pages: [Security and Identity](Security-and-Identity) · [Architecture](Architecture#tenant-scoping-fail-closed)

---

## Permission model

A request is allowed when **either** of two paths grants the required `Resource + Action` pair:

- **Roles** — the primary gate, coarse and reusable: `Administrator`, `Manager`, `User` (seeded as the hierarchy Administrator → Manager → User).
- **Policies** — **additive grants** layered on top, the lever for raising *one* user above their role without widening the role for everyone. A policy can also grant a pair no role grants. Policies never *remove* access.

```mermaid
graph LR
    user["User"]
    ur["UserRole"] --> rar["ResourceActionRole"]
    up["UserPolicy"] --> rap["ResourceActionPolicy"]
    user --> ur
    user --> up
    rar --> ok["Allowed"]
    rap --> ok
```

1. `AuthorizationBehavior` reads the `[Authorize(Resource, Action, PrincipalTypes)]` attribute on the command or query.
2. It asks Security `authorizeUser`, which evaluates the role path and the policy path in one call.
3. Access is granted if either path matches.

Decisions are cached for 30 s, so a new grant can take up to half a minute to reach an active session.

Role hierarchy is **not** used for grant resolution — `ResourceActionRoleReader` matches role names exactly and does not walk `ParentRoleId`. The hierarchy only answers "is Administrator" (a top-level role) and "is Manager" (a role whose parent is top-level) for UI screen gating and same-account management checks.

### Four gates, not one

| Gate | Failure | Meaning |
|---|---|---|
| **Permission** | `FORBIDDEN` (with `requiredResource` / `requiredAction`) | The role/policy check failed |
| **Tenant scope** | `FORBIDDEN` | The request named an account the principal does not own |
| **Account status** | `ACCOUNT_SUSPENDED` | The account is suspended, cancelled or archived |
| **Feature flag** | `FEATURE_DISABLED` | The account does not have the required feature enabled |

---

## Actions

| Action | Meaning |
|--------|---------|
| `Read` | View or query |
| `Write` | Create |
| `Edit` | Update |
| `Delete` | Remove |
| `Export` | Read a report dataset |
| `Execute` | Run an operation (manual device sync) |
| `Custom` | Resource-specific operations — self-service password change (`Users`), ping (`Operators`), route planning and sharing (`Trips`), test notification (`Notifications`), and service-only operations |

## Resources

| Group | Resources |
|---|---|
| Accounts & platform | `Accounts`, `AccountsMaster`, `AccountFeatures`, `AccountFeaturesMaster`, `Administrative`, `SupportGrants` |
| Identity | `Users`, `Profile`, `Permissions`, `ServiceClients` |
| Assets | `Transporters`, `TransporterType`, `Devices`, `DevicesMaster`, `SynchronizedDevices`, `Groups` |
| GPS integration | `Operators`, `OperatorsMaster`, `OperatorHealth`, `OperatorSyncRuns`, `Credentials`, `GpsIntegrationDashboard`, `Positions`, `PositionHistory`, `GeocodingProviders`, `PointsOfInterest` |
| Geofencing | `Geofences`, `Geofencing` |
| Trips | `Trips`, `TripTracking`, `TollCatalog` |
| Workforce | `Staff` (the staff catalogue), `StaffOperations` (assignments, staff pickers, staff devices) |
| Content & comms | `Documents`, `PublicLinks`, `Alerts`, `Notifications` |
| Reporting & ops | `Reports`, `BackgroundJobs`, `Audit` |

The `…Master` variants are the batched, service-identity twins of their tenant-facing counterparts — see [Inter-Service Communication](Inter-Service-Communication#batched-cross-service-reads). Names are the constants in `Common.Domain.Constants.Resources` / `Actions`, never literals.

---

## The mandatory baseline

Every authenticated portal user reaches the shell, the dashboard, their profile and the reports catalog **before any account feature is enabled**. A role missing any of these 14 pairs has a broken sign-in, not a reduced one; `Administrator`, `Manager` and `User` all hold them.

| Resource.Action | What breaks without it |
|---|---|
| `Accounts.Read` | The account-context bootstrap (status, branding, features) — the shell cannot render |
| `Profile.Read` / `Profile.Edit` | Current user, principal and settings; profile save |
| `Users.Custom` | Self-service password change |
| `Positions.Read` | The live map, reverse geocoding |
| `Transporters.Read` | Unit list and every unit picker |
| `Devices.Read` | Dashboard operator filter resolution |
| `Groups.Read` | Group filter |
| `Operators.Read` | Operator filter |
| `PointsOfInterest.Read` | POI map overlay |
| `Alerts.Read` | Critical-alerts tile |
| `Notifications.Read` / `.Edit` | In-app notification feed and mark-as-read |
| `Reports.Read` | The reports catalog (filtered separately by feature and role) |

**The live map is never feature-gated.** There are no `maps.*` feature keys. Anything on the dashboard that *is* feature-gated (the in-geofence tile and geofence overlay, `geofencing`) is hidden by the portal when the feature is off, never called and allowed to error.

---

## Default role matrix

Seeded from the `IRbacSeedContribution` files in `TrackHubSecurity/src/DBInitializer/`. `Administrator` receives every pair in the catalog.

| Resource | Manager | User |
|---|---|---|
| `Accounts` | R, E | R |
| `AccountFeatures` | R | — |
| `Alerts` | R, E | R |
| `Audit` | R | — |
| `BackgroundJobs` | R | — |
| `Credentials` | R, W, E, D | — |
| `Devices` | R, D | R |
| `Documents` | R, W, E, D | R |
| `Geofences` | R, W, E, D | R, W, E, D |
| `Geofencing` | R | R |
| `GpsIntegrationDashboard` | R | — |
| `Groups` | R, W, E, D | R |
| `Notifications` | R, W, E, D, Custom | R, W, E, D |
| `Operators` | R, W, E, D, Custom | R, Custom |
| `OperatorHealth` / `OperatorSyncRuns` | R / R | — |
| `Permissions` | R | — |
| `PointsOfInterest` | R, W, E, D | R |
| `Positions` / `PositionHistory` | R / R | R / R |
| `Profile` | R, E | R, E |
| `PublicLinks` | R, W, D | — |
| `Reports` | R | R |
| `Staff` | R, W, E, D | — |
| `StaffOperations` | R, W, E | R, W, E |
| `SynchronizedDevices` | R, W, E, Execute | — |
| `TollCatalog` | R | R |
| `Transporters` | R, W, E, D | R |
| `TransporterType` | R | R |
| `Trips` | R, W, E, D, Export, Custom | R, W, E, Export, Custom |
| `Users` | R, W, E, D, Custom | Custom |

Notes:

- **`Users/Custom` is self-service password change only** — the handler requires the subject to be the caller or a same-account manager.
- **`Positions/Custom` is a service-identity write** from the Router feed and is never granted to a role.
- **`Credentials` (sight of credential material) is Manager-only.** Operating the integration — ping — is `Operators/Custom`; manual sync is `SynchronizedDevices/Execute`.
- **`Trips/Delete` is withheld from `User`** — retiring a trip is a Manager action; the portal hides delete-trip, remove-stop and delete-delivery without the pair. Grant it to an individual dispatcher with a policy.
- **`TollCatalog` Write/Edit/Delete is Administrator-only** — the toll catalog is platform reference data.
- **`TripTracking` has no role grant.** Its only operation, `processTripPositions`, is a service-client grant.
- `SupportGrants`, `ServiceClients`, `Administrative`, `GeocodingProviders`, `AccountsMaster`, `AccountFeaturesMaster`, `OperatorsMaster`, `DevicesMaster` and `AccountFeatures` writes are Administrator-only.

---

## Screens

Screen visibility is decided by the portal (`App.tsx` `routeAllowed`, `routes.tsx`); the backend re-checks every call.

| Screen | Route | Gate |
|---|---|---|
| Dashboard | `/dashboard` | `User` principal |
| Trip Manager | `/tripManager` | `User` principal + `trip-management` feature |
| Geofence Manager | `/geofenceManager` | `User` principal + `geofencing` feature |
| Reports | `/reports` | `User` principal |
| Account Management | `/manageAdmin` | Manager role |
| GPS Integration | `/manage-admin/gps-integration` | Manager role |
| System Administration | `/systemAdmin` | Administrator role |
| Profile | `/profile` | `User` principal |
| Public trip tracking | `/track` | Public — anonymous share link |
| Platform status | `/status` | Public |

Destructive controls are gated with `usePermissions().can(resource, action)`, sourced from Security's `authorizedActions` (roles UNION policies). It is UX only: it answers true until the set has loaded and if the read fails, because the backend is the enforcement point.

### Public trip tracking

The customer-facing tracking page is **anonymous**. What a recipient sees is controlled per share by the `trip_shares` disclosure flags (staff name, vehicle, live position, stop detail, POD summary, route), not by RBAC. Every flag defaults to false.

### Platform status

| Tier | Sees | Gate |
|---|---|---|
| Anonymous | Service tiles, active announcements | none |
| Manager or Administrator | Additionally the GPS-synchronisation (SyncWorker) tile | `OperatorSyncRuns/Read` |
| Administrator | Additionally the background-jobs table and announcement CRUD | `Administrative/Read`, `Administrative/Write` |

### Reports

`Reports/Read` opens the catalog. The catalog itself is governed: `getReports` filters by the caller's account features and role, and Reporting re-enforces that at execution time, together with the dataset's own grant (for example `Trips/Export` for the trip reports). See [Reporting](Reporting).

---

## Raising one user above their role

Per-user exceptions belong in policies, not in the role matrix:

1. **System Administration → Policies**: create a policy (for example `TripDeleters`).
2. Attach the resource/action pairs it grants (`Trips` + `Delete`).
3. Assign the policy to the users who need it.

`authorizedActions` returns the union of both paths, so the portal shows the corresponding controls automatically.

> Policies grant; they never restrict. To *remove* an action from a role, edit the role's seed contribution — and since seeding only ever adds rows, also delete the row from `security.resource_action_role` on existing databases.

---

## Implementation

```csharp
[Authorize(Resource = Resources.Transporters, Action = Actions.Write)]
public readonly record struct CreateTransporterCommand(TransporterDto Transporter)
    : IRequest<TransporterVm>;
```

`AuthorizationBehavior` enforces the attribute before the handler runs. The full pipeline order is on [Architecture](Architecture#behavior-pipeline).
