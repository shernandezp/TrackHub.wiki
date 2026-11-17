# TrackHub

TrackHub is a **GPS asset-tracking integration platform**. It connects to the web services of multiple GPS tracking providers, normalizes their real-time and historical positions into one data model, and gives an organization one live map, one set of geofences, one trip board, one report catalog and one permission model over the whole fleet — whichever vendor each device belongs to.

**This wiki is the technical documentation for the platform.** Repository `README` files carry only an overview, setup instructions and gotchas. End-user documentation ships inside the portal (see [User Guide](User-Guide)).

Source: the monorepo [shernandezp/TrackHub](https://github.com/shernandezp/TrackHub) holds every service, the portal, the shared library, the contract suite and the deployment package. The MAUI mobile app is a separate repository (TrackHubMobile).

---

## Wiki index

### Platform

| Page | Description |
|------|-------------|
| **[Architecture](Architecture)** | Monorepo layout, Clean Architecture layers, CQRS pipeline, tenant scoping, composition root, exception mapping |
| **[Technology](Technology)** | Stack and versions, OAuth clients and flows, API surfaces |
| **[Inter-Service Communication](Inter-Service-Communication)** | GraphQL service-to-service calls, caller vs service identity, resilience, service-client grants |
| **[Database](Database)** | Databases, schema ownership, read-only projections, views, conventions |
| **[Security and Identity](Security-and-Identity)** | AuthorityServer + Security API, principal types, token claims, session revocation, service clients |
| **[User Permissions Overview](User-Permissions-Overview)** | Role + policy model, resources and actions, default role matrix, screen gates |

### Services

| Page | Description |
|------|-------------|
| **[Manager](Manager)** | Master data, accounts and features, groups and staff, documents, alerts and notifications, background jobs |
| **[Telemetry](Telemetry)** | Latest-position projection, position history, operator sync runs and health checks |
| **[Router](Router)** | Multi-provider GPS integration, sync pipeline, provider capabilities |
| **[Adding a Provider](Adding-a-Provider)** | Step-by-step guide for integrating a new GPS provider |
| **[Geofencing](Geofencing)** | Geofences (polygons and circles), visit detection, dwell evaluation, alerts, local reverse geocoding |
| **[Trip Management](Trip-Management)** | Zero-touch trip lifecycle, stops and deliveries, routes and corridors, tolls, proof of delivery, public tracking |
| **[Reporting](Reporting)** | Governed report catalog, datasets, filters, Excel and PDF rendering |
| **[Common Library](Common-Library)** | What `TrackHubCommon` provides to every service |
| **[Frontend](Frontend)** | Portal architecture, data-access layering, codegen, i18n, contextual help, status page |

### Engineering

| Page | Description |
|------|-------------|
| **[Deployment and Operations](Deployment-and-Operations)** | Topology, routes, configuration keys, migrations, health, background jobs, retention, rollback |
| **[Testing Strategy](Testing-Strategy)** | Unit, contract, portal and end-to-end layers and what each guarantees |
| **[Coding Standards](Coding-Standards)** | Dependency rules, required and forbidden patterns, new-feature checklists |

### User Guide

User documentation lives **in the app**: the Help button (or F1) on any screen opens contextual help, a topic index and search, in English and Spanish. See **[User Guide](User-Guide)**.

---

## Architecture at a glance

Eight backend services on **.NET 10**, a **React 19 + TypeScript** portal and a background **SyncWorker**. Services expose **GraphQL**, including for service-to-service calls; REST Minimal APIs are used for file transfer and anonymous endpoints.

```mermaid
graph TB
    web["Portal<br/><i>React 19 + TypeScript</i>"]
    mobile["Mobile apps"]
    nginx["nginx<br/><i>SSL termination, path routing</i>"]

    subgraph Backend["Backend services"]
        auth["AuthorityServer<br/><i>OpenIddict</i>"]
        sec["Security"]
        mgr["Manager"]
        rtr["Router"]
        tele["Telemetry"]
        geo["Geofencing"]
        trip["TripManagement"]
        rpt["Reporting<br/><i>REST</i>"]
    end

    sync["SyncWorker"]
    providers["GPS providers"]
    ors["OpenRouteService"]
    secdb[("TrackHubSecurity")]
    db[("TrackHub<br/><i>PostgreSQL + PostGIS</i>")]

    web & mobile --> nginx --> auth & sec & mgr & rtr & tele & geo & trip & rpt

    rtr & sync --> providers
    rtr & sync --> mgr & tele & geo & trip
    mgr --> sec & rtr
    sec --> mgr
    geo & trip --> mgr
    trip --> tele
    trip --> ors
    rpt --> mgr & rtr & tele & geo & trip

    auth & sec --> secdb
    mgr & tele & geo & trip --> db
```

See [Inter-Service Communication](Inter-Service-Communication) for what each edge carries.

| Service | Protocol | Database | Purpose |
|---------|----------|----------|---------|
| **Portal** (`TrackHub.Portal`) | — | — | Live map, trip board, geofences, reports, administration, public status and tracking pages, in-app help (EN/ES) |
| **AuthorityServer** | OAuth 2.0 / OIDC | TrackHubSecurity | Sign-in, PKCE, client credentials, token issue/refresh/revoke |
| **Security** | GraphQL | TrackHubSecurity | Users, roles, policies, staff credentials, service-client allowlist |
| **Manager** | GraphQL + REST | TrackHub (`app`, `map`, `telemetry` DDL) | Master data, accounts and features, groups, staff, documents, alerts and notifications, announcements, report catalog |
| **Router** | GraphQL + REST | — | GPS provider integration (20 provider protocols) and manual sync |
| **SyncWorker** | — | — | Background position, device and health synchronization (built from the Router) |
| **Telemetry** | GraphQL | TrackHub (`telemetry`) | Position storage and history, operator sync runs and health checks |
| **Geofencing** | GraphQL | TrackHub (`geofencing`) | Geofences, spatial detection, visit events, dwell evaluation, local reverse geocoding |
| **TripManagement** | GraphQL + REST | TrackHub (`trip`) | Trip planning and zero-touch execution, routes and corridors, tolls, proof of delivery, public tracking links |
| **Reporting** | REST | — | Governed report catalog: preview, Excel and PDF |
| **TrackHubMobile** | — | — | .NET MAUI mobile app (separate repository) |

The Router and Reporting services hold **no database of their own** — they compose data from the services that own it. Every backend service builds on [TrackHubCommon](Common-Library), referenced as source within the monorepo.
