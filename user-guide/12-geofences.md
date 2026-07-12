# Geofences

*Draw named zones on the map — depots, client sites, danger areas — so you can see at a glance which units are inside them.*

**Contents**
- [What a geofence is](#what-a-geofence-is)
- [Opening the Geofence Manager](#opening-the-geofence-manager)
- [Creating a geofence](#creating-a-geofence)
- [Geofence details: name, type, colour](#geofence-details)
- [Editing a geofence](#editing-a-geofence)
- [Deleting a geofence](#deleting-a-geofence)
- [Finding a geofence in the list](#finding-a-geofence-in-the-list)
- [How geofences appear on the live map](#how-geofences-appear-on-the-live-map)

---

## What a geofence is

A geofence is an area you draw on the map and give a name, a type, and a colour. Once a zone exists, TrackHub can tell you which units are currently inside it — the **In Geofence** count on the [live map](10-live-map-and-dashboard.md#the-summary-cards) is exactly that: the number of units located within any of your geofences right now.

## Opening the Geofence Manager

Open **Geofences** from the left-hand menu. The screen has the map on the left and a list of your existing geofences on the right.

## Creating a geofence

1. On the map, click the **+** control (top of the map's control area) to start a new geofence.
2. **Draw the shape** by clicking points on the map to lay out the corners of the area (a polygon). You can adjust the corners while drawing.
3. When the shape looks right, click the **save (💾)** control — this appears on the map while you are drawing/editing.
4. A details form opens. Fill it in (see below) and click **Save**.

## Geofence details

The form has these fields:

- **Name** – required; how the zone is labelled.
- **Description** – optional free text.
- **Type** – required; choose what the zone represents. The available types are: Client Location, Construction Site, Danger Zone, Fuel Station, Garage, Hospital, Hotel, Office, Park, Parking Lot, Restricted Area, Retail Store, School, Warehouse.
- **Color** – required; the colour the zone is drawn in (Red, Blue, Green, Yellow, Orange, Purple, Pink, Brown, Black, White). Use colour to tell zone types apart at a glance.
- **Active** – tick to keep the geofence in use.

## Editing a geofence

Select the geofence (from the list or on the map), then use the map's edit control to reshape it: drag its corners to the new outline and click the **save (💾)** control to commit the shape. The details form reopens so you can also change the name, type, colour, or description; click **Save** to finish.

## Deleting a geofence

From the list on the right, choose the delete action for the geofence. A **Delete Geofence** confirmation appears — confirm to remove it. This cannot be undone.

## Finding a geofence in the list

Use the search box to filter the list on the right by name. Selecting an entry highlights the matching shape on the map.

## How geofences appear on the live map

Geofences are not shown on the live map until you turn the **geofence overlay** on there (for example via the pin icon on the **In Geofence** card — see [10-live-map-and-dashboard.md](10-live-map-and-dashboard.md#map-overlays)). With the overlay on, each geofence is drawn as a coloured shape in the colour you chose, and the **In Geofence** card tells you how many units are inside a zone at that moment.

---

*Role note: managing geofences requires geofence permissions. See [01-roles-and-permissions.md](01-roles-and-permissions.md).*
