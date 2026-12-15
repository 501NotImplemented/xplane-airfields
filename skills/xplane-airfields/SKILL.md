---
name: "xplane-airfields"
description: "Build and maintain X-Plane 12 airfield scenery anywhere in the world, including Scenery Gateway submissions: apt.dat 1200, WED (earth.wed.xml), Gateway IDs, grass runways with Laminar grass_runway markings and lawn_tracks, custom objects from photos (Blender + XPlane2Blender), shared object libraries, VFR landmark packs from 3D Warehouse/Sketchfab, and scenery_packs.ini order. Use when asked to create, fix, validate or export an X-Plane airfield, draw a grass strip, edit apt.dat or earth.wed.xml, model a tower or hangar, or build a VFR landmark pack."
---

# X-Plane 12 airfields

Answer in the user's language. Give concrete paths and commands. Take airfield facts (coordinates, runway headings, surface, frequencies, elevation) from sources — AIP, the national civil aviation registry, satellite imagery, photos — never from memory; if there is no source, say so.

## Local paths and personal settings
This skill holds no machine-specific paths. It uses placeholders:

| Placeholder | Meaning |
|---|---|
| `<XP12>` | X-Plane 12 installation folder (contains `Custom Scenery`, `Resources`) |
| `<WED>` | WorldEditor executable (`WED.exe`) |
| `<XPTOOLS>` | Laminar XPTools folder (DSFTool, etc.) |
| `<PYTHON>` | Python interpreter used for helper scripts |
| `<REPOS>` | folder with the user's scenery git repositories |
| `<AIRFIELDS_REPO>` | the user's main airfield scenery repository, if any |
| `<PHOTOS>` | the user's reference photos of airfields, if any |
| `<VFR_TOOLS>` | VFR landmark pack tools, if any |

Before the first command, read `~/.claude/xplane-airfields.local.md` (on Windows `%USERPROFILE%\.claude\xplane-airfields.local.md`). It has two sections:
1. **Paths** — the placeholder table above with real values. Optional placeholders (`<AIRFIELDS_REPO>`, `<PHOTOS>`, `<VFR_TOOLS>`) may be absent; then skip what depends on them.
2. **Personal rules** — the user's own workflow: answer language, working copies and branch permissions, local tools (e.g. a vision model), other skills to use for specific projects. These override the general rules of this skill.

If the file is missing, find the paths you need (look in the usual Steam / Laminar locations first) or ask the user, then create it with both sections. Write new local paths and personal rules only there, never into this skill.

## New airfield from scratch (checklist)
1. **Gateway**: check whether the airfield is already on the X-Plane Scenery Gateway (`gateway.x-plane.com`) — name, datum, elevation, existing packs, locked or not. If the API is blocked in your environment, open the airport page in a browser and read its text. Don't work around network restrictions.
2. **Sources**: the country's AIP / airfield registry (e.g. Poland: lotniska.dlapilota.pl, ULC), the owner's site, OurAirports (its elevation is often wrong). A registry heading (e.g. "122/302") may be true, not magnetic — check against imagery; the runway designator is the magnetic heading.
3. **Satellite**: Google Maps satellite view at ~90 m. Find thresholds by the real markings (the "L" corner marks, etc.): right-click → the first menu line is the exact coordinate. The registry reference point can be off by tens of metres — place the runway by its markings and the field edge, not by the ARP.
4. **Photos** from the owner/spotters — for marking type, marker spacing, buildings.
5. **Where to put it**: if the user keeps airfields in a git repository (`<AIRFIELDS_REPO>`), use a branch/worktree there (see "Working copies"). Otherwise straight into `<XP12>\Custom Scenery\<GatewayID>_Scenery_Pack`. If unclear, ask.
6. **For the Gateway — Laminar library only** (`<XP12>\Resources\default scenery\*\library.txt`; the path must be in a `PUBLIC` section). Third-party libraries only for packs that won't go to the Gateway.
7. Generate `Earth nav data\apt.dat` (CRLF) and `earth.wed.xml` (use a small existing airfield as a template), check the XML (dangling ids, duplicates), render a textured top view for self-checking, and only then write. Before overwriting, back up as `*.bak_before_claude`.

## Grass runway: required set
- **Markings — only `lib/airport/markings/grass_runway/`** (not Runway_Markers/Rectangular, not custom objects):
  - `markings.pol` — a 2048×1024 atlas, placed as `WED_DrapedOrthophoto` with a `WED_Ring` and 4× `WED_TextureNode` (`s`,`t`). Subtextures: digits 0.0–0.9 × t 0.5–1.0; 0 L R C 0.0–0.4 × 0.0–0.5; **threshold corners at t 0.3–0.5: 0.4–0.5 "┘" short, 0.5–0.6 "┘" long (right edge), 0.6–0.7 "└" long (left edge)**; T 0.4–0.55 × 0.05–0.3; arrow 0.7–0.75; chevron 0.75–0.85 × 0.2–0.5; edge stripe 0.9–0.95 × 0.0–0.2. A corner tile is square (0.1×0.2 = 204.8 px); the t axis runs along the runway inwards, s across it to the right of the landing direction. The "└" corner sits ≈ (8 px, 34 px) from the tile's lower-left, "┘" at ≈ 0.95 of the width; a tile of ~4.5 m gives legs of ~4 and ~3 m.
  - `edge_marker.obj` — a draped white 1.53×4 m rectangle, long axis = Z. **Edge markers: heading = runway heading** (along the runway), centred on the edge line. **Threshold boards lie across the runway: heading = runway heading + 90°** — runway heading there puts them along it, and the Gateway rejects that ("marker orientation is not correct"). Spacing from photos/imagery. `edge_marker.str` places a chain.
  - `line_solid.lin`, `line_broken_50m/60m.lin` — lines.
- **Mown grass**: `WED_PolygonPlacement` with `lib/airport/ground/terrain_FX/lawn_tracks/area_2.pol` (also area_1/3, single_*.obj, spot_*.obj, strip_*.lin) in a "Terrain FX" group, outline = runway, **heading = runway heading**.
- Gateway examples to copy from: `EDXL Barssel` (edge_marker), `XEP000D` (Oleszyce — full set).

## WED: launching and safe editing
- Launch `<WED>` yourself if your tools allow it; WED's own UI (pick pack, Validate, Export) is usually done by the user.
- Before writing `earth.wed.xml`: `tasklist /v /fi "IMAGENAME eq WED.exe"` — the window title shows the open pack. If this pack is open, ask the user to close it (without saving) and wait in a loop on tasklist; compare the file's mtime with your last write.

## Editing earth.wed.xml directly
- Only while WED is closed (ask the user); write with an mtime check.
- Keep CRLF; child references are `<child id="x"/>`; after editing, validate the XML and look for dangling ids.
- The texture direction of a draped polygon (.pol) = the polygon's heading in WED (V axis).
- Tower viewpoint: `WED_TowerViewpoint` in the tower cab, height ≈ eye level.
- Afterwards remind the user to run Validate → Export in WED.

## apt.dat 1200 (spec: developer.x-plane.com)
- Supported by X-Plane 12.00+ and WED 2.5+. File: `I` line, version line, airport blocks, `99` at the end.
- Row 1 (header): `1 <elevation ft> 0 0 <ID up to 7 chars, upper case> <name up to 40 chars>`.
- Row 100 (runway): width m, surface, shoulder, smoothness 0–1, centreline lights, edge lights, distance signs; then for each end: number (with leading zero), lat/lon to 8 decimals, displaced threshold, overrun, markings, approach lights, TDZ, REIL.
- Surface: 1 asphalt, 2 concrete, 3 grass, 4 dirt, 5 gravel, 14 snow/ice, 15 transparent; XP12 asphalt shades 20–38, concrete 50–57.
- Other codes: 14 viewpoint, 18 beacon, 19 windsock, 21 PAPI/VASI, 110/120/130 pavement/lines/boundary, 1050–1056 8.33 kHz frequencies, 1200–1206 taxi network, 1300/1301 parking, 1302 metadata.
- 1302 metadata: the key table lists `icao_id`/`faa_id`/`iata_id`, the examples use `icao_code`/`city`/`country`/`datum_lat`/`datum_lon` — the spec is inconsistent; follow what WED itself writes.

## Gateway IDs
- Airfields with an ICAO code use it.
- Without one, the Gateway assigns a temporary ID (`X` + country prefix + serial, e.g. `XUK005R`, `XEP000D`). Before creating a new airport, check the Gateway so you don't duplicate one.

## scenery_packs.ini order
Top to bottom: custom airports → libraries / SimHeaven X-World → overlays → orthophotos / AutoOrtho → mesh. If an airfield "sinks" or is covered by autogen, check the order and the exclusion zones in WED first.

## Common problems
- **WED crashes on open**: often a damaged `earth.wed.xml`. Restore from `earth.wed.bak.xml` (WED keeps it) or from git/backup (`robocopy <backup> <target> /E`). Copy the current state before any restore.
- **Apartment blocks on the field**: SimHeaven/OSM autogen — add exclusions for objects/facades within the airfield in WED.
- **Before export**: WED → Validate; fix all errors, not just warnings, especially the taxi network and runway names.

## General rules
- Suggest process improvements (tools, automation, token savings). Don't dump large data (face lists, UVs) into the conversation — compute in place and return a summary; render previews only when needed.
- Run helper tools yourself rather than asking the user to (`<PYTHON>`, with `PYTHONIOENCODING=utf-8`).
- For X-Plane plugins and datarefs use an X-Plane developer knowledge base if one is connected; for models, Blender (MCP if available).

## Custom objects (tower, hangars, buildings)
- Look for local files first (`<PHOTOS>`, old models), then the web. Report captchas/site blocks to the user right away.
- Photo analysis — a local vision model is optional:
  - If the local file names one (e.g. LM Studio with a VLM), let it inventory photo folders and return JSON to save tokens; open single photos yourself only when it fails (small details, proportions, empty or contradictory answers) — say which frame and why. Unload the model from VRAM afterwards.
  - If there is none, don't install or start one unasked. Read the photos yourself, but pick frames first (by file names, EXIF, thumbnails or a contact sheet) and open only the ones you need, not whole folders.
- Model in Blender → export OBJ8 with XPlane2Blender → into the pack's `objects` folder → place in WED.
- Take sizes and proportions from photos, panoramas, imagery; check scale against known things (door 2.0 m, runway length). Don't invent what's missing: say which angle/photo you lack, ideally with a screenshot; leave unknown walls neutral.
- Copy lettering from photos; never Comic Sans or invented fonts. If lettering is unreadable, leave it out.
- Show numbered previews (rendered images; a Blender window screenshot can be stale).
- Interior objects get a `0int_` prefix (drawn first, behind transparent windows).
- Normal maps follow X-Plane NORMAL_METALNESS (R/G slope, B metalness, A gloss); keep oversaturated pixels < 3% or walls look noisy instead of embossed.
- XPlane2Blender writes coordinates from the world origin and drops hand-placed lights: shift VT and restore `LIGHT_*` after export. Axes: Blender (x,y,z) → OBJ (x, z, −y).
- Reusable objects (sheds, masts, .fac fences, paving .pol, signs) belong in a shared library pack, not the airfield pack; library.txt edits must keep the file's line endings.

## Working copies and Custom Scenery junctions
If the user keeps packs in git, each pack in progress lives in a git worktree and X-Plane sees it through a junction (`mklink /J`) from Custom Scenery, so WED and Blender exports land in the repository directly. The user's list of junctions, branches and branch permissions is in the local file.
- The main checkout stays on its default branch if X-Plane loads a shared library from it — don't switch it.
- New airfield: branch `<code>-custom-pack` from the default branch → commit the Gateway version first → `git worktree add <REPOS>\<repo>-<code> <branch>` → copy ignored files (backups, zips, validation) into the worktree → compare every file with the pack (ignore CRLF/LF differences) → move the old folder to `<XP12>\Custom Scenery_backup\<name>_<date>` → `mklink /J`. WED and X-Plane must be closed first.
- Service files (`_blender/`, `_to_delete/`, `*.bak.xml`, `*.bak_before_claude`, zips, validation_report.txt) are ignored locally via `.git/info/exclude`.
- Run long git operations (push) in the background with a log. Force-push and deleting remote branches only with explicit permission.

## VFR landmark packs (3D Warehouse / Sketchfab)
City landmarks for VFR flying, one pack per region (`<Region>_VFR`), built with `<VFR_TOOLS>` if the user has them.
- **Model sources**: only specific real buildings — 3D Warehouse (geo-referenced) and individual Sketchfab models with a permissive licence. Don't propose OSM generation, generic X-Plane libraries or filler models — SimHeaven already covers that. Add monuments and sculptures, but don't recolour them as buildings.
- Filter by the region's real boundary from OSM (relation with `ISO3166-2`), not by a bbox — a bbox catches neighbouring regions and countries.
- New region: scan → report to the user → download and generate only after a "yes".
- Pipeline: scan 3D Warehouse by OSM street/city names → GLB → convert to OBJ8 in Blender **headless** (`blender -b --factory-startup --python <script>`; don't touch the user's open Blender) → colours from OSM → generate DSF + `library.txt` and exclude OSM buildings under each model → pack check → sync to Custom Scenery. Generate a WED project for every new pack, or WED shows it empty.
- Keep all `*_VFR` packs together in `scenery_packs.ini`, above SimHeaven; an external sorter may reorder the file — check.
- Manual edits only in override/manifest files; generated DSF and placement files are never edited by hand.
- Several models sharing one origin (a common SketchUp origin) is fine — after centring on geometry they spread out. Check how many distinct positions you got; drop only unaddressed models that still share one point.
- Terrain inside a model: a "monument" or "castle" can come with its hill or lawn (once a 1.4×1.3 km grass hill). After conversion look for sizes > 250 m on anything that isn't a stadium or a block; cut the terrain out or skip the model.
- Several versions of one landmark: convert all, compare atlases side by side, keep the one with façade photos and fewer triangles, not flat colours or textures with the author's signature. Crude block-sized boxes (≈12 triangles, overlapping textures) — skip. Duplicates with different footprints are not caught automatically — keep one per landmark.
- Buildings on a slope or bridges: the converter puts the lowest point on the terrain, so walls hang or a deck lies on the water. Set the ground level explicitly (courtyard level / deck level). Heavy small parts (20k-triangle lamps) usually drop out on cleanup; decimate railings.

### Textures: no flat surfaces
- Repeating textures (tiles, brick, shingles) are **never averaged into a colour**: up to 32 repeats per axis are pre-tiled in the atlas; more — stretch to 32; if a photo would be stretched > 4×, it gets its own OBJ with a tiling texture (at most 1 per model).
- Untextured faces (SketchUp colour) get procedural detail (plaster / roof tiles / flat roofs) tinted with the face colour, box-projected; flat colour only for groups < 1 m².
- Repeat sizes are computed per axis; at least 16 px per repeat.
- Check doubtful models by an atlas crop (not the whole 2048²) and a sim screenshot.

### Polygons and sim impact
- Budget per model: up to 30,000 triangles is fine; 30–100k only for prominent landmarks, simplify first; > 100k — don't add as is: skip it, or, if the user wants it, decimate to budget and ask them to check it in the sim. Check the source polygon count before downloading and warn the user.
- Draw calls: 1 OBJ per model, 2 at most. Atlas 2048² (≈5 MB VRAM with DXT and mipmaps); 4096 only for landmarks.
- After every change report the pack check summary: models, triangles, OBJs, VRAM estimate, and what changed.

## File rules
- Never overwrite `earth.wed.xml` or `apt.dat` without a backup.
- Don't keep work files in photo folders (`<PHOTOS>`); work files go in the pack (`_blender`, `_src`) or the repository.
- Commit changes to git with a message naming the airfield and what changed. The working copy often holds the user's uncommitted work — don't switch branches or stage files that aren't yours.
- Force-push only with explicit permission. If `gh` isn't available, give the user a compare link for the PR.
