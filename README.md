# xplane-airfields

Claude skills (packaged as a Claude Code plugin) for building X-Plane 12 airfield scenery anywhere in the world and exporting it to MSFS 2024. Formerly `xplane-ukrainian-airfields`.

## Skills

### `xplane-airfields`
Building and editing the X-Plane airfield:

- `apt.dat` 1200 and WED (`earth.wed.xml`): new airfields from AIP/registry data and satellite imagery, safe direct edits, validation
- Scenery Gateway submissions: Gateway IDs, Laminar-library-only rules
- Grass runways with `lib/airport/markings/grass_runway` markings and `lawn_tracks` mown grass
- Custom objects from photos (Blender + XPlane2Blender), shared object libraries
- VFR landmark packs from 3D Warehouse / Sketchfab models, with triangle and texture budgets
- `scenery_packs.ini` order and common problems

### `xplane-msfs2024-export`
Porting a finished X-Plane airfield to MSFS 2024: apt.dat → airport XML for bglcomp, taxiways and parking, replacing the stock MSFS airport, custom models through the MSFS glTF exporter, textures, the fspackagetool build and Community install. Needs MSFS 2024 and its SDK.

## Install

Copy the folders from `skills/` into `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`), or load the repository as a Claude Code plugin.

## Local configuration

The skills contain no machine-specific paths. They use placeholders such as `<XP12>`, `<WED>`, `<XPTOOLS>`, `<PYTHON>`, `<PHOTOS>` and `<MSFS_SDK>`, and read their values from one shared personal file:

- `~/.claude/xplane-airfields.local.md` (Windows: `%USERPROFILE%\.claude\xplane-airfields.local.md`)

If the file is missing, Claude finds the paths or asks you, then creates it. Keep it out of version control. It has two sections:

1. **Paths**: values for the skills' placeholders. Every user needs this section.
2. **Personal rules**: your own workflow, such as answer language, git working copies, branch permissions, local tools, or other skills to use for particular projects. These rules take priority over the skills' general rules.

Example:

```markdown
## 1. Paths
| Placeholder | Path |
|---|---|
| `<XP12>` | `C:\X-Plane 12` |
| `<WED>` | `C:\X-Plane 12\Utilities\WED\WED.exe` |
| `<XPTOOLS>` | `C:\X-Plane 12\Utilities\xptools` |
| `<PYTHON>` | `C:\Python313\python.exe` |
| `<PHOTOS>` | `D:\Photos\Airfields` |

## 2. Personal rules
- Answer in Polish.
- Polish airfields go into my git repo `<REPOS>\pl-airfields`, one branch per airfield.
```

## Optional parts

These are used only when configured in the local file:

- **A local vision model** (e.g. LM Studio with a VLM) to pre-sort reference photos and save tokens. Without one, Claude picks the frames it needs and reads them itself.
- **VFR pack tools** for converting 3D Warehouse / Sketchfab models into X-Plane landmark packs.

## Layout

- `.claude-plugin/plugin.json` — plugin manifest
- `skills/xplane-airfields/SKILL.md` — X-Plane airfield skill
- `skills/xplane-msfs2024-export/SKILL.md` — MSFS 2024 export skill
