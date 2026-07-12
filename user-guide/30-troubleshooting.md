# Troubleshooting

*Purpose: quick, symptom-first fixes for the problems administrators and operators run into most — sign-in trouble, missing features, blocked accounts, error messages, and vehicles that won't move on the map.*

Find your symptom below and follow the steps. If a fix points at a setting you cannot change, note the exact message and contact your administrator (or, for platform-wide issues, the platform support team).

## Contents

- [I can't log in](#i-cant-log-in)
- [The page says my account is not operational](#the-page-says-my-account-is-not-operational)
- [A feature is missing from my menu](#a-feature-is-missing-from-my-menu)
- ["This feature is not enabled for your account"](#this-feature-is-not-enabled-for-your-account)
- [Red error messages (toasts)](#red-error-messages-toasts)
- [My vehicles don't move on the map](#my-vehicles-dont-move-on-the-map)
- [A connectivity test fails](#a-connectivity-test-fails)
- [My report is empty or far too big](#my-report-is-empty-or-far-too-big)
- [I saved something but the dialog stayed open](#i-saved-something-but-the-dialog-stayed-open)
- [Browser security / certificate warnings](#browser-security--certificate-warnings)

---

## I can't log in

Sign-in problems have a few distinct causes. Work through them in order:

- **Wrong username or password.** Re-enter your credentials carefully (check Caps Lock). Passwords always contain at least **8 characters**, including **one uppercase letter**, **one lowercase letter** and **one number**.
- **Your account is locked.** After repeated failed sign-ins a user can be locked out. An account administrator can clear this from **Account Management → Users**: a locked user shows an **Unlock** button in the Status column (see [20-management.md](20-management.md#users)). Once unlocked, try again.
- **Too many attempts in a row (cooldown).** The portal limits repeated login attempts: after **3** attempts it makes you wait about **30 seconds** before it will start another sign-in. If nothing happens when you click sign in, wait half a minute and try once more.
- **Your session expired.** If you were signed in and suddenly get sent back to sign in, your session (token) simply timed out. Log in again. If it keeps happening immediately after signing in, your session could not be refreshed — wait a moment and retry.
- **"Authentication Failed" error page.** If sign-in is interrupted you may land on a full-screen **Authentication Failed** page. It explains the likely causes (the authentication service is temporarily unavailable, network problems, or an invalid/expired request). Wait for the **Retry in Ns** countdown to finish, then press **Retry Authentication**, or press **Go Back**. Specific variants:
  - A message about failing to exchange the authorization code means the authentication service was unreachable — retry shortly.
  - A message about no authorization code, or a mismatched request state (a security check that protects against stale or forged sign-in links), means the sign-in was interrupted or you used an old link — start a fresh sign-in rather than reusing a bookmarked callback URL. Retrying from this page starts a clean attempt.

If retries keep failing across several minutes, the authentication service may be down — contact your administrator.

## The page says my account is not operational

If you see a full-screen **Account Not Available** message — "This account is not currently operational. Please contact support for assistance." — with a **Status** shown at the bottom, your whole account has been put into a non-operational state (Suspended, Cancelled or Archived).

Only **Trial** and **Active** accounts can use the app. This is not something you can fix from inside the portal: **contact your administrator** (or the platform team) to have the account reinstated. Platform super administrators change account status from **System Admin → Accounts → Change Status** (see [21-system-administration.md](21-system-administration.md#changing-an-accounts-status)).

## A feature is missing from my menu

A section or menu item you expected is not there. Two common reasons:

- **Your role or policies don't include it.** Access to screens and actions is controlled by roles and policies. Ask an administrator to review your assignments — see [01-roles-and-permissions.md](01-roles-and-permissions.md).
- **The feature isn't enabled for your account.** Optional features (GPS integration, geofencing, trip management, documents, public links, notifications, and so on) only appear when they are switched on for your account. Menu items for a disabled feature are hidden automatically. You can see which features are on under **Account Management → Account Features** (view only). Turning one on is a subscription decision handled by the platform team (see [21-system-administration.md](21-system-administration.md#account-features)).

## "This feature is not enabled for your account"

If an action shows the message **"This feature is not enabled for your account."**, the underlying feature is switched off for your account. Nothing is broken — the capability simply is not part of your current plan. Ask your administrator to enable the feature (platform super administrators do this in **System Admin → Account Features**). See [21-system-administration.md](21-system-administration.md#account-features).

## Red error messages (toasts)

A red banner that appears briefly at the top-centre of the screen and fades after a few seconds is an error notification. Most are **transient server errors** — the action didn't go through this time.

- **Retry the action.** Many of these clear on a second attempt.
- If the message is **"This feature is not enabled for your account"** or **"This account is not currently operational"**, see the dedicated sections above — retrying won't help.
- If an operation keeps failing after several retries, note the exact wording and roughly when it happened, then **escalate to your administrator**. Repeated failures across different actions usually point to a service or connectivity problem rather than something you did.

## My vehicles don't move on the map

If units show old positions or don't update, the problem is almost always in the GPS integration chain. Check, in order, on the **GPS Integration** page (see [22-gps-integration.md](22-gps-integration.md)):

- **Is the operator enabled?** A disabled operator stops pulling data and shows health **Disabled**. Re-enable it.
- **Are the credentials working?** Use **Test Credential** on the operator. A failed test means the connection to the provider is broken (see below).
- **Is the operator healthy?** On the dashboard, check whether operators are **Degraded** or **Offline**, and look at **Recent Sync Runs** for **Failed** results and error codes, and at **Open GPS Alerts**.
- **Is the device still assigned to the unit?** If a device's assignment was ended, its unit stops receiving positions. Check **Device Assignments** — the link should be **Active**, not **Ended**. Re-assign the device if needed (see [20-management.md](20-management.md#assigning-a-device-to-a-unit)).
- **Trigger a sync** to force an update, and watch the result.

## A connectivity test fails

When **Test Credential** reports **"An error occurred while testing the credential"**, TrackHub could not reach the provider with the stored details. Check:

- The **URL** in the operator's **Credential** dialog is correct.
- The **Username**, **Password**, **Secret Key** / **Secret Key 2** match what the provider expects and haven't expired or been rotated.
- The provider itself is online.

Correct the details in the **Credential** dialog, save, and test again. See [22-gps-integration.md](22-gps-integration.md#credentials-and-testing-connectivity).

## My report is empty or far too big

- **Empty results.** The most common cause is the **filters** — the date range, unit selection or other criteria matched nothing. Widen the date range, pick the correct unit(s), and generate again. Also confirm the units actually reported data in that period.
- **Huge downloads.** A very wide date range or "all units" can produce a very large export. Exports are capped at **100,000 rows** — anything beyond that is cut off. Narrow the **From**/**To** window or select fewer units to keep the download complete and manageable.

For how to run reports, see [13-reports.md](13-reports.md).

## I saved something but the dialog stayed open

When a create/edit dialog stays open after you press **Save**, the save did **not** succeed — an error was shown (usually a red toast at the top of the screen). The dialog is deliberately kept open with your entries intact so you don't have to retype them.

- Read the error message, fix the cause (for example a missing required field, a validation error shown under a field, or a transient server error), and press **Save** again.
- Required fields are marked and will show a message if left blank; correct those first.

## Browser security / certificate warnings

In development or test environments, the portal and its services may use self-signed certificates, so your browser can show a "your connection is not private" or certificate warning. This is expected in those environments only. In a properly deployed production environment you should **not** see certificate warnings — if you do, stop and report it to your administrator rather than bypassing it.
