# Changelog

User-facing changes per release. Downloads: [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198184)
and the [releases page](https://github.com/cecell/skyrim-query-engine/releases); the full notes are in the
repository's `release_notes` folder.

## Unreleased (next release)

Not released yet: what the next release brings, from the repository's `release_notes\next.md`.

**Rebuild your databases** (plugin schema 20, asset schema 7). `db sync`, `db add`, `db drop` and the dbq questions
refuse a schema 19 plugin database with "rebuild it"; dbq refuses a schema 6 asset database, and `assets sync` builds
one fresh.

- **skqeedit is now skqe-w** (skqe reads, skqe-w writes). The program is `skqe-w.exe`, the reference is
  `SKQE_W_REFERENCE.md`, the variables are `SKQE_W_JOURNAL` and `SKQE_W_JOURNAL_RECORDS` (the `SKQEEDIT_` names
  still work for at least one release; the new name wins), and the journal folder is `%LOCALAPPDATA%\skqe-w\journal`
  (an old `skqeedit\journal` is used while it is the only one; nothing is moved). Rule IDs and the journal format are
  unchanged ([[skqe-w Overview|skqe-w-Overview]]).
- **skqe-w in the downloads, on Windows and Linux,** with NIF support on both (nif-ffi 1.5.0 from
  [nif-rs](https://github.com/cecell/nif-rs)): `skqe-w --version` names the library ([[Installation]], [[Linux]]).
- **New: [[skqe-w check-assets|skqe-w-check-assets]]** finds asset files Skyrim SE cannot use: Skyrim LE meshes
  (triangle strips) and 32-bit Havok files, meshes and Havok files the game cannot load, skinned meshes still in the LE
  layout, damaged textures and formats Direct3D 11 does not have, on four tiers. Give it folders, files, archives or
  plugins; or give it a plugin database and an asset database of one snapshot (`--plugin-db`, `--assets-db`, or
  `--build`) and it reports only the files the game provably loads, with the chain that loads each one (`via`).
- **Plugin database schema 20** ([[Plugin Database Schema|Plugin-Database-Schema#asset-file-names]]): `asset_refs`
  has one plain file name per row (`form_id`, `idx`, `kind`, `raw`, `name`, `alt`), so "which records name
  sword.nif" is `WHERE name = 'sword.nif'`; debris models, lens flares and a few world and ragdoll fields are read
  now. New tables `stat_mnam` (a static's LOD meshes) and `vmad_scripts` (every record's script names), and the
  dictionary table `st_asset_columns` (the plain columns that hold one file name).
- **Asset database schema 7** ([[skqe build-assets|skqe-build-assets#what-is-in-it-schema-version-7]]):
  `nif_textures` gains `raw` and `name` and reads sky shaders, `NiSourceTexture` and the `.btr` / `.bto` LOD meshes;
  new tables `nif_refs` (other files a mesh names), `hkx_refs` (project, character and behaviour links between Havok
  files), `pex_form_refs` and `pex_lookups` (the forms and plugins a compiled script fetches); `pex.parent_path`.
- **Counted lists never outgrow their count:** no op leaves a list longer than its count can say (a leveled list over
  255 entries, `IDLA`, `DSTD`, `XLRM`, an MGEF's `ESCE` over 32767), forced or not (`count_overflow`). `check` reports
  a plugin that already has one (`R-SHARED-002`, an error); such a list may only shrink. A leveled list whose
  entries are not in level order can need more than 255 slots in the game, whose count byte then wraps; `check`
  counts the slots and says which entries the Creation Kit would keep, and notes an unsorted list (`C-LVLI-006`).
  Every op that leaves an over-long list warns; `apply` lists the ones it did not change under `plugin_warnings`
  ([[check and rules|skqe-w-check]]).
- **ECZN max level:** an op that writes a max level on an encounter zone below form version 39 (where the game reads it
  as 0) raises that record to form version 44 (43 in an HEDR 0.94 plugin), with a warning; `check` warns about such a
  zone (`B-ECZN-004`).
- **finalize-navmesh** takes the cell or world a copied door or navmesh needs from its winning copy, as the Creation
  Kit does, and refuses a winner that cannot be read (`parent_unreadable`) or deletes it (`parent_deleted`)
  ([[Navmesh|skqe-w-Navmesh]]).
- **restore** no longer reads freed memory in a rollback plan that changes and removes records of one group.
- **Building:** `SKQE_EMBED_DATA_FILES` chooses which data files a build with `SKQE_EMBED_DATA=ON` holds
  ([[Building from Source|Building-from-Source]]).

## 0.98.1

**Rebuild your plugin databases** (dml 11): a few decoded values change.

- **Linux:** skqe for 64-bit Linux (glibc 2.38+: Ubuntu 24.04 and later, current SteamOS and Arch), a tarball on
  Nexus Mods and the releases page; Skyrim's paths are matched ignoring case and the game is found in Steam's Proton
  prefix ([[Installation]]). skqeedit is Windows-only for now.
- **skqeedit refuses the shapes the game crashes on:** half-built subrecord groups (XPRD/XPPA patrols, XCZC/XCZA,
  XWCN/XWCU, XRMR room markers, quest alias fill types), a fifth weather DALC, a perk PRKC past its tabs, a package
  input past PKCU, an interior cell with MHDT, an empty XRGD, and enumeration values outside their lists. Every op is
  judged, and the save refuses an unfinished group even when forced. Findings a plugin already had are kept, not
  blamed on the edit. [[skqeedit check|skqe-w-Inspect]] reports these as `R-` rules on existing plugins.
- **[[skqeedit log|skqe-w-Log]]:** refused ops and refused saves are journaled too (`--status`, `--code`).
- **skqeedit localize** `"ids"` takes string IDs from a [[skqe dump-strings|skqe-dump-strings]] file, so equal
  texts share one ID.
- **Catalog:** PERK EPFD with no function type is shown as raw bytes.
- **[[skqe dbq|skqe-dbq]]:** answers keep the question's spelling and article.

## 0.98

**Rebuild your databases** (plugin schema 19, asset schema 6): the plugin database has a new layout (`forms.id` is an
integer key and every record type has its own table `t_<type>`; the old table names stay as views, so most queries keep
working), many decoded values change, and `db add` refuses an older database.

- **[[skqe corpus|skqe-corpus]]**: index a whole mod collection (one folder per mod, many copies of a plugin name, no
  load order) and ask which mods touch a cell (`corpus cell`, persistent references placed by position) or a form
  (`corpus who`); `--full` dumps every field.
- **[[skqe dump-strings|skqe-dump-strings]]**: the text of every localized field as two JSON files, by form and by
  distinct text with the near-duplicates (`--similarity`).
- **[[skqeedit strings|skqe-w-Strings]]**: `decompile` a plugin's string tables to editable JSON, `compile` them back.
- **[[skqeedit log|skqe-w-Log]]**: an operation journal of everything the ops saved (including `ripple` changes
  nobody asked for) and `--rollback-plan` to undo them.
- **[[skqe db|skqe-db]]**: `db sync`, `db watch` and `assets sync` bring databases up to date in place;
  **[[Snapshots and Settings|Snapshots-and-Settings]]**: settings, dated snapshot names, an output folder with a size
  limit; `build-db --early`; **[[skqe invalid-refs|skqe-invalid-refs]]**; **[[skqe bash-tags|skqe-bash-tags]]**.
- **[[skqe dbq|skqe-dbq]]**: world and city names (`"cells in Solitude"`), one row per record for a field's value,
  and a question for a database that isn't loaded says which database it needs.
- **Packed values** (several small values in the bits of one integer) are shown as named values; fields whose meaning
  depends on their place are read the way the game reads them; 4-byte booleans and 64-bit numbers
  (`printf('%020d', n)` in SQL); `skqe export --display`; many field types corrected, booleans keep their number.
- **build-assets and db sync** skip Vortex's bookkeeping files; a whole load order builds faster.
- **skqeedit**:
  - new subrecords are placed where the Creation Kit writes them, leveled lists stay sorted by level, fields the Creation
    Kit never writes are refused;
  - text follows xEdit (translatable text and VMAD strings UTF-8, every other text Windows-1252);
  - `check` reports wrong counts (`COUNT_MISMATCH`, fixed by `--fix`), undecodable subrecords and unknown layouts, and
    has 30 new navmesh rules (`C-NAVM-018` to `049`);
  - new ops and refusals: `vmad-set-object-format`, `readback`, fixed-length text slots, raw values of the right size;
  - [[Ops Reference|skqe-w-Ops]]: every op also works in the flag form.

## 0.97

- **`skqe dbq`**: ask a plugin or asset database in plain English; tested SQL templates, an interactive console,
  `--json` / `--csv`, `--list`. History stays on your PC.
- **`skqe db use`**: remember the databases dbq asks.
- **`skqe diff --raw`**: the bytes that differ, record header facts and the TES4 header too.
- **New tables**: `skqe_version`, `st_record_types`.
- **Renamed**: `NPC_` tables are `npc_` and `npc__snam` (was `npc`, `npc_snam`); value and flag lists are named after
  their record type and field.
- Rebuild databases (`db add` refuses older ones).

## 0.96

- **`tes4.form_version`**: each plugin's header form version as a column of its own. Rebuild databases.

## 0.95

- **Catalog of 2,010 patterns** (was 1,893), with 179 corrected.
- **Lookup tables** (`ut_*`) in build-db: condition functions, value lists, flag lists, display rules.
- **`skqe export --labels`**: names beside coded values and flags.
- **More asset facts** for meshes, lip and Havok files.
- **One self-contained `skqe.exe`**: the data files are built in (a copy on disk still wins), and it has an icon.
- Delete old `patterns.json` / `search_filters.txt` next to the exe when you upgrade.

## 0.94

- **`skqe search`**: files by name in Data and BSAs; `--all` adds the staging folder, `--winner` the copy the game
  uses; filter rules per file type.
- **`skqe staging`**: where Vortex or MO2 keeps your mods; `--set-data`, `--set-staging`.
- **`build-assets --staging auto`**.

## 0.93

- **`skqe export --psv`**: pipe-separated output for long text.
- **`skqe fields --names`**: xEdit's field names.
- **Fixed**: accented Windows-1252 text no longer turns into replacement characters (rebuild databases).

## 0.92

- **Renamed**: the tool is now `skqe` (it was `spf`); `spf_meta` / `spf_modules` became `skqe_meta` /
  `skqe_modules`.

## 0.91

- Credits and third-party notices (`THIRD_PARTY_NOTICES.md`); `--version` points to them.

## 0.90

- First release: `info`, `fields`, `export` (with `--load-order` and conflicts), `diff`, `build-db`,
  `build-assets`. Read-only, Skyrim SE plugins.

## See also
- [[Home]] · [[Installation]] · [[Building from Source|Building-from-Source]]
