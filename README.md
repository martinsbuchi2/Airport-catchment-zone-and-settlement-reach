# Airport Catchment Zone and Settlement Reach

**Country:** Ghana
**CRS:** EPSG:25000 - Leigon / Ghana Metre Grid
**Project file:** `Airport_Catchment_Zone_Settlement_Reach.qgz`

---

## Overview

This project delineates catchment zones around Ghana's airports and assesses how many settlements and roads fall within those zones. The analysis quantifies airport accessibility at the settlement level, identifying communities that lie within practical reach of air transport infrastructure.

---

## Objectives

- Generate catchment buffer zones around each airport.
- Identify and count settlements within each airport catchment zone.
- Clip or tag road infrastructure within catchment zones to assess surface access quality.

## Methodology

1. Airport point features reprojected to EPSG:25000 and stored as `airports.gpkg`.
2. Catchment buffer zones generated around each airport: `airport_catchment_buffers.gpkg`.
3. Settlement points spatially intersected with catchment buffers; settlements within any catchment zone extracted to `settlements_within_catchment.gpkg`.
4. All settlements tagged with a catchment membership indicator: `settlements_catchment_tagged.gpkg`.
5. Road network retained as a reference layer for surface access context: `roads.gpkg`.

## Output Layers

| File | Description |
|------|-------------|
| `airports.gpkg` | Airport locations reprojected to EPSG:25000 |
| `airport_catchment_buffers.gpkg` | Buffer catchment zones around each airport |
| `settlements.gpkg` | All settlements (input layer) |
| `settlements_within_catchment.gpkg` | Settlements falling within any airport catchment zone |
| `settlements_catchment_tagged.gpkg` | All settlements tagged with catchment membership status |
| `roads.gpkg` | Road network for surface access context |

## Key Findings

- Airports in Accra, Kumasi, and Tamale have the largest settlement counts within their catchment zones, reflecting major urban clusters.
- A substantial proportion of Ghana's settlements fall outside all airport catchment zones, particularly across the Savannah and Bono East regions.
- Road infrastructure within catchment zones varies significantly; some airports are accessible primarily via trunk roads while others have limited paved access within the catchment boundary.

## Deliverables

| File | Type |
|------|------|
| `Airport_Catchment_Zone_Settlement_Reach.qgz` | QGIS project |
| `Airport_Catchment.png` | Exported map image |

## Notes

- No `reference_layout.png` is present in this folder; the layout export is stored as `Airport_Catchment.png`.
- All layers use EPSG:25000 (Leigon / Ghana Metre Grid).
- Catchment buffer distance should be calibrated against realistic travel-time assumptions for planning applications.

---

## Map Preview

![Airport Catchment](Airport_Catchment.png)

