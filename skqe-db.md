# skqe db

The `skqe db` family: build both databases for your game in one step, remember them for dbq, add optional modules
later, keep a database up to date (`sync`, `watch`), drop extras, compare two databases.

## What it does

| Command | Does |
|---|---|
| `skqe db build [--in data\|local\|<folder>] [--threads n] [--plugins-only\|--assets-only]` | finds your game's Data folder, mod manager and load order, builds `skqe_plugins.db` ([[build-db|skqe-build-db]]) and `skqe_assets.db` ([[build-assets|skqe-build-assets]]) and remembers them for dbq |
| `skqe db use <file.db> [<file.db>]` | remembers the database(s) [[skqe dbq|skqe-dbq]] and [[skqe invalid-refs|skqe-invalid-refs]] read |
| `skqe db add <module>[,<module>] --db <file.db>` | adds an optional module or an extra to a database build-db made |
| `skqe db drop <extra>[,<extra>] --db <file.db>` | removes built extras (an index is dropped, a fact table emptied) |
| `skqe db sync --db <file.db>` | brings a database up to date in place: only what changed is read again |
| `skqe db watch --db <file.db>` | watches Data and plugins.txt while it runs, and syncs (or asks) after changes |
| `skqe db compare <a.db> <b.db>` | whether two databases of the same kind hold the same rows |

The databases are only ever read from the game's files; Data and staging folders are never written.

## Quick examples

```powershell
skqe db sync --db "<file.db>"
```

```powershell
skqe db sync --db D:\skqe-work\lo.db --dry-run
skqe db sync --db D:\skqe-work\lo.db
```

```text
[  0.84s] warning: more plugins than the game loads (257 full, max 254; 2512 light, max 4096)
[  0.84s] warning: DoorModPatch.esp: master(s) not in the load order: DoorMod.esp
[  0.85s] load order: 2769 plugins (257 full, 2512 light), 1 missing masters
[  0.87s] plan: decode 0, remove 0, 0 moved; 0.0% of the load order's bytes
plan (0.0 s)
```

## Build both for your game: `db build`

Finds this game's Data folder (`skqe staging --set-data`, else the installed game), its mod manager (Vortex's
staging folder, or MO2's selected profile as the game sees it) and load order (plugins.txt, or the MO2 profile's),
builds `skqe_plugins.db` and `skqe_assets.db` in the folder, and remembers them for dbq. `skqe dbq` offers this when
there is no database.

```powershell
skqe db build
skqe db build --in local
skqe db build --in "D:\skqe-work\dbs" --threads 8
skqe db build --plugins-only
```

| Option | Meaning |
|---|---|
| `--in local` | (default) `%LOCALAPPDATA%\skqe\db` |
| `--in data` | the Data folder |
| `--in <folder>` | any folder |
| `--threads n` | default: half the logical cores |
| `--plugins-only` / `--assets-only` | build one of the two |

## Remember databases for dbq: `db use`

One plugin database and one asset database are remembered; which is which comes from the database itself. A
database replaces only the remembered one of its own kind (`skqe db use new_assets.db` keeps the plugin database).
Each question uses the one it needs, or both. A `--db` on a dbq command overrides them for that question.

```powershell
skqe db use D:\skqe-work\lo.db D:\skqe-work\assets.db
skqe db use
skqe db use D:\skqe-work\lo.db --only
skqe db use --clear
```

```text
plugins  lo.db  (built 2026-11-26 17:35 UTC-6)
assets   assets.db  (built 2026-11-26 17:58 UTC-6)
```

`skqe db use` alone shows them, `--only` keeps just the ones given, `--clear` forgets them. (Build times are local time with the UTC
offset.) The list lives in `%LOCALAPPDATA%\skqe\dbq\state.json` (`SKQE_DBQ_STATE`
moves that folder).

## Add a module or an extra later: `db add`

Re-reads only those modules' subrecords from the same plugins and fills their tables (plus reference rows for any
FormIDs in them). Core tables are not touched. One transaction: if anything fails, nothing is added. It refuses
when a plugin changed (size or date) since the build (rebuild then; extras alone do not check), and refuses a
module that is already built.

| Name | What |
|---|---|
| `navmesh` | NAVM geometry (vertices, triangles, edge and door links) and NAVI |
| `landscape` | LAND terrain, CELL / WRLD height maps, occlusion, LOD offsets |
| `wrld_large_refs` | WRLD.RNAM large-reference lists |
| `fts_names` | full-text search over editor IDs and names |
| `eslable`, `deleted`, `missing_masters`, `invalid_refs` | plugin facts |
| `itm` | ITM records (reads the plugins: refused if one changed) |
| `idx_persistent_type`, `idx_ref_base` | indexes off by default (see `db drop`) |

```powershell
skqe db add navmesh --db D:\skqe-work\lo.db
skqe db add landscape,wrld_large_refs --db D:\skqe-work\lo.db
skqe db add itm --db D:\skqe-work\lo.db
skqe db add fts_names --db D:\skqe-work\lo_small.db
```

`lo_small.db` was built with `--skip fts_names,asset_refs` ([[skqe build-db|skqe-build-db#a-smaller-database]]); on a
database that has it, `db add fts_names` says `fts_names is already built` (exit 1).

`--threads n` and `--quiet` work as in build-db.

## Drop an extra: `db drop`

An index is dropped, a fact table emptied; `db add` builds them again. Modules cannot be dropped. Two indexes are
off by default and meant for this: build one for the queries that need it, drop it when done.

| Index | For |
|---|---|
| `idx_persistent_type` | persistent forms by type ("only persistent" filters) |
| `idx_ref_base` | placed objects by base object (filter references by the base's EditorID, name or type) |

```powershell
skqe db add idx_ref_base --db D:\skqe-work\lo.db
skqe db drop idx_ref_base --db D:\skqe-work\lo.db
```

```text
[  4.59s] idx_ref_base
[ 60.13s] done: D:\skqe-work\lo.db
dropped idx_ref_base
```

## Bring it up to date: `db sync`

```text
skqe db sync --db <file.db> [--data <Data>] [--load-order plugins.txt | --plugins a,b,..]
             [--dry-run] [--no-rebuild] [--max-share pct] [--analyze] [--json] [--threads n] [--quiet]
```

In place, in one transaction: the result holds what a fresh build-db of the same inputs holds. A plugin keeps its
`plugin_no` for as long as the database has it, and a new plugin gets the next free one, so after a sync `plugin_no`
order is not load order (`plugins.load_order` is). An asset database is synced as `skqe assets sync` does it.

**Inputs:** by default what the database recorded at build time (`skqe_meta`: `data_dir`, `load_order_source`,
`plugins_list`, and for an MO2 build `mo2_instance`, `mo2_profile`); `--load-order` or `--plugins` gives another load
order, and the database then records that one.

**What it looks at:** every plugin's size and write time, and for localized plugins their strings files (loose or in
a BSA). A plugin whose write time alone changed is checked by CRC. Then: added and changed plugins are decoded (only
those) and their old rows removed; removed plugins lose their rows; moved plugins are not re-read (only winners are
recomputed); a light-flag change re-reads the plugin and every plugin that lists it as a master. Winners,
fts_names, asset_refs, plugin facts, invalid_refs, itm and rebuild data follow.

**It builds fresh instead**, and says why, when that is faster or sync can't compare: the change touches more than
35% of the load order's bytes (`--max-share`), the schema, catalog or Data folder differ, an index sync uses was
dropped, or a COED owner changed record type. `--no-rebuild` refuses then instead; `--dry-run` only reports.

Measured on a 2,734-plugin load order (fresh build 118 s): nothing changed 1.4 s, 20 plugins moved 1.2 s, 3 added +
3 removed + 5 moved 3.6 s.

```powershell
skqe db sync --db D:\skqe-work\lo.db --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --dry-run
skqe db sync --db D:\skqe-work\lo.db --no-rebuild --json
skqe db sync --db D:\skqe-work\lo.db --max-share 50 --analyze
```

```json
{"action":"up to date","added":0,"changed":0,"removed":0,"moved":0,"touched":0,"failed":0,"share":0.0,"seconds":1.0781753}
```

| Option | Meaning |
|---|---|
| `--db <file.db>` | the database to update |
| `--data <Data>` | another Data folder (default: the recorded one) |
| `--load-order <file>` / `--plugins a,b,..` | another load order (it is then recorded) |
| `--dry-run` | only report what would happen |
| `--no-rebuild` | refuse instead of building fresh |
| `--max-share <pct>` | build fresh above this share of the load order's bytes (default 35) |
| `--analyze` | refresh SQLite's statistics (ANALYZE) after the sync |
| `--json` | the result as one JSON object |
| `--threads n`, `--quiet` | as in build-db |

## Keep it current while you mod: `db watch`

```text
skqe db watch --db <file.db> [--db <file.db>] [--auto | --ask] [--quiet-ms n] [--once] [--for seconds]
skqe db watch --set-mode auto|ask
```

Runs in the foreground (Ctrl+C stops) and watches, read-only, the folders each database was built from:

- plugin database: Data (plugins, BSAs, `Strings\`), the load-order file's folder (that file only), the game folder
  (`Skyrim.ccc`);
- asset database: Data and every staging or MO2 folder (all files), the load-order file, the MO2 profile folder,
  `Skyrim.ccc`.

When files change it waits until nothing has changed for `--quiet-ms` (default 3000) and no changed file is still
open for writing, so a mod manager deploying thousands of files, or the game rewriting plugins.txt at launch, is one
change. Then it prints what changed and syncs (`db sync` / `assets sync`), or asks first. plugins.txt rewritten with
the same lines is no change.

```powershell
skqe db watch --db D:\skqe-work\lo.db --db D:\skqe-work\assets.db
skqe db watch --db D:\skqe-work\lo.db --auto
skqe db watch --db D:\skqe-work\lo.db --ask --quiet-ms 5000
```

```powershell
skqe db watch --db D:\skqe-work\lo.db --auto --once --for 10
```

```text
watching (syncs automatically; 3000 ms quiet before a change counts; Ctrl+C stops):
  D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\* (plugins, BSAs, Strings)
  ...\play-Skyrim Special Edition (plugins.txt)
  D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition (skyrim.ccc)
```

```powershell
skqe db watch --set-mode ask
```

```text
watch.mode = ask (...\skqe\settings.json)
```

| Option | Meaning |
|---|---|
| `--auto` / `--ask` | sync at once / ask y/n each time. Without either: the saved choice (the `watch.mode` setting), asked for the first time |
| `--quiet-ms n` | how long nothing must change before it acts (default 3000) |
| `--once` | stop after the first change |
| `--for seconds` | stop after that many seconds |
| `--set-mode auto\|ask` | save the choice |

## Compare two databases: `db compare`

Whether two databases of the same kind hold the same rows: plugin numbers, form keys and ids are compared by what
they name; row ids, build times and ANALYZE statistics are left out. Lists the tables that differ with sample rows.
Exit code 0 = the same. (This is how sync is tested against fresh builds.)

```powershell
skqe build-db --out D:\skqe-work\vanilla_fresh.db --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --plugins Skyrim.esm,Update.esm,Dawnguard.esm,HearthFires.esm,Dragonborn.esm --quiet
skqe db compare D:\skqe-work\vanilla.db D:\skqe-work\vanilla_fresh.db
```

## See also
- [[skqe build-db|skqe-build-db]] · [[skqe build-assets|skqe-build-assets]] — build them
- [[skqe dbq|skqe-dbq]] — ask them
- [[Snapshots and Settings|Snapshots-and-Settings]] — the `watch.mode` setting, where state lives
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
