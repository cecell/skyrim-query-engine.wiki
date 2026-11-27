# Changelog

User-facing changes per release. Downloads: [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198184)
and the [releases page](https://github.com/cecell/skyrim-query-engine/releases); the full notes are in the
repository's `release_notes` folder.

## Next (unreleased)

- **Rebuild your databases**: many decoded values change, tables and columns were added, split or retyped.
- **Packed values** (several small values in the bits of one integer) are shown as named values, each with its own
  column; fields whose meaning depends on their place are read the way the game reads them.
- **New value types**: 4-byte booleans and 64-bit numbers (stored as 20-digit text in the database).
- **`skqe export --display`**: values as the Creation Kit shows them (scaled or inverted); `st_columns.disp_transform`
  in the database.
- **build-assets and db sync** skip Vortex's bookkeeping files.
- **Field types corrected** across the catalog; booleans that hold another number keep it.
- **skqeedit**: new subrecords placed where the Creation Kit writes them, leveled lists kept sorted, `new-plugin`,
  `convert-text-utf8`, 30 new navmesh rules (`C-NAVM-018` ..), `navmesh-world` and `navmesh-report`.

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
