# Roles and Permissions

> Who can see and do what in TrackHub: the three portal roles, how account features hide or show parts of the app, and what happens when an account is suspended.

## Contents

1. [The three kinds of sign-in](#the-three-kinds-of-sign-in)
2. [The three portal roles](#the-three-portal-roles)
3. [What each role sees in the left menu](#what-each-role-sees-in-the-left-menu)
4. [Account features that switch parts of the app on or off](#account-features-that-switch-parts-of-the-app-on-or-off)
5. [Account status: what a suspended account looks like](#account-status-what-a-suspended-account-looks-like)
6. [Quick reference matrix](#quick-reference-matrix)

---

## The three kinds of sign-in

TrackHub recognises different kinds of "who is asking". Only the first one uses this web portal:

- **User** — a person who signs in to the TrackHub web portal (an administrator, a manager, or an everyday operator). **This guide is about Users.**
- **Driver** — a field driver who signs in through the **mobile app**, not this portal. Drivers do not see the portal screens described here.
- **Service Client** — a machine-to-machine integration (another system connecting automatically). No person signs in as a Service Client, and it never uses the portal.

Because every portal screen is reserved for **Users**, Drivers and Service Clients are never shown the portal even if they reach its address.

---

## The three portal roles

Every portal user is given one or more **roles**. TrackHub ships with three standard roles:

| Role | Who it is for | In plain terms |
|------|---------------|----------------|
| **Administrator** | Platform-level super administrator | Can do everything, across every account, including platform-wide administration. |
| **Manager** | Account administrator | Runs their own account: units, users, devices, groups, GPS providers, documents, and more. |
| **User** | Everyday operator | Uses the day-to-day screens — sees the live map, runs reports, and works with the zones and points they are allowed to see. |

You can check which roles you have on your **Profile** screen, in the **Roles** card. Your account also lists any access **Policies** you belong to (named groupings such as **Full Access**, **Manage Users**, **Read Only**, **Limited Update**, and **Audit**), shown in the **Policies** card next to it.

**What the roles unlock in the menu:**

- Being an **Administrator** unlocks the **System Admin** area.
- Being a **Manager** unlocks the **Account Management** and **GPS Integration** areas, and the **Account Settings** gear button in the bottom-right corner.
- Everyone with portal access (including plain **Users**) can reach the **Dashboard**, **Reports**, **Geofences** (when enabled), and their own **Profile**.

> In a typical setup an Administrator is also a Manager, so an Administrator sees everything a Manager sees **plus** the System Admin area.

TrackHub decides what you can see by asking the security service, in the background, whether you are an administrator and whether you are a manager. You do not set this yourself; it comes from the roles you have been given.

---

## What each role sees in the left menu

| Left-menu item | Everyday **User** | **Manager** | **Administrator** |
|----------------|:-----------------:|:-----------:|:-----------------:|
| **Dashboard** (live map) | Yes | Yes | Yes |
| **Reports** | Yes | Yes | Yes |
| **Geofences** *(only if geofencing is enabled)* | Yes | Yes | Yes |
| **Profile** | Yes | Yes | Yes |
| **Account Management** | — | Yes | Yes |
| **GPS Integration** | — | Yes | Yes |
| **Account Settings** gear button (bottom-right) | — | Yes | Yes |
| **System Admin** | — | — | Yes |

If you try to open a screen your role does not allow, TrackHub simply returns you to the **Dashboard**.

### What lives inside the manager and admin areas

**Account Management** (Managers and Administrators) gathers the tools for running your own account, including:

- **Account** details and **Branding**
- **Devices**, **Units**, and **Groups**
- **Users**, **Roles**, and **Policies**
- **Points of Interest**
- **Account Features** (view only — see below)
- **Drivers**
- **Audit Trail**
- **Notification Rules** and **Alert Events**
- **Public Links**
- **Documents**
- **Background Jobs**

**GPS Integration** (Managers and Administrators) is the control room for your GPS providers: an overview dashboard, **GPS Operators**, **Synchronized Devices**, **Device Assignments**, **Position Retention**, **Recent Sync Runs**, and **Open GPS Alerts**.

**System Admin** (Administrators only) is for running the whole platform across accounts, including **Accounts**, **Account Features**, **Support Grants**, **API Clients**, **Service Client Permissions**, **Geocoding Providers**, **Transporter Types**, plus platform-level **Roles** and **Policies**.

---

## Account features that switch parts of the app on or off

Separate from your personal role, **your whole account** has a set of **features** that can be switched on or off (usually as part of your subscription plan). When a feature is off, the related screens or buttons are **hidden for everyone** in the account — regardless of role.

You can see which features your account has under **Account Management → Account Features**. Managers can *view* this list, but turning features on or off is a billing decision handled by the platform administrator.

The account features are:

| Feature | What it controls |
|---------|------------------|
| **GPS Integration** (`gps.integration`) | The GPS provider synchronisation tooling and its position-retention settings. |
| **Position History** (`gps.positionHistory`) | Storing and replaying a unit's past track ("TrackHub" history playback). |
| **Geofencing** (`geofencing`) | The whole **Geofences** menu item and map zones. When off, Geofences disappears from the left menu. |
| **Trip Management** (`trip-management`) | Trip and route-planning capabilities. |
| **Driver Mobile** (`driver-mobile`) | The field driver mobile app for your account. |
| **Public Links** (`public-links`) | Creating shareable public links (for example, to share a document or a live view). |
| **Documents** (`documents`) | The document management surfaces (uploading, sharing, and tracking files). |
| **Notifications** (`notifications`) | Notification rules and alert delivery. |

So what you can see is decided by **two things together**: your **role** (are you a User, Manager, or Administrator) **and** your account's **features** (which capabilities are switched on).

---

## Account status: what a suspended account looks like

Every account is in one of five states. This affects whether anyone in the account can use TrackHub at all.

| Status | Can people use the app? |
|--------|-------------------------|
| **Trial** | Yes — full access during the trial period. |
| **Active** | Yes — normal, full access. |
| **Suspended** | No — the app is blocked (see below). |
| **Cancelled** | No — the app is blocked. |
| **Archived** | No — the app is blocked. |

When your account is **Suspended**, **Cancelled**, or **Archived**, signing in does **not** bring you to the Dashboard. Instead, every user in the account sees a single **"Account Not Available"** screen with the message:

> *"This account is not currently operational. Please contact support for assistance."*

along with the current **Status**. No menus, maps, reports, or management tools are available until the account is returned to **Active**. If you see this screen, contact your TrackHub support or account administrator.

---

## Quick reference matrix

| Capability | User | Manager | Administrator | Also needs an account feature? |
|------------|:----:|:-------:|:-------------:|--------------------------------|
| See the live map (Dashboard) | Yes | Yes | Yes | — |
| Run and export Reports | Yes | Yes | Yes | — |
| View and manage Geofences | Yes | Yes | Yes | Geofencing |
| Replay a unit's past track | Yes | Yes | Yes | Position History |
| Edit own Profile & password | Yes | Yes | Yes | — |
| Manage units, devices, users, groups | — | Yes | Yes | — |
| Manage Documents | — | Yes | Yes | Documents |
| Create Public Links | — | Yes | Yes | Public Links |
| Notification rules & alerts | — | Yes | Yes | Notifications |
| GPS Integration control room | — | Yes | Yes | GPS Integration |
| Account Settings (map options) | — | Yes | Yes | — |
| Platform-wide System Admin | — | — | Yes | — |

*A dash means the item is not shown for that role. "Yes" still depends on the account being **Active** or in **Trial**; a Suspended, Cancelled, or Archived account blocks everything.*
