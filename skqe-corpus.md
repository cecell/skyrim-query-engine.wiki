# skqe corpus

Index a whole mod collection (many copies of the same plugin name, no load order) and ask which mods touch a cell or
a form.

## What it does

`build-db` models **one load order** and holds one plugin per name. A **corpus** is a folder of many plugins with no
load order: for example a mod archive with one subfolder per mod (named by its Nexus mod ID), where the same plugin
name can come in many copies and versions. `skqe corpus` indexes every copy, keyed by its path, so that you can ask
*which mods add or edit records in this cell?* or *which mods hold this form?* across all of them. It only reads.

| Command | Does |
|---|---|
| `skqe corpus build --in <folder> --out <corpus.db>` | indexes every record header of every copy (about two minutes for 50,000 plugins) |
| `skqe corpus build --full --in <folder> --out <corpus.db>` | the complete dump: every field of every record, through build-db's own decoder |
| `skqe corpus cell <cell> --db <corpus.db>` | every plugin copy that adds or edits records in that cell |
| `skqe corpus who <form> --db <corpus.db>` | every plugin copy that adds or edits that form |

## The folder

Any `.esp`, `.esm` or `.esl` anywhere under `--in` is indexed (read only, any depth). `mod_id` is the first folder
under `--in`:

```text
C:\skqe-work\corpus\
  10001\MyMod.esp
  10002\MyMod.esp           (an older version of the same mod)
  10003\MyPatch.esp
  10004\MyMod_Patch.esp
```

A plugin that cannot be read gets a row with its error and the build goes on.

## Quick examples

```powershell
skqe corpus build --in "<corpus folder>" --out "<corpus.db>" --reference "<Data folder>"
```

```powershell
skqe corpus build --in C:\skqe-work\corpus --out C:\skqe-work\corpus.db
skqe corpus build --in C:\skqe-work\corpus --out C:\skqe-work\corpus.db --reference "C:\...\Skyrim Special Edition\Data" --quiet
skqe corpus cell Skyrim.esm:0AF227 --db C:\skqe-work\corpus.db --summary
```

```text
4 plugin files to index
indexing (0 s so far)
C:\skqe-work\corpus.db: 4 plugin copies (0 unreadable) + 0 reference plugins, 1194 records, 34 cells, 2 worlds, 0 persistent refs by position (0 mapped to a grid cell), 0.2 MB, 0 s
```

```text
cell Skyrim.esm:0AF227 Mzulft04z (interior)
3 plugin copies in 3 mods, 51 records

mod_id  plugin          records  new  override  deleted  persistent  by_position  types    rel_path
10001   MyMod.esp       17       17   0         0        0           0            REFR:17  10001/MyMod.esp
10002   MyMod.esp       17       17   0         0        0           0            REFR:17  10002/MyMod.esp
10004   MyMod_Patch.esp 17       0    17        0        0           0            REFR:17  10004/MyMod_Patch.esp
```

`--reference <Data folder>` also indexes that game's Bethesda masters and the Creation Club plugins `Skyrim.ccc` lists,
as *reference* rows. They give the vanilla grid cells their names and positions, so persistent references can be
placed in their cell (below). Queries leave reference rows out unless `--with-reference`.

## Options

| Option | Meaning |
|---|---|
| `build --in <folder>` | the corpus folder |
| `build --out <db>` | the database; built beside it and moved over it at the end |
| `build --threads N` | threads (default: all cores, at most 16; one writer) |
| `build --reference <Data folder>` | add the Bethesda masters and Creation Club plugins as reference rows |
| `build --quiet` | no progress |
| `build --full` | the complete dump (below) |
| `build --sample N` | with `--full`: only N copies, spread evenly over the corpus (to estimate the size and time of a full run) |
| `cell <cell> --db <db>` | the cell: `Skyrim.esm:01A26F`, an 8-digit FormID read by the vanilla order (00 Skyrim, 01 Update, 02 Dawnguard, 03 HearthFires, 04 Dragonborn; any other index needs `Plugin:ID`), or a cell EditorID |
| `cell --type T,..` | record types (default `REFR`); `placed` = REFR, ACHR, PGRE, PHZD, PMIS, PARW, PBAR, PBEA, PCON, PFLA; any record type works (`NAVM`, `LAND`...) |
| `cell --summary` | one row per plugin copy with counts |
| `cell --with-reference` | include the reference plugins' rows |
| `who <Owner:ID> --db <db>` | the form |
| `who --type T,..` | only these record types |
| `--json`, `--csv`, `--out <file>` | as the other commands |
| `--explain` | with a `--full` database: also print the main query's `EXPLAIN QUERY PLAN` |

## Which mods touch a cell

Each row: `mod_id`, `plugin`, `form`, `type`, `change` (`new` = the plugin owns the record, `override`), `deleted`,
`persistent`, `rel_path`. The cell's **persistent references** are handled for you: in an exterior world a
persistent reference sits in the world's persistent cell, not the grid cell it stands in, so corpus maps each one to
the grid cell of its position (floor(x / 4096), floor(y / 4096)) and lists it there as `yes (by position)`.

```powershell
skqe corpus cell Skyrim.esm:0AF227 --db C:\skqe-work\corpus.db --summary --json
skqe corpus cell Mzulft04z --db C:\skqe-work\corpus.db --type NAVM
skqe corpus cell Skyrim.esm:0AF227 --db C:\skqe-work\corpus.db --type placed --summary
skqe corpus cell Skyrim.esm:0AF227 --db C:\skqe-work\corpus.db
```

```json
{"cell":{"form":"Skyrim.esm:0AF227","edid":"Mzulft04z","interior":true,"world":null,"world_edid":null},"plugins":[{"mod_id":"10001","plugin":"MyMod.esp","rel_path":"10001/MyMod.esp","records":17,"new":17,"override":0,"deleted":0,"persistent":0,"by_position":0,"types":{"REFR":17}}, ...]}
```

```text
cell Skyrim.esm:0AF227 Mzulft04z (interior)
0 records in 0 plugin copies of 0 mods
```

(The second command: none of the four plugins holds a navmesh in that cell.) Without `--summary` one row per record:

```text
mod_id  plugin           form              type  change    deleted  persistent  rel_path
10001   MyMod.esp        MyMod.esp:00BA72  REFR  new                            10001/MyMod.esp
10001   MyMod.esp        MyMod.esp:00BA73  REFR  new                            10001/MyMod.esp
...
10004   MyMod_Patch.esp  MyMod.esp:00BA72  REFR  override                       10004/MyMod_Patch.esp
```

## Which mods hold a form

```powershell
skqe corpus who MyMod.esp:00BA72 --db C:\skqe-work\corpus.db
skqe corpus who Skyrim.esm:0AF227 --db C:\skqe-work\corpus.db --csv
```

```text
MyMod.esp:00BA72: 3 plugin copies of 3 mods

mod_id  plugin           type  change    deleted  in                           rel_path
10001   MyMod.esp        REFR  new                Skyrim.esm:0AF227 Mzulft04z  10001/MyMod.esp
10002   MyMod.esp        REFR  new                Skyrim.esm:0AF227 Mzulft04z  10002/MyMod.esp
10004   MyMod_Patch.esp  REFR  override           Skyrim.esm:0AF227 Mzulft04z  10004/MyMod.esp
```

```text
mod_id,plugin,type,change,deleted,in,rel_path
10001,MyMod.esp,CELL,override,,,10001/MyMod.esp
10002,MyMod.esp,CELL,override,,,10002/MyMod.esp
10004,MyMod_Patch.esp,CELL,override,,,10004/MyMod_Patch.esp
```

`in` is the cell or world the record sits in. Two copies of one plugin name (10001 and 10002) are two rows: that is the
point of a corpus.

## The tables

A normal (header-only) corpus database holds:

| Table | Holds |
|---|---|
| `plugins` | `id`, `reference`, `mod_id`, `rel_path`, `name`, `owner_id`, `size`, `mtime`, `crc32`, `flags`, `hedr`, `masters` (JSON), `record_count`, `error` |
| `records` | `plugin_id`, `form_owner`, `form_obj`, `type`, `flags`, `parent_owner`, `parent_obj`, `is_new`: every record (`is_new` = owned by itself) |
| `cells` | `plugin_id`, `owner`, `obj`, `edid`, `world_owner`, `world_obj`, `grid_x`, `grid_y`, `interior`, `persistent`, `flags` |
| `worlds` | `plugin_id`, `owner`, `obj`, `edid` |
| `ref_pos` | placed references with their position and grid: `x`, `y`, `grid_x`, `grid_y`, `cell_owner`, `cell_obj` |
| `grid_cells` | `world_owner`, `world_obj`, `grid_x`, `grid_y`, `cell_owner`, `cell_obj` |

`owners.id` names form owners; the `*_named` views (`records_named`, `cells_named`) show the names. The tables are
plain SQLite with integer keys, so they load into another database as they are. `skqe help corpus` lists their
columns. A header-only corpus holds, for each record, its type, FormID (owner + object ID), flags, the WRLD / CELL /
DIAL it sits in and whether it is new or an override; for each CELL its EditorID, world and grid; for each WRLD its
EditorID; and the position of the placed references in a world's persistent cell.

## The full dump: `--full`

`skqe corpus build --full` writes every field of every record of every copy, decoded by build-db's engine into
build-db's tables ([[Plugin Database Schema|Plugin-Database-Schema]]): `forms`, the per-type and child tables with every
optional module, `form_refs`, `strings`, `form_names` and its full-text indexes, `asset_refs`, `st_tables`,
`st_columns`. What a corpus needs instead of a load order:

- `plugins`: every copy is its own row (`mod_id`, `rel_path`, `is_reference`, `owner_no`); names repeat;
  `load_order` is NULL;
- `owner_names(name_no, name)`: form owners by name, and `form_key = name_no * 16777216 + object ID` (24 bits: whether
  an owner is light depends on a load order), so every copy that edits `Skyrim.esm:0165A8` shares one key;
- `plugin_master_names(plugin_no, idx, name_no)`: each copy's masters;
- `persistent_cells`, `grid_cells`, `ref_cells`: persistent references mapped to their grid cell by position.

There are no winners (`is_winner` is 0) and none of the load-order extras (eslable, missing_masters, invalid_refs, itm,
deleted); `skqe db sync` refuses it. `cell` and `who` read either kind of database. A full dump of a big collection is very large, so try `--sample N` first.

```powershell
skqe corpus build --full --in C:\skqe-work\corpus --out C:\skqe-work\corpus_full.db
skqe corpus who Skyrim.esm:0AF227 --db C:\skqe-work\corpus_full.db
```

Then plain SQL works on it like on any plugin database.

## PostgreSQL commands (source builds only)

`skqe help corpus` also lists `corpus pg-schema`, `corpus add` and `corpus add-files`. They load plugins and other mod
files into the project's own corpus database on a PostgreSQL server (schema `skyrim`), with options such as `--db`
(a libpq connection string), `--share-root`, `--arch-out`, `--kinds` and `--threads`. They exist only in a build
configured with PostgreSQL support (`SKQE_PG`, [[Building from Source|Building-from-Source]]); the released skqe is
built without it and answers "PostgreSQL support is not built into this skqe". Everything else on this page works
without a server.

## See also
- [[skqe build-db|skqe-build-db]] — one load order as SQLite
- [[Plugin Database Schema|Plugin-Database-Schema]] — the tables a full dump uses
- [[Conflicts and Winners|Conflicts-and-Winners]] — copies of a form inside one load order
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
