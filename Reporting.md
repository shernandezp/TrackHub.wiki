# Reporting

The Reporting service turns platform data into files. It is **REST-only** (Minimal APIs) and has **no database of its own** — every dataset is composed from the services that own the data.

Related pages: [Manager](Manager#report-catalog) · [Trip Management](Trip-Management#reporting-integration) · [Inter-Service Communication](Inter-Service-Communication)

---

## The governed catalog

A report is not just code. Each one has a **catalog row in Manager** (`app.reports`) carrying its governance metadata:

| Column | Meaning |
|---|---|
| `Code` | The stable identifier used to invoke it |
| `Category` | Operations, Gps, Documents, Workforce, Trips, Administration |
| `RequiredFeatureKey` | The account feature that must be enabled; `null` means global |
| `ManagerOnly` | Restricted to the Administrator and Manager roles |
| `SupportsPdf` | Whether PDF rendering is offered |
| `SortOrder` | Display order within its category |
| `Filters` | JSON list of the report's filter definitions (see below) |
| `RequiredGrants` | `Resource/Action` grants the caller must hold, checked before the feeds are called |
| `Active` | Whether the report is offered at all |

Governance is enforced **twice**:

1. Manager's `reports` query filters server-side by the caller's account features and role, so the portal only lists what the caller may run.
2. Reporting re-enforces the same metadata at execution time (`ReportAccessGuard`, via Manager `reportByCode`, cached 60 s): inactive → 404, feature disabled → `FEATURE_DISABLED`, `ManagerOnly` or a missing required grant → 403. The portal filter is convenience, not the control.

The catalog is re-seeded idempotently on every Manager start, per-code upsert, from the `IReportCatalogContribution` implementations (`CoreReportCatalogContribution`). **Code is the source of truth for seeded metadata**; only `Active` survives a restart. See [Manager](Manager#report-catalog).

### Catalog-driven filters

Filters are **named values**, not positional slots. Each catalog row's `Filters` lists definitions `{ name, type, labelKey, source? }`:

| Field | Values |
|---|---|
| `name` | Shared vocabulary: `transporterId`, `operatorId`, `geofenceId`, `deviceId`, `status`, `from`, `to`, `maxRows`, `withinDays`, `lookbackHours` |
| `type` | `text`, `guid`, `datetime`, `number` |
| `labelKey` | A portal i18n key (never a localized string) |
| `source` | Portal picker list: `transporters`, `operators`, `geofences`, `accountStatus`; absent = free input |

The portal renders the form from these definitions (there is no client-side filter registry) and posts `{ name, language, values: { [name]: value } }`. Every filter is optional: an empty value — or an all-zeros GUID from a cleared picker — means "All". Reports read values through `FilterDto.GetText/GetGuid/GetDate/GetNumber`. Reuse the definitions in `DBInitializer/ReportFilterDefinition.cs` for the same semantics so names stay uniform.

---

## Catalog contents (34 reports)

| Category | Codes | Feature | Notes |
|---|---|---|---|
| Operations | `live-report`, `position-record`, `transporters-in-geofence`, `geofence-events` | — / `geofencing` for the geofence pair | |
| Gps | `gps.provider-health-summary`, `gps.provider-sync-history`, `gps.sync-statistics`, `gps.synchronized-device-inventory`, `gps.recently-added-devices`, `gps.unassigned-devices`, `gps.ignored-devices`, `gps.assignment-history`, `gps.latest-position-freshness`, `gps.position-history` | `gps.integration`; `gps.positionHistory` for the last | Health summary is `ManagerOnly` + PDF; device reports require `SynchronizedDevices/Read`, sync reports `OperatorSyncRuns/Read` |
| Documents | `documents-expiring`, `documents-missing-required`, `documents-share-activity`, `documents-upload-volume` | `documents` | The first two have PDF; share activity requires `PublicLinks/Read` |
| Workforce | `workforce-staff-registry`, `workforce-qualification-expirations`, `workforce-assignment-history` | `workforce` | All `ManagerOnly` — their feeds require `Staff/Read`, which the dispatcher role does not hold. Expirations has PDF |
| Trips | `trip-summary`, `trip-detail`, `trip-on-time-performance`, `trip-stop-dwell`, `trip-toll-cost`, `trip-pod-export` | `trip-management` | **Not** `ManagerOnly`: the feeds require `Trips/Export`, which the User role holds; the control on bulk PII export (`trip-pod-export`) is the export audit. On-time and toll have PDF |
| Administration | `accounts-by-status`, `feature-enablement-matrix`, `group-membership-export` | — | `ManagerOnly`; the first two have PDF and require `Administrative/Read` / `AccountFeaturesMaster/Read` |

---

## Dataset model

Every report supplies `GetDatasetAsync(FilterDto)` and returns a shared **`ReportDataset`**. Preview, Excel and PDF all render from that one dataset — there is no per-format data path to drift.

- **Time zone.** The dataset is converted to the caller's **account time zone** (`IAccountTimeZoneResolver`, Manager `accountTimeZone`) before rendering. Date-range reports derive their period with `ReportCalendar.Period` — calendar days in the account zone, defaulting to the last month, at most 400 days.
- **Culture.** The request's `language` selects number/date formatting and header text (`ReportCulture`, invariant fallback).
- **Headers** are resolved by **VM property name** through the Reporting `Resources` ResourceManager. Renaming a VM property requires renaming the matching resx keys, or the header falls back to the raw property name.
- **Values** from a fixed vocabulary (statuses, types) are translated in preview, Excel and PDF when the VM property carries `[property: ReportValues("Vocabulary")]`; the resx keys are `{Vocabulary}_{Value}`, matched ignoring case and underscores, and an unknown value is shown as stored. PDF booleans use `Boolean_True`/`Boolean_False`.
- **Names, not ids.** Reports show unit, operator, staff and document names and device serials, resolved through `IReportNameReader` under the caller's token. A lookup the caller may not make (retired units without `Transporters/Delete`, a feature that is off) leaves the id in place instead of failing the report. The PDF filter header (`ReportFilterLabeler`) uses the same names and the translated account status.
- Every export is audited (format, filters, row count) through Manager.

---

## Limits

Configured under `AppSettings:Reporting`:

| Setting | Default | Behaviour |
|---|---|---|
| `MaxExportRows` | 100 000 | Excel export ceiling (exceeded → 400) |
| `MaxPdfRows` | 500 | **PDF refuses a larger dataset — it never truncates** |
| `PreviewRows` | 100 | In-portal preview |

Paged upstream feeds are drained at **500 rows per page** with a **100 000-row defensive cap**.

---

## Rendering

| Format | Implementation |
|---|---|
| Preview | JSON from the shared `ReportDataset` (`POST /api/BasicReports/preview`) |
| Excel | ClosedXML — the default for every catalog row (`POST /api/BasicReports`) |
| PDF | `PdfReportBuilder` over the shared `TrackHubCommon/src/Common.Pdf` library (SkiaSharp, Linux native assets included) — **only** for rows flagged `SupportsPdf` |

PDF exports fetch account branding from Manager's `accountBranding` (cached 60 s per account, failure-tolerant — a branding error never fails the export). The account name is rendered; the builder supports a logo, but the branding reader does not download the logo document yet, so none is embedded.

---

## Upstream reads

| Source | Provides |
|---|---|
| Manager | Master data, GPS integration inventory, documents, staff/workforce, account and feature data, branding, time zone, the catalog metadata itself |
| Telemetry | Position history feed, operator health summaries, sync-run feed |
| Router | Device positions, provider position records |
| Geofencing | Transporters in geofence, geofence events |
| TripManagement | Trip, stop, toll and proof-of-delivery datasets |

Reporting's Geofence, Telemetry and TripManagement clients are registered `WithRetry` — they are **query-only**, so a retry is safe. Router is not (provider reads are rate-limited per user and each retry would spend that budget), nor is Manager (it carries the report-audit mutation). See [Inter-Service Communication](Inter-Service-Communication#client-registration).

Because Reporting is REST-only, it does **not** host a GraphQL server and the platform's GraphQL hardening does not apply to it.

---

## Adding a report

1. Implement the report (`GetDatasetAsync`) under `Application/Report/Factory/{Category}` with its `ReportCode` and register it as an `IReport` in `Application/DependencyInjection.cs` (`ReportFactory` resolves by code).
2. Add the catalog row to `CoreReportCatalogContribution` — Category, RequiredFeatureKey, ManagerOnly, SupportsPdf, SortOrder, **Filters** (reusing `ReportFilter` definitions) and any `RequiredGrants`.
3. Add the portal `reportList` and `reportDescriptions` i18n keys (and any new filter `labelKey`), in **both** `en.json` and `es.json`.
4. Add resx keys for every VM property name that becomes a column header. Mark vocabulary columns with `[ReportValues]` and add their `{Vocabulary}_{Value}` keys in every resx (a unit test fails if English and Spanish differ).
