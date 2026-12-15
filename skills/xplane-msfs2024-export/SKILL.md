---
name: "xplane-msfs2024-export"
description: "Export an X-Plane 12 airfield (apt.dat 1200, DSF objects, Blender models) to Microsoft Flight Simulator 2024: airport XML for bglcomp, taxiways and parking, replacing the stock MSFS airport, custom models via the MSFS glTF exporter, textures, fspackagetool build and Community install. Use when asked to port, convert or export an X-Plane airfield or scenery pack to MSFS 2024."
---

# Export an X-Plane 12 airfield to MSFS 2024

Answer in the user's language. For building and editing the X-Plane airfield itself (WED, apt.dat, objects), use the `xplane-airfields` skill.

## Local paths and personal settings
This skill holds no machine-specific paths. Placeholders:

| Placeholder | Meaning |
|---|---|
| `<XP12>` | X-Plane 12 installation folder |
| `<XPTOOLS>` | Laminar XPTools folder (DSFTool) |
| `<PYTHON>` | Python interpreter for the converter scripts |
| `<MSFS2024>` | MSFS 2024 installation folder |
| `<MSFS_SDK>` | MSFS 2024 SDK folder |
| `<MSFS_REPO>` | git repository for the MSFS projects (converter in `_tools`, ident map) |

Read them, and the user's personal rules, from the same file as `xplane-airfields`: `~/.claude/xplane-airfields.local.md` (Windows: `%USERPROFILE%\.claude\xplane-airfields.local.md`). Personal rules there override this skill. If a path is missing, look in the usual locations or ask the user, then add it to that file — never into this skill.

## Principles
X-Plane stays the source of truth: edit in WED/Blender and regenerate the MSFS package each time, never edit it by hand. There is no ready apt.dat → MSFS converter, so use a script (keep it in `<MSFS_REPO>\_tools` and extend it rather than writing one-off scripts).

## Environment (check before the first export, don't guess)
- `<MSFS2024>` and `<MSFS_SDK>`; if `MSFS2024_SDK` is set, use it. After an SDK update check `version.txt`.
- XML schema: `<MSFS_SDK>\Tools\bin\bglcomp.xsd`. Validate generated airport/scenery XML against it (lxml) before running fspackagetool.
- Build: `"<MSFS_SDK>\Tools\bin\fspackagetool.exe" "<project.xml>" -rebuild`. It starts part of the sim, so it needs MSFS 2024 installed; with the Steam version `steam.exe` must be running, or it silently builds nothing. Build in the background with a log (~1.5 min) and check `_PackageInt\_RPTErrors.xml` and the .bgl files in `Packages`. fspackagetool and its helper `FlightSimulator2024.exe` stay running after the build — that's normal; never kill `FlightSimulator2024.exe` yourself, it may be the user's sim. The package is in `<project>\Packages\<name>`.
- Community: take the path from `InstalledPackagesPath` in `UserCfg.opt` (Steam: `%APPDATA%\Microsoft Flight Simulator 2024\`; MS Store: `%LOCALAPPDATA%\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\`). If not found, ask. Copy the package into Community (`robocopy /MIR`), don't point the build output there.
- Models: Blender add-on `io_scene_gltf2_msfs_2024` from `<MSFS_SDK>\Tools\Blender\addons`. It targets Blender 3.x LTS: if the main Blender is newer, use a separate portable Blender 3.6 for MSFS. Don't enable the MSFS 2020 and 2024 add-ons together. Export `.gltf`, not `.glb`.

## Structure
- Everything MSFS lives in its own git repository (`<MSFS_REPO>`), one project per airfield; nothing MSFS-related goes into the X-Plane repository, which is only read (apt.dat, DSF, .blend, textures). A `_template` project (created in Dev Mode / Project Editor — the SDK has no `Samples` folder) is copied for each airfield; don't delete or hand-edit it.
- Build output is not committed: ignore `Packages/`, `PackagesMetadata/`, `_PackageInt/`, `_PackageCache/`, `*.xml.user`, build logs.

## apt.dat 1200 → airport XML
Use `<FSData version="9.0">`; other versions don't parse.
- Row 1 → `<Airport ident name lat lon alt>`. `ident` must be 3–4 characters; Gateway IDs like `XUK005R` don't fit. Ask the user once for a 4-character ident and record it in an ident map (`xplane_id,msfs_ident,msfs_elev_ft,replace`) in `<MSFS_REPO>`; don't invent one.
- Before the first export, check whether MSFS already has the airfield under another code or elevation — e.g. the Little Navmap database `%APPDATA%\ABarthel\little_navmap_db\little_navmap_msfs24.sqlite` (tables `airport`, `runway`, `runway_end`; search by coordinates and name, not just code; open read-only). If it does, use the MSFS code and elevation with `replace=1`. Exporting under your own code shows two airports in one place; a different elevation sinks the terrain under the runway.
- 100 → `<Runway>`: centre, heading and length from the two ends along the great circle, width in metres. Surface: 1 and 20–38 → ASPHALT, 2 and 50–57 → CONCRETE, 3 → GRASS, 4 → DIRT, 5 → GRAVEL, 14 → SNOW. Displaced threshold → `<OffsetThreshold>`, overrun → `<Overrun>`/`<BlastPad>`.
- 110 → `<Aprons><Apron>` with `<Vertex>`; flatten Béziers to polylines with ≤ 2 m steps.
- 1201/1202/1204 → `<TaxiwayPoint>` / `<TaxiwayPath>` (+ `<TaxiName>`), 1300 → `<TaxiwayParking>`. Order in the XML: Point → Parking → TaxiName → Path; `index` unique within 0–3999.
- 14 → `<Tower>`, 1050–1056 → `<Com>`, 21 → `<Vasi>` (inside `<Runway>`), 19 → `<Windsock>`, 18 → `<Beacon>`; take attributes from the schema; list whatever didn't carry over in the report.
- `replace=1` adds `<DeleteAirport>` (taxiways, runways, aprons, parking, frequencies, tower, markings, signs) so the stock MSFS airport is replaced by ours.
- MSFS has no equivalent of 130 (boundary) or `1302 flatten`; parking names don't carry over, only numbers. Without 1201/1202 in apt.dat AI/ATC has no routes to parking.

## Objects
- Placement from DSF: `<XPTOOLS>\DSFTool --dsf2text` → `OBJECT_DEF` + `OBJECT <idx> <lon> <lat> <heading>` (lon first). Height from the .blend or OBJ.
- Export each custom OBJ from the same .blend with the MSFS add-on into a ModelLib group; place with `<SceneryObject>` + `<LibraryObject name=…>`. Check model axes: XPlane2Blender shifts to the world origin, the MSFS exporter doesn't.
- Materials: the X-Plane normal map (R/G slope, B metal, A gloss) doesn't work in MSFS directly — generate a separate normal and a comp texture (occlusion/roughness/metallic) from the same source.
- References to third-party X-Plane libraries (`lib/…`, SimHeaven, shared libraries) don't carry over: replace with MSFS objects or skip, and list them for the user. Facades (.fac) and draped .pol don't convert automatically: .pol → `<Apron>`/`<ProjectedMesh>` with a material, .fac → a model or skip, also in the report.
- Remove autogen and photogrammetry inside the airfield with `excludeBuildingAround` on `<Runway>` and exclusion polygons/rectangles in the Scenery Editor.

## Workflow
WED Validate → Export → airport XML + objects → build → open the airport in Dev Mode / Scenery Editor and check runways, taxiways and object heights → install. Show fspackagetool errors as they are (the first ERROR lines, not the whole log). End with a short report: what carried over, what was skipped and why.

