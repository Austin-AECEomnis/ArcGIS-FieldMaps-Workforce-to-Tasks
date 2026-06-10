# 📱 ArcGIS Field Maps: Workforce to Tasks

**Mobile Data Collection and Field Workforce Management**
**Telephone Pole Condition Inspection — Boerne, TX**

---

## 📋 Overview

In Q4 2026, Esri will officially retire ArcGIS Workforce. The Tasks capability in ArcGIS Field Maps is the designated replacement, offering a more integrated and flexible experience for field workforce management within the same app used for mobile data collection.

This repository documents a complete end-to-end Field Maps deployment built around the Tasks workflow. It covers hosted feature layer schema design, smart form configuration, two-map architecture, task assignment, mobile data collection, and field-to-office sync verification — the full operational stack a GIS administrator would configure when standing up a Field Maps deployment for a field crew.

The use case is a telephone pole condition inspection workflow. The asset type is immediately recognizable infrastructure with direct relevance to utility, AEC, and municipal GIS roles. Four poles in the Boerne, TX area were inventoried with condition, material, attachment count, and lean assessment attributes.

---

## ⚙️ Requirements

| Requirement | Detail |
|-------------|--------|
| Platform | ArcGIS Online (AGOL) |
| Tool | ArcGIS Field Maps Designer |
| Mobile App | ArcGIS Field Maps (iOS or Android) |
| License | ArcGIS Online with Field Maps Designer included |
| Account | AGOL organizational account |

---

## 🗂️ AGOL Items Created

| Item | Type | Sharing |
|------|------|---------|
| Telephone_Pole_Inspection | Hosted Feature Layer (source, editable) | Private |
| Telephone_Pole_Inspection view | Hosted Feature Layer View (read-only) | Public |
| Telephone Pole Inspection | Web Map | Public |
| Telephone Pole Inspection - Field Collection | Web Map | Private |

The two-map, two-layer architecture is a deliberate design decision. See the [Two-Map Architecture](#two-map-architecture) section for full rationale.

---

## 🧱 Schema Design

The hosted feature layer was created from scratch in AGOL Content using the Define your own option under New Item > Feature Layer. Geometry type: Point.

Nine attribute fields were defined in addition to the system-managed OBJECTID and GlobalID:

| Field Name | Display Name | Type | Length | Allow Null | Notes |
|------------|-------------|------|--------|------------|-------|
| pole_id | Pole ID | String | 10 | No | Inspector-assigned. Format: TP-001 |
| pole_material | Pole Material | String | 20 | No | Coded value domain |
| condition | Condition | String | 10 | No | Coded value domain |
| attachment_count | Attachment Count | Integer | — | Yes | Count of lines or equipment |
| lean_observed | Lean Observed | String | 10 | No | Coded value domain. Default: None |
| inspection_notes | Inspection Notes | String | 250 | Yes | Open text, optional |
| inspector_name | Inspector Name | String | 50 | No | — |
| inspection_date | Inspection Date | Date Only | — | No | — |
| inspection_status | Inspection Status | String | 20 | No | Coded value domain. Ties to Tasks workflow |

**On GPS metadata, Z-values, and M-values:** All three optional settings were left unchecked at layer creation. GPS metadata fields add positional quality data relevant to high-accuracy GNSS workflows but add noise for a standard phone-based collection. Z-values apply to 3D subsurface assets, not surface-mounted poles. M-values apply to linear referencing workflows. None are applicable here.

**On field descriptions:** AGOL carries field descriptions entered during schema creation into the Field Maps Designer form automatically. Writing accurate descriptions at schema creation time reduces form configuration work downstream.

When Tasks is enabled on the map, seven additional system fields are automatically added to the schema:

| Field Name | Purpose |
|------------|---------|
| esritask_type | Task type/title display in mobile app |
| esritask_assignee | AGOL username of assigned mobile worker |
| esritask_status | Task completion state managed by Tasks engine |
| esritask_priority | Priority level |
| esritask_duedate | Due date |
| esritask_description | Task description |
| esritask_notes | Task notes |

These fields are managed by the Tasks engine and are not intended for inspector input. See [Form Configuration](#form-configuration) for how they are handled in the form.

---

## 🗺️ Two-Map Architecture

Two separate Field Maps maps are configured to implement a public/private split that mirrors real organizational deployments:

**Telephone Pole Inspection (public)**
References the read-only view layer. Shared to Everyone. This is the portfolio-facing map that can be viewed by anyone without an AGOL login. Recruiters and stakeholders access the collected data through this map.

**Telephone Pole Inspection - Field Collection (private)**
References the editable source layer. Stays private. This is the map loaded on the inspector's phone for data collection and task management.

**Why this split matters:** Sharing an editable layer publicly in AGOL requires explicitly approving public data collection, which opens the layer to anonymous submissions. The view layer approach solves this cleanly: the source data stays protected, and the public map exposes a read-only snapshot. This is the pattern real organizations use for any publicly visible field data.

**Creating the view layer:** From the source layer item page in AGOL Content, use the three-dot overflow menu to select Create View Layer. On the view layer Settings tab, confirm Enable editing is toggled Off. Set sharing to Everyone (public).

---

## 📝 Form Configuration

Smart form configuration is done in Field Maps Designer at fieldmaps.arcgis.com. Open the target map, click the dropdown arrow next to Add Data to access your content and add the layer, then select the layer in the Forms panel to open the form builder.

> **UI quirk:** Clicking the words "Add Data" opens the layer selector. Clicking the dropdown arrow next to Add Data opens a different content selector. The behavior is the reverse of standard UI conventions where the arrow is the interactive element. Click the label text, not the arrow.

Each field was configured with the following input types:

| Field | Input Type | Required | Notes |
|-------|-----------|----------|-------|
| pole_id | Text - Single line | Yes | Placeholder: e.g. TP-001 |
| pole_material | Combo box | Yes | Values: Wood, Steel, Concrete, Unknown |
| condition | Combo box | Yes | Values: Good, Fair, Poor, Failed |
| attachment_count | Integer | No | Placeholder: Enter number of attachments |
| lean_observed | Combo box | Yes | Values: None, Slight, Moderate, Severe |
| inspection_notes | Text - Multiline | No | Placeholder: Enter any additional observations |
| inspector_name | Text - Single line | Yes | — |
| inspection_date | Date | Yes | — |
| inspection_status | Combo box | Yes | Values: Pending, In Progress, Complete |

**Coded value domains** for combo box fields are entered in Field Maps Designer at the form level. Label and Code are set identically (e.g., Label: Wood, Code: Wood) to keep stored values human-readable without requiring a lookup table to decode exported data.

**esritask_ system fields:** All seven system fields were added to the form canvas using Add all fields, then each was set to Visible: Off. These fields are managed by the Tasks engine and keeping them hidden produces a clean inspector interface.

> **Important:** The esritask_assignee field must be made temporarily visible when populating task assignments. See [Known Quirks](#known-quirks-and-troubleshooting) for the full resolution sequence.

**Templates tab:** Under the Templates tab in Field Maps Designer, set the default values for the New Feature template:

- Display name: New Telephone Pole Inspection
- Lean Observed: None
- Inspection Status: Pending

These defaults reduce required taps in the field for the most common inspection scenario.

> **UI quirk:** View layer form configuration does not inherit from the source layer form. If you add a view layer to a second map, the form must be configured independently from scratch even though the schema is identical. The coded value domains defined on the schema fields do carry over, reducing rework on dropdown values.

---

## ✅ Tasks Configuration

Tasks is the capability in ArcGIS Field Maps that replaces ArcGIS Workforce (retiring Q4 2026). It adds a task assignment and tracking layer on top of the data collection workflow, enabling GIS administrators to assign work orders to specific mobile workers, track completion status, and provide in-app navigation to each asset.

**Enabling Tasks:** On the Tasks tab in Field Maps Designer, click Enable Tasks and select Start with custom status values. Enter three values matching the inspection_status field schema:

| Label | Code |
|-------|------|
| Pending | Pending |
| In Progress | In Progress |
| Complete | Complete |

Using custom status values that match the inspection_status field schema produces a consistent vocabulary across both the Tasks engine and the attribute data. The default Esri status values were not used.

**Adding mobile workers:** Under Task settings > Task assignee > Manage mobile workers, add the inspector as an assignee. The Code (stored value) must be the AGOL username, not the display name. The label can be the human-readable name.

| Label | Code |
|-------|------|
| Austin Berlin | austinberlin_aece |

**Creating task assignments:** Tasks are created in Map Viewer by an administrator, not from within Field Maps Designer or the mobile app. Open the field collection map in Map Viewer, click Edit, place a point at the asset location, and populate the attribute fields including esritask_assignee and esritask_status.

> **Note on parallel status fields:** The inspection_status field and the esritask_status field operate independently. The inspection_status field reflects what the inspector entered in the form. The esritask_status field is managed by the Tasks engine. They are not automatically synchronized. In a production deployment, an Arcade expression could keep them in sync. For this demonstration both fields are populated manually to maintain consistency.

---

## 📡 Data Collection Patterns

Field Maps supports two distinct collection patterns depending on whether asset locations are known in advance:

**Pattern 1 — Pre-populated assets**
The GIS administrator loads known asset locations from an existing inventory before field deployment. The inspector opens the map, navigates to each pre-existing point, and updates or verifies the attributes on arrival. Common when an organization already maintains an asset registry and is conducting condition reassessments or periodic inspections.

**Pattern 2 — Field capture from scratch**
The inspector travels to each asset location, taps the plus button in the Field Maps app to place a new point at the current GPS location, and populates all attributes on the ground. Used for initial inventory builds or assets not yet in any registry.

This demonstration used Pattern 2 with desktop placement on high-resolution satellite imagery in Map Viewer to simulate field capture. In a production deployment the workflow executes identically using the Field Maps mobile app with device GPS. The data model, form configuration, task assignment, and sync architecture are unchanged regardless of capture method. The end result in the geodatabase is identical.

Four telephone pole inspection records were created representing poles in the Boerne, TX area:

| Pole ID | Material | Condition | Lean Observed | Status |
|---------|----------|-----------|--------------|--------|
| TP-001 | Wood | Good | None | Complete |
| TP-002 | Wood | Good | None | Complete |
| TP-003 | Wood | Good | None | Complete |
| TP-004 | Wood | Good | None | Complete |

---

## 📱 Mobile Verification

ArcGIS Field Maps was installed on iPhone and signed in with AGOL credentials. Both maps appeared immediately in the app home screen upon sign-in.

In the Telephone Pole Inspection - Field Collection map:

- All four assigned tasks confirmed visible in the Tasks list
- Task cards display status, assignee, and coordinates
- Get Directions navigation confirmed functional
- Full attribute form accessible by tapping into each task from the map

The Tasks list counter at the bottom of the map reflects assigned tasks for the signed-in user in real time.

---

## 🌐 CRS Handling

CRS is largely transparent to Field Maps users on both the administrator and field worker sides.

AGOL hosted feature layers store geometry in WGS84 Web Mercator (EPSG 3857) by default. Phone GPS reports coordinates in WGS84 geographic (EPSG 4326) and Field Maps reprojects on ingest. Neither the administrator configuring the layer nor the inspector collecting data in the field needs to manage projection during collection. An administrator in one state configuring a layer for inspectors in another state is working in the same coordinate system without any additional steps.

CRS becomes relevant when exported data is brought into ArcGIS Pro or QGIS for analysis. At that point, reprojection to an appropriate coordinate system such as NAD83 Texas State Plane or UTM Zone 14N is required for accurate distance and area calculations. Web Mercator distorts area and distance measurements and is not appropriate for analytical work.

---

## 🔧 Known Quirks and Troubleshooting

### 1. Add Data button behavior
Clicking the words "Add Data" in Field Maps Designer opens the layer content selector. Clicking the dropdown arrow next to the Add Data button opens a different interface. This is the reverse of standard dropdown UI conventions. Always click the label text to access your layers.

### 2. View layer form does not inherit from source layer
When a view layer is added to a new map in Field Maps Designer, the form starts blank even though the schema is identical to the source layer. The form must be configured independently. Coded value domains defined on the schema fields carry over and will pre-populate combo box choices, reducing rework on dropdown values.

### 3. esritask_ fields added automatically at Tasks enablement
When Tasks is enabled on a map, seven esritask_ system fields are automatically added to the feature layer schema. These fields appear in the form canvas when all fields are added. Set Visible to Off on all seven to keep the inspector form clean. These fields are managed by the Tasks engine and should not be filled in manually by inspectors.

### 4. esritask_assignee visibility and username requirement
**Symptom:** Tasks assigned in Map Viewer do not appear in the mobile app Tasks list.

**Cause and resolution:** Two separate issues can produce this symptom.

First, the esritask_assignee field must be Visible in the form when creating or editing records. If the field is hidden, the assignee cannot be populated through Map Viewer's edit interface. The resolution sequence:

- Go to Field Maps Designer
- Set esritask_assignee Visible to On
- Save the map
- Go to Map Viewer
- Edit the affected records and populate the assignee field
- Return to Field Maps Designer and set Visible back to Off
- Save the map

Second, the esritask_assignee field requires the AGOL username as the stored code value, not the display name. Entering a display name such as Austin Berlin instead of the AGOL username such as austinberlin_aece causes the Tasks engine to fail to route the task to the correct mobile worker. If tasks still do not appear after making the field visible, go to the feature layer Data tab in AGOL Content and verify the esritask_assignee column contains the AGOL username. Click into any cell showing a display name and use the dropdown to select the correct coded value.

### 5. esritask_type required for task title display
Task cards in the mobile app show no title when the esritask_type field is empty. Populate esritask_type with an available value from the dropdown in the feature layer Data tab. The value Task Type 1 is the default available option and produces a visible title in the task card.

### 6. Two parallel status fields operate independently
The feature layer contains both inspection_status (the custom field defined in the schema) and esritask_status (the Tasks engine system field). These fields are not linked and update independently. inspection_status reflects what the inspector selected in the collection form. esritask_status reflects the task completion state as tracked by the Tasks engine. Both must be updated separately to maintain consistency. In a production deployment, an Arcade expression in the form configuration can synchronize them automatically.

---

## 🔗 Related Portfolio Products

- [Telephone Pole Inspection Map (public)](https://aeceomnis.maps.arcgis.com/home/item.html?id=be251510f0b04dfbbf18b07cbe111f1d)
- [AGOL Public Gallery](https://aeceomnis.maps.arcgis.com/home/gallery.html)
- [ESRI GIS Master Workflow](https://github.com/Austin-AECEomnis/ESRI-GIS-Master-Workflow)
- [CampMystic Flood Change Detection](https://github.com/Austin-AECEomnis/CampMystic-FloodChangeDetection)
- [StoryMap](https://arcg.is/0bGXv02)
- [Live Monitoring Dashboard](https://www.arcgis.com/apps/dashboards/ac7607e8f4fa4185a97697b25cd6b181)

---

## 👤 Author

Austin Addington Berlin
Founder, AECE Omnis LLC
AI-GIS Convergence Research

[linkedin.com/in/austinberlin](https://linkedin.com/in/austinberlin)
[github.com/Austin-AECEomnis](https://github.com/Austin-AECEomnis)
