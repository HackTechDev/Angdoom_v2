# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`angdoom` generates a Doom `PWAD` level (`output.wad`, map `MAP01`) by reusing the Angband roguelike's
dungeon-generation algorithm and converting the resulting grid into Doom map geometry (vertexes, linedefs,
sidedefs, sectors). It's a small, single-purpose C command-line tool — run it, get a `output.wad` in the
current directory, load it in a Doom source port.

Pipeline: `main()` → `generate_cave()` (build an Angband-style dungeon grid) → `vectorize()` (turn the grid
into WAD geometry, write `output.wad`, then open a GGI window to visualize the sector boundaries).

## Build

```sh
make          # builds ./angdoom
make clean    # removes binary and .o files
```

There is no test suite, linter, or CI config in this repo.

Requires libggi development headers/libs (`ggi/ggi.h`, `-lggi`) — `vectorize.c` uses GGI purely to draw a
debug visualization of sector boundaries after generation; it is not used for anything else and the WAD is
already written to disk before the GGI window opens.

Run: `./angdoom` (no arguments; writes `output.wad` in the working directory and blocks on a GGI window —
press a key to close it and exit).

## Code architecture

Four translation units, compiled into one binary (see `Makefile`'s `OBJS`):

- **`generate.c`** — Angband's cave/dungeon generator, essentially verbatim (see license note below). Fills
  the global `cave_feat[DUNGEON_HGT][DUNGEON_WID]` / `cave_info[...]` grids with rooms, corridors, doors,
  stairs, monsters, and objects using Angband's block-based room placement and tunnel-carving algorithm.
  Entry point: `generate_cave()`. Internal room-building functions (`build_type1..4`, `build_tunnel`,
  `room_build`, `cave_gen`) are static and mirror Angband's `generate.c` closely — when in doubt about
  intended behavior of an Angband-derived routine, that's the reference implementation to compare against.
  DUNGEON_HGT/DUNGEON_WID (132x198, see `defines.h`) size the grid; `BLOCK_HGT`/`BLOCK_WID` (11x11) size the
  room-placement blocks.

- **`misc.c`** — a mashup of Angband utility routines (`los()`, `distance()`, `scatter()`, `Rand_normal()`,
  `cave_set_feat()`) and this project's own glue code. Notably, `place_object()`, `place_monster()`, and
  `player_place()` are *not* Angband's originals — they're overridden here to instead pick a Doom thing type
  (weapon, monster, pickup — see the `#define`s for Doom doomednum values) and call `add_thing()` to append a
  `Thing` to the WAD's THINGS lump. `cave_sector_map[DUNGEON_HGT][DUNGEON_WID]` (defined in `vectorize.c`,
  declared where needed) tags each grid cell with the Doom sector index it belongs to — this is the bridge
  between the Angband grid and Doom's sector-based geometry, and it's populated throughout `generate.c`
  wherever a new room, corridor, or door is carved (each `generate_fill`/`generate_draw`/tunnel call also
  stamps `cave_sector_map`).

- **`vectorize.c`** — walks `cave_feat`/`cave_sector_map` and converts grid-cell boundaries into Doom
  LINEDEFS/SIDEDEFS/VERTEXES/SECTORS (`do_linedef()`, called once per horizontal and once per vertical
  boundary where the sector map changes at `vectorize()`). `do_linedef()` distinguishes three boundary
  types: wall/floor (plain wall linedef, `ROCK1` texture), floor/door (two-sided linedef with a door special
  and a sector tag, secret doors get pushable walls via flag `0x20`), and floor/floor (two-sided
  transparent linedef with `-` textures, just marking a sector boundary with no visible wall). Each 1x1 grid
  cell wall segment starts as its own linedef; `optimize_linedefs()` then greedily merges collinear adjacent
  linedefs with identical flags/type/tag/sidedef texture data to reduce the final linedef count. `write_wad()`
  assembles the final `PWAD` (`Wad_Header` + lumps THINGS/LINEDEFS/SIDEDEFS/VERTEXES/SECTORS + zeroed
  REJECT; SEGS/SSECTORS/NODES/BLOCKMAP are written as empty lumps — this WAD is not BSP-built, so it needs a
  node builder (e.g. glBSP/ZenNode) before it's playable in most ports).

- **`wadstructs.h`** — packed struct defs mirroring the raw Doom WAD binary format (`Wad_Header`,
  `Lump_Entry`, `Thing`, `Linedef`, `Sidedef`, `Vertex`, `Sector`). Field layout must exactly match the Doom
  WAD spec (`__attribute__((packed))`, fixed-size arrays for texture/lump names) since these structs are
  `fwrite()`'d directly to the output file.

- **`h-define.h` / `h-type.h` / `z-rand.h` / `externs.h` / `defines.h`** — Angband's own header layer,
  imported wholesale. `h-type.h` defines Angband's fixed-width typedefs (`byte`, `s16b`/`u16b`, `s32b`/`u32b`,
  `bool`, `cptr`, etc.) used throughout instead of stdint types. `defines.h` holds the large block of Angband
  constants (dungeon size, `CAVE_*` flags, `FEAT_*` terrain feature IDs, `cave_*_bold()` grid-query macros).
  `externs.h` is Angband's original auto-generated extern-declaration file for its whole codebase — most of
  its declarations (spells, monsters, macros, etc.) refer to Angband subsystems that were never ported into
  this project and are dead as far as `angdoom` is concerned; only a handful of declarations (`cave_feat`,
  `cave_info`, `distance()`, `los()`, `generate_cave()`, etc.) are actually used.

## Provenance / licensing (see `LICENSE`)

This codebase mixes two licenses per-file:

- `defines.h`, `externs.h`, `generate.c`, `h-define.h`, `h-type.h`, `z-rand.h` — Angband source (Ben
  Harrison/James E. Wilson/Robert A. Koeneke), "educational, research, and not for profit" license.
- `misc.c` — a mashup of the above Angband license and this project's own code.
- `main.c`, `vectorize.c`, `wadstructs.h` — MIT licensed, Peter Amstutz.

Keep this split in mind when editing: changes to the Angband-derived files should stay recognizable as
Angband's dungeon generator (the point of this project is reusing that algorithm), while `vectorize.c` /
`main.c` / `wadstructs.h` are this project's own WAD-emission layer and are freer to restructure.

## Notes for making changes

- `cave_sector_map` is the critical piece of shared state connecting generation to vectorization: any new
  terrain-placing code added to `generate.c`/`misc.c` needs to also assign a sector id into
  `cave_sector_map[y][x]`, or `vectorize()` will treat that cell as sector 0 (merging it with the dungeon
  border) instead of giving it a distinct Doom sector.
- Grid coordinates are `[y][x]` (row-major) throughout, and Doom map units are grid-cell-index * 64 (see
  `vertexes[...].x = x * 64` in `vectorize.c` and the `* 64 + 32` thing-placement offsets in `misc.c`) — one
  grid cell is one 64x64 Doom map square.
- `generate_cave()`'s outer loop (in `generate.c`) is structured to retry level generation on failure
  (`okay` / `why`), mirroring Angband, but in this stripped-down port `okay` is never set to `FALSE`, so it
  always accepts the first generated level.
