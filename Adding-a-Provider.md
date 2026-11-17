# Adding a GPS Provider to the Router

This guide is for developers integrating a new GPS tracking platform ("provider") into TrackHub. A provider is a self-contained class library under `TrackHubRouter/src/Infrastructure/{Protocol}` that translates one external API into the Router's uniform contracts.

Providers are **compiled in, activated by configuration**: every provider project ships with the Router, and `AppSettings:Protocols` decides which ones register at startup. There is no runtime plugin loading — a misconfigured or missing provider fails **at startup**, loudly, on purpose.

Existing providers to crib from:

| Auth model | Providers |
|---|---|
| Static header or query key | **Mapon**, TrustTrack, GpsTrackit, Motive (simplest — good templates), Traccar / Cartrack (Basic auth), Samsara, Flespi, GpsGate |
| Login → cached session | Wialon, Navixy, Pegasus, Mettax |
| Token with absolute expiry, persisted back to Manager | CommandTrack, Protrack, Tracksolid, RedGps, Plaspy |
| Vendor SDK | Geotab |
| Strict request pacing | RedGps, GpsTrackit (`RequestPacing`), Webfleet (`CredentialGate`) |

Related pages: [Router](Router)

---

## 1. The contract

A provider implements up to three interfaces from `TrackHub.Router.Domain.Interfaces`, each in its own class with an **exact, convention-bound name**:

| Class name | Interface | Used by |
|---|---|---|
| `DeviceReader` | `IExternalDeviceReader` | Device-catalog sync (SyncWorker + manual "sync now") |
| `PositionReader` | `IPositionReader` | Position sync loop + on-demand position and history queries |
| `ConnectivityTester` | `IConnectivityTester` | Health loop + the operator "ping" button |

### The descriptor

Each provider assembly ships exactly one `ProviderDescriptor : IProviderDescriptor` in its root namespace:

| Member | Required | Meaning |
|---|---|---|
| `Protocol` | ✅ | The `ProtocolType` value |
| `DisplayName` | ✅ | The name the portal shows |
| `Capabilities` | ✅ | `ProviderCapability` flags over `RealTimePositions`, `PositionHistory`, `DeviceCatalog`, `ConnectivityPing` |
| `MinPositionIntervalSeconds` | | The API's limit on polling one account (default 0). The automatic position loop never polls faster; the portal shows it |
| `CredentialFields` | | Which of `Username`, `Password`, `Key`, `Key2` the provider uses (default all). The portal credential form shows only these |
| `DefaultUri` | | The provider's single public endpoint, pre-filled in the form; leave null when the URL is per customer or region |

The descriptors build the runtime `IProviderCapabilityCatalog`, which is the **client-facing truth**: the `providerCapabilities` query is the portal's provider list, so there is no client-side protocol table to maintain. A request for an undeclared capability fails with `PROVIDER_CAPABILITY_NOT_SUPPORTED` (`ProviderCapabilityNotSupportedException`), whose message attributes the limitation to the GPS provider — never a masked server error, never confused with `FEATURE_DISABLED`.

Startup cross-checks the declaration against the reader classes actually present. **History is the only capability a shipped `PositionReader` may leave undeclared**: implement `GetPositionAsync(from, to, …)` as a stub that throws `ProviderCapabilityNotSupportedException` (GpsGate is the precedent). Any other mismatch — a declared capability with no reader, or an implemented reader the descriptor hides — throws. A *history-only* provider is not representable: shipping a `PositionReader` requires `RealTimePositions`.

> **Credential fields carry no `Token`.** The portal form and Manager's credential inputs collect `Uri`, `Username`, `Password`, `Key`, `Key2` only (finding **PV-08**). Design the credential mapping around those; a provider that needs a static token reads it from `Key`.

### Partial providers

A provider may ship **without** a `DeviceReader` or `ConnectivityTester`. Omit the class *and* the capability; the two must agree. The background loops then skip the operator quietly for that capability (no FAILED runs, no OFFLINE marks), while manual "sync now" and ping fail with `PROVIDER_CAPABILITY_NOT_SUPPORTED`. Devices of a catalog-less provider are registered by hand (`registerManualDevice`); document on the reader base which `DeviceTransporterVm` field — `Identifier`, `Serial` (IMEI) or `Name` — keys the provider.

### Shared semantics

- **`Protocol` property** — return your `ProtocolType` value. Readers are resolved keyed by it.
- **`Init(CredentialTokenDto credential, CancellationToken ct)`** — called before *every* batch of calls (each sync cycle, query, ping) with the operator's **decrypted** credential. `Init` must:
  - build the `HttpClient` through `ICredentialHttpClientFactory` — **never `new HttpClient()`**; the factory sets the base address, disables auto-redirect and applies the 30 s timeout — and hand it to `IHttpClientService.Init`;
  - **be cheap on repeat calls**: cache any login artifact (§3). `Init` runs for every operator on every cycle.
- **Readers are keyed-transient**, so instance fields set in `Init` are safe; anything shared across instances must be thread-safe.
- **Errors must throw, never degrade to empty results.** If the provider reports failures as HTTP 200 with an error payload (Wialon, Navixy, Webfleet, Mettax all do), detect it and throw with the provider's error code.

> A swallowed error becomes a "successful" sync of 0 positions — **the worst failure mode in this pipeline**, because it silently stops position flow while Health stays green.

### `IPositionReader`

```csharp
Task<PositionVm> GetDevicePositionAsync(DeviceTransporterVm device, CancellationToken ct);
Task<IEnumerable<PositionVm>> GetDevicePositionAsync(IEnumerable<DeviceTransporterVm> devices, CancellationToken ct);
Task<IEnumerable<PositionVm>> GetPositionAsync(DateTimeOffset from, DateTimeOffset to, DeviceTransporterVm device, CancellationToken ct);
```

- The plural overload is the sync-loop hot path — prefer **one batched provider call**. When the API only reads one device at a time, use `ProviderConcurrency.ReadEachDeviceAsync`: bounded parallelism (6), gives up after 3 failures with nothing read, and throws `PartialPositionReadException` carrying what it did read — recorded as `PARTIALLY_SUCCEEDED`.
- The history overload must honour the provider's maximum window: split with `TimeWindows.Split`. When the provider reads an undated range in its own zone, pad by `TimeWindows.LargestUtcOffset` and filter by each point's own timestamp.
- Drop points without a fix with `GpsFix.IsValid` (missing or 0,0 coordinates).
- **Units contract** for `PositionVm`: speed in **km/h**, timestamps UTC `DateTimeOffset`. **Verify what the provider emits against a live instance — do not guess conversions**; record unverified assumptions as a finding.
- **Attributes**: the five promoted fields — ignition, satellites, mileage, hourmeter, temperature — are typed on `AttributesVm`; every other provider signal goes into the `Extra` bag via `Domain.Helpers.AttributesExtra`. **Never add a cross-service schema field for a provider-specific signal.** Remap vendor spellings at your model.
- JSON from loosely typed APIs: `LenientBoolConverter` / `LenientDoubleConverter` accept numbers or strings.

### `IExternalDeviceReader`

```csharp
Task<DeviceVm> GetDeviceAsync(DeviceTransporterVm device, CancellationToken ct);
Task<IEnumerable<DeviceVm>> GetDevicesAsync(IEnumerable<DeviceTransporterVm> devices, CancellationToken ct);
Task<IEnumerable<DeviceVm>> GetDevicesAsync(CancellationToken ct);
```

The parameterless overload returns the full catalog for device reconciliation. Map with a `DeviceMapperBase<TDevice>` subclass (`Domain/Mappers`): implement `Serial` and `Name` (and optionally `Identifier`, `ProviderDisplayName`, `IsCatalogued`); the base matches catalog entries to existing assignments by key.

### `IConnectivityTester`

```csharp
Task Ping(CredentialTokenDto credential, CancellationToken ct);
```

`Ping` **must perform a real provider round-trip** — `Init` plus one minimal authenticated call. With session caching, `Init` alone may be a pure in-memory hit, which would turn the health monitor into a no-op reporting HEALTHY while the provider is down.

---

## 2. The alignment points

Registration (`ProtocolRegistrationExtensions`, called from `AddCommonContext`) resolves everything by convention, case-insensitively. Everything below must line up:

| # | Where | What |
|---|---|---|
| 1 | `TrackHubCommon/src/Common.Domain/Enums/ProtocolType.cs` | The enum value, plus its case in `TrackHubCommon/tests/Common.Domain.Tests/Enums/EnumTests.cs` |
| 2 | The provider assembly | `AssemblyName` + `RootNamespace` = `TrackHub.Router.Infrastructure.{Protocol}`; readers named exactly `DeviceReader` / `PositionReader` / `ConnectivityTester`; one `ProviderDescriptor` matching them |
| 3 | `AppSettings:Protocols` | The enum spelling, in **both** `src/Web/appsettings.json` and `src/SyncWorker/appsettings.json` |
| 4 | Manager | A migration: `ck_operators_protocoltype` is generated from the enum (`EnumColumn.Check<ProtocolType>`), and the `protocoltype` column comment lists the values. Without it, creating an operator with the new protocol violates the check constraint |
| 5 | Build | The project in `TrackHub.slnx` and `TrackHubRouter/TrackHub.Router.slnx`, and a `ProjectReference` in `src/Infrastructure/Common/Common.csproj` (that is what puts the DLL in the Web and SyncWorker output) |
| 6 | Deployment | A `COPY` of the `.csproj` in `TrackHub.Deployment/docker/Dockerfile.router` **and** `Dockerfile.syncworker` (restore layer), and the protocol in both lists of `scripts/generate-appsettings.sh` |

Mismatches in 1–3 fail at startup with a message naming the protocol. Mismatches in 4–6 fail later — at operator creation, image build or in deployed config — so check them explicitly.

> Keep folder, project, assembly and namespace spelled like the enum value. Casing drift (`GeoTab` ↔ `Geotab`) resolves, but do not add more.

Optional: if the provider names the generic credential fields differently (appKey, API secret, account name …), add labels to `PROVIDER_FIELD_NAMES` in the portal's `gpsintegration/components/operators/CredentialDialog` and the `credential.providers.{Protocol}.*` keys in **both** `en.json` and `es.json`.

---

## 3. Sessions, tokens and pacing

The singleton `IProviderSessionStore` keeps one session artifact per credential, fingerprinted by the **full credential value**, so a rotated password or key is automatically a miss:

```csharp
bool TryGet(CredentialTokenDto credential, out string session);
void Set(CredentialTokenDto credential, string session, TimeSpan timeToLive, bool sliding = true);
void Invalidate(Guid credentialId);
```

Do not call it directly for login flows — use the `ProviderSessions` extensions, which add what every provider got wrong at least once:

| Helper | Use for |
|---|---|
| `sessionStore.AcquireAsync(scope, credential, rejectedSession, create, ct)` | Login → session/token. Serializes logins per credential (`CredentialGate`), returns the cached value, and on a **rejected** session (pass the value the provider just refused) either adopts the session another reader just issued or logs in once more. `create` returns a `ProviderSessionGrant(value, ttl, sliding)` |
| `sessionStore.AcquireReusingStoredTokenAsync(...)` | Tokens with an absolute expiry that are also persisted to the Manager credential (`ICredentialWriter.UpdateTokenAsync`): a still-live stored token is reused instead of logging in |
| `ProviderSessions.ExpiringAt(value, expiresAt)` | A non-sliding grant expiring one minute before the provider's expiry |
| `RequestPacing.RunAsync(scope, credentialId, minInterval, request, ct)` | APIs that require a minimum gap between any two requests |
| `CredentialGate.RunAsync(scope, credentialId, work, ct)` | APIs that forbid overlapping requests on one credential |

| Auth model | Pattern | Example |
|---|---|---|
| Static header / key | No caching — `Init` is already free | Mapon, Motive, Traccar |
| Inactivity-timeout session | `AcquireAsync` with a **sliding** TTL below the provider's timeout; on an invalid-session error call it again with the rejected value, retry **once**, then throw | Wialon (4 min), Navixy (30 min), Pegasus (50 min), Mettax (3 h) |
| Absolute-expiry token | `AcquireReusingStoredTokenAsync` + persist the new token to Manager | CommandTrack, Protrack, Plaspy, RedGps (Tracksolid does the same by hand with `AcquireAsync`) |
| Vendor SDK | Cache the SDK session id; construct the client with password **and** session id so it self-heals | Geotab |

- **Never let a cached session weaken error semantics**: a second failure after re-login must throw, and `Ping` must still round-trip.
- Retry only what means "session expired" (typically 401 or the provider's session error code). A 429 must surface — some providers ban clients that keep calling.
- All of this is in-process, matching the single-instance SyncWorker. Pacing is **not** shared between the Web host and the SyncWorker (finding **PV-02**); size `MinPositionIntervalSeconds` with headroom for on-demand reads, device sync and health pings.

---

## 4. Step by step

1. **Enum value** — add `{Protocol} = N` to `ProtocolType` and its `EnumTests` case. TrackHubCommon is a `ProjectReference`, so there is no package to repack.
2. **Project** — `src/Infrastructure/{Protocol}/{Protocol}.csproj`:

   ```xml
   <Project Sdk="Microsoft.NET.Sdk">
     <PropertyGroup>
       <RootNamespace>TrackHub.Router.Infrastructure.{Protocol}</RootNamespace>
       <AssemblyName>TrackHub.Router.Infrastructure.{Protocol}</AssemblyName>
     </PropertyGroup>
     <ItemGroup>
       <ProjectReference Include="..\..\Domain\Domain.csproj" />
     </ItemGroup>
   </Project>
   ```

   `TargetFramework`, nullable and warnings-as-errors come from `Directory.Build.props`. Add `InternalsVisibleTo("Infrastructure.UnitTests")` if tests need internal models.
3. **Implement** — `{Protocol}ReaderBase` (Init, auth, shared HTTP helpers), `DeviceReader`, `PositionReader`, `ConnectivityTester`, `ProviderDescriptor`, `Models/` (provider DTOs, `internal`) and `Mappers/` (a `DeviceMapperBase` subclass and a static position mapper — mapping is manual, there is no AutoMapper).
4. **Wire** alignment points 3–6 (§2).
5. **Tests** — in `tests/Intfrastructure.UnitTests` (the folder name carries a historical typo): `{Protocol}PositionMapperTests`, `{Protocol}PositionReaderTests` and, when shipped, `{Protocol}DeviceReaderTests`, deriving from `PositionReaderTestsBase<T>` / `DeviceReaderTestsBase<T>` (mocks for `ICredentialHttpClientFactory`, `IHttpClientService` and `IProviderSessionStore`). Cover mapping and units, empty results, error payloads (must throw), history windowing, and the re-login-and-retry path. `ProtocolRegistrationExtensionsTests.EveryProtocolTypeValue_IsRegistrable` fails automatically if an enum value has no registrable assembly.
6. **Verify** — `dotnet build TrackHub.slnx` and `dotnet test TrackHubRouter/TrackHub.Router.slnx` from the monorepo root; start the Web project (startup throws if points 1–3 are off); then create an operator with the new protocol and use **Ping** and **Sync now** in the portal against a live account.

> **No Security permission work is needed.** Provider calls go outward with the operator's credential, not through the service-client grant system.

---

## 5. Runtime behaviour you inherit

- **Concurrency** — accounts sync concurrently under the global operator gate (`AppSettings:MaxConcurrentOperatorSyncs`, default 10); two same-protocol operators get separate reader and `HttpClientService` instances.
- **Polling limit** — the position loop skips an operator polled within `MinPositionIntervalSeconds`.
- **Failure handling** — a thrown error produces a FAILED sync run carrying your message, a `GpsOperatorPositionSyncFailed` alert, and backoff (1 → 30 min) until the first success.
- **Device catalog cache** — 60 s (`AppSettings:DeviceCatalogCacheSeconds`), invalidated by device sync.
- **Health** — every ping and device-sync attempt records a HEALTHY/OFFLINE observation.
- **Authorization and rate limiting** — handled at the command layer; your reader never checks callers.

---

## 6. Documentation upkeep

When the provider lands:

- update the provider table on [Router](Router) and in `TrackHubRouter/README.en.md` / `README.es.md`;
- record any assumption not verified against a live account in `system-context/findings.md`;
- regenerate the machine-generated catalogs with `tools/Tools.McpExtractor`.
