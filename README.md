# Export2KMZ — QGIS 3 plugin

Exports selected vector layers from the current QGIS project to a Google Earth KMZ file.

## Features
- Point, line, polygon, and multipart vector geometry export.
- Reprojects output coordinates to EPSG:4326.
- Preserves the existing QGIS layer-tree group hierarchy in KML/KMZ.
- Per-layer statistics are user-controlled: select `要素数量` to append the feature count, select `字段求和` plus a numeric field to append its sum, or uncheck both to append no statistic. The two modes are mutually exclusive.
- When `字段求和` and `字段分组` are both selected, the parent layer folder shows the whole-layer sum and each child field-group folder shows that group's subtotal.
- For `SUB BOX`, counts features by the `Type` field and writes compact child Folder names such as `SUB BOX(70/30)=8`, `SUB BOX(50/50)=4`, and `END BOX=4`.
- HOMES PASS defaults to summing `UNITS` for these seven layers: `Sdus`, `Mdus`, `Church`, `Commercial`, `Hospitals`, `Institution`, and `Offices`. Each layer can still be changed independently in the export dialog.
- Retains the layer's existing placemark Name, geometry, selected Description field, and optional ExtendedData attributes.
- Keeps renderer categories with zero features in the SUB BOX Type folders when those categories exist in the QGIS categorized renderer.
- Supports style templates and per-layer Description field selection.

## ODN naming rules
- Examples: `Sdus=1010` when `字段求和` + `UNITS` is selected; with `Feeder Cable` grouped by `HUB`, the parent can show `Feeder Cable=12345.6` while its child folders show `HUB-A=5000.2`, `HUB-B=7345.4` (illustrative values).
- SUB BOX parent: `SUB BOX=feature_count`
- SUB BOX Type children: `SUB BOX(70/30)=count`, `SUB BOX(50/50)=count`, `END BOX=count`
- Any layer can use either statistic or no statistic, according to its current checkbox selection.
- Folder hierarchy follows the selected layer's current QGIS layer-tree parent groups, such as `KIM-HB10/HOMES PASS/Sdus=1010`.

## Installation
Download the latest `Export2kmz.zip` from the repository's **Releases** page. Extract the ZIP into your QGIS profile's `python/plugins/` directory so that the `Export2kmz` folder is directly inside `python/plugins/`. Restart QGIS and enable Export2KMZ in Plugins → Manage and Install Plugins.

## Build
GitHub Actions packages the root plugin files into an installable `Export2kmz/` directory and publishes the ZIP as the latest release.
