# Architecture

Every TrackHub backend service is built the same way: **Clean Architecture** in four layers, a custom **CQRS mediator** with a fixed behavior pipeline, and a composition root that wires them in a fixed order. Learning one service teaches you all of them.

Related pages: [Inter-Service Communication](Inter-Service-Communication) · [Database](Database) · [Coding Standards](Coding-Standards)

---

## Repository layout

All services, the portal, the shared library, the contract suite and the deployment package live in **one monorepo** ([shernandezp/TrackHub](https://github.com/shernandezp/TrackHub)). The MAUI mobile app is a separate repository (TrackHubMobile).

| Path | Contents |
|---|---|
| `TrackHub.slnx` | Root solution — the whole .NET graph. `dotnet build TrackHub.slnx` from the root builds everything |
| `global.json` | .NET SDK 10 |
| `Directory.Build.props` | `net10.0`, nullable, implicit usings, warnings as errors — for every project |
| `Directory.Packages.props` | Central package versions for every project |
| `TrackHubCommon/` | The shared framework, consumed by `ProjectReference` — see [Common Library](Common-Library) |
| `TrackHub.AuthorityServer/`, `TrackHubSecurity/`, `TrackHub.Manager/`, `TrackHubRouter/`, `TrackHub.Telemetry/`, `TrackHub.Geofencing/`, `TrackHub.TripManagement/`, `TrackHub.Reporting/` | The backend services, each with its own `.slnx` for working on one service alone |
| `TrackHub.Portal/` | React portal — see [Frontend](Frontend) |
| `TrackHub.IntegrationTests/` | Cross-service contract suite — see [Testing Strategy](Testing-Strategy) |
| `TrackHub.Deployment/` | Docker Compose, nginx, scripts — see [Deployment and Operations](Deployment-and-Operations) |

Changing Common and its consumers is one commit; the compiler reports breakage immediately.

---

## Clean Architecture layers

```mermaid
graph LR
    web["Web<br/><i>GraphQL resolvers, REST endpoints,<br/>middleware, Program.cs</i>"]
    app["Application<br/><i>Commands / Queries,<br/>validators, behaviors</i>"]
    domain["Domain<br/><i>Interfaces, models,<br/>records, events</i>"]
    infra["Infrastructure<br/><i>EF Core, external clients,<br/>reader/writer implementations</i>"]

    web --> app
    web --> infra
    app --> domain
    infra --> app
    infra --> domain
```

| Layer | Purpose | Depends on | Never depends on |
|---|---|---|---|
| **Domain** | Interfaces, models, records, enums, resources | `Common.Domain` | Application, Infrastructure, Web |
| **Application** | Use cases (commands/queries), validation, DTO mapping | Domain, `Common.Application` | Infrastructure, Web |
| **Infrastructure** | Data access (EF Core), clients for other services and providers, reader/writer implementations | Domain, Application, `Common.Infrastructure` | Web |
| **Web** | GraphQL resolvers, Minimal APIs, hosted jobs, `Program.cs` | Application, Infrastructure, `Common.Web` | — |

Additional project types:

- **SyncWorker** — the Router's standalone worker process. Every other recurring job runs inside its own service's web host (see the [background job catalog](Deployment-and-Operations#background-jobs)).
- **DBInitializer** — seed data (Manager, Security).
- **ClientSeeder** — OAuth client registration (AuthorityServer).

### Naming

Every assembly and root namespace is `TrackHub.{Service}.{Layer}`. Folder names keep their historical spellings (`TrackHubSecurity`, `TrackHubRouter`, `TrackHubCommon`); the assemblies inside do not. The Router adds `TrackHub.Router.SyncWorker`, the AuthorityServer `TrackHub.AuthorityServer.ClientSeeder`.

Clients of other services are separate Infrastructure projects named for their target: `TrackHub.{Service}.Infrastructure.{TargetService}Api` — for example `TrackHub.Router.Infrastructure.ManagerApi`.

Type naming: `{Feature}{Action}Command` / `{Feature}{Action}Query` (readonly record structs), `{Name}Handler`, `{Name}Validator`, `{Entity}Reader : I{Entity}Reader`, `{Entity}Writer : I{Entity}Writer`, `{Entity}Dto` for input and `{Entity}Vm` for output. GraphQL resolvers are partial `Query` / `Mutation` classes; REST endpoints are `{Feature} : EndpointGroupBase`, mapped at `/api/{GroupClassName}/...`.

---

## CQRS and the mediator

TrackHub uses its **own mediator**, the `Common.Mediator` package (separate repository, [shernandezp/Common.Mediator](https://github.com/shernandezp/Common.Mediator)) — **not MediatR**. The contracts are `IRequest<TResult>` / `IRequest`, `IRequestHandler<,>`, `IPipelineBehavior<,>`, `INotification`, `MediatorDispatcher : ISender, IPublisher`, and `Unit` for void results. Every command and query is a `readonly record struct`.

```csharp
[Authorize(Resource = Resources.Users, Action = Actions.Write)]
public readonly record struct CreateUserCommand(CreateUserDto User) : IRequest<UserVm>;
```

GraphQL resolvers and REST endpoints contain no business logic — they only dispatch through `ISender`.

### Behavior pipeline

`AddApplicationServices(assembly, isGraphQL = true)` registers the pipeline in this order:

```mermaid
graph LR
    r["Request"] --> b1["Logging"] --> b2["Unhandled<br/>exception"] --> b3["Authorization"] --> b4["Account scope"] --> b5["Account status"] --> b6["Feature flag<br/><i>only if used</i>"] --> b7["Rate limiting"] --> b8["Validation"] --> h["Handler"]
```

| Behavior | Purpose |
|---|---|
| `LoggingBehavior` | Logs the request lifecycle at Debug. Resolves the caller's display name only when Debug is enabled and only for user principals. |
| `UnhandledExceptionBehavior` | Logs unhandled exceptions and rethrows. |
| `AuthorizationBehavior` | Enforces `[Authorize(Resource, Action, PrincipalTypes)]`. See [Security and Identity](Security-and-Identity#authorization-decisions). |
| `AccountScopeBehavior` | Fail-closed tenant isolation — see [below](#tenant-scoping-fail-closed). |
| `AccountStatusBehavior` | Rejects work on a suspended, cancelled or archived account with `ACCOUNT_SUSPENDED`. Opt-out per request with `[AllowSuspendedAccount]`. Skipped when no account resolves. |
| `FeatureFlagBehavior` | Enforces `[RequireFeature(FeatureKeys.X)]` against the resolved account. Registered only when the Application assembly uses the attribute. |
| `RateLimitingBehavior` | Token bucket via `[RateLimiting(PermitLimit, WindowSeconds)]`. |
| `GraphQLValidationBehavior` / `ValidationBehavior` | FluentValidation. The GraphQL variant for GraphQL hosts; `isGraphQL: false` selects the REST variant (Reporting). |

`AddBasicApplicationServices` registers only exception handling and validation, for hosts that need no authorization (the AuthorityServer).

**The status and feature gates have no fail-open fallback.** A hosted `PipelineDependencyCheck` stops the host at startup if `IAccountOperationalStatusService` — or, when `[RequireFeature]` is used, `IFeatureFlagService` — is not registered.

> **Handler idiom caution.** Never write `new Guid(user.Id)` or `Guid.Parse(user.Id)`. Service-client tokens carry the client id as their subject, which is not a GUID, and the resulting `FormatException` surfaces as a masked *"Unexpected Execution Error"*. Use `Guid.TryParse(user.Id, out var id) ? id : throw new UnauthorizedAccessException()`.

---

## Tenant scoping (fail-closed)

`AccountScopeBehavior` runs immediately after authorization and is **fail-closed**: a request that resolves no `AccountId` is denied unless the caller carries an account scope or the request type declares why it needs none. `[Authorize]` answers *"may this caller do this?"* and says nothing about *which* tenant was named — that is this behavior's job, and it is never hand-rolled in handlers.

Every request falls into exactly one category:

| Category | Marker | Meaning |
|---|---|---|
| **Account-bearing** | *(none)* | An `AccountId` is within the resolver's reach. The behavior enforces it equals the principal's account. |
| **Caller-scoped** | *(none)* | The account is derived from `IUser` / `ICurrentPrincipal`. Passes only when the principal actually has an account; a global service identity is denied. |
| **Handler-enforced** | `[AccountScopeEnforcedInHandler]` | Keyed/by-id requests whose ownership is enforced by the reader or writer they delegate to. Documentation and coverage only — it does **not** admit account-less principals. |
| **Platform-owned** | `[PlatformScoped("justification")]` | Data with no tenant dimension: the RBAC catalog, the toll catalog, platform status and announcements, geocoding-provider and transporter-type registries, the report catalog, login/token primitives. |
| **Deliberate cross-tenant** | `[AllowCrossAccount("justification")]` | The only opt-out, reserved for audited cross-tenant surfaces (global service identities, Administrator consoles). |

### Rules that are easy to get wrong

- **Never put `[AllowCrossAccount]` on a request an ordinary user can reach.** The attribute is per *request type*, so it hands cross-tenant reach to every caller of that type. Thread the caller's account through, or split a `…Master` service twin.
- **`[PlatformScoped]`'s justification is a positive claim** naming the platform owner. *"I could not find the account"* never qualifies.
- **The guard also sees a nested `AccountId`.** `RequestAccountResolver` searches the request root first, then recurses breadth-first at most two levels into members whose types are declared in a `TrackHub*` or `Common.*` assembly — **never into a collection**, because a batch names zero or many accounts. A root-level `AccountId` wins. New account-scoped requests should carry a **top-level** `AccountId`.
- Handler unit tests do not run the pipeline. `Common.Application.Tests` (`AccountScopeBehaviorTests`) proves the behavior; each service's `AccountScopeCoverageTests` proves every keyed request type declares its scope.

`grep -r AllowCrossAccount` is the complete inventory of deliberate cross-tenant surfaces, and every entry is a review item.

---

## Data access

Reader/Writer separation: interfaces in `Domain/Interfaces`, implementations in `Infrastructure/{DbContext}/`, registered **Scoped**.

`ApplicationDbContext : IApplicationDbContext` (a `partial` class) is configured with:

- `NoTracking` by default, `SplitQuery`
- `AuditableEntityInterceptor` (created/modified columns) and `DispatchDomainEventsInterceptor` (domain events published *after* successful persistence)
- NetTopologySuite for spatial data (Geofencing, TripManagement)
- `IEntityTypeConfiguration<T>` classes discovered via `ApplyConfigurationsFromAssembly`
- `configurationBuilder.UseUtcTimestamps()` in `ConfigureConventions`

Mapping between entities and DTO/VM records is **manual**, via static extension methods. There is no AutoMapper.

New by-id readers and writers extend the service's `AccountScopedDataAccess` base and call `RequireAccountAccess` / `RequireAccountWriteAccess` on the loaded row's owning account — never an inline ad-hoc `if`.

### Persistence gotchas

- **`NoTracking` by default has two failure modes.** A row fetched for mutation must be `Attach`ed or its changes are silently discarded at `SaveChangesAsync`; and `Attach` on a row the request already attached **throws** on the second write — use `AsTracking()` for rows a request writes more than once. EF InMemory defaults to `TrackAll`, so unit tests catch neither unless the fixture sets `NoTracking`.
- **PostgreSQL `json` columns have no equality operator.** `transporter_position.attributes` is `json`, so `Distinct()`, `GroupBy()` or set operations over an entity or projection that includes it fail with error `42883`. De-duplicate with `EXISTS` or key-based predicates.
- **Never apply `OrderBy`/`ThenBy` after projecting into a DTO or VM record struct.** Npgsql cannot translate an ordering keyed on a constructor-built record member. Order on **entity** columns inside the query. EF InMemory evaluates it client-side and the unit tests pass.

---

## Composition root

`Program.cs` follows the same shape in every service:

```
AddTrackHubSerilog / AddTrackHubDataProtection
  → AddApplicationServices
  → AddApplicationDbContext
  → AddInfrastructureServices
  → AddApp{Target}Context         (one per downstream service client)
  → AddWebServices
  → AddScheduledJob<…>            (hosted jobs, where the service has any)
  → AddHealthChecks
  → AddTrackHubGraphQLServer<Query, Mutation>(builder.Environment.IsDevelopment())
```

Each Infrastructure DI also calls `services.AddDiscoveredModules(assembly, configuration)`, which registers every `IServiceModule` implementation found in that assembly — the seam for adding a feature module without touching the composition root.

The GraphQL server chain lives **once**, in `Common.Web`:

```csharp
AddGraphQLServer()
    .AddAuthorization()
    .AddMaxExecutionDepthRule(15)
    .AddErrorFilter<TrackHubGraphQLErrorFilter>()
    .ModifyRequestOptions(opt => opt.IncludeExceptionDetails = isDevelopment)
    .DisableIntrospection(disable: !isDevelopment)
    .AddQueryType<TQuery>()
    .AddMutationType<TMutation>()
```

Per-service additions chain onto the returned builder — the Router appends `GeocodingErrorFilter`, `OperatorSyncErrorFilter` and `ProviderCapabilityErrorFilter`. The six GraphQL services (Security, Manager, Router, Telemetry, Geofencing, TripManagement) use it; Reporting is REST-only.

### Middleware order

```
UseForwardedHeaders (TrustedProxies)
  → UseExceptionHandler
  → UseHeaderPropagation
  → UseCors("AllowFrontend")
  → UseHsts                    (outside Development)
  → UseHealthChecks("/health")
  → UseHttpsRedirection
  → UseAuthentication
  → UseAuthorization
  → UseRateLimiter / UseOutputCache   (where anonymous endpoints exist)
  → MapEndpoints(assembly)  +  MapGraphQL().RequireAuthorization()
```

Two details are load-bearing:

- **`UseAuthentication` and `UseAuthorization` are explicit in every service.** Never rely on `WebApplication`'s auto-insertion.
- **`UseCors` runs before `UseHealthChecks`.** The public [status page](Frontend#status-page) probes each service's `/health` cross-origin with no token; inverting the two makes that service's tile permanently unreadable.

---

## Exception handling

`CustomExceptionHandler : IExceptionHandler` (REST) and `TrackHubGraphQLErrorFilter` (GraphQL) map the same typed exceptions:

| Exception | HTTP | GraphQL code |
|---|---|---|
| `ValidationException` | 400 | the exception's code |
| `UnauthorizedAccessException` | 401 | `UNAUTHORIZED` |
| `ForbiddenAccessException` | 403 | `FORBIDDEN` (with `requiredResource` / `requiredAction` extensions) |
| `FeatureDisabledException` | 403 | `FEATURE_DISABLED` |
| `AccountSuspendedException` | 403 | `ACCOUNT_SUSPENDED` |
| `NotFoundException` | 404 | `NOT_FOUND` |
| `ConflictException`, unique-index violation | 409 | `CONFLICT` (or the exception's specific code) |
| `DbUpdateConcurrencyException` | 409 | `CONCURRENT_UPDATE` |
| `TooManyRequestsException` | 429 | `TOO_MANY_REQUESTS` |
| `ProviderCapabilityNotSupportedException` *(Router)* | — | `PROVIDER_CAPABILITY_NOT_SUPPORTED` (with `protocol` / `capability` extensions) |
| anything else | 500 | masked |

Never throw a raw `Exception`. Use the typed exceptions so callers get an actionable code.

> **Debugging a masked error.** Outside Development, unhandled exceptions surface as *"Unexpected Execution Error"*. Check the producing service's log, or run the binary with `ASPNETCORE_ENVIRONMENT=Development` on a spare port to unmask it.

---

## Cross-cutting attributes

| Attribute | Enforced by |
|---|---|
| `[Authorize(Resource, Action[, PrincipalTypes])]` | `AuthorizationBehavior` |
| `[AllowCrossAccount("why")]` / `[PlatformScoped("why")]` / `[AccountScopeEnforcedInHandler]` | `AccountScopeBehavior` |
| `[AllowSuspendedAccount]` | `AccountStatusBehavior` |
| `[RequireFeature(FeatureKeys.X)]` | `FeatureFlagBehavior` |
| `[RateLimiting(PermitLimit, WindowSeconds)]` | `RateLimitingBehavior` |
| `AbstractValidator<T>` | validation behavior |
| `BaseAuditableEntity` | `AuditableEntityInterceptor` |
| `entity.AddDomainEvent(...)` | `DispatchDomainEventsInterceptor` |

There is no response-caching attribute in the pipeline.
