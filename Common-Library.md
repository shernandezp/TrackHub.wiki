# Common Library

`TrackHubCommon` is the shared foundation every backend service builds on. It lives in the monorepo and is consumed by **`ProjectReference`** (`$(RepoRoot)TrackHubCommon/src/Common.X/Common.X.csproj`) — services always compile against the source beside them, so a change to Common and its consumers is one commit and breakage is a compile error. There is no version to bump and no package feed to refresh. Each project still declares a `PackageId` (`TrackHubCommon.*`), so `dotnet pack` can produce packages for code outside the repository.

| Project | Contents |
|---|---|
| `Common.Domain` | Constant catalogs, enums, cryptography, localization, time-zone helpers, entity and domain-event primitives |
| `Common.Application` | Pipeline behaviors and attributes, exceptions, paging, background-job and module abstractions, the coverage testing helper |
| `Common.Infrastructure` | JWT authentication, the GraphQL client factory, `IdentityService`, EF interceptors and conventions, feature-flag and account-status readers, Serilog sink, data protection |
| `Common.Web` | GraphQL server registration, error filter, exception handler, endpoint groups, CORS, trusted proxies, scheduled-job host |
| `Common.Pdf` | SkiaSharp-based PDF document builder used by Reporting |

The mediator itself is the separate `Common.Mediator` NuGet package ([shernandezp/Common.Mediator](https://github.com/shernandezp/Common.Mediator)). MediatR is not used.

Related pages: [Architecture](Architecture) · [Inter-Service Communication](Inter-Service-Communication)

---

## Domain

| Area | What it provides |
|---|---|
| **Constants** | `Resources`, `Actions`, `Roles`, `Policies`, `Clients`, `FeatureKeys`, `BackgroundJobKeys`, `Reports`, `ReportGrants`, `StaffTypes` and the staff-capability catalogs, `SchemaMetadata`, `TableMetadata`, `ColumnMetadata`, `ViewMetadata`, `GroupMetadata` |
| **Enums** | `ProtocolType`, `AccountStatus`, `GeofenceType`, `PointOfInterestType`, `GeocodingProviderType` and the other cross-service enums |
| **Cryptography** | BCrypt for user and staff passwords |
| **Localization** | `ResourceLocalizer` — `GetString(key)` against the request culture, `GetString(key, locale)` for background or per-recipient rendering, `NormalizeLanguage("es-CO") → "es"` |
| **Time** | `AccountTimeZone` (IANA id handling) |
| **Json** | UTC `DateTimeOffset` converters |
| **Entities** | `BaseEvent`, `BaseAuditableEntity`, `AddDomainEvent()` |

> **The constant catalogs are the contract.** Resource, action, feature-key, schema and table names are never string literals at a call site — a typo becomes a silent authorization or mapping failure.

The registries are `static partial class`es, so a module adds its members in a separate partial file instead of editing the core one.

---

## Application

### Behaviors

`AddApplicationServices(assembly, isGraphQL)` registers the full pipeline; `AddBasicApplicationServices` registers only exception handling and validation. Order and semantics are on [Architecture](Architecture#behavior-pipeline).

| Behavior | Role |
|---|---|
| `LoggingBehavior` | Request lifecycle at Debug |
| `UnhandledExceptionBehavior` | Catch-all logging |
| `AuthorizationBehavior` | `[Authorize]` through `IIdentityService` |
| `AccountScopeBehavior` | Fail-closed tenant isolation |
| `AccountStatusBehavior` | Blocks non-operational accounts (`[AllowSuspendedAccount]` opts out) |
| `FeatureFlagBehavior` | `[RequireFeature]`, registered only when the assembly uses it |
| `RateLimitingBehavior` | `[RateLimiting]` token bucket |
| `GraphQLValidationBehavior` / `ValidationBehavior` | FluentValidation |

### Other abstractions

- `IServiceModule` + `AddDiscoveredModules(assembly, configuration)` — self-registering feature modules.
- `IScheduledJob` — the contract behind every hosted recurring job; `Common.Web`'s `AddScheduledJob<T>()` hosts it.
- `PageRequest.Clamp` and `LookupLimits` — the pagination and lookup ceilings (see [Database](Database#pagination)).

### Testing helper

`Common.Application.Testing.AccountScopeCoverage` backs the `AccountScopeCoverageTests` in every service's `Application.UnitTests`. It fails the build when a request carrying an entity key (other than a required `AccountId`) declares neither `[AccountScopeEnforcedInHandler]`, `[PlatformScoped]` nor `[AllowCrossAccount]`.

> The gate only sees **wire keys**. Keyless service-called surfaces are invisible to it and must be checked by enumerating the consumers' GraphQL documents. See [Inter-Service Communication](Inter-Service-Communication#batched-cross-service-reads).

---

## Infrastructure

| Component | Role |
|---|---|
| `AddInfrastructureServices` | JWT bearer validation against the AuthorityServer, interceptors, `TimeProvider`, and (for GraphQL-client hosts) the Identity client, client-credentials token provider, `IGraphQLClientFactory`, `IIdentityService`, account time-zone resolver |
| `AuditableEntityInterceptor` | Maintains created/modified columns |
| `DispatchDomainEventsInterceptor` | Publishes domain events **after** successful persistence |
| `UseUtcTimestamps()` | EF convention that keeps every timestamp `timestamp with time zone` |
| `AddGraphQLClient` / `AddGraphQLServiceClient` | The single registration path for every inter-service client — timeouts, header propagation, resilience |
| `IdentityService` | Permission checks against Security, with the 30 s decision cache |
| `DbFeatureFlagService` / `ManagerFeatureFlagService` | `IFeatureFlagService` over a mapped `app.account_features` projection, or over Manager's GraphQL API (Manager registers its own) |
| `ManagerAccountOperationalStatusReader` | Account status over Manager's GraphQL API, wrapped by `CachedAccountOperationalStatusService` (Common.Application) for services without a local projection |
| `AddTrackHubSerilog` | Shared Serilog configuration and the PostgreSQL `logs` sink |
| `AddTrackHubDataProtection` | Data-protection key ring in PostgreSQL, protected with the OpenIddict certificate |

---

## Web

`AddTrackHubGraphQLServer<TQuery, TMutation>(isDevelopment)` is the **single** definition of the GraphQL server configuration; per-service extras chain onto the returned builder. `TrackHubGraphQLErrorFilter` and `CustomExceptionHandler` map the typed exceptions onto stable codes — see [Architecture](Architecture#exception-handling). `EndpointGroupBase` + `MapEndpoints(assembly)` map REST groups at `/api/{GroupName}`.

---

## Gotchas

- **`Common.Domain.Enums` must not be added to Manager's Infrastructure `GlobalUsings`** — its `TransporterType` collides with the infrastructure entity of the same name. Import it per file there.
- **There is no fail-open default for the account-status or feature-flag service.** A host whose pipeline enforces them must register the real implementation, or `PipelineDependencyCheck` stops it at startup.
- **Adding a resource constant is not enough to authorize it.** It also needs a Security seed contribution and a role or service-client grant — see [Security and Identity](Security-and-Identity#seeding-rules-that-bite).
