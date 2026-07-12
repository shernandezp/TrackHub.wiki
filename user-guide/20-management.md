# Account Management

*Purpose: everything an account administrator or manager can configure for their own account — users, groups, units, drivers, points of interest, documents, notifications, branding and audit — all from the **Account Management** page.*

The Account Management page is a single scrolling page made up of collapsible sections. Click a section heading to expand it; most sections load their data the first time you open them. Sections that let you add a new record show a **+** (add) icon on the section heading. This guide describes each section in the order it appears on the page.

Access to this page and to individual actions depends on your role and policies — see [01-roles-and-permissions.md](01-roles-and-permissions.md). If a section or button described here is missing, you probably do not have the matching permission, or the related feature is not enabled for your account (see [30-troubleshooting.md](30-troubleshooting.md)).

## Contents

- [Account](#account)
- [Branding](#branding)
- [Devices](#devices)
- [Units (transporters)](#units-transporters)
- [Assigning a device to a unit](#assigning-a-device-to-a-unit)
- [Users](#users)
- [Roles](#roles)
- [Policies](#policies)
- [Groups](#groups)
- [Points of Interest](#points-of-interest)
- [Account Features](#account-features)
- [Drivers](#drivers)
- [Audit Trail](#audit-trail)
- [Notification Rules](#notification-rules)
- [Alert Events](#alert-events)
- [Public Links](#public-links)
- [Documents](#documents)
- [Background Jobs](#background-jobs)

---

## Account

Shows your account's core details.

- Columns: **Name**, **Description**, **Type**, **Modified**, and an **Edit** action.
- Click **Edit** to open the **Account Details** dialog, change the **Name** (required) or **Description**, and press **Save**.

Account type, status and creation are handled by the platform team in System Administration — see [21-system-administration.md](21-system-administration.md).

## Branding

Customise how your account looks in the portal and on exports.

Fields:

- **Display Name** (required) — the name shown for your account.
- **Logo Document** — the identifier of the logo document to use.
- **Primary Color** (required) — a hex colour such as `#1A73E8`. A small colour swatch next to the field shows a live **Preview**; the value must be a valid 6-digit hex colour or the save is rejected.
- **Report / Export Header** — text placed at the top of generated reports and exports.

Press **Save** to apply. Some changes may only appear after the page is refreshed.

## Devices

Lists the raw tracking devices known to your account.

- Columns: **Name** (with device ID), **Serial Number**, **Description**, **Type**, and an action.
- The only action is **Delete**. Deleting asks you to confirm ("Are you sure you want to delete this device?").
- There is no "add device" button here — devices normally appear automatically when they are synchronised from your GPS provider (see [22-gps-integration.md](22-gps-integration.md)).

## Units (transporters)

A **Unit** is a tracked vehicle, asset, person or thing (the app labels these "Units"; some screens refer to them as transporters). This section lets you create and manage them.

- Columns include the unit **Name**, **Type**, and edit/delete actions.
- Click the **+** icon to add a unit. The **Unit Details** dialog asks for:
  - **Name** (required)
  - **Type** (required) — chosen from the list of unit types (car, truck, motorcycle, asset, and so on)
- Press **Save**.
- Use **Edit** to change a unit, or **Delete** to remove it (you are asked to confirm).

## Assigning a device to a unit

Linking a GPS device to a unit is done on the **GPS Integration** page, in the **Device Assignments** section (see [22-gps-integration.md](22-gps-integration.md)). It is described here because it connects your devices to your units.

To assign a device:

1. Open **Device Assignments**.
2. Pick the **Unit to receive the device** and an **Unassigned GPS device** (only devices not already assigned to a unit are listed).
3. Press **Assign Device**.

The assignment table shows, for each link:

- **Primary** — Yes/No. The primary device is the main source of position data for that unit. When you assign a device from the portal it is created as the primary device.
- **Priority** — a number used to order multiple devices on the same unit (lower numbers are considered first). Portal-created assignments use priority 0.
- **Status** — **Active** (in effect), **Ended** (stopped), or **Superseded** (replaced by a newer assignment).
- **Effective From** / **Effective To** — the time window the assignment is valid.

**Ending an assignment:** for an **Active** assignment, press **End Assignment**. You are prompted for a reason, then the link is closed (its status becomes **Ended**) and the device becomes available to assign again. Use **Show All** / **Show Active Only** to include or hide ended assignments.

## Users

Manage the people who can sign in to your account.

- Columns: **Username** (with email), **First Name**, **Last Name**, **Status**, an **Action** column, and a **Password** column.
- Click the **+** icon to add a user. The **User Details** dialog collects:
  - **Email Address** (required)
  - **Password** (required, shown only when creating a new user)
  - **Username**
  - **First Name** (required), **Second Name**, **Last Name** (required), **Second Surname**
  - **Date of Birth**
  - **Active** and **Integration User** checkboxes
- Press **Save**.

Row actions:

- **Edit** — reopen the User Details dialog to change the person's details (the password field is hidden when editing).
- **Delete** — remove the user (you are asked to confirm).
- **Password** (in the Password column) — opens the **Update Password** dialog; type a new password and **Save**.
- **Unlock** — appears in the **Status** column only when a user is currently locked out (for example after too many failed sign-ins). Click it to unlock the account immediately. Users who are not locked show **Active**.

Passwords must contain at least **8 characters**, including **one uppercase letter**, **one lowercase letter** and **one number**.

Which roles and policies a user has are assigned in the **Roles** and **Policies** sections below.

## Roles

Roles group permissions together (for example Manager, User, Administrator). Use this section to control which users hold each role.

- The section lists the roles available in your account.
- Selecting a role opens the **Assign Role** dialog, which shows the users currently assigned to that role. Inside the dialog:
  - Pick a user from the dropdown and add them to the role.
  - Select one or more listed users and remove them from the role.
  - Close the dialog when finished.

For what each role can do, see [01-roles-and-permissions.md](01-roles-and-permissions.md).

## Policies

Policies are fine-grained permission sets (such as Full Access, Manage Users, Read Only, Limited Update, Audit). This section controls which users hold each policy.

- The section lists the policies available in your account.
- Selecting a policy opens the **Assign Policy** dialog, which works like the role dialog: add a user from the dropdown, or select listed users and remove them, then close.

See [01-roles-and-permissions.md](01-roles-and-permissions.md) for how roles and policies combine.

## Groups

Groups let you organise units and users together (for example by branch or region).

- Columns include the group **Name**, **Description**, and actions.
- Click the **+** icon to add a group. The **Group Details** dialog asks for **Name** and **Description** (both required); **Save**.
- Row actions:
  - **Edit** the group's name/description.
  - **Delete** the group (confirm when asked).
  - **Assign Unit** — opens the unit allocator: add units to the group from the dropdown, or select listed units and remove them.
  - **Assign User** — opens the user allocator: add users to the group from the dropdown, or select listed users and remove them.

## Points of Interest

Points of Interest (POIs) are named locations you can show on the map, such as client sites, warehouses, fuel stations or workshops.

- Columns: **Name**, **Type**, **Coordinates**, **Group**, **Active**, and edit/delete actions.
- Click the **+** icon to add a POI. The **Point of Interest Details** dialog collects:
  - **Name** (required)
  - **Description**
  - **Type** (required) — Client Site, Warehouse, Fuel Station, Toll Booth, Rest Area, Workshop, Port or Other
  - **Latitude** (required) — a number between -90 and 90
  - **Longitude** (required) — a number between -180 and 180
  - **Address**
  - **Color** and **Group** (optional)
  - **Active** checkbox
- Press **Save**. You enter the coordinates and address yourself; the dialog validates that latitude and longitude are within range.
- Use **Edit** or **Delete** on any row (deletion asks you to confirm).

## Account Features

A read-only list of the optional features provisioned for your account (such as GPS integration, position history, geofencing, trip management, driver mobile, public links, documents and notifications).

- Columns: **Feature**, **Enabled** (Yes/No), **Tier**, **Source**, and **Modified**.
- Managers can only view this list. Turning features on or off is a subscription decision handled by the platform team in System Administration (see [21-system-administration.md](21-system-administration.md)).

## Drivers

Manage the drivers associated with your units.

- Columns include the driver's details and actions.
- Click the **+** icon to add a driver. The **Create Driver** dialog collects:
  - **Name** (required)
  - **Phone**
  - **Document Type** and **Document Number**
  - **Employee Code**
  - **License Number** and **License Expires At** (date)
  - **Default Transporter** (the unit this driver usually operates)
  - **Active** checkbox
- Press **Save**. Editing an existing driver opens the same dialog titled **Update Driver**.

## Audit Trail

A read-only record of security-relevant actions taken in your account, so you can see who did what.

- Columns: **Action**, **Actor** (who performed it), **Resource** (what was affected), **Result** (for example success or failure), and **Occurred At**.
- The list is for review only; there are no actions to take here.

## Notification Rules

Define rules that send notifications when specific events happen.

- Columns: **Key**, **Type**, **Status** (enabled Yes/No), **Modified**, and actions.
- Click the **+** icon to add a rule. The **Create Notification Rule** dialog collects a **Key**, **Type**, **Trigger Event**, and optional recipient/channel/throttling/configuration settings, plus an **Enabled** flag; press **Create Rule**.
- Row actions:
  - **Edit** an existing rule (**Update Notification Rule**).
  - **Disable** an enabled rule.

For a broader overview of alerts and notifications, see [14-alerts-and-notifications.md](14-alerts-and-notifications.md).

## Alert Events

Shows alerts raised for your account and lets you work through them.

- Columns: **Type**, **Status**, **Modified**, and actions.
- Row actions:
  - **Acknowledge Alert** — marks an open alert as seen (available until it is acknowledged or resolved).
  - **Resolve Alert** — marks the alert as resolved (available until it is resolved).

## Public Links

Public links (share tokens) let you grant limited, time-boxed access to a specific resource without a login.

- Columns: **Resource**, **Scopes**, **Expires At**, **Access Count**, **Status**, and an action.
- The **+** (create) icon appears only when the public-links feature is enabled for your account. The **Create Public Link** dialog collects:
  - **Resource Type** (required)
  - **Resource Id** (required)
  - **Scopes (comma separated)** (required)
  - **Purpose**
  - **Expires At** (required)
- After you create a link, the portal shows the **Public Link Token** once. Copy it immediately — the warning "Copy this token now. It will not be shown again." means it cannot be retrieved later.
- **Access Count** shows how many times the link has been used.
- **Revoke Public Link** immediately disables an active link. Once revoked, a link shows a revoked status and cannot be used again. You can list and revoke existing links even when creating new ones is not enabled.

## Documents

Store and manage documents. This section has three sub-sections, each a collapsible panel.

**Document Library** — search across your account's documents.

- Filter by **Type** (category) and/or **Status**, then press the search button.
- Columns: **File Name** (or title), **Owner**, **Type**, **Classification**, **Status**, **Scan Status**, and a **Download** action when the document is available.

**Expiring Documents** — a dashboard of documents nearing expiry.

- Columns: **Type**, **Owner**, **Expires At**, **Status**.

**Document Types** — configure the categories your account uses (visible add button when the documents feature is enabled).

- Columns: **Type**, **Required**, **Tracks Expiration**, **Default Validity (days)**, **Status**, and an action.
- The **+** icon opens the type dialog: set a **Type** (category, required), a display **Title**, a **Default Validity (days)**, and the **Required** and **Tracks Expiration** flags. Press **Save**.
- The block action on a row disables that type.

**Uploading, versions and sharing.** Documents are usually uploaded from the detail panel of the thing they belong to (for example a unit or driver), using an embedded documents panel that offers:

- **Upload Document** — drag a file onto the drop area ("Drag and drop a file here, or click to select") or click to browse, then choose a **Type** (category), **Classification** (Public, Internal, Confidential or Legal), an optional **Title**, and an optional expiry date. Press **Save**.
- **New Version** — upload a replacement file for an existing document; you can add a **Reason**. The **Version** column tracks the current version number.
- **Download** — download the current file.
- **Share** — create a public share link for the document. Set a **Purpose** and an **Expires At**, then **Save**; the share URL is shown once with the warning "Copy this link now. The token will not be shown again."
- **Void** — mark a document void.
- **Remove Reference** — remove the document from that owner.

**What Scan Status means.** Every uploaded document is virus-scanned. The status tells you whether it is safe to use:

- **Clean** — the file passed the scan and can be downloaded.
- **Quarantined** — "Scanning — available once clean." The file is still being checked and is not yet downloadable.
- **Infected** or **Failed** — "Blocked: failed virus scan." The file did not pass and is blocked from download.

## Background Jobs

A read-only view of the automated jobs that run for your account (for example scheduled maintenance, expiry checks or synchronisation tasks).

- Columns: **Job**, **Status**, **Attempts**, **Started At**.
- This is for visibility only; there are no actions. If a job repeatedly fails, contact your administrator.
