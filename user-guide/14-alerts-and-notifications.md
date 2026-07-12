# Alerts and Notifications

*Know when something needs attention — see recorded alert events, work through them, and set up rules that tell the right people automatically.*

**Contents**
- [Alert events vs error messages](#alert-events-vs-error-messages)
- [Where to see alerts](#where-to-see-alerts)
- [Working through an alert (acknowledge and resolve)](#working-through-an-alert)
- [Reading GPS alerts](#reading-gps-alerts)
- [Notification rules](#notification-rules)

---

## Alert events vs error messages

Two different things in TrackHub can look like "an alert":

- **Alert events** are recorded conditions that TrackHub keeps until someone deals with them — for example a problem with a GPS integration. They stay in a list with a **Status** and you work through them (below).
- **Error messages (toasts)** are the small pop-up notices that briefly appear in a corner when an action fails (for example a screen could not load). They are momentary reminders to retry — they are **not** stored and there is nothing to acknowledge.

The rest of this page is about **alert events**.

## Where to see alerts

There are two places, depending on what you need:

**1. Account Management → Alert Events**
Open **Account Management** from the left-hand menu and expand the **Alert Events** section. This is the working list where you acknowledge and resolve alerts. Columns:

- **Type** – what kind of event it is.
- **Status** – where the alert is in its lifecycle.
- **Modified** – when it was last updated.
- **Action** – the buttons to act on it.

**2. GPS Integration → Open GPS Alerts**
Open **GPS Integration** from the left-hand menu and expand the **Open GPS Alerts** section. This is a **read-only** view of the most recent open alerts that come from the GPS integration, so you can check connection health without leaving that screen. Columns:

- **Event Type**
- **Severity** – shown as a coloured badge: **Critical** (red), **High** (orange), **Medium** (blue), lower (grey).
- **Status**
- **Source Module** – which part of the system raised it.
- **Last Successful Sync / Last Seen** time.

To actually acknowledge or resolve an alert, use the **Alert Events** list in Account Management.

## Working through an alert

In **Account Management → Alert Events**, each open alert offers up to two actions:

- **Acknowledge Alert** – marks that you have seen it and are looking into it. Available while the alert is still open.
- **Resolve Alert** – marks it as dealt with. Available until the alert is resolved.

An alert you have acknowledged can still be resolved afterwards. Once an alert is **resolved**, no further actions are offered. The list refreshes after each action.

## Reading GPS alerts

The **Severity** badge tells you how urgent a GPS alert is at a glance — treat **Critical** (red) and **High** (orange) first. The **Source Module** and **Last Seen** columns help you see where the problem is and whether it is still happening. If GPS connections look wrong, the wider **GPS Integration** screen shows operator health and sync history to investigate further.

## Notification rules

Notification rules decide **who gets told, and how, when an event happens** — so you do not have to watch the alert list yourself. Find them in **Account Management → Notification Rules**.

Each rule in the list shows its **Key**, **Type**, whether it is enabled (**Status**), and when it was last **Modified**, with **Edit** and **Disable** actions.

To create one, use the add (**+**) control on the section and fill in the **Create Notification Rule** form:

- **Key** – a short identifier for the rule (required).
- **Type** – the kind of rule (required).
- **Trigger Event** – the event that fires the rule (required).
- **Recipient Selector** – who should be notified.
- **Channels** – how they are notified (entered in a structured/JSON format).
- **Throttling** – optional limits so people are not flooded with repeats (structured/JSON).
- **Configuration** – optional extra settings (structured/JSON).
- **Enabled** – tick to switch the rule on.

Click **Save** to create the rule, or **Update Notification Rule** when editing. Use **Disable** on an enabled rule to switch it off without deleting it.

> Notification rules are an advanced setup: the **Channels**, **Throttling**, and **Configuration** fields expect structured (JSON) values, so they are normally configured by an administrator. If you are unsure what to type, ask whoever manages your account.

---

*Role note: Alert Events and Notification Rules live under Account Management and require the corresponding management permissions. See [01-roles-and-permissions.md](01-roles-and-permissions.md).*
