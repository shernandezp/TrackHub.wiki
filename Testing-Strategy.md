# Testing Strategy

TrackHub tests in layers, each with a different cost and a different guarantee. Knowing which layer catches which class of bug is the point — several defects have shipped past a fully green suite because they belonged to a layer that was not running.

Related pages: [Inter-Service Communication](Inter-Service-Communication) · [Coding Standards](Coding-Standards)

---

## The layers

| Layer | Location | Guarantees | Needs |
|---|---|---|---|
| **Unit tests** | Each service's `tests/` (`Application`, `Infrastructure`, `Web` `.UnitTests`; NUnit + Moq, EF InMemory); `TrackHubCommon/tests` (xUnit v3) | Handler, reader/writer and behavior logic | Nothing |
| **Contract tests** | `TrackHub.IntegrationTests/` | Every inter-service GraphQL call validates against the producer's **real** schema, and critical flows round-trip through **real** resolvers | Nothing — no database, no running services |
| **Portal tests** | `TrackHub.Portal` (Vitest) | Component, hook and utility behavior | Nothing |
| **Portal e2e** | `TrackHub.Portal/e2e` (Playwright) | The real portal in a real browser against the real deployed stack: OAuth sign-in, every screen's primary action, persistence across reload | A running stack (see `TrackHub.Deployment/LOCAL-DOCKER.md`) |
| **Smoke tests** | Kept outside the repository | Deployed services: health, tokens, authorization, real database | A running stack |

```bash
dotnet test TrackHub.slnx                 # everything .NET, including the contract suite
dotnet test TrackHub.IntegrationTests     # contract suite only — run after ANY GraphQL surface or client change
```

CI (`.github/workflows/ci.yml`) builds `TrackHub.slnx`, runs the tests of every changed service plus its dependents (a Common change runs all of them), the contract suite, and the portal's `typecheck`, `test` and `build`.

---

## Contract tests

Consumer → producer pairs covered:

Router → Manager · Router → Telemetry · Router → Geofencing · Router → TripManagement · Reporting → Manager · Reporting → Telemetry · Reporting → Router · Reporting → Geofencing · Reporting → TripManagement · Manager → Security · Manager → Router · Security → Manager · Geofencing → Manager · TripManagement → Manager · TripManagement → Telemetry — plus cross-cutting suites for account status, the Common identity client, documents and the error-code mapping.

### Layer A — contract validation

Every GraphQL document a consumer ships — **the exact `internal const` production sends**, exposed via `[assembly: InternalsVisibleTo]` — is validated against the producer's real, in-process-built schema. A renamed or removed field, argument or input property fails the matching test with a message naming the call.

### Layer B — round-trip execution

For critical and complex flows, the consumer's real reader or writer executes against the producer's real resolvers over an in-process `IGraphQLClient`; only the mediator (`ISender`) behind the resolvers is faked. This catches serialization drift — enum, UUID and timestamp coercion, casing, field-to-property mapping.

> **Enum values travel in GraphQL variables and are invisible to Layer A.** Every enum-typed literal a client sends **must** have a Layer B case asserting it coerces into the producer's enum.

### Layout

| Project | Purpose |
|---|---|
| `src/TrackHub.ServiceContracts.Harness` | `InProcessGraphQLClient`, the client factory, and the producer schema/executor builder that reuses the production `AddTrackHubGraphQLServer` configuration |
| `tests/TrackHub.ServiceContracts.Tests` | `ContractTests/` (Layer A), `RoundTripTests/` (Layer B), `Harness/` |

The projects reference the services by `ProjectReference` within the monorepo. The `SchemaSdlExport` test writes each producer's SDL to `TrackHub.Portal/schemas/<service>.graphql`, which the portal's `npm run codegen` validates every frontend operation against. See [Frontend](Frontend#schema-contract-and-codegen).

---

## What EF InMemory will not catch

| Divergence | Consequence |
|---|---|
| InMemory defaults to `TrackAll`; every `ApplicationDbContext` is `NoTracking` | An untracked mutation is silently discarded at `SaveChangesAsync`, and a second `Attach` of the same row **throws** — both invisible under `TrackAll`. Writer fixtures must set `UseQueryTrackingBehavior(NoTracking)` and call `ChangeTracker.Clear()` after seeding. |
| No `json` column semantics | `Distinct()` / `GroupBy()` over `transporter_position.attributes` fails on PostgreSQL with `42883`. |
| Un-translatable LINQ is evaluated client-side | `OrderBy` over a projected record member, or `GroupBy(...).Select(g => g.First())`, throws only against Npgsql. |

### The cheap guard

Run the reader against the **real Npgsql provider pointed at an unreachable host** (for example Manager's `WorkforceQueryTranslationTests`). Translation happens before the connection is attempted, so a translation failure is distinguishable from a connection failure — and no database is required.

---

## The seam between layers

Handler fixtures mock the writers; writer fixtures call the writers directly. **Nothing joins the two**, and that seam is where the worst defects live — an automatic path that throws on its second write in one request, swallowed by its caller, behind a green suite. Two cheap shapes close it:

- **An end-to-end fixture** wiring the real service to the real writers on one context configured exactly as the composition root registers it (TripManagement's `ZeroTouchEndToEndTests`).
- **A multi-write fixture** with one case per real call sequence (`MultiWriteRequestTests`), plus a persistence fixture that writes and re-reads with `AsNoTracking` for every writer mutation (`WriterPersistenceTests`).

State a unit test constructs by hand — applied migrations, real data, shared seed rows — is still only proven by a run against the deployed stack. **For anything the position feed drives, the deployed run is the evidence; the unit suite is the design check.**

---

## What handler unit tests do not cover

Handler unit tests call the handler directly, so **no behavior runs**: `[Authorize]`, tenant scope, account status, feature flags, rate limiting and validators are all inert. `Common.Application.Tests` (`AccountScopeBehaviorTests` and the other behavior tests) proves the behaviors; the per-service `AccountScopeCoverageTests` proves every keyed request is classified, not that the classification is correct.

---

## Rules

- **Never re-type a GraphQL query string in a test.** Reference the production `internal const`.
- **Mutation-test every guard.** A green suite is not evidence a guard works — break the guard deliberately and confirm the test goes red. Never write an assertion that states the buggy behaviour.
- **Every new inter-service call gets a Layer A test**; complex or critical ones get a Layer B round-trip.
- **Provider mappers carry a value-correctness unit test.** Speed, odometer and position feed every downstream report.
- **Assert round-trip properties, not literals**, for anything timezone-dependent — dev boxes and CI run under `TZ=UTC`, which hides a missing offset shift.
- **A test fixture mirrors the production registration** — tracking behaviour, provider, interceptors.
- **Suites that share a deployed stack must be repeatable**: cleanup in a `finally`, setup that clears what a crashed run left behind, and cleanup that can actually succeed.
- **A skip is an answer; a silent pass is not.** Skip with a reason naming the missing entitlement, seed row or setting. In the Playwright suite a portal defect must fail the run — never `test.fail()` / `test.fixme()` a known defect.

---

## The gates

| Scope | Command |
|---|---|
| The .NET graph | `dotnet build TrackHub.slnx && dotnet test TrackHub.slnx` |
| One service | `dotnet test` on its `.slnx` |
| Any GraphQL surface change | `dotnet test TrackHub.IntegrationTests`, then `npm run codegen` in the portal |
| The portal | `npm run typecheck && npm test && npm run build` |
| Help content | `npm run help:check` (also runs on `predev` / `prebuild`) |
| A deployed environment | `npm run e2e` in `TrackHub.Portal` against the running stack |
