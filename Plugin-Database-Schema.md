# Plugin Database Schema

What is in a database from [[skqe build-db|skqe-build-db]] (schema version 19), and how its keys work.

## What it does

The database is plain SQLite: any client opens it (the examples use the `sqlite3` command-line program, which is
not part of skqe; Python's `sqlite3` module works the same). The database documents itself: `st_tables` and
`st_columns` describe every table and column ([below](#the-data-dictionary-st_tables-st_columns)).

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
integer joins. In light plugins the object ID is 12-bit, as the game reads it. `plugin_no` is a plugin's number in
*this* database (not its load order position: `plugins.load_order` is that). An occurrence of a form (one plugin's
copy) is `(form_key, plugin_no)`. `forms.id` identifies an occurrence too: 2^40 + plugin_no × 2^24 + the record's
index in its plugin.

## Core tables and views

| Table / view | What it holds |
|---|---|
| `plugins` | one row per plugin: `plugin_no`, `name`, `load_order`, `mod_index` (the light slot for light plugins), `is_light`, `is_master`, `is_localized`, header facts (`header_flags`, `hedr_version`, `num_records`, `next_object_id`, `author`, `description`), `file_exists`, `path`, `size`, `mtime`, `crc32`, `form_count`, `load_error`. Masters not in the load order get a row with `load_order` NULL |
| `plugin_masters` | `plugin_no`, `idx`, `master_no` |
| `forms` | one row per occurrence of a form: the plugin that owns it and every plugin that overrides it. `id`, `form_key`, `plugin_no`, `type`, `edid`, record flags, `parent_key` (the WRLD / CELL / DIAL it sits in), `stored_formid`, `is_winner` (the copy loaded last) |
| `forms_v` | view: `forms` with readable keys (`form` = `Skyrim.esm:012EB7`), the in-game load-order FormID, `recorded_in`, `is_override`, `is_deleted`, `is_winner` |
| `winning_forms` | `forms_v` of the winners only |
| `strings` | `plugin_no`, `kind` (strings / dlstrings / ilstrings), `id`, `text` |
| `skqe_meta` | build settings and versions (`schema_version`, `data_dir`, `load_order_source`, `built_at`, `language`, ...) |
| `skqe_modules` | what is built: `name`, `built_at`, `settings` |

## One view per record type

`weap`, `npc_`, `cell`, `refr`, ...: one row per occurrence (`form_key`, `plugin_no`), one column per field of each
subrecord that occurs once, named `subrecord_field`: `weap.data_damage`, `npc_.acbs_level`, `weap.full` (the name as
text). `winning_<type>` (`winning_weap`) holds the winners.

**Child views** `<type>_<subrecord>` (`form_key`, `plugin_no`, `idx`) hold subrecords that repeat in a record
(`npc__snam` factions, `lvli_lvlo` entries, conditions `*_ctda`) and lists of FormIDs inside one (`weap_kwda`
keywords).

The rows live in physical tables `t_<name>` (`st_tables.data_table`): `t_<type>(id, columns...)` with
`id = forms.id`, and `t_<type>_<subrecord>(form_id, idx, columns...)` WITHOUT ROWID. The views join them to
`forms`, so queries by `form_key, plugin_no` work; a query by `forms.id` can use the physical tables directly.
**Coming from an older database** (built before 0.98): the old table names (`weap`, `npc_`, `weap_kwda`...) stay as views,
so most queries keep working; `forms.id` is now an integer key and the rows live in `t_<type>` tables. Rebuild older databases
(`db add` refuses them).

Value conventions: FormID columns hold `form_key` integers; other lists, and anything nested below them, are JSON
text; bitfield flags are a JSON list of names; raw byte runs are BLOBs (`SELECT hex(col)` gives the hex text skqe
export shows). A uint64 column holds 20-digit text: compare it with `printf('%020d', n)`.

## References (the xref)

| View | What it holds |
|---|---|
| `form_refs` | one row per FormID inside a record, wherever it sits: (`form_key`, `plugin_no`) = the occurrence, `ref_key` = the form it points at, `path_id` → `ref_paths` (record type and field path, such as `SNAM.Faction` or `KWDA`). Indexed by `ref_key`: what references X |
| `form_refs_v` | the same, readable |
| `winning_refs` | references made by the winning copies: `form`, `recorded_in`, `type`, `path`, `ref`, keys |
| `dangling_refs` | references to forms no plugin defines |

"Sits in this cell" is `forms.parent_key`, not a reference.

## Extras (built by default; `--skip` to leave out)

| Extra | Tables |
|---|---|
| `fts_names` | full-text search over every occurrence's editor ID and name: `form_names` (`id`, `form_key`, `plugin_no`, `edid`, `name`), `fts_names` (words, prefixes: `MATCH 'iron sword'`, `'iro*'`), `fts_names_tri` (substrings of 3+ characters: `MATCH 'onswo'`) |
| `eslable` | `plugin_facts.master_forms`, `eslable` (`Already`, `True`, `Save in CK`, `False`, `Corrupted`), `esl_needs_1130` |
| `deleted` | `plugin_facts.deleted_refs` (placed objects), `deleted_navm` |
| `missing_masters` | `plugin_facts.missing_masters`; view `missing_masters` (`plugin_no`, `plugin`, `master_no`, `master`, `file_exists`) |
| `invalid_refs` | `invalid_refs` (`form_key`, `plugin_no`, `ref_key`, `path_id`, `reason`, `holder_referenced`, `holder_parent`): references to forms no plugin defines. `plugin_facts.invalid_refs` counts only those held by a form another form references; `invalid_refs_all` counts all |
| `asset_refs` | `asset_refs` (`form_key`, `plugin_no`, `path`, `path_id`): every file a form names (models, textures, sounds, music, VMAD scripts as `scripts\<name>.pex`), normalized like the asset database's paths so the two join on `path`. Sound fields name `.wav`; the game also plays `.xwm` / `.fuz` |
| `itm` | **off by default** (`--with itm`): `itm_forms` (`form_key`, `plugin_no`, `type`), overrides identical to their masters' version; `plugin_facts.itm` |
| indexes | `idx_forms_key`, `idx_forms_plugin`, `idx_forms_type`, `idx_forms_edid`, `idx_forms_parent`, `idx_forms_flags`, `idx_plugin_masters`, `idx_leftovers`, `idx_refs_to`, `idx_asset_refs`; off by default: `idx_persistent_type`, `idx_ref_base` |

`plugin_facts` (`plugin_no`, `master_forms`, `eslable`, `esl_needs_1130`, `deleted_refs`, `deleted_navm`,
`missing_masters`, `invalid_refs`, `invalid_refs_all`, `itm`) gathers the per-plugin facts.

## Modules (optional; their tables exist in every build, empty until built)

| Module | What |
|---|---|
| `navmesh` | NAVM geometry (vertices, triangles, edge and door links) and NAVI |
| `landscape` | LAND terrain (heights, normals, colours, texture layers), CELL / WRLD height maps, occlusion, LOD offsets |
| `wrld_large_refs` | WRLD.RNAM large-reference lists |
| `rebuild` | `rb_*` tables: what `skqeedit rebuild` needs to write each plugin back from the database |

Build with `--with`, or add later: `skqe db add <module> --db <file.db>` ([[skqe db|skqe-db]]).
`st_tables.module` says which table belongs to which module or extra.

## Leftovers

`subrecord_overflow` (extra occurrences of subrecords expected once) and `subrecord_raw` (subrecords with no
pattern, or bytes that did not fit; `bytes` is a BLOB).

## Lookup tables

`ut_*`: `ut_ctda_functions` (condition functions and their parameter formats), `ut_enum_kinds` /
`ut_enum_values`, `ut_flag_kinds` / `ut_flag_values`, `ut_data_types`, `ut_stored_formats`,
`ut_disp_transforms`. `st_columns.flag_kind` / `enum_kind` bind a column to its names. Views:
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
