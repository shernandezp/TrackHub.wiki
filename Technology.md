# Technology

TrackHub is built on **.NET 10** and **React 19 + TypeScript**. Backend services expose **GraphQL** (via [HotChocolate](https://chillicream.com/docs/hotchocolate)), with **REST Minimal APIs** where file transfer or anonymous access is required. Authentication is OAuth 2.0 / OpenID Connect via [OpenIddict](https://documentation.openiddict.com/).

Related pages: [Architecture](Architecture) · [Security and Identity](Security-and-Identity) · [Frontend](Frontend)

---

## Versions

Backend package versions are pinned once, in the monorepo's `Directory.Packages.props`; the SDK in `global.json`; portal versions in `TrackHub.Portal/package.json`.

| Area | Component | Version |
|---|---|---|
| Runtime | .NET SDK / ASP.NET Core / EF Core | **10** (EF Core and ASP.NET Core packages 10.0.15) |
| API | HotChocolate | 16.7 |
| Identity | OpenIddict | 7.9 |
| Data | Npgsql EF Core provider (+ NetTopologySuite) | 10.0 |
| Data | PostgreSQL + PostGIS | 14+ |
| Validation | FluentValidation | 12.2 |
| Resilience | Microsoft.Extensions.Http.Resilience | 10.11 |
| Logging | Serilog (PostgreSQL sink) | 10 |
| Reporting | ClosedXML (Excel), SkiaSharp (PDF, through `Common.Pdf`) | 0.105 / 4.156 |
| Notifications | MailKit (SMTP) | 5.0 |
| Document storage | AWS S3 / Azure Blob SDKs, or the local file system | — |
| Tests | NUnit 5 (services, contract suite), xUnit v3 (Common), Moq, FluentAssertions | — |
| Portal | React / TypeScript | 19.3 / 7 |
| Portal | Vite / Vitest | 8 / 5 |
| Portal | MUI / React Router / TanStack Query / i18next | 9 / 8 / 5 / 27 |
| Portal | Leaflet + react-leaflet, Google Maps (`@react-google-maps/api`) | 1.9 / 5 |
| Portal | graphql-codegen (client preset) / Playwright | 8 / 1.65 |

The project convention is **prefer latest**: a newly introduced component is never pinned back. If a tool lags — `typescript-eslint` does not yet support TypeScript 7 and is installed but disabled — scope or disable that tool rather than downgrading the stack.

---

## Authentication

Public clients use the **Authorization Code Flow with PKCE**, so no client secret is stored in the browser or on the device.

```mermaid
sequenceDiagram
    participant User as User (Browser)
    participant App as TrackHub Web<br/>(React)
    participant Auth as AuthorityServer<br/>(OpenIddict)
    participant API as Backend Services

    Note over App: Generate code_verifier<br/>code_challenge = SHA256(code_verifier)

    App->>Auth: GET /Identity/authorize<br/>response_type=code, client_id=web_client<br/>code_challenge, code_challenge_method=S256<br/>scope=web_scope, redirect_uri

    Auth->>User: Login page
    User->>Auth: Email + password

    Auth-->>App: 302 → /authentication/callback?code=AUTH_CODE

    App->>Auth: POST /Identity/token<br/>grant_type=authorization_code<br/>code, code_verifier, redirect_uri

    Auth-->>App: { access_token, refresh_token, expires_in }

    App->>API: GraphQL request<br/>Authorization: Bearer {access_token}
    Note over API: Validate JWT signature,<br/>issuer and audience

    App->>Auth: POST /Identity/token<br/>grant_type=refresh_token
    Auth-->>App: { new access_token, new refresh_token }
```

### OAuth clients

Seeded by the AuthorityServer `ClientSeeder` from `clients.json` (and `clients.*.json` overlays).

| Client | Type | Grants | Scope | Usage |
|--------|------|--------|-------|-------|
| `web_client` | Public | authorization_code, refresh_token | `web_scope` | React portal |
| `mobile_client` | Public | authorization_code, refresh_token, password | `mobile_scope` | TrackHubMobile app |
| `staff_mobile_client` | Public | authorization_code, refresh_token | `staff_mobile_scope` | Staff (operational personnel) mobile client |
| `postman_client` | Public | authorization_code, refresh_token | `web_scope` | API exploration — development overlay only |
| `router_client` | Confidential | client_credentials | `service_scope` | Router |
| `syncworker_client` | Confidential | client_credentials | `service_scope` | SyncWorker |
| `security_client` | Confidential | client_credentials | `service_scope` | Security (audit forwarding, user replica) |
| `geofence_client` | Confidential | client_credentials | `service_scope` | Geofencing (alerts, job runs) |
| `trip_client` | Confidential | client_credentials | `service_scope` | TripManagement |
| `manager_client` | Confidential | client_credentials | `service_scope` | Manager (sync relay, staff credential revocation) |
| `reporting_client` | Confidential | client_credentials | `service_scope` | Reporting (account time zone and status) |

Every scope resolves to the same resource, **`trackhub_api`**, which every backend service validates as the audience. A confidential client also needs rows in `security.service_client_permissions` — see [Security and Identity](Security-and-Identity#service-clients).

### Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/Identity/authorize` | Start the authorization flow |
| `/Identity/token` | Code exchange, refresh, client credentials, password grant |
| `/Identity/revoke` | Revoke a token |
| `/Identity/logout` | End the session |
| `/Identity/.well-known/openid-configuration` | OIDC discovery metadata |

Lifetimes: access token 1 hour, refresh token 14 days (set explicitly); authorization code is OpenIddict's default.

---

## API surfaces

| Style | Where | Why |
|---|---|---|
| **GraphQL** | Security, Manager, Router, Telemetry, Geofencing, TripManagement | The default for portal and service-to-service traffic |
| **REST (Minimal APIs)** | Reporting (`BasicReports`); Manager (`Documents`, `PlatformStatus`, `PublicLinks`); Router (`DevicePositions`, `Devices`, `PositionRecord`); TripManagement (`PublicTrips`) | File upload/download, and anonymous endpoints |
| **MVC + Minimal APIs** | AuthorityServer | The login UI and the OAuth endpoints |

GraphQL hardening — max execution depth 15, introspection and exception details only in Development — is applied by `AddTrackHubGraphQLServer` and covers every GraphQL service uniformly.

---

## Where the rest is documented

- Layers, mediator pipeline, composition root, middleware order — [Architecture](Architecture)
- Service-to-service calls, resilience, identity propagation — [Inter-Service Communication](Inter-Service-Communication)
- Portal internals and browser-side hardening — [Frontend](Frontend)
