# Reports

*Generate an Excel report about your fleet — positions, geofence activity, GPS integration health — filtered to the units and dates you care about.*

**Contents**
- [Opening Reports](#opening-reports)
- [Choosing a report](#choosing-a-report)
- [The report catalogue](#the-report-catalogue)
- [Filling in the filters](#filling-in-the-filters)
- [Generating the Excel file](#generating-the-excel-file)
- [The 100,000-row limit](#the-100000-row-limit)

---

## Opening Reports

Open **Reports** from the left-hand menu.

## Choosing a report

At the top is a **Select Report** dropdown. Pick the report you want; the first available report is selected for you. The **filter panel below adapts to the report you choose** — some reports need a unit and a date range, others need nothing.

The list of reports you can pick from depends on your account and permissions (see [01-roles-and-permissions.md](01-roles-and-permissions.md)), so you may see fewer than the full catalogue below.

## The report catalogue

The reports TrackHub can offer include:

**Fleet / activity reports**
- **Units Report** – a snapshot of your units.
- **Position Record** – recorded positions for a unit over a date range.
- **Units in Geofence** – which units are inside geofences.
- **Geofence Events** – geofence entry/exit activity for a unit over a date range.

**GPS integration reports** (about the health of your GPS operator connections and devices)
- **GPS Integration Dashboard**
- **GPS Operator Health**
- **GPS Sync History**
- **GPS Synchronized Devices**
- **GPS Recently Added Devices**
- **GPS Unassigned Devices**
- **GPS Ignored Devices**
- **GPS Device Assignment Audit**
- **GPS Credential Rotation Audit**
- **GPS Position History**

## Filling in the filters

The filter panel only shows the fields a report actually needs:

- **Position Record** and **Geofence Events** show a **Unit** selector plus **From** and **To** date-and-time pickers. Pick the unit and the range you want to report on.
- **Units Report** and **Units in Geofence** need no filters — just generate them.
- Other reports generate without extra filters in the panel.

Field meanings:
- **Unit** – restricts the report to a single unit.
- **From** / **To** – the start and end of the reporting period.

## Generating the Excel file

Click **Generate Report**. TrackHub builds the report on the server and downloads it as an Excel (`.xlsx`) file named after the report. Open it in Excel, Google Sheets, or any spreadsheet app.

## The 100,000-row limit

Reports are capped at **100,000 rows** per export. If your chosen filters would produce more than that (for example a very wide date range on a high-volume position report), narrow the date range or the unit selection and try again. Choosing a tighter **From**/**To** window is the usual fix.

---

*Role note: which reports appear, and the data inside them, are limited to what your role and groups allow. See [01-roles-and-permissions.md](01-roles-and-permissions.md).*
