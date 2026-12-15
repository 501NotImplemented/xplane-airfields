# xplane-airfields

A Claude skill (packaged as a Claude Code plugin) for building X-Plane 12 airfield scenery anywhere in the world:

- `apt.dat` 1200 and WED (`earth.wed.xml`): new airfields from AIP/registry data and satellite imagery, safe direct edits, validation
- Scenery Gateway submissions: Gateway IDs, Laminar-library-only rules
- Grass runways with `lib/airport/markings/grass_runway` markings and `lawn_tracks` mown grass
- Custom objects from photos (Blender + XPlane2Blender), shared object libraries
- VFR landmark packs from 3D Warehouse / Sketchfab models, with triangle and texture budgets
- `scenery_packs.ini` order and common problems
- Exporting an airfield to MSFS 2024 (airport XML, objects, fspackagetool)

Formerly `xplane-ukrainian-airfields`.

## Install

Copy `skills/xplane-airfields` into `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`), or load the repository as a Claude Code plugin.

## Local configuration

The skill contains no machine-specific paths. It uses placeholders such as `<XP12>`, `<WED>`, `<XPTOOLS>`, `<PYTHON>`, `<PHOTOS>` and `<MSFS_SDK>`, and reads their values from a personal file:

- `~/.claude/xplane-airfields.local.md` (Windows: `%USERPROFILE%\.claude\xplane-airfields.local.md`)

If the file is missing, Claude finds the paths or asks you, then creates it. Keep it out of version control. It has two sections:

1. **Paths**: values for the skill's placeholders. Every user needs this section.
2. **Personal rules**: your own workflow, such as answer language, git working copies, branch permissions, local tools, or other skills to use for particular projects. These rules take priority over the skill's general rules.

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
- **MSFS 2024 and its SDK** for the MSFS export.

## Layout

- `.claude-plugin/plugin.json` — plugin manifest
- `skills/xplane-airfields/SKILL.md` — the skill
