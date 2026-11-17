# Manager

The Manager is TrackHub's **master-data service** and the largest one. It owns the `app` and `map` schemas, and the DDL for the `telemetry` schema that the [Telemetry](Telemetry) service serves.

Related pages: [Database](Database#trackhub-database--master-data-app-map) · [Inter-Service Communication](Inter-Service-Communication) · [Reporting](Reporting)

---

## What it owns

| Module | Contents |
|---|---|
| **Accounts** | Accounts and lifecycle status, settings, time zone, holidays, features, branding, support grants |
| **Identity (portal-side)** | Users, user settings, groups, and the user–group, transporter–group and staff–group memberships |
| **Assets** | Transporters, transporter types, devices, transporter–device assignments |
| **GPS integration** | Operators, encrypted provider credentials, synchronized-device reconciliation, operator sync backoff |
| **Staff** | Staff members, staff qualifications, staff–transporter assignment history |
| **Geospatial reference** | Geocoding providers, points of interest (`map` schema) |
| **Documents** | Documents, versions, types, signatures, sharing |
| **Alerts & notifications** | Alert events, notification rules, deliveries, templates, alert subscriptions |
| **Platform** | Announcements, audit events, background job runs, public link grants, the report catalog |

High-volume position data is **not** here — it belongs to [Telemetry](Telemetry).

---

## Accounts, features and multi-tenancy

An **Account** is the tenant boundary. Every tenant-owned row across the platform carries its `AccountId`, and `AccountScopeBehavior` enforces it centrally (see [Architecture](Architecture#tenant-scoping-fail-closed)).

Each account has an IANA `TimeZoneId` (default `UTC`), exposed as `accountTimeZone`; services use it to turn UTC instants into the account's calendar (reports, trip schedules). `account_holidays` holds the account's holiday calendar (`accountHolidays` / `setAccountHolidays`, years 2000–2100).

### Account features

`app.account_features` is the per-account feature switchboard (keys in `Common.Domain.Constants.FeatureKeys`). A request for a disabled feature fails with GraphQL code `FEATURE_DISABLED` — distinct from a permission failure.

| Feature key | Gates |
|---|---|
| `gps.integration` | GPS provider synchronization |
| `gps.positionHistory` | Position history storage and replay (its configuration carries `retentionDays`) |
| `geofencing` | Geofence management and detection |
| `trip-management` | The entire trip module — dispatch board, commands, queries, jobs, position feed, public links |
| `documents` | Document management |
| `workforce` | Extended staff capabilities: qualifications, time-bounded assignment history, expiration alerts, workforce reports |
| `notifications` | The notification delivery layer (rules, subscriptions, templates, dispatch) |
| `notifications.email` | The email channel — enforced at configuration time **and** re-checked at dispatch |
| `notifications.whatsapp` | The WhatsApp channel — same treatment |
| `public-links` | Public link grants |
| `staff-mobile` | Staff mobile application access |

- **Staff identity itself — registry, credentials, device administration — is core platform and is deliberately NOT gated by `workforce`.** Only the extended capabilities are.
- **Alert *events* are platform baseline and ungated.** It is the *delivery* layer that `notifications` gates. A dispatcher holds deliveries as Pending or Deferred (never sends them) when the base key or the channel key is disabled.

Feature decisions are cached 30 s, the same window as authorization decisions and account status.

> A service that does not register its own `IFeatureFlagService` silently ignores every `[RequireFeature]` attribute — `Common`'s default is fail-open. See [Architecture](Architecture#cross-cutting-attributes).

### Account status

Accounts carry a lifecycle status. A suspended account is rejected platform-wide with `ACCOUNT_SUSPENDED` by an opt-out `AccountStatusBehavior`, read cross-service through the same 30 s cache. The `trial-expiration` job moves expired trials on.

---

## Groups and visibility

There is **one group concept**. Transporters (units) and staff members are placed in groups (`transporter_group`, `staff_group`), and groups are assigned to users (`user_group`). Administrators and Managers see the whole account; any other user sees only the units and staff of the **active** groups they belong to.

- `validateGroupVisibility` is the cross-service check other services call (e.g. the [Router](Router) before a history read).
- Services with their own schema (Geofencing, TripManagement) do not call Manager per request: they read visibility through SQL views over these tables (`vw_visible_transporter`), which also require `groups.active`.
- New devices discovered by a provider sync are provisioned into the account's only user-bearing group, or into the default group when that is ambiguous — see [Router](Router#why-a-synced-device-is-not-on-the-map).

---

## Staff

A **staff member** (`app.staff_members`) is any person working for the account. `StaffType` is one of `Driver` (default), `Operator`, `DriverAssistant`, `Mechanic`, `Supervisor`, `Administrative`, `Other`. A staff member may have a `DefaultTransporterId`; tracking a person on the map is done through a unit linked to them, so the dashboard shows units only.

| Entity | Purpose |
|---|---|
| `staff_members` | The registry — core platform, not feature-gated (`Staff` resource; `StaffOperations` for operational reads) |
| `staff_group` | Staff membership in groups (managed under the `Groups` resource) |
| `staff_qualifications` | Licences and certifications with validity windows (`workforce`) |
| `staff_transporter_assignments` | Time-bounded assignment history (`workforce`) |

Staff sign-in credentials and device registrations for the mobile app live in the security database (`staff_credentials`, `staff_device_registrations`, managed by the Security service — see [Security and Identity](Security-and-Identity)), not here; `myStaffProfile` serves the signed-in staff member.

The `workforce-expiration-scan` job raises alert events for qualifications approaching expiry. The three workforce reports are `ManagerOnly` — their feeds require `Staff/Read`, which the dispatcher role does not hold.

---

## GPS integration

Manager is the system of record for operators, credentials and the device catalog; the [Router](Router) does all provider I/O.

- **Credentials** are stored encrypted; the Router reads them decrypted only with its service identity. Token refreshes come back through `updateToken` (`ServiceClient`-only).
- **Device reconciliation** (`synchronizeOperatorDevices`, called by the Router) upserts the provider catalog and moves devices through `DetectedStatus` `New` → `Available` / `Assigned` / `Ignored` / `Removed`. Devices still `New` are auto-provisioned (adopt a same-name transporter without an active device, or create one) unless the sync disables it. Ignored devices stay ignored; retired ones get `RemovedAt`.
- **Manual devices** (`registerManualDevice`) cover providers without a device catalog.
- **Manual sync** (`triggerOperatorDeviceSync`) is throttled by `GpsIntegration:ManualSyncMinIntervalSeconds` (default 60) and relayed to the Router, which queues it and returns immediately.
- **Sync backoff** lives in `operator_sync_backoffs` (`setOperatorSyncBackoff` / `clearOperatorSyncBackoff`, written by the Router); the operator projection exposes `SyncRetryAt` so every Router process skips a failing operator.
- `ck_operators_protocoltype` is generated from the `ProtocolType` enum (`EnumColumn.Check<ProtocolType>`), so a new provider needs a Manager migration — see [Adding a Provider](Adding-a-Provider#2-the-alignment-points).

---

## Documents

Uploaded files are stored **outside PostgreSQL** — on the `manager-documents` volume by default (`LocalFileSystemDocumentStorage`), or in S3 / Azure Blob. That volume is the only stateful data outside the database, so it must be backed up separately; `backup-database.sh` does not cover it.

| Capability | Behaviour |
|---|---|
| Versioning | Every upload creates a `document_versions` row; the document row points at the current version |
| Scanning | The `document-scan` job (30 s) scans uploads; access policy requires a clean scan before a document can be shared or attached |
| Signatures | `document_signatures` records signing evidence |
| Sharing | Through `public_link_grants` — revocable, expiring, audited on resolution |
| Expiration | The `document-expiration` job (12 h) raises alert events for documents nearing or past expiry |
| Retention | The `document-retention-cleanup` job (24 h) removes expired versions per policy |

The REST surface is mounted at `~/documents` (**not** under `api/`): `upload`, `{id}/versions`, `{id}/download`, and the anonymous `public/{grantId}`. Uploads are capped at 50 MB by nginx.

---

## Alerts and notifications

Everything about alerting lives in Manager — a deliberate decision, so there is exactly one alert pipeline for the whole platform.

```mermaid
graph LR
    src["Source event<br/><i>geofence visit, doc expiry,<br/>comm loss, trip delay…</i>"]
    rec["recordAlertEvent"]
    ev["AlertEventRecorded<br/><i>domain event</i>"]
    eval["AlertRuleEvaluator"]
    del["NotificationDelivery<br/><i>Pending / Deferred</i>"]
    disp["notification-dispatch<br/><i>30 s</i>"]
    ch["Channels"]

    src --> rec --> ev --> eval --> del --> disp --> ch
```

### Evaluation

`RecordAlertEventCommandHandler` publishes `AlertEventRecorded`, which `IAlertRuleEvaluator` picks up. It matches enabled rules on `TriggerEvent == EventType`, applies throttling, resolves recipients and creates `Pending` deliveries.

| Control | Default |
|---|---|
| Per rule + event dedupe window | 60 min, unless `dedupeWindowMinutes` is set |
| `maxPerHour` | per rule |
| `digest` | deliveries start `Deferred` and are folded hourly |

**Evaluation failures never fail the originating command.** Jobs that raise alerts directly (document expiration, comm loss) call the evaluator explicitly.

### Visibility

Visibility follows the **source resource**. `AlertEventReader` and the in-app feed filter transporter-mapped events through `IVisibleTransporterReader` for non-privileged users — at *read* time, where the caller's token role is known, because the evaluator cannot know a subscriber's role. Events without a group-mappable resource stay Administrator/Manager-only.

`AlertEventWriter.RecordAlertEventAsync` rejects known source resources (Transporter, Operator, Document, Staff) that do not belong to the event's account; unmapped resource types such as Geofence pass through. Rule writes reject selector user and staff ids outside the account.

### Role recipients are read-time fan-out

Manager stores no per-user roles. A `roles` selector — and the critical-alert escalation — therefore creates **one** delivery row with `RecipientPrincipalType = "Role"`, and `myNotifications` matches it against the caller's token role within the account. See [Security and Identity](Security-and-Identity#the-role-claim).

Rule, template and delivery administration is enforced as privileged **inside the writers**, because the `Notifications` grants are held by all portal roles for the self-service surfaces.

Email and WhatsApp always target explicit contact endpoints (selector `contacts`, or subscription `Contact`, defaulted from the staff member's `Phone`). **Contacts live on subscriptions and selectors, never on identity records**, and delivery list VMs mask them.

### Dispatch

`notification-dispatch` runs every 30 s over `Pending` rows. Backoff eligibility is derived from `LastModified` plus attempt count — 1 / 5 / 15 / 60 minutes, maximum 5 attempts, then `Failed` plus a `NotificationDeliveryFailed` alert recorded **without** evaluation (loop safety).

| Channel | Implementation |
|---|---|
| In-app | Mark `Sent`; the portal renders from event metadata |
| Email | MailKit / SMTP, `AppSettings:Smtp` |
| Webhook | HMAC-SHA256 `X-TrackHub-Signature`, 10 s timeout, per-rule URL and secret in `ConfigurationJson` |
| WhatsApp | Meta Cloud API, `AppSettings:WhatsApp` — an outbound utility template with the rendered text as `{{1}}`; the stored `ProviderMessageId` is the metering record |
| Push | Contract only |

`alert-evaluation` (5 min) detects communication loss from stale `transporter_position` per rule `thresholdMinutes` (default 60; one alert per silence episode, closed by the next fix), escalates unacknowledged critical alerts per `escalateAfterMinutes`, and runs a daily credential-expiry scan (7 days ahead). `notification-digest` (hourly) folds Deferred deliveries into one pre-rendered summary per rule/recipient/channel.

JSON column contracts (`ChannelsJson`, `RecipientSelector`, `ThrottlingJson`) are formalized in `TrackHub.Manager.Domain.Records.NotificationRuleContracts` and validated by the rule CRUD validators.

---

## Localization

Localized text lives in exactly two places — the recipient-facing resources, and the UI.

1. **Never in the database.** No platform-default templates are seeded. `notification_templates` holds account-authored overrides only, and the templates panel's read-only "defaults" are synthesized from the resources at query time (`NotificationTemplateReader.BuiltInKeys`).
2. **Never in code.** Default subject and body texts live in `Infrastructure/ManagerDB/Notifications/NotificationDefaultMessages.resx` (plus an `.es.resx` satellite), read through `Common.Domain.Localization.ResourceLocalizer`.
3. **The locale comes from the recipient** (`NotificationLocaleResolver`): a User recipient's own `UserSettings.Language`, normalized (`es-CO` → `es`) → the rule's `ConfigurationJson.locale` → `en`. Contacts and webhooks have no user identity, so they use the rule fallback.
4. **In-app deliveries are never rendered server-side.** The feed returns event metadata; the portal localizes through its i18n layer.
5. **WhatsApp localization belongs to Meta.** The pre-approved per-language template handles the framing; Manager passes the recipient-resolved language code plus the parameter text.

---

## Platform announcements

`PlatformAnnouncement` (`app.platform_announcements`) backs the maintenance banner on the public [status page](Frontend#status-page).

- **Administered** through Administrator-only GraphQL (`Administrative` resource).
- **Read** through an anonymous REST endpoint, `GET /api/PlatformStatus/announcements`.

The anonymous path deliberately **bypasses the mediator** — the pipeline's logging, authorization and account-status behaviors all assume a principal — and calls the reader directly behind 60 s output caching and a **per-client-IP** rate limit. A non-partitioned limiter would share one budget platform-wide and fail hardest during an incident, which is why Manager also runs `UseForwardedHeaders` so the partition key is the real client rather than nginx.

Author text is **user content, not a system string**. It is written per language (`MessageEn` required, `MessageEs` optional, ES falling back to EN) and rendered as plain text.

> **Accepted degradation:** announcements are stored *and served* by Manager, so a Manager outage removes the banner while the service tiles keep working. A maintenance notice must therefore be published **before** Manager goes down.

---

## Background jobs

Registered with `AddScheduledJob<T>` in `Web/Program.cs`; implementations live in `Application/BackgroundJobs`.

| Job key | Interval | What it does |
|---|---|---|
| `alert-evaluation` | 5 min | Comm-loss detection, escalation, daily credential-expiry scan |
| `notification-dispatch` | 30 s | Sends `Pending` deliveries |
| `notification-digest` | 1 h | Folds `Deferred` deliveries into summaries |
| `document-scan` | 30 s | Scans uploaded documents |
| `document-expiration` | 12 h | Raises document expiry alerts |
| `document-retention-cleanup` | 24 h | Removes expired document versions |
| `workforce-expiration-scan` | 24 h | Raises qualification expiry alerts |
| `trial-expiration` | 6 h | Account trial lifecycle |

`alert-evaluation` is the **only** key with a guaranteed recording floor, and that floor is daily. Every other job records a run **only when it actually did work**, so an old timestamp there is the healthy steady state. See [Deployment and Operations](Deployment-and-Operations#background-jobs).

Row retention (job runs, alert events, audit events, notification deliveries, logs, position history, sync runs) is **not** a Manager job: it is the `ops.run_purge()` SQL procedure installed by db-init and scheduled externally — see [Telemetry](Telemetry#retention-and-partitioning).

---

## Unscoped readers

`BackgroundJobStatusReader` deliberately does **not** derive from `AccountScopedDataAccess`: it is a documented platform-wide read gated by `[Authorize(Administrative, Read)]`, which only Administrator holds. (Telemetry's `PlatformSyncActivityReader` is the other.)

It issues one query per distinct `JobKey` rather than a single grouped query, because `GroupBy(...).Select(g => g.OrderByDescending(...).First())` is not reliably translatable — and **EF InMemory would client-evaluate it, hiding the failure until production.**

---

## Report catalog

Manager owns the governed report catalog (`app.reports`). Each row carries `Category`, `RequiredFeatureKey` (null = global), `ManagerOnly`, `SupportsPdf`, `SortOrder`, `Filters` (the catalog-driven filter definitions) and `RequiredGrants`. `reports` filters server-side by the caller's account features and role; Reporting re-enforces the metadata at execution time. See [Reporting](Reporting).

The catalog is re-seeded idempotently on every start by the DBInitializer, per-code upsert, from the `IReportCatalogContribution` list. **Code is the source of truth for seeded metadata** — edits to anything but `Active` revert on the next restart. That is intentional: the catalog's shape ships with the deployment, and `updateReport` is for toggling availability, not re-authoring it.

---

## Gotchas

- **`ApplicationDbContext` is `NoTracking` by default.** A row fetched for mutation must be `Attach`ed (or queried `AsTracking()`) or its changes are silently discarded at `SaveChangesAsync`; attaching after a NoTracking read throws on the second write to the same row in one request. EF InMemory defaults to `TrackAll`, so tests must mirror the production tracking mode.
- **`Common.Domain.Enums` must NOT be added to Manager's Infrastructure `GlobalUsings`** — its `TransporterType` collides with the `Infrastructure.Entities` table entity of the same name. Import it per file there.
- Manager → Router uses a **120 s** client timeout. Manual sync no longer waits for the provider (the Router queues it), so this only bounds the synchronous Router calls.
