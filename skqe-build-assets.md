# skqe build-assets

Every asset file (loose in Data, in your mod manager's staging folders, MO2, and packed in BSAs) as one SQLite
database, with header facts per file type and the copy the game loads.

## What it does

`skqe build-assets --out <assets.db> --data <Data folder> [options]` catalogues every file in the Data folder, in
mod staging folders and packed in their BSAs, reads header facts for textures, meshes, sounds, scripts, animations
and tri files, and works out which copy of each path the game loads (the **winner**). ATTACH it to a plugin
database and join on `paths.path` and plugin names ([[SQL Cookbook|SQL-Cookbook#both-databases-together]]).

Files are only read: Data and staging folders are never written. The database is built as `<file.db>.building`
and moved over `<file.db>` when the build succeeds.

How it reads: folders are walked from directory listings with their NTFS file IDs (no file is opened for that), file
headers are read by a thread pool, largest work first, and one thread writes. The real Data folder (870,401 loose
files, 892 BSAs, 1.53 million rows) builds in about 100 seconds and 1.3 GB. To use it with a plugin database, run
`ATTACH` on one from the other and join on `paths.path` and plugin names. With `--mo2` it does for every asset file
what `skqe build-db --mo2` does for plugins.

## Quick examples

```powershell
skqe build-assets --out "<assets.db>" --data "<Data folder>" --load-order "<plugins.txt>"
```

```powershell
skqe build-assets --out C:\skqe-work\assets.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt"
skqe build-assets --out C:\skqe-work\assets_staging.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --staging auto
```

```text
[  3.65s] reading 583093 files (829 archives) with 16 threads
[ 33.73s]   679506 file rows, 168/583093 work items started
...
```

## Options

| Option | Meaning |
|---|---|
| `--out <file.db>` | the database to write. A folder, or no `--out` (`output.dir`): a standard name ([[Snapshots and Settings|Snapshots-and-Settings]]) |
| `--data <folder>` | the game's Data folder; always scanned. Default: the `build.data` setting |
| `--staging <root>` | a mod staging root (any manager): each immediate subfolder is one mod. A Vortex staging folder is recognised. `--staging auto` finds Vortex's or MO2's for this Data folder ([[skqe staging|skqe-staging]]) |
| `--manager vortex\|mo2` | with `--staging auto`: which manager to look for |
| `--mo2 <instance> --profile <name>` | an MO2 instance (the folder with `ModOrganizer.ini`): every mod folder, enabled flags and priority from the profile's `modlist.txt`, overwrite highest, the profile's plugins.txt and inis. With nothing deployed in Data, winners come from the virtual Data |
| `--load-order <file>` | plugins.txt (its active plugins, after the base masters and `Skyrim.ccc`): which plugin BSAs load. Default: the MO2 profile's, else every plugin in Data |
| `--hash` | SHA-256 of every file (packed: of its unpacked bytes). Off by default: it reads everything |
| `--skip e1,e2` | leave out extras (on by default): `nif_textures` (with `nif_refs`), and the indexes `files_path`, `files_root`, `files_archive`, `paths_kind`, `paths_name` (a file by its name alone), `nif_textures_path` (which meshes use a texture), `nif_textures_name`, `nif_refs_path` and `nif_refs_name` |
| `--threads <n>` | read threads. Default: the `build.threads` setting, else logical cores - 1 |
| `--quiet` | no progress output |
| `--desc`, `--stamp`, `--diagnostic`, `--no-diagnostic`, `--comment` | snapshot names and the stats file, as in build-db ([[Snapshots and Settings|Snapshots-and-Settings]]) |
| `--settings <file>`, `--patterns <file>` | as on every command |

Settings supply defaults (a flag wins): `build.data`, `build.load_order`, `build.staging`, `build.mo2`,
`build.profile`, `build.manager`. `build.staging` and `build.mo2` are not used when `--staging` or `--mo2` is on the
command line.

## Winners

- `in_data = 1`: the game sees this copy in Data. A staging file that is the same physical file as the Data file at
  its path (a hardlink) is stored once, with its staging root. A Data file no staging folder holds keeps the Data root.
  A staging copy that differs from Data has `in_data = 0`. Packed files take their archive's.
- `is_winner = 1`: the copy the game loads. A loose `in_data` copy wins. Otherwise the copy in the loaded archive with
  the highest `load_rank` wins: archives in the ini lists (`sResourceArchiveList`, `sResourceArchiveList2` of
  `Skyrim.ini` / `SkyrimCustom.ini` in `Documents\My Games\Skyrim Special Edition`; the vanilla list when neither
  sets one) load first, then `<Plugin>.bsa` and `<Plugin> - Textures.bsa` of active plugins, in load order. Paths the
  game does not see have no winner.

## What is in it (schema version 7)

| Table / view | What it holds |
|---|---|
| `roots` | where files come from: `kind` (data / staging / overwrite), `name`, `path`, `manager`, `enabled`, `priority`, `file_count`, `total_size`, `max_mtime` |
| `paths` | every normalized relative path once (lower case, backslashes, relative to Data): `dir`, `name`, `ext`, `kind` (texture, mesh, audio, voice, script, animation, plugin, archive, strings, interface, facegen, bodyslide, other) |
| `files` | every copy of every file: `path_id`, `root_id`, `archive_id` (the BSA it is packed in; NULL = loose), `size` (packed: unpacked), `packed_size`, `mtime`, `in_data`, `is_winner`, `hash` (optional SHA-256), `error` (why the file or its header could not be read), and for loose files `file_ref` (the NTFS file ID) and `write_time` (in 100 ns units), which `assets sync` compares |
| `archives` | per BSA: `version`, `flags`, `file_flags`, `file_count`, `compressed`, `loaded_by` (ini / plugin / NULL: whether and why the game loads it), `plugin`, `load_rank` (in which order) |
| `dds`, `tga`, `nif`, `audio`, `lip`, `pex`, `hkx`, `hkx_names`, `tri`, `tri_morphs` | header facts by type, keyed by `files.file_id`, loose and packed alike. `nif.game`: `se`, `le` (strips: SE cannot use them), `both`, `unknown` (Cathedral Assets Optimizer's rule, not the BS version). The `.btr` / `.bto` terrain and object LOD meshes get only their texture names, no `nif` row |
| `hkx_refs` | the names that link Havok files, one row per name: a project's characters, a character's behaviour graph, skeleton, ragdoll and animations, a graph's clips, the graphs it calls and its `.kf` sequences (`kind`, `raw` as stored, `name` = the file name alone, indexed). The row as stored has `project_file_id` NULL; for every winning project that reaches the file (project → character → behaviour) there is one more row with `project_file_id` = that project and `path` = the name resolved against the project's folder (`..\` applied, lower case: joins `paths.path`), with its `path_id` |
| `pex_form_refs` | where a compiled script fetches a form by number and plugin name (`Game.GetFormFromFile`, `GetForm`, `GetFormEx`, and wrappers that pass an integer, then a plugin name; not JContainers' `getForm`): one row per call with `callee`, `kind` (`literal`, `propagated`, `property_default`, `dynamic`), `raw_id`, `form_id` (low 24 bits), `plugin` (lower case, NULL when the script computes it), `plugin_kind`, `object`, `state`, `function`, `ip` |
| `pex_lookups` | the same for a form fetched by EditorID (`Quest.GetQuest`, `Keyword.GetKeyword`, `GetFormFromEditorID`: `kind` `editor_id`) or a plugin by name (`Game.GetModByName`: `mod_name`); `arg` is the literal (NULL when computed), compared without regard to case |
| `voice` | `Sound\Voice\<plugin>\<voicetype>\...`: `plugin`, `voice_type`, `object_id` (the INFO), `response` |
| `facegen` | `FaceGenData\FaceGeom\|FaceTint\<plugin>\<formid>`: `kind`, `plugin`, `object_id` |
| `winning_files` | view: the copy of each path the game loads (`path`, `kind`, `root`, `archive`, `size`, ...) |
| `conflicts` | view: paths with more than one copy, the winner marked |
| `nif_textures` | (extra) every texture name a mesh holds (`BSShaderTextureSet`, `BSEffectShaderProperty`, `BSSkyShaderProperty`, every `NiSourceTexture` that reads a file; in `.nif` and in the `.btr` / `.bto` LOD meshes), one row per name: `texture` the plain normalized path (joins `paths.path`), `name` the file name alone (lower case, indexed), `raw` the text as the mesh stores it; `path_id` NULL when no such file exists anywhere. A name that does not normalize keeps a row (what the file says, lower case) |
| `nif_refs` | (extra, with `nif_textures`) the other files a mesh names, one row each: its behaviour graph (`BSBehaviorGraphExtraData`) and the string extra data that hold a file name (BODYTRI's `.tri`, a physics engine's `.xml`): `block`, `field`, `kind`, `raw`, `path`, `name`, `path_id` |
| `skqe_meta`, `st_tables`, `st_columns` | settings and counts; the dictionary. `skqe_meta` also holds `build_stamp` and `load_order_plugins` (the load order's plugins with their size and write time), which [[skqe-w check-assets|skqe-w-check-assets]] compares with a plugin database |

The header facts per type. The `dds`, `tga`, `nif`, `audio`, `lip`, `hkx` and `hkx_names` facts all come from
[beth-asset-metadata](https://github.com/cecell/beth-asset-metadata):

- `nif`: with vertex and triangle counts and skin-partition strips;
- `audio`: with a FUZ's lip units; `lip`;
- `hkx`: Havok version, pointer size (LE or SE), content kind, animation duration, frames and tracks, and counts of
  annotations, behaviour events and variables, clip animations and a character's animations; `hkx_names` holds each
  of those names: annotations with their times, variables with their types, object classes;
- `pex`: script, parent and the parent's file (`parent_path`, `scripts\<parent>.pex`); `pex_form_refs` and `pex_lookups`
  come from the compiled scripts through the [skqe-papyrus-tools](https://github.com/cecell/skqe-papyrus-tools)
  library, the same reading as its `pex refs`. A script it refuses is recorded in `files.error` (`pex calls: ...`);
- `tri` / `tri_morphs`: FaceGen and BodySlide morph names;
- `voice` and `facegen` come from their path conventions (plugin and object ID), not from file contents.

The extra indexes are `files_path`, `files_root`, `files_archive`, `paths_kind`, `paths_name` (a file by its name
alone), `nif_textures_path` (which meshes use a texture), `nif_textures_name`, `nif_refs_path` and `nif_refs_name`.

**Older databases:** dbq and [[skqe-w check-assets|skqe-w-check-assets]] refuse a schema 6 database with "rebuild it
with skqe build-assets"; `assets sync` builds it fresh instead, saying why (with `--no-rebuild`: an error).

## More examples

### A Vortex staging folder named explicitly

```powershell
skqe build-assets --out C:\skqe-work\assets_staging.db --data "C:\...\Skyrim Special Edition\Data" --staging "<staging folder>" --manager vortex
```

### Mod Organizer 2

```powershell
skqe build-assets --out C:\skqe-work\assets.db --data "<Data folder>" --mo2 "<MO2 instance>" --profile Default
```

### With file hashes

```powershell
skqe build-assets --out C:\skqe-work\assets_hash.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --hash
```

`--hash` reads every byte of every file, loose and packed: much slower than a normal build.

### Smaller and quieter

```powershell
skqe build-assets --out C:\skqe-work\assets_small.db --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --skip nif_textures --threads 8 --quiet
```

## Keep it up to date: `skqe assets sync`

```text
skqe assets sync --db <assets.db> [--data <folder>] [--staging <root>|auto | --mo2 <instance> --profile <name>]
                 [--load-order <file>] [--threads <n>] [--dry-run] [--no-rebuild] [--quiet]
```

Brings an asset database up to date in place: the result equals a fresh build-assets of the same inputs, apart from
row ids, timestamps and ANALYZE statistics. It walks every root as the build does and compares each loose file with its row
by path, size, mtime, NTFS file ID and write time; only new and changed files are read (a changed BSA has every packed
file read again); gone files are deleted with their detail rows. Hardlinks, the archive load plan, winners,
`nif_textures.path_id`, roots and counts are recomputed. One transaction: a failure leaves the database as it was.

It builds fresh (into the same file) instead, saying why, when that is faster (more than half the reads), when the
database has another schema version, or when an older skqe built it without file stamps. Defaults are what it was
built from (Data, staging or MO2, the load-order file, `--hash`, skipped extras: all recorded in `skqe_meta`); the
hash setting and skipped extras are always the ones it was built with. `--no-rebuild` makes those cases an error, and
`--dry-run` only reports the plan. `skqe db sync` given an asset database syncs it this way.

Measured on the real Data folder above (874k loose files, 831 BSAs, 1.53 million rows; a fresh build takes 143 s): a
sync with nothing changed takes 2.4 s (the walk is 0.8 s), a plugins.txt reorder that re-ranks 409 archives 7.6 s,
and adding a 1,926-file mod with a BSA to a staging folder 5.6 s. Each compared equal to a fresh build.

```powershell
skqe assets sync --db C:\skqe-work\assets.db --dry-run
skqe assets sync --db C:\skqe-work\assets.db
skqe assets sync --db C:\skqe-work\assets.db --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --no-rebuild
```

| Option | Meaning |
|---|---|
| `--db <assets.db>` | the database to update |
| `--data`, `--staging` (or `auto`), `--mo2 --profile`, `--load-order` | other inputs (default: what it was built from) |
| `--threads <n>` | read threads (default: logical cores - 1) |
| `--dry-run` | say what would change (or why it would rebuild); change nothing |
| `--no-rebuild` | fail instead of falling back to a fresh build |
| `--quiet` | no progress output |

## Compare two asset databases: `skqe assets compare`

Whether two asset databases hold the same: every table, ids mapped to what they stand for (a file to its root, path
and archive), row order, build / edit times and statistics ignored. Exit code 0 when equal; otherwise the differing
rows are listed.

```powershell
skqe assets compare C:\skqe-work\assets.db C:\skqe-work\assets_small.db
```

```text
...
table skqe_meta: 19 vs 19 rows, 1 only in the first, 1 only in the second
  < key='modules_not_built'	value=''
  > key='modules_not_built'	value='nif_textures'
```

(`assets_small.db` skipped `nif_textures`, so this lists that table as different and exits 1.)

## Query it

```sql
SELECT path, root, archive FROM winning_files WHERE path LIKE 'meshes\armor\iron\%';
```

The schema 7 tables, on files from Bethesda's own archives: the forms a script fetches by number, the names a Havok
character file links, and the behaviour graph a mesh names.

```sql
SELECT w.path, p.callee, p.kind, printf('%06X', p.form_id), p.plugin FROM pex_form_refs p JOIN winning_files w ON w.file_id = p.file_id WHERE p.plugin = 'dawnguard.esm' AND p.kind = 'literal' AND w.archive LIKE 'Skyrim%' LIMIT 3;
SELECT w.path, r.kind, r.raw, r.name FROM hkx_refs r JOIN winning_files w ON w.file_id = r.file_id WHERE w.path = 'meshes\actors\character\characters\defaultmale.hkx' AND r.project_file_id IS NULL LIMIT 4;
SELECT w.path, n.block, n.kind, n.raw FROM nif_refs n JOIN winning_files w ON w.file_id = n.file_id WHERE w.archive LIKE 'Skyrim - Meshes%' LIMIT 1;
```

```text
scripts\dlc2initcrossdlcscript.pex|game.GetFormFromFile|literal|001408|dawnguard.esm
scripts\dlc2initcrossdlcscript.pex|game.GetFormFromFile|literal|001DB8|dawnguard.esm
scripts\dlc2initcrossdlcscript.pex|game.GetFormFromFile|literal|00352A|dawnguard.esm
```

```text
meshes\actors\character\characters\defaultmale.hkx|behavior|Behaviors\0_Master.hkx|0_master.hkx
meshes\actors\character\characters\defaultmale.hkx|rig|Character Assets\skeleton.HKX|skeleton.hkx
meshes\actors\character\characters\defaultmale.hkx|ragdoll|Character Assets\skeleton.HKX|skeleton.hkx
meshes\actors\character\characters\defaultmale.hkx|animation|Animations\1HM_1stP_Run.hkx|1hm_1stp_run.hkx
```

```text
meshes\dlc01\effects\dlc1falmerscorpion.nif|BSBehaviorGraphExtraData|animation|DLC01\SharedBehaviors\ScorpionTrap\ScorpionTrap.hkx
```

More recipes, and joins with the plugin database: [[SQL Cookbook|SQL-Cookbook#asset-database]]. In plain English:
[[skqe dbq|skqe-dbq]] ("which meshes use femalehead.dds").

## See also
- [[skqe search|skqe-search]] — find a file without building anything
- [[skqe staging|skqe-staging]] — where your mod manager keeps its mods
- [[skqe db|skqe-db]] — `db build` builds this and the plugin database in one step; `db watch` keeps both current
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
