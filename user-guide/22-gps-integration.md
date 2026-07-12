# GPS Integration

*Purpose: connect your account to your GPS tracking providers, keep the device list in sync, watch integration health, and understand what each status means.*

The **GPS Integration** page brings together everything about the link between TrackHub and your GPS provider(s). At the top is a health dashboard; below it are collapsible sections for operators, sync history, alerts, devices, assignments and retention. Click a heading to expand a section; the operators section has a **+** (add) icon.

Access depends on your role and on the GPS integration feature being enabled for your account — see [01-roles-and-permissions.md](01-roles-and-permissions.md) and [30-troubleshooting.md](30-troubleshooting.md).

## Contents

- [What an operator is](#what-an-operator-is)
- [Creating an operator](#creating-an-operator)
- [Credentials and testing connectivity](#credentials-and-testing-connectivity)
- [Enabling and disabling an operator](#enabling-and-disabling-an-operator)
- [Triggering a device sync](#triggering-a-device-sync)
- [The integration dashboard](#the-integration-dashboard)
- [Recent Sync Runs](#recent-sync-runs)
- [Open GPS Alerts](#open-gps-alerts)
- [Synchronized Devices](#synchronized-devices)
- [Device Assignments](#device-assignments)
- [Position Retention](#position-retention)

---

## What an operator is

An **operator** is a configured connection to a GPS provider — the account, server and credentials TrackHub uses to pull devices and positions from a tracking platform. Each operator speaks one **protocol** (the provider's integration type). The supported protocols are:

- **COMMAND_TRACK**
- **TRACCAR**
- **GEOTAB**
- **GPS_GATE**

You can have several operators (for example one per provider or per provider account).

## Creating an operator

In the **GPS Operators** section, click the **+** icon. The **Operator Details** dialog collects:

- **Name** (required)
- **Description**
- **Phone Number**, **Email Address**, **Address**, **Contact Name**
- **Sync Interval (min)** — how often the operator is synchronised automatically (defaults to 30)
- **Protocol** (required) — one of the protocols listed above

Press **Save**. The new operator appears in the list showing its protocol, sync interval, enabled state, health, last successful sync and last modified time.

## Credentials and testing connectivity

Each operator needs credentials before it can connect. In the operator's row, click **Credential** (the key action). The **Credential** dialog collects:

- **URL** (required) — the provider's endpoint
- **Username**
- **Password**
- **Secret Key** and **Secret Key 2** (used by providers that authenticate with keys)

Fill in the fields your provider requires and **Save**.

To check the connection, click the **Test Credential** action (the check mark) on the operator's row. A dialog reports the result:

- **The credential was successfully tested** — TrackHub reached the provider with the stored credentials.
- **An error occurred while testing the credential** — the connection failed. This usually means the URL is wrong, the username/password/keys are incorrect or expired, or the provider is unreachable. Re-open the **Credential** dialog, correct the details and test again.

## Enabling and disabling an operator

Each operator has an **Enable** / **Disable** action (the power action) in its row. Disabling an operator stops it from being synchronised automatically and marks its health as **Disabled**; its devices stop receiving new positions. Enabling it resumes normal operation. Use disable when you want to pause a provider without deleting its configuration.

You can also **Edit** an operator's details, or **Delete** it (you are asked to confirm).

## Triggering a device sync

A sync pulls the current device list (and recent positions) from the provider on demand, instead of waiting for the automatic interval.

- **Trigger Sync** (the sync action) on an operator's row starts a synchronisation immediately. If it does not complete, a dialog appears: "Sync did not complete. Check provider connectivity and try again." — usually a sign of a credential or connectivity problem (test the credential as above).
- **Reset Sync** (the restart action) is a stronger option. It warns first: it deletes the synchronised devices for that operator and any units that existed only for those devices, then starts a fresh sync. Use it only when you want to rebuild that operator's device list from scratch.

## The integration dashboard

The panel at the top of the page summarises the state of your integration at a glance. It shows counts such as:

- **Operators (Enabled/Total)**, and how many are **Healthy**, **Degraded** and **Offline**
- **Devices Total**, **Devices Assigned**, **Devices Unassigned**, **Devices Ignored**
- **Added (last 24h)**, **Sync OK (24h)**, **Sync Failed (24h)**
- **Average Sync Duration**, **Last Automatic Sync**, **Last Manual Sync**
- **Devices by Provider/Status** — a per-operator breakdown

**Operator health** (shown here and on each operator row) means:

- **Healthy** — syncing normally.
- **Degraded** — working but with problems (for example slow or partly failing syncs).
- **Offline** — not reachable / syncs are failing.
- **Disabled** — the operator has been turned off.
- **Unknown** — no health information yet.

## Recent Sync Runs

A history of the most recent synchronisations (the latest runs across your operators).

- Columns: **Operator**, **Trigger** (what started the run), **Result**, **Started**, **Completed**, **Devices (+/~/-)** (added / updated / removed), **Positions Accepted/Read**, and **Error Code**.
- **Result** values include **Succeeded**, **Partial** (finished with some problems), **Failed**, and **Running**/**Pending** (in progress). A failed run usually carries an **Error Code** to help diagnose the cause.

## Open GPS Alerts

Lists the open alerts raised by the GPS integration (up to the most recent 20).

- Columns: **Event Type**, **Severity**, **Status**, **Source Module**, and **Last Seen**.
- **Severity** ranges from **Critical** (most serious) through **High** and **Medium** to lower levels. Use this section to spot integration problems that need attention.

## Synchronized Devices

The devices discovered from your providers.

- Columns: **Name**, **ID**, **Serial Number**, **Status**, **First Seen**, **Last Seen**, and actions.
- Filter the list with the **Search** box, the **Status** filter, and the **Operator** filter, and with the **Show unassigned only** and **Show recently added only** switches.

**Device status** means:

- **Unassigned** — a device that is not linked to a unit yet (shown for both newly seen and available devices).
- **Assigned** — linked to a unit.
- **Ignored** — deliberately hidden from normal views.
- **Removed** / **Missing** — no longer reported by the provider.

Row and bulk actions:

- **Ignore** / **Unignore** — hide or unhide a device. **Bulk Ignore** / **Bulk Unignore** apply to every device currently shown by your filters.
- **Delete** — remove a synchronised device (it warns first; assignment history stays in the audit logs).

## Device Assignments

Links between GPS devices and your units. This section is described in full — including what **Primary** and **Priority** mean and how to end an assignment — under [20-management.md](20-management.md#assigning-a-device-to-a-unit). In short: choose a unit and an unassigned device and press **Assign Device**; use **End Assignment** to stop an active link.

## Position Retention

Shows how long position history is kept and how often positions are stored. These values come from your subscription and are **read-only** for managers.

- The note reads: "These storage settings depend on your subscription plan and are managed by the administrator."
- Fields shown: **Position History** (whether history is enabled, Yes/No), **Retention Days**, and **Storing Interval (Seconds)**.

To change these, the platform team adjusts your account's GPS features in System Administration (see [21-system-administration.md](21-system-administration.md)).
