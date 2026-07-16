# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this repository is

This is a **data / test-fixture repository**, not a software project. It holds a
corpus of **sample embroidery files** used to develop and test embroidery file
format libraries — principally [`pyembroidery`](https://github.com/EmbroidePy/pyembroidery)
and the broader EmbroidePy ecosystem (MIT-licensed, © 2019 EmbroidePy).

There is **no source code, build system, test runner, or dependency manifest**
here. The deliverable *is* the files. Consuming projects vendor or download this
corpus and use it as fixtures to verify their readers and writers.

Key implications for any task:
- Do **not** look for or add `package.json`, `requirements.txt`, `Makefile`,
  CI config, etc. — none exist and none belong here unless explicitly requested.
- "Running" this repo means nothing. There is nothing to execute.
- Almost every file is a **binary embroidery format**. Do not attempt to open,
  reformat, or "fix" binaries as text. Treat them as opaque fixtures.

## Repository layout

All files live in a **single flat directory** (the repo root). There are no
subdirectories. Only `README.md` and `LICENSE` are non-sample files.

```
samples/
├── LICENSE            MIT, © 2019 EmbroidePy
├── README.md          one line: "Sample Embroidery Files"
├── CLAUDE.md          this file
└── <design>-<source>[-<variant>].<ext>   ~625 sample files
```

## The sample designs

Every sample is one of a small set of base **designs**, each a simple stitch
pattern, exported many times over. The designs are:

| Design       | Notes                                          |
|--------------|------------------------------------------------|
| `random1`    | ~40 random stitches with color changes         |
| `random2`    | random stitches variant                        |
| `random3`    | random stitches variant                        |
| `scene`      | a "scene" test design                          |
| `spiralbox`  | a spiral/box geometric design                  |

Some files use uppercase design names (`RANDOM1`, `SCENE`, `SPIRALBOX`) or
truncated stems (`spiralb0`, `sceneU01`, `randoU01`) — these come from formats
with short/8.3-style filename limits and are the *same* designs.

## Filename convention

```
<design>-<source>[-<variant>].<format-extension>
```

- **design** — one of the base designs above (`random1`, `scene`, ...).
- **source** — what produced the file. Common sources:
  - *(none)* — exported by pyembroidery/EmbroidePy itself (the reference writer).
  - `brother`, `janome`, `premier`, `wilcom`, `bernina` — native exports from
    that commercial embroidery software, kept as ground-truth references.
  - `ew` — EmbroideryWare (`ew-+` denotes a plus/extended variant).
  - `me` — "my editor" test-editor output (`me-c`, `me-s` variants).
- **variant** — software version or option, e.g. `-v1`…`-v6`, `-e15`, `-e2006`,
  `-a`/`-b`/`-c`, `-bernina`. These capture format differences *between versions
  of the same software*, which is exactly what round-trip tests need.
- **extension** — the machine format. Case is meaningful only as a label; the
  same format may appear as `.dst`, `.DST`, `.Dst` across samples because
  different tools emit different casing. Do not "normalize" casing.

Example: `random1-wilcom-e2006.EMB` = the `random1` design, exported natively
from Wilcom EmbroideryStudio e2006, in Wilcom's `.EMB` format.

## File formats present

The corpus spans ~70 embroidery/related formats. A non-exhaustive map:

- **Stitch/machine formats:** `.dst` (Tajima), `.dsb`, `.dsz`, `.exp` (Melco),
  `.jef`/`.jef+` (Janome), `.sew`, `.pes`/`.pec` (Brother), `.vp3`/`.vp4`/`.vip`
  (Husqvarna/Viking/Pfaff), `.hus`, `.shv`, `.xxx` (Singer/Compucon), `.pcs`/
  `.pcd`/`.pcm`/`.pcq` (Pfaff), `.csd`, `.emd`, `.sst`, `.stx`, `.tap`, `.tbf`,
  `.u01`/`.z01`, `.10o`/`.00o`/`.101`, `.hp1`/`.hqf`, `.ksm`, `.max`, `.mit`,
  `.new`, `.pmv`/`.pmu`/`.pum`, `.dsz`, `.gcode` (CNC/plotter), `.qli`, etc.
- **Native design/source formats:** `.emb` (Wilcom), `.clf` (Janome), `.ngs`.
- **pyembroidery debug/interchange outputs:** `.csv` and `.txt` (see below),
  plus `.svg` and `.png` renders and `.bmp` previews.
- **Color/metadata sidecars:** `.col`, `.edr`, `.inf`, `.mon` — thread color
  and design-info companions to the stitch files.

### Human-readable fixtures (`.csv`, `.txt`, `.svg`)

A few extensions are text and *are* meant to be read/diffed:

- **`.csv`** — pyembroidery's CSV export. A header block of `>` variable rows
  (`STITCH_COUNT`, `EXTENTS_*`, command counts), a `$` thread-list block
  (index, hex color, description, brand, catalog, weight), and stitch rows.
- **`.txt`** — one stitch per line: `x,y color:<int> command:<NAME> flags:<n>`,
  where commands are `STITCH`, `COLOR_CHANGE`, `JUMP`, `TRIM`, `END`, etc.
  Coordinates are in 1/10 mm units (pyembroidery's internal scale).
- **`.svg`** — vector render of the design for visual inspection.

These three are the best way to understand what a given design *is* without an
embroidery viewer.

## Development workflow

Work here is almost always **adding, replacing, or organizing fixture files** —
not editing them. Typical tasks:

1. **Adding samples** — place new files at the repo root following the
   `<design>-<source>-<variant>.<ext>` convention. Match the naming of existing
   siblings exactly (including the design stem) so tooling can pair
   round-trip inputs/outputs.
2. **Regenerating exports** — when a sample comes from pyembroidery or a specific
   software version, keep the `source`/`variant` in the name accurate so the
   provenance stays clear. Commit messages historically state the tool that
   produced the batch (e.g. "Wilcom Spiralbox export", "Native Janome Exports").
3. **Never hand-edit binary formats.** If a fixture is wrong, regenerate it from
   the authoritative tool and replace the file.

### Conventions to follow

- Keep the directory **flat** — do not introduce subfolders unless the task
  explicitly calls for a reorganization.
- Preserve existing filename casing and odd truncations; they encode real format
  constraints and are relied upon by tests.
- One logical export batch per commit, with a message naming the source tool and
  design(s), matching the existing `git log` style.
- Don't add tooling, licenses-per-file, or metadata scaffolding. The corpus is
  intentionally minimal.

## Git & branch workflow

- Active development branch for AI-assisted work: **`claude/claude-md-docs-157zio`**.
  Develop, commit, and push there; create it from the latest default branch if
  needed. Do not push to `master` without explicit permission.
- Push with `git push -u origin <branch>`.
- Do **not** open a pull request unless explicitly asked.

## Quick reference

- Count files by format:
  `git ls-files | sed 's/.*\.//' | sort | uniq -c | sort -rn`
- List all base design stems:
  `git ls-files | sed -E 's/[-.].*//' | sort -u`
- Inspect a design as text: open its `.txt`, `.csv`, or `.svg`.
