# System Administration

*Purpose: the platform-wide controls used by super administrators to create and manage accounts, their managers, integration clients, shared reference data, per-account features, and support access.*

The **System Admin** page is a single scrolling page of collapsible sections, similar to Account Management but operating across the whole platform rather than one account. Click a heading to expand a section; sections that create new records show a **+** (add) icon.

This page is restricted to platform super administrators — see [01-roles-and-permissions.md](01-roles-and-permissions.md). Sections are described in the order they appear.

## Contents

- [Accounts](#accounts)
- [Creating an account manager](#creating-an-account-manager)
- [Changing an account's status](#changing-an-accounts-status)
- [API Clients](#api-clients)
- [Service Client Permissions](#service-client-permissions)
- [Unit Types](#unit-types)
- [Geocoding Providers](#geocoding-providers)
- [Account Features](#account-features)
- [Support Grants](#support-grants)

---

## Accounts

The master list of every account (tenant) on the platform.

- Columns: **Name**, **Description**, **Type**, **Status**, **Modified**, an **Edit** action, a **Change Status** action, and an **Add** (user) action.
- Click the **+** icon to create a new account. The **Account Details** dialog collects:
  - **Name** (required)
  - **Description**
  - The first user for the account: **Email Address** (required), **Password** (required), **First Name** (required), **Last Name** (required)
  - **Type** (required)
  - **Active** checkbox
- Press **Save**. Creating an account also creates its initial administrator user from the fields above.
- Use **Edit** on a row to change an existing account's name, description, type or active flag.

### Creating an account manager

Each account row has an **Add** action in the **Add User** column. Click it to open the user dialog pre-linked to that account, then fill in the manager's details (email, password, name, and so on) and **Save**. This adds a manager-level user to that specific account without leaving System Administration.

### Changing an account's status

Accounts move through a lifecycle. The current state is shown as a coloured badge in the **Status** column:

- **Trial** — a new account on trial.
- **Active** — a fully operational account.
- **Suspended** — temporarily blocked (users see an "account not operational" screen).
- **Cancelled** — closed.
- **Archived** — retired and read-only.

Click **Change Status** on a row to open the **Change Status** dialog. The **New Status** dropdown only offers the transitions allowed from the current state:

- From **Trial** → Active, Suspended or Cancelled
- From **Active** → Suspended or Cancelled
- From **Suspended** → Active (reinstate), Cancelled or Archived
- From **Cancelled** → Active or Archived
- **Archived** is final — no further changes are offered, so the Change Status action does not appear.

Enter a **Reason** and press **Save**. A reason is **required** when moving an account to **Suspended** or **Cancelled**; for other transitions it is optional. Suspending or cancelling an account immediately stops its users from using the app (they see the "Account Not Available" screen — see [30-troubleshooting.md](30-troubleshooting.md)).

## API Clients

Integration clients allow external systems to connect to the platform, optionally acting as a linked user.

- Columns include **Name**, and a **Linked User**, plus edit/delete actions.
- Click the **+** icon to add a client. The **API Client Details** dialog collects (for a new client):
  - **Name** (required)
  - **Description**
  - **Secret** (required) — the client's credential
  - **Linked User** — optionally tie the client to an existing user (an "integration user")
- Press **Save**. When editing an existing client, only the linked-user selection can be changed; name, description and secret are set at creation.
- **Delete** removes a client after you confirm ("Are you sure you want to delete this client?").

Integration users are ordinary users flagged as integration accounts (created in Account Management → Users, or here via the linked-user field). They let a client act on behalf of a machine identity rather than a person.

## Service Client Permissions

Fine-grained rules that say which client may perform which action on which resource, optionally scoped to one account.

- Columns: **Client**, **Account** (or **All accounts**), **Resource**, **Action**, **Scope**, **Audience**, **Active**, **Effective Window**, and edit/delete actions.
- Click the **+** icon to add a permission. The dialog collects **Client**, an optional **Account** (leave blank for all accounts), **Resource**, **Action**, **Scope**, **Audience**, an **Active** flag, and an optional **Effective From** / **Effective To** window (required fields: client, resource, action, scope, audience).
- Use **Edit** to change a rule or the delete icon to remove it (you are asked to confirm).

## Unit Types

Define the categories of tracked units and the movement thresholds used to interpret their data.

- Click the **+** icon to add a type. The **Unit Type Details** dialog collects:
  - **Stopped Gap (Minutes)** (required) — how long without movement counts as stopped
  - **Max Time Gap (Minutes)** (required)
  - **Max Distance (Km)** (required)
  - **ACC Based** checkbox — whether stop/move is decided from the ignition (ACC) signal
- Press **Save**.

## Geocoding Providers

Configure the services used to turn coordinates into street addresses. Only one provider is active at a time.

- Columns: **Name**, **Type**, **Endpoint URI**, **Requests per Second**, **Active**, and actions.
- Click the **+** icon to add a provider. The **Geocoding Provider Details** dialog collects:
  - **Name** (required)
  - **Type** (required) — **Nominatim**, **OpenRouteService** or **Google**
  - **Endpoint URI** (required)
  - **API Key**
  - **Requests per Second** (default 1) and **Timeout (Seconds)** (default 5)
  - **Configuration (JSON)** — optional advanced settings
- Press **Save**.
- Row actions:
  - **Edit** the provider.
  - **Delete** it (confirm when asked).
  - **Activate** — shown only on providers that are not currently active. Activating a provider makes it the one used for address lookups (and deactivates the previous one).

## Account Features

Turn optional features on or off per account and set their subscription tier and storage settings. This is the master control that managers can only view in their own Account Management page.

- The list is grouped by account and shows each feature's **Account**, **Feature**, **Enabled** (Yes/No), **Tier**, and **Source**, with an **Edit** action.
- Click the **+** icon to add a feature to an account (**Add Feature to Account**): choose the **Account** and the **Feature**, then set the options below.
- Editing an existing row fixes the account and feature and lets you change:
  - **Enabled** — the on/off switch for that feature on that account.
  - **Tier** — the subscription tier (defaults to `default`).
  - A storage/cost value for certain features: **Storing Interval (Seconds)** for GPS integration, or **Retention Days** for position history.
- Press **Save**.

The features that can be managed include GPS integration, GPS position history, geofencing, trip management, driver mobile, public links, documents and notifications. When a feature is disabled for an account, its users do not see the related menu items and receive a "feature not enabled" message if they try to use it (see [30-troubleshooting.md](30-troubleshooting.md)).

## Support Grants

Time-boxed grants that let a support user access a specific account for troubleshooting, with a reason and a ticket reference for accountability.

- Columns: **Account**, **Support User Id**, **Reason**, **Ticket Reference**, **Access Level**, the start/end window, **Status**, and actions.
- Click the **+** icon to request a grant (**Support Grant Request**). The dialog collects:
  - **Account** (required) and **Support User Id** (required)
  - **Reason** (required) and **Ticket Reference** (required)
  - **Access Level** (defaults to `read`)
  - **Starts At** (required) and **Ends At** (required)
- Press **Save**.
- Row actions:
  - **Approve Support Grant** — approves a pending request; the status becomes approved. Available until the grant is approved or revoked.
  - **Revoke Support Grant** — cancels the grant immediately. Available until it is revoked.

A support grant is what lets a platform support user temporarily see and work inside another account — it is scoped by the access level and only valid for the time window and ticket you record, and every grant is visible here for review.
