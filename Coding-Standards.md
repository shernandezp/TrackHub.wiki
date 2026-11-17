# Coding Standards

The rules a change must satisfy to be mergeable. [Architecture](Architecture) explains *why* these patterns exist; this page is the checklist.

---

## Dependency rules

Clean Architecture direction: `Domain ← Application ← Infrastructure ← Web`.

| | |
|---|---|
| **Allowed** | Web → {Infrastructure, Application, Domain}; Infrastructure → {Application, Domain}; Application → Domain; any layer → `Common.*` of the same or lower tier |
| **Forbidden** | Domain → {Application, Infrastructure, Web}; Application → {Infrastructure, Web}; Infrastructure → Web |

Package versions live only in the root `Directory.Packages.props`; project files carry `PackageReference` without a version. `TrackHubCommon` is referenced by `ProjectReference`, never as a package.

---

## Forbidden patterns

- `DbContext` usage in the Web layer.
- Direct HTTP calls without `IGraphQLClientFactory` or a registered named `HttpClient`.
- **MediatR** (the project uses `Common.Mediator`) or **AutoMapper** (manual mapping only).
- Non-async database operations, or a dropped `CancellationToken`.
- Throwing a raw `Exception` — use the typed exceptions (`NotFoundException`, `ForbiddenAccessException`, `ValidationException`, `ConflictException`, `TooManyRequestsException`, …).
- Service locator; static state outside DI; hard-coded connection strings or URLs.
- Exposing domain entities directly in API responses — use records and DTOs.
- Business logic in GraphQL resolvers or endpoints — they only dispatch via `ISender`.
- **`new Guid(user.Id)` / `Guid.Parse(user.Id)`** — service-client tokens carry a non-GUID subject. Use `Guid.TryParse` and throw `UnauthorizedAccessException`.
- **`OrderBy` / `ThenBy` after projecting into a DTO or VM record struct** — order on entity columns inside the query.
- **`Distinct()` / `GroupBy()` / set operations over a projection containing a `json` column** (`transporter_position.attributes`).
- `[AllowCrossAccount]` on a request an ordinary user can reach.
- Re-typing a GraphQL query string in a test — reference the production `internal const`.
- `System.DateTime` anywhere in `src` or tests — use `DateTimeOffset.UtcNow` or `TimeProvider`.
- Localized strings in the database or hard-coded in backend code — `.resx` only.
- New `.js` / `.jsx` files under `TrackHub.Portal/src` — an ESLint guard errors on them.

---

## Required patterns

- Commands and queries as `readonly record struct : IRequest<TResult>` with `[Authorize(Resource, Action[, PrincipalTypes])]`; handlers implement `IRequestHandler<,>`; validation via FluentValidation validators.
- Every keyed request declares its tenant scope (`[AccountScopeEnforcedInHandler]`, `[PlatformScoped]` or `[AllowCrossAccount]`) or carries a top-level `AccountId` — the `AccountScopeCoverageTests` gate enforces it.
- Reader/Writer separation — `I{Entity}Reader` / `I{Entity}Writer` in `Domain/Interfaces`, implementations in `Infrastructure/{DbContext}`, registered **Scoped**.
- By-id readers and writers extend the service's `AccountScopedDataAccess` and call `RequireAccountAccess` / `RequireAccountWriteAccess` on the loaded row's owning account.
- Rows a request writes more than once are loaded `AsTracking()`; rows fetched under the default `NoTracking` are attached before mutation.
- EF configuration via `IEntityTypeConfiguration<T>`; `BaseAuditableEntity` for audited entities; domain events via `BaseEvent` + `AddDomainEvent()`.
- DI registration through a `DependencyInjection.cs` extension per layer; feature modules may self-register through `IServiceModule`.
- A service using `[RequireFeature]` registers an `IFeatureFlagService`; every service using the full pipeline registers an `IAccountOperationalStatusService` (startup fails otherwise).
- GraphQL server registration via `AddTrackHubGraphQLServer<Query, Mutation>(...)`; REST endpoints via `EndpointGroupBase`.
- Inter-service clients registered through `AddGraphQLClient` / `AddGraphQLServiceClient`; query documents as `internal const string` fields with `[assembly: InternalsVisibleTo("TrackHub.ServiceContracts.Tests")]`.
- A writer whose target grant no portal role holds uses the service identity (`asService: true`) — and the identity's grant is seeded in a Security `IRbacSeedContribution`.
- Paged queries return `…PageVm { Items, TotalCount }`, take `int? Skip` / `int? Take`, clamp through `PageRequest.Clamp` (default 50, max 500), and order by a human column **then** the primary key.
- Lookup endpoints fetch through `LookupLimits.FetchSize` and validate with `LookupLimits.EnsureWithinCeiling`.
- Delete mutations return the deleted entity's identifier, not a boolean.
- Index names that would exceed PostgreSQL's 63-character limit get an explicit `.HasDatabaseName(...)`.
- Provider mappers convert to the canonical position units (speed km/h, decimal degrees, UTC `DateTimeOffset`) and carry a value-correctness unit test.

---

## Naming

- Assemblies and root namespaces: `TrackHub.{Service}.{Layer}` (folder names keep their historical spellings). Consumer clients: `TrackHub.{Service}.Infrastructure.{Target}Api`.
- `{Feature}{Action}Command|Query`, `{Name}Handler`, `{Name}Validator`, `{Entity}Reader|Writer`, `{Entity}Dto` (input) / `{Entity}Vm` (output), `ApplicationDbContext : IApplicationDbContext`, endpoints `{Feature} : EndpointGroupBase`.
- Client-credentials counterparts of propagating clients end in `SystemReader` / `SystemWriter`.
- The telemetry attribute field is `hourmeter` everywhere; provider-specific spellings are remapped only at the provider model.
- Resource, action, feature-key, schema and table names come from `Common.Domain.Constants`.

---

## File organization

```
Application/{Feature}/Commands|Queries/{Name}.cs
Infrastructure/{DbContext}/Readers|Writers/{Entity}Reader|Writer.cs
Infrastructure/{DbContext}/Configurations/{Entity}Configuration.cs
Domain/Interfaces|Models|Records/...
Web/GraphQL/Query|Mutation/{Feature}.cs
Web/Endpoints/{Feature}.cs
{Layer}/DependencyInjection.cs
```

**One public class per file.** Sanctioned exceptions: the CQRS feature file (a command plus its handler and validator), and grouped DTO/VM contract files holding several related records.

---

## New feature checklist — backend

1. Domain interfaces and records; EF entity + configuration + `DbSet` + migration (`dotnet ef migrations add`) in the owning service.
2. Reader and writer implementations, registered Scoped, extending `AccountScopedDataAccess` where by-id.
3. Command and query record structs with `[Authorize]`, tenant-scope declaration, handlers, validators.
4. GraphQL resolver methods (partial `Query` / `Mutation`) or an `EndpointGroupBase` for REST.
5. New resource or action pair: add the constant in `Common.Domain.Constants` and an `IRbacSeedContribution` (resource, custom-action resource, role grants, service-client grants) in Security's DBInitializer.
6. New or changed inter-service call: `internal const` document, contract test (Layer A, plus Layer B for anything enum-bearing or critical), service-identity grant if it runs as a service.
7. New report: an `IReport` (with its dataset) in Reporting **and** a catalog row — code, category, required feature, manager-only flag, PDF support, filter definitions — in a Manager `IReportCatalogContribution`, plus portal `reportList` / `reportDescriptions` i18n keys.
8. `dotnet build TrackHub.slnx`, the service's tests, and `dotnet test TrackHub.IntegrationTests`.

## New feature checklist — frontend

1. TypeScript (`strict`) only.
2. Data access is layered — components never call the network directly:
   `src/api/<backend>/<domain>Operations.ts` (documents via the generated `graphql()` tag, values as **variables only**) → `src/api/<backend>/<domain>.ts` (typed functions that throw `ApiError`) → `src/queries/<domain>.ts` (TanStack Query hooks owning cache keys and invalidation). REST goes through `src/api/core/restClient.ts`; endpoint URLs live **only** in `src/api/core/endpoints.ts`.
3. After a backend GraphQL change: run the contract tests (which re-export the SDLs), then `npm run codegen`. `npm run typecheck && npm test && npm run build` is the gate.
4. i18n keys are compile-checked — add them to **both** `src/locales/en.json` and `src/locales/es.json`.
5. Escape everything interpolated into a map popup with `escapeHtml` (`src/utils/htmlUtils.ts`) — Leaflet popups and the Google InfoWindow assign via `innerHTML`.
6. `datetime-local` ⇄ UTC goes through `toDateTimeLocalInput` / `fromDateTimeLocalInput` (`src/utils/dateUtils.ts`). Assert the round-trip property, never a literal.
7. Argon components and controls export **real** prop types — use them directly. No local prop-slice interfaces or `as unknown as` casts at call sites; widen the control's exported type instead. Theme extensions live in `src/types/mui-theme.d.ts`.
8. Gate destructive controls with `usePermissions().can(resource, action)`; hide feature-gated widgets with `useFeatures().isFeatureEnabled` instead of calling and catching `FEATURE_DISABLED`.
9. A new or renamed screen updates the help topic's `screens:` frontmatter — `build-help.mjs` validates the mapping in both directions.

---

## Dependency versions

- **Prefer latest.** A newly introduced component is never pinned back; scope or disable a lagging tool instead.
- Bump the shared stack in `Directory.Packages.props` once — every project follows. Current versions are on [Technology](Technology#versions).
