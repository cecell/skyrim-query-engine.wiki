# skqe build-db

One SQLite database of a whole load order, for any app or script to query with plain SQLite.

## What it does

`skqe build-db --out <file.db> --data <Data folder> [options]` decodes every plugin of a load order (in parallel)
and writes every record, every field, every FormID reference, the strings, the winners and a set of plugin facts
into one database. Plugins are decoded in parallel and one thread writes. The Bethesda plugins take about 20 seconds
(640 MB); a 2,769-plugin load order took 97 seconds with 16 threads on the author's PC. A 4,883-plugin load order
(5.6 million forms, 19 million field rows, 13 million references) took about 85 seconds and 3.6 GB.

- **Inputs:** the Data folder, and the load order from plugins.txt (`--load-order`), an explicit list
  (`--plugins`), a Mod Organizer 2 profile (`--mo2 --profile`), or neither: every plugin in the Data folder. Either
  way the five base masters and `Skyrim.ccc`'s Creation Club plugins come first, and ESM-flagged plugins load first.
- **Safe replace:** it builds `<file.db>.building` and replaces `<file.db>` only when the build succeeds.
- **Early database:** on a first build an *early* database (plugins, every record with its winner, EditorIDs, names
  and name search) is ready in seconds, then the full build replaces it.
- **Optional modules** (navmesh, landscape, large references), **extras** (name search, plugin facts, invalid
  references, asset references, ITMs) and **indexes**: `--with`, `--skip`, or later with
  [[skqe db add|skqe-db#add-a-module-or-an-extra-later-db-add]].
- **Snapshots:** with no `--out` (or a folder) the file gets a standard name with a time stamp
  ([[Snapshots and Settings|Snapshots-and-Settings]]).

What is in the database: [[Plugin Database Schema|Plugin-Database-Schema]]. Queries: [[SQL Cookbook|SQL-Cookbook]].
Plain-English questions: [[skqe dbq|skqe-dbq]]. It only reads plugins. To combine it with the asset database, run
`ATTACH 'assets.db'` in SQLite and join on `path` ([[skqe build-assets|skqe-build-assets]]).

**With `--mo2`** it builds what the game sees when Mod Organizer 2 starts it, without MO2 running. Each plugin is read
from the highest of Overwrite, the profile's enabled mods (`modlist.txt`: the first line wins) and the real Data
folder, and the load order is the profile's `plugins.txt`. `skqe_meta.data_source` records this, and `mo2_instance` /
`mo2_profile` let `db sync` and `db watch` resolve the same virtual Data again. `build-assets --mo2` does the same for
every asset file.

**Every form has one integer key**, `form_key = owner plugin_no * 16777216 + object ID`, computed from the bytes. It
is the same whichever plugin a reference is read from, so joins are plain integer joins. `plugin_no` is a stable id,
not a position: after a `db sync` it no longer follows load order (`plugins.load_order` does)
([[Plugin Database Schema|Plugin-Database-Schema#keys]]). `skqe build-db --help` has the details.

## Quick examples

```powershell
skqe build-db --out "<file.db>" --data "<Data folder>" --load-order "<plugins.txt>"
```

```powershell
skqe build-db --out C:\skqe-work\lo.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt"
```

Progress goes to stderr (trimmed):

```text
[  0.70s] warning: more plugins than the game loads (257 full, max 254; 2512 light, max 4096)
[  0.70s] warning: DoorModPatch.esp: master(s) not in the load order: DoorMod.esp
[  0.70s] load order: 2769 plugins (257 full, 2512 light), 1 missing masters
[  1.46s] winners of 4819172 forms (in memory)
[  6.13s] early: 5180771 forms written
...
[ 17.42s] early database ready: C:\skqe-work\lo.db (search works now; the full build continues)
[ 17.50s] decoding 2769 plugins with 16 threads
...
[ 89.95s] fts_names
[ 90.73s] eslable
[ 90.73s] deleted
[ 90.73s] missing_masters
[ 93.10s] invalid_refs
[ 96.67s] committed
[ 96.84s] done: C:\skqe-work\lo.db
```

## Options

| Option | Meaning |
|---|---|
| `--out <file.db>` | the database to write (built as `<file.db>.building`, moved into place on success). A folder, or no `--out` with the `output.dir` setting: a standard name is made ([[Snapshots and Settings|Snapshots-and-Settings]]) |
| `--data <folder>` | the game's Data folder (plugins, `Strings\`, BSAs). Default: the `build.data` setting |
| `--load-order <file>` | plugins.txt: its active (`*`) plugins, after the base masters and `Skyrim.ccc`. Default: the `build.load_order` setting |
| `--plugins a.esm,b.esp` | an explicit load order instead. Neither: every plugin in the Data folder (base masters, `Skyrim.ccc` order, then by name) |
| `--mo2 <instance> --profile <name>` | a Mod Organizer 2 setup as the game sees it when MO2 starts it: each plugin from the highest of Overwrite, the profile's enabled mods and the real Data folder; the load order is the profile's plugins.txt unless `--load-order` / `--plugins` is given. `<instance>` is the folder with `ModOrganizer.ini`. Default: the `build.mo2` and `build.profile` settings |
| `--language <name>` | the strings language (default `english`) |
| `--with m1,m2` | build optional modules too: `navmesh`, `landscape`, `wrld_large_refs`, the `itm` extra, the off-by-default indexes, or `rebuild` (what `skqe-w rebuild` needs; builds every module) |
| `--skip e1,e2` | leave out extras built by default (`fts_names`, `eslable`, `deleted`, `missing_masters`, `invalid_refs`, `asset_refs`, and the indexes) |
| `--threads <n>` | decode threads. Default: the `build.threads` setting, else logical cores - 1 |
| `--quiet` | no progress output |
| `--early` / `--no-early` | write an early database first (default: on when `--out` does not exist yet, off when it does, so the old database stays usable until the new one is done) |
| `--early-only` | stop after the early database |
| `--desc <text>` | a short description in the standard name (lowercased, spaces to `-`, `[a-z0-9-]`, at most 40 characters) |
| `--stamp <YYYY-MM-DD_HHMMSS>` | use this stamp in the standard name (`SKQE_BUILD_STAMP` does the same; the flag wins) |
| `--diagnostic` / `--no-diagnostic` | write (or not) the stats `.txt` next to the database; default: the `diagnostic` setting (off) |
| `--comment <text>` | a line for the stats file's comments (repeatable) |
| `--settings <file>` | read and write that settings file instead of the usual one |
| `--patterns <file>` | use another pattern catalog |

A flag on the command line always beats a setting ([[Snapshots and Settings|Snapshots-and-Settings]]).

## Output

One `.db` file (SQLite, schema version 20). Every record type has its own table `t_<type>` and the old per-type names stay as views, so queries written for
earlier versions mostly keep working. With `--diagnostic`, also `<name>.txt`: skqe version, command line,
inputs, threads, per-phase times, every table with its row count. See
[[Plugin Database Schema|Plugin-Database-Schema]] for the tables.

Schema 20 holds every file name a record names as a plain value: `asset_refs` has one row per name (`name`, `raw`,
`kind`, `form_id`, ...), `stat_mnam` and `vmad_scripts` hold the names a type table keeps as JSON, and
`st_asset_columns` lists every column that holds a file name
([[Asset file names|Plugin-Database-Schema#asset-file-names]]). A schema 19 database is refused by `db sync`,
`db add`, `db drop` and dbq: rebuild it. The run records its stamp (`skqe_meta.build_stamp`) so that
[[skqe-w check-assets|skqe-w-check-assets]] can tell a plugin database and an asset database of one snapshot.

## More examples

### Only the base game

```powershell
skqe build-db --out C:\skqe-work\vanilla.db --data "C:\...\Skyrim Special Edition\Data" --plugins Skyrim.esm,Update.esm,Dawnguard.esm,HearthFires.esm,Dragonborn.esm
```

### A Mod Organizer 2 profile

```powershell
skqe build-db --out C:\skqe-work\mo2.db --data "<Data folder>" --mo2 "<MO2 instance>" --profile Default
```

### Navmesh, landscape and ITM tables

```powershell
skqe build-db --out C:\skqe-work\lo_nav.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --with navmesh,landscape
skqe build-db --out C:\skqe-work\lo_itm.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --with itm
```

ITM detection reads every plugin and its masters: the slowest extra. Both can also be added later:
`skqe db add navmesh --db <file.db>`, `skqe db add itm --db <file.db>` ([[skqe db|skqe-db]]). The navmesh module is
about 0.5 GB for the Bethesda plugins and landscape about 1.5 GB; `wrld_large_refs` is small. Their tables exist in
every build and stay empty until the module is built.

### A smaller database

```powershell
skqe build-db --out C:\skqe-work\lo_small.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --skip fts_names,asset_refs
```

### A usable database in seconds

```powershell
skqe build-db --out C:\skqe-work\lo_early.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --early-only
```

The early database has plugins, every record with its winner, EditorIDs, names and name search
(`skqe_meta.build_state` = `early`); every other table is empty.

### Fewer threads, no progress, no early database

```powershell
skqe build-db --out C:\skqe-work\lo.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --no-early --threads 8 --quiet
```

### Strings in another language

```powershell
skqe build-db --out C:\skqe-work\lo.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --language english
```

`--language` names the string tables read (`Strings\<plugin>_<language>.STRINGS`...).

### What skqe-w rebuild needs

```powershell
skqe build-db --out C:\skqe-work\rebuild.db --data "C:\...\Skyrim Special Edition\Data" --plugins Skyrim.esm,Update.esm --with rebuild
```

### A labelled snapshot in a folder

`--out` names an existing folder: the file gets a standard name, here `<stamp>_plugin_before-patch.db`.

```powershell
skqe build-db --out C:\skqe-work --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --desc "before patch"
```

### No options at all

With the settings `build.data`, `build.load_order` and `output.dir` set
([[Snapshots and Settings|Snapshots-and-Settings]]), this builds a snapshot into `output.dir`:

```powershell
skqe build-db
```

## Exit codes

0 the database was built (a plugin that could not be read is reported, gets a `load_error` and no rows, and the
build carries on); otherwise an error, and `<file.db>` is left as it was.

## See also
- [[Plugin Database Schema|Plugin-Database-Schema]] — the tables
- [[SQL Cookbook|SQL-Cookbook]] — queries
- [[skqe db|skqe-db]] — keep it up to date (`db sync`, `db watch`), add modules later
- [[Snapshots and Settings|Snapshots-and-Settings]] — standard names, stamps, the stats file
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
