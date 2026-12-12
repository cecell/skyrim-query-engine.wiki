# Plugin Database Schema

What is in a database from [[skqe build-db|skqe-build-db]] (schema version 20), and how its keys work.

## What it does

The database is plain SQLite: any client opens it (the examples use the `sqlite3` command-line program, which is
not part of skqe; Python's `sqlite3` module works the same). The database documents itself: `st_tables` and
`st_columns` describe every table and column ([below](#the-data-dictionary-st_tables-st_columns)); `st_asset_columns`
lists the columns that hold a file name ([Asset file names](#asset-file-names)).

## Quick examples

```powershell
sqlite3 C:\skqe-work\lo.db "SELECT form, recorded_in FROM forms_v WHERE edid = 'IronSword';"
sqlite3 C:\skqe-work\lo.db ".tables"
```

```text
Skyrim.esm:012EB7|Skyrim.esm
Skyrim.esm:012EB7|CommunityPatch.esp
Skyrim.esm:012EB7|TestPatch.esp
```

## Keys

```text
form_key = owner plugin_no * 16777216 + object ID
owner    = form_key >> 24          object ID = form_key & 0xFFFFFF
```

`form_key` names a form, the same in every table whichever plugin a reference was read from, so joins are plain
integer joins. skqe computes it from the record's bytes. In light plugins the object ID is 12-bit, as the game reads it. `plugin_no` is a plugin's number in
*this* database (not its load order position: `plugins.load_order` is that). It is a stable id, not a position: a
plugin keeps its `plugin_no` for as long as the database has it, and after a `db sync` a new plugin gets the next free
number, so `plugin_no` order no longer follows load order ([[skqe db|skqe-db#bring-it-up-to-date-db-sync]]). An occurrence of a form (one plugin's
copy) is `(form_key, plugin_no)`. `forms.id` identifies an occurrence too: 2^40 + plugin_no × 2^24 + the record's
index in its plugin.

## Core tables and views

| Table / view | What it holds |
|---|---|
| `plugins` | one row per plugin: `plugin_no`, `name`, `load_order`, `mod_index` (the light slot for light plugins), `is_light`, `is_master`, `is_localized`, header facts (`header_flags`, `hedr_version`, `num_records`, `next_object_id`, `author`, `description`), `file_exists`, `path`, `size`, `mtime`, `crc32`, `form_count`, `load_error`. Masters not in the load order get a row with `load_order` NULL, and so does `SkyrimSE.exe`, the owner of the forms the engine defines itself (PlayerRef...) |
| `plugin_masters` | `plugin_no`, `idx`, `master_no` |
| `tes4`, `tes4_mast`, `tes4_onam` | each plugin's header record: HEDR, author, masters, and the list of overridden forms (ONAM). `tes4` is keyed by `plugin_no`; its last column, `form_version`, is the form version from the record header (44 = saved by an SE tool, 43 = LE) |
| `forms` | one row per occurrence of a form: the plugin that owns it and every plugin that overrides it. `id`, `form_key`, `plugin_no`, `type`, `edid`, record flags, `parent_key` (the WRLD / CELL / DIAL it sits in), `stored_formid`, `is_winner` (the copy loaded last) |
| `forms_v` | view: `forms` with readable keys (`form` = `Skyrim.esm:012EB7`), the in-game load-order FormID, `recorded_in`, `is_override`, `is_deleted`, `is_winner` |
| `winning_forms` | `forms_v` of the winners only |
| `strings` | `plugin_no`, `kind` (strings / dlstrings / ilstrings), `id`, `text` |
| `skqe_meta` | build settings and versions (`schema_version`, `data_dir`, `load_order_source`, `built_at`, `language`, ...). `data_source` records where the plugins were read from; for a Mod Organizer 2 build (`--mo2`) `mo2_instance` and `mo2_profile` let `db sync` and `db watch` resolve the same virtual Data again |
| `skqe_version` | who built the database, with its `ddl_version` and `dml_version` |
| `st_record_types` | every record type |
| `skqe_modules` | what is built: `name`, `built_at`, `settings` |

## One view per record type

`weap`, `npc_`, `cell`, `refr`, ...: one row per occurrence (`form_key`, `plugin_no`), one column per field of each
subrecord that occurs once, named `subrecord_field`: `weap.data_damage`, `npc_.acbs_level`, `weap.full` (the name as
text). `winning_<type>` (`winning_weap`) holds the winners.

**Child views** `<type>_<subrecord>` (`form_key`, `plugin_no`, `idx`) hold subrecords that repeat in a record
(`npc__snam` factions, `lvli_lvlo` entries, conditions `*_ctda`) and lists of FormIDs inside one (`weap_kwda`
keywords).

The rows live in physical tables `t_<name>` (`st_tables.data_table`): `t_<type>(id, columns...)` with
`id = forms.id`, and `t_<type>_<subrecord>(form_id, idx, columns...)` WITHOUT ROWID. A type table is keyed by
`forms.id` (`id`), a child table by `(form_id, idx)`, the TES4 header by `plugin_no`; nothing else is indexed. The
views join them to `forms`, so queries by `form_key, plugin_no` work; a query by `forms.id` can use the physical
tables directly.

Table names keep all 4 characters of the record type (`NPC_` is `npc_`). The tables are generated from the pattern
catalog, so every record type has the same tables in every build.
**Coming from an older database** (built before 0.98): the old table names (`weap`, `npc_`, `weap_kwda`...) stay as views,
so most queries keep working; `forms.id` is now an integer key and the rows live in `t_<type>` tables. Rebuild older databases
(`db add` refuses them).

Value conventions: FormID columns hold `form_key` integers; other lists, and anything nested below them, are JSON
text; bitfield flags are a JSON list of names; raw byte runs are BLOBs (`kind` = `bytes` in `st_columns`;
`SELECT hex(col)` gives the hex text skqe export shows; inside JSON values they stay hex text). A uint64 column holds 20-digit text: compare it with `printf('%020d', n)`.

## References (the xref)

| View | What it holds |
|---|---|
| `form_refs` | one row per FormID inside a record, wherever it sits: (`form_key`, `plugin_no`) = the occurrence, `ref_key` = the form it points at, `path_id` → `ref_paths` (record type and field path, such as `SNAM.Faction` or `KWDA`). Indexed by `ref_key`: what references X |
| `form_refs_v` | the same, readable |

`form_refs` is a view over the table `t_form_refs(form_id, n, ref_key, path_id)`, which is clustered by form (what a
form references) and indexed by `ref_key` (what references a form). References are found wherever they sit: in
columns, in child tables and in nested JSON.

| View | What it holds |
|---|---|
| `winning_refs` | references made by the winning copies: `form`, `recorded_in`, `type`, `path`, `ref`, keys |
| `dangling_refs` | references to forms no plugin defines |

A `COED` whose owner is an `NPC_` adds a row for its +4, the
Global: path `COED.global_variable_or_rank`, unless +4 is 0 or -1 ("none"). The owner is read from any plugin of the
load order; the last copy in load order decides. The `COED` column keeps the number as stored.

"Sits in this cell" is `forms.parent_key`, not a reference.

## Asset file names

Every file a record names can be found by its plain name, with no `LIKE`, no JSON function and no parsing.

**`asset_refs`** holds one row per file name a form names (every occurrence its own rows; a name repeated in a record
is not merged):

| Column | What |
|---|---|
| `form_key`, `plugin_no` | the occurrence |
| `form_id` | its `forms.id` (NULL for the TES4 header) |
| `path` | the name normalized like the asset database's paths (`meshes\weapons\iron\ironswordtopbroken.nif`): join on it |
| `name` | the file name alone, lower case (`ironswordtopbroken.nif`) |
| `raw` | the name as the plugin stores it (`Weapons\Iron\IronSwordTopBroken.nif`) |
| `kind` | `nif`, `texture`, `animation`, `sound`, `script` or `other` |
| `idx` | the position inside the field: a list row, a VMAD script, a LOD level of `STAT.MNAM`; 0 for a single value. In a child table it is `row * 65536 + position` |
| `alt` | 1 for the `.xwm` the game plays instead of a `.wav` a sound field names; 0 for the name as declared |
| `path_id` | → `ref_paths`: which record type and field |

`path`, `name` and `form_id` are indexed (`asset_refs_path`, `asset_refs_name`, `asset_refs_form`). Every field that
names a file is read, the debris models (`DEBR`), lens flare textures (`LENS`), `WRLD` `XNAM` / `NNAM` and `RGDL`
`ANAM` included; a test of the build fails when a field that names a file is not.

```sql
SELECT fv.form, fv.type, fv.edid, fv.recorded_in, a.kind, a.raw FROM asset_refs a JOIN forms_v fv ON fv.id = a.form_id WHERE a.name = 'ironswordtopbroken.nif';
```

```text
Skyrim.esm:0E72B0|MISC|IronSwordBrokenTop|Skyrim.esm|nif|Weapons\Iron\IronSwordTopBroken.nif
Skyrim.esm:0E72B0|MISC|IronSwordBrokenTop|CommunityPatch.esp|nif|Weapons\Iron\IronSwordTopBroken.nif
```

**Two plain tables** hold the file names that a type table can only keep as JSON. Both are child views like the
others (`form_key`, `plugin_no`; physical tables `t_stat_mnam` and `t_vmad_scripts` keyed by `forms.id`), filled by
every build and by `db sync`, and their name columns are indexed and compared without regard to case. The JSON
columns (`stat.mnam`, `<type>.vmad_scripts`, `<type>.vmad_fragments`) stay as they were.

| View | What |
|---|---|
| `stat_mnam` | one row per LOD level of a static that has a LOD mesh: `idx` = the level, `mnam` = the file name as stored |
| `vmad_scripts` | the script names of every record type's VMAD: `source` says which column the name is in (`t_acti.vmad_scripts` for an attached script, `t_qust.vmad_fragments` for a fragment script), `idx` the position in it, `name` the script name as stored |

```sql
SELECT fv.form, fv.edid, s.idx, s.mnam FROM stat_mnam s JOIN forms_v fv ON fv.form_key = s.form_key AND fv.plugin_no = s.plugin_no WHERE fv.recorded_in = 'Skyrim.esm' LIMIT 4;
SELECT fv.form, fv.type, fv.recorded_in, v.source, v.idx FROM vmad_scripts v JOIN forms_v fv ON fv.form_key = v.form_key AND fv.plugin_no = v.plugin_no WHERE v.name = 'defaultActivateSelf' LIMIT 3;
```

```text
Skyrim.esm:10F167|ICLOD|0|LOD\ICLOD.nif
Skyrim.esm:10F167|ICLOD|1|LOD\ICLOD.nif
Skyrim.esm:10F167|ICLOD|2|LOD\ICLOD.nif
Skyrim.esm:10AAEA|NorTmpExtPlatTowerBridge01LightIce|0|LOD\NordicExterior\NorTmpExtPlatTowerBridge01_LOD.nif
```

```text
Skyrim.esm:048AC0|ACTI|Skyrim.esm|t_acti.vmad_scripts|0
Skyrim.esm:102FBC|REFR|Skyrim.esm|t_refr.vmad_scripts|0
Skyrim.esm:108535|REFR|Skyrim.esm|t_refr.vmad_scripts|0
```

**`st_asset_columns`** (`id`, `column_name`, `type`) is part of the data dictionary: one row per plain column that
holds exactly one asset file name, `column_name` as `table.column` of the physical table (`t_armo.model`), `type` one
of `texture`, `mesh`, `animation`, `sound`, `voice`, `script`, `other`. It is filled at build time from the same test
`asset_refs` reads its fields with, so the two always agree. No listed column is JSON: `STAT.MNAM` and the VMAD
script names are listed through their plain tables (`t_stat_mnam.mnam`, mesh; `t_vmad_scripts.name`, script).
`asset_refs`'s own columns hold names of every kind and are not listed.

```sql
SELECT type, count(*) FROM st_asset_columns GROUP BY type;
SELECT column_name, type FROM st_asset_columns WHERE column_name LIKE 't_weap%' OR column_name LIKE 't_stat%' OR column_name LIKE 't_vmad%';
```

```text
animation|1
mesh|72
other|2
script|1
sound|4
texture|90
```

```text
t_stat.modl|mesh
t_weap.icon|texture
t_weap.mico|texture
t_weap.mod3|mesh
t_weap.modl|mesh
t_weap_dmdl.dmdl|mesh
t_stat_mnam.mnam|mesh
t_vmad_scripts.name|script
```

**Older databases:** a schema 19 database is refused with "rebuild it with skqe build-db" (`db sync`, `db add`,
`db drop` and [[skqe dbq|skqe-dbq]] say so). Before schema 20 `asset_refs` had only `form_key`, `plugin_no`, `path`
and `path_id`, and there was no `st_asset_columns`, `stat_mnam` or `vmad_scripts`.

## Extras (built by default; `--skip` to leave out)

| Extra | Tables |
|---|---|
| `fts_names` | full-text search over every occurrence's editor ID and name: `form_names` (`id`, `form_key`, `plugin_no`, `edid`, `name`), `fts_names` (words, prefixes: `MATCH 'iron sword'`, `'iro*'`), `fts_names_tri` (substrings of 3+ characters: `MATCH 'onswo'`) |
| `eslable` | `plugin_facts.master_forms`, `eslable` (`Already`, `True`, `Save in CK`, `False`, `Corrupted`), `esl_needs_1130` |
| `deleted` | `plugin_facts.deleted_refs` (placed objects), `deleted_navm` |
| `missing_masters` | `plugin_facts.missing_masters`; view `missing_masters` (`plugin_no`, `plugin`, `master_no`, `master`, `file_exists`) |
| `invalid_refs` | `invalid_refs` (`form_key`, `plugin_no`, `ref_key`, `path_id`, `reason`, `holder_referenced`, `holder_parent`): references to forms no plugin defines. `plugin_facts.invalid_refs` counts only those held by a form another form references; `invalid_refs_all` counts all |
| `asset_refs` | `asset_refs`: every file a form names (models, textures, sounds, music, VMAD scripts as `scripts\<name>.pex`), one row per name, with the plain file name in `name` ([Asset file names](#asset-file-names)). `path` is normalized exactly like the asset database's paths, so `ATTACH 'assets.db'` and join on `path` to find a form's files or a file's users. On a 192-plugin load order: 150,946 references from 141 fields, of which 95-99.9% resolve to existing files |
| `itm` | **off by default** (`--with itm`): `itm_forms` (`form_key`, `plugin_no`, `type`), overrides identical to their masters' version; `plugin_facts.itm`. It reads every plugin and its masters, which is why it is off. It is compared the way xEdit's Quick Auto Clean does, without its known false positives (an added INFO PNAM or a DIAL subtype fix is a real change) |
| indexes | `idx_forms_key`, `idx_forms_plugin`, `idx_forms_type`, `idx_forms_edid`, `idx_forms_parent`, `idx_forms_flags`, `idx_plugin_masters`, `idx_leftovers`, `idx_refs_to`, `idx_asset_refs`; off by default: `idx_persistent_type`, `idx_ref_base` (references by their base object: 221 ms down to 5 ms on a 192-plugin load order) |

Every index is optional: each is an extra, on by default, that `--skip` leaves out and `skqe db add` builds later.
On a 192-plugin load order the indexes are 29% of the file (about 320 MB of 1.16 GB) and about 10 s of build time.
Without them a lookup scans its table: about 100 ms instead of under 1 ms at 2.3 million forms.

`plugin_facts` (`plugin_no`, `master_forms`, `eslable`, `esl_needs_1130`, `deleted_refs`, `deleted_navm`,
`missing_masters`, `invalid_refs`, `invalid_refs_all`, `itm`) gathers the per-plugin facts. The view `plugin_facts_v`
shows the shell extension's columns per plugin by name: master forms, ESLable, deleted, ITM, dirty, missing masters,
invalid references.

## Modules (optional; their tables exist in every build, empty until built)

| Module | What | Size for the Bethesda plugins |
|---|---|---|
| `navmesh` | NAVM geometry (vertices, triangles, edge and door links) and NAVI | about 0.5 GB |
| `landscape` | LAND terrain (heights, normals, colours, texture layers), CELL / WRLD height maps, occlusion, LOD offsets | about 1.5 GB |
| `wrld_large_refs` | WRLD.RNAM large-reference lists | small |
| `rebuild` | `rb_*` tables: what `skqe-w rebuild` needs to write each plugin back from the database | |

Build with `--with`, or add later: `skqe db add <module> --db <file.db>` ([[skqe db|skqe-db]]).
`st_tables.module` says which table belongs to which module or extra. `db add` re-reads only that module's
subrecords, fills only its tables (plus xref rows), runs in one transaction, and refuses if a plugin changed since the
build. Building with `--with` and adding later give identical databases.

The tables were checked cell for cell against `skqe export` on 21 record types of Skyrim.esm and Dawnguard.esm
(12.8 million values, 0 mismatches).

## Leftovers

`subrecord_overflow` (extra occurrences of subrecords expected once) and `subrecord_raw` (subrecords with no
pattern, or bytes that did not fit; `bytes` is a BLOB).

## Lookup tables

`ut_*`: `ut_ctda_functions` (condition functions and their parameter formats), `ut_enum_kinds` /
`ut_enum_values`, `ut_flag_kinds` / `ut_flag_values`, `ut_data_types`, `ut_stored_formats`,
`ut_disp_transforms`, and `ut_field_links` (which field of which record type used which list). They are carried
forward from the old database: shipped as `data/ut_reference.sql`, regenerated by `tools/import_ut_tables.py` from
`data/ut_kind_names.csv` and the list corrections in `data/ut_value_fixes.csv`.

`st_columns.flag_kind` / `enum_kind` bind a column to its names, by the `ut_field_links` first and then by name (on
the 5 masters plus USSEP: 119 flag columns and 85 value columns). Flag and enum kinds (`ut_flag_kinds`,
`ut_enum_kinds`) are named:

| Name | For |
|---|---|
| `{rt}_{fs}` | a flag set (`npc__acbs`) |
| `{rt}_{fs}_{field}` | an enumeration (`spel_spit_cast_type`) |
| `{rt}_head` | the record header flags |

`rt` is the record type and `fs` the subrecord signature, with all 4 characters of each. Generic sets keep generic
names (`ctda_run_on`). `skqe export --labels` puts the same names beside the values in its JSON. Views:
`record_flags_v` (record header flag names per type), `form_flag_names_v` (every set flag of every form by name),
`conditions_v` (every condition of every record type with its function's name: `form_key`, `plugin_no`, `type`,
`idx`, `type_flags`, `func_idx`, `function`, `comp_value`, `param1`, `param2`, `run_on`, `reference`, ...).

## The data dictionary: st_tables, st_columns

Every table and column, with its subrecord, its `skqe export` path, what a key column refers to, xEdit's name for
the subrecord, notes (how to read a BLOB column...), and `disp_transform` (how the Creation Kit shows a stored
number: `x255`, `1/x`, `/24`...; `skqe export --display` applies it).

```sql
SELECT column_name, kind, path, description FROM st_columns WHERE table_name = 'npc_';
```

```text
acbs_bleedout_override|int|ACBS.Bleedout Override|Configuration
acbs_calc_max_level|int|ACBS.Calc max level|Configuration
acbs_calc_min_level|int|ACBS.Calc min level|Configuration
...
```

```sql
SELECT table_name, column_name, disp_transform FROM st_columns WHERE disp_transform IS NOT NULL AND disp_transform <> '';
```

```text
imgs|tnam_blue|x255
...
ligh|data_flicker_frequency|1/x
...
wthr|data_wind_speed|/255
```

```sql
SELECT name, built_at FROM skqe_modules;
```

## See also
- [[SQL Cookbook|SQL-Cookbook]] — copy-paste queries
- [[skqe build-db|skqe-build-db]] — build it
- [[skqe build-assets|skqe-build-assets]] — the asset database, which joins on `path`
- [[Concepts]] · [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
