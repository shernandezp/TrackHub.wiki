# Security and Identity

Two services share this concern:

- **AuthorityServer** — the OpenIddict-based OAuth 2.0 / OpenID Connect token server, mounted under `/Identity`. It authenticates users, staff and service clients and issues the access tokens (resource `trackhub_api`) that every other service validates.
- **Security API** — the owner of the authorization model: users, roles, policies, resources, actions, staff credentials and the service-client permission allowlist. It answers the permission questions the other services ask on each request.

Related pages: [Technology](Technology#authentication) · [User Permissions Overview](User-Permissions-Overview) · [Database](Database#trackhubsecurity-database)

---

## Principal types

Every token carries a `principal_type` claim, and `[Authorize]` gates on it.

| Principal type | Who | Notes |
|---|---|---|
| `User` | A portal or mobile user | Carries `account_id`, `user_id` and a role claim |
| `Staff` | Operational personnel (driver, operator, mechanic, …) signing in from a staff mobile client | Authenticated against `security.staff_credentials`; carries `staff_id`, `staff_credential_id`, `account_id` |
| `ServiceClient` | A backend service or partner integration | Subject is the client id — **not a GUID** |
| `PublicLink` | An anonymous holder of a share link | Resolved per request from a public link grant |

> **`AuthorizeAttribute.PrincipalTypes` defaults to `"User,ServiceClient"`.** An attribute that does not set it is **not** unrestricted. `Staff` and `PublicLink` principals must be named explicitly to reach a request.

---

## Authentication flows

### Authorization Code Flow with PKCE

Used by every public client — `web_client`, `mobile_client`, `staff_mobile_client`. The sequence is diagrammed on [Technology](Technology#authentication).

The login page validates credentials (BCrypt) against `security.users`, or against `security.staff_credentials` when the request comes from `staff_mobile_client`, and stores the claims in the auth cookie; the authorize endpoint forwards them into the access token. A staff principal can only obtain tokens for `staff_mobile_client`, and a user principal is never issued one for it.

- **Password policy** (Security): minimum length 8, at least one uppercase letter, one lowercase letter and one digit.
- **Lockout**: users and staff share one model — 5 consecutive failures lock the login for 15 minutes; a successful login resets the counter. Every credential failure returns the same message, and the unknown-email path still pays the BCrypt cost, so the form is neither an enumeration nor a timing oracle.

### Resource Owner Password grant

Enabled only for clients seeded with `"passwordGrant": true` (`mobile_client`). It runs the same user validation and lockout as the login page and issues the same claims.

### Client Credentials Flow

Used by backend services and partner integrations. Tokens carry `sub`, `client_id`, `principal_type=ServiceClient` and — when the client is tenant-bound — an `account_id` claim.

The account is **not supplied freely by the caller**. It is derived from the client's active rows in `security.service_client_permissions`, so a partner credential cannot widen its own reach:

| Client's effective grants | `account_id` claim |
|---|---|
| At least one `allowcrossaccount` grant (the platform-internal identities) | **Not issued** — the token stays unscoped, which is what a platform-wide grant matches against |
| Grants naming exactly one account (the partner case) | Issued automatically for that account |
| Grants naming several accounts | **Requires the `account_id` request parameter** |
| No account-bound grant | Not issued |

A multi-account client names the tenant on each token request:

```bash
curl -X POST https://<authority>/Identity/token \
  -d grant_type=client_credentials \
  -d client_id=<partner_client> \
  -d client_secret=<secret> \
  -d scope=service_scope \
  -d account_id=<account-guid>
```

The parameter can only narrow, never widen: the requested account must match one of the client's own active grants. The endpoint answers `invalid_request` when the value is not a valid identifier, when the client holds no active grant for it, or when a multi-account client omits it.

> **Provisioning a partner client:** seed its rows in `security.service_client_permissions` **with** an `accountid` and **without** `allowcrossaccount`, then re-run `db-init`. A client seeded with `allowcrossaccount = true` receives no account claim and is treated as platform-internal.

---

## Session revocation

User and staff rows carry a **security stamp**, which Security re-stamps on deactivation, password change, lock, reset and credential revocation. The stamp is copied into the session and the tokens (`security_stamp` claim), and the AuthorityServer re-checks it on every authorize request and every refresh. A session minted before the change — or one that predates the claim — ends there.

Deactivating a staff member in Manager revokes the staff's Security credentials under `manager_client` (`revokeStaffCredentials`, a `ServiceClient`-only `Staff/Custom` command).

---

## The role claim

**User access tokens carry a role claim**, resolved from the read-only `security.roles` / `security.user_role` mapping when the token is issued and **re-resolved on every refresh**, so staleness is bounded by one access-token lifetime.

- **It drives visibility scoping** — group-based filtering, `IsPrivileged` checks, and role-addressed notification feed matching.
- **It never drives permission enforcement.** That is always `AuthorizationBehavior` → Security `authorizeUser`.

---

## Authorization decisions

`AuthorizationBehavior` reads the `[Authorize(Resource, Action, PrincipalTypes)]` attribute on the command or query and asks Security:

| Principal | Call | What it checks |
|---|---|---|
| `User` | `authorizeUser` — one combined role + policy call | The role path **or** the policy path grants the `Resource + Action` pair |
| `ServiceClient` | `isValidServiceForResource` | The client **name** is registered in `security.clients` **and** a matching row exists in `security.service_client_permissions` (client, resource, action, scope, audience) |

Both decisions are **cached for 30 s** in `Common.Infrastructure.IdentityService` (`AppSettings:AuthorizationCacheSeconds`; `0` disables).

Security's identity queries pin the subject to the caller (`IdentityCallerGuard`): a user token may only ask about itself, and a service token only about its own client.

A denied request throws `ForbiddenAccessException`, which surfaces as GraphQL `FORBIDDEN` with `requiredResource` and `requiredAction` extensions.

---

## Users: owner and replica

Security owns user identity (`security.users`). Manager keeps a replica in `app.users` for account-scoped joins and group visibility. Security records each user change in `security.outbox_messages`, and `OutboxDispatchJob` (every 30 s) replays them to Manager under `security_client`, so a Manager outage delays the replica instead of losing it.

---

## Service clients

A confidential client is only usable once **both** of these exist:

1. the OAuth application in OpenIddict — seeded by the AuthorityServer `ClientSeeder` from `clients.json` plus any `clients.*.json` overlay beside it (overlays are additive; `clients.development.json` adds `postman_client`);
2. the client name in `security.clients` **and** its grants in `security.service_client_permissions` — seeded by the Security `DBInitializer`.

Missing the second step yields `FORBIDDEN` from every call while the service reports healthy — the usual cause of "the service is up but everything is denied" after adding a module. See [Inter-Service Communication](Inter-Service-Communication#service-side-setup-for-a-service-identity) for the grant inventory.

---

## Seeding rules that bite

- **RBAC seed data lives in `IRbacSeedContribution` files** in `TrackHubSecurity/src/DBInitializer/` (`CoreRbacSeedContribution` plus one file per module). A new module adds a new contribution file.
- **Adding a resource-action row and granting it to a role are two separate steps.** A new `Actions.Custom` pair needs its resource in the contribution's `CustomActionResources` **and** an entry in each role's grant list. `ResourceActionRoleReader` matches role names exactly, with no `ParentRoleId` walk — nothing is inherited.
- **Seeding only ever ADDS rows.** Removing a grant from a contribution does not remove it from an already-seeded database; retracted grants need explicit cleanup SQL.

---

## Committed development credentials

Seeded OAuth client secrets (`clients.json`), sample `appsettings`, `.env` examples and DBInitializer seed data are **intentionally committed**, so the multi-service development environment stands up without manual secret plumbing. Production overrides every one of them through environment variables — see `TrackHub.Deployment/INSTALL.md`. A committed **real** production or third-party credential is not acceptable.

---

## Cryptography

| Data | Protection |
|---|---|
| User and staff passwords | BCrypt (`Common.Domain.Extensions.Cryptographic`) |
| GPS provider credentials (`app.credentials`) | Encrypted at rest; decrypted only for the Router's service identity |
| ASP.NET Core data-protection keys | Stored in the TrackHub database through `AddTrackHubDataProtection`, encrypted with the OpenIddict certificate, isolated per service |
| Webhook notification payloads | HMAC-SHA256 signature in the `X-TrackHub-Signature` header |
| Public tracking links | Opaque public link grant identifiers, revocable and expiring |
