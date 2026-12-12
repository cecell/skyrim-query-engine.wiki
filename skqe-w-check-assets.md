# skqe-w check-assets

Find the asset files Skyrim SE cannot use, or may not: Skyrim LE meshes and Havok files, meshes the game cannot load,
damaged textures. Read-only.

## What it does

`check-assets` reads meshes (`.nif`), Havok files (`.hkx`) and textures (`.dds`), loose or in BSAs, and reports each
problem as a finding with a check ID and a **tier**:

| Tier | Name | Means |
|---|---|---|
| 4 | critical | might crash, will crash, or corrupts |
| 3 | serious | not a proven crash, but not good |
| 2 | warning | wrong or odd; the game copes |
| 1 | benign | worth knowing |

Only headers and block tables are read; nothing is decoded or converted. The checks are calibrated on Bethesda's own
archives (the game's and the Creation Club's: 25,433 meshes, 7,705 Havok files, 35,665 textures), where nothing is
above tier 1. `--list-checks` prints [the checks](#the-checks).

It works in two modes:

- **File mode:** give it folders, files, archives or plugins. It checks every file it finds, but it cannot know whether
  the game loads a file, so every finding says `loaded: unknown`.
- **Database mode:** give it a [[plugin database|skqe-build-db]] and an [[asset database|skqe-build-assets]] of one
  snapshot (`--plugin-db`, `--assets-db`), or let it build the pair (`--build`). A problem file matters only when the
  game loads it, so each finding says how the game reaches the file (`loaded`), one shortest chain that reaches it
  (`via`) and how many used records do (`records`). By default only the files the game **provably** loads are listed.

The CSV of `--csv` is the only file it writes (and `--build`'s two databases), never into the game's folder or the
Data folder.

## Quick examples

```powershell
skqe-w check-assets "<Data folder>\MyMod.esp"
skqe-w check-assets "<mod folder>"
skqe-w check-assets --build
skqe-w check-assets --plugin-db "<file.db>" --assets-db "<assets.db>"
```

One archive, critical findings only (exit code 1: a tier 4 finding):

```powershell
skqe-w check-assets "C:\...\Skyrim Special Edition\Data\MuseumMod.bsa" --tier 4
```

```text
tier 4 critical  AS-NIF-003  not a Skyrim NIF version (4)
    a mesh of another game or an older exporter; the game cannot load it, and a mesh it cannot load can crash it
  C:\...\Skyrim Special Edition\Data\MuseumMod.bsa:meshes\fossils\digsitecol.nif: NIF 20.2.0.7, user version 11, BS version 34
  C:\...\Skyrim Special Edition\Data\MuseumMod.bsa:meshes\fossils\dragonnewcol.nif: NIF 20.2.0.7, user version 11, BS version 34
  C:\...\Skyrim Special Edition\Data\MuseumMod.bsa:meshes\mwl\wg_0.nif: NIF 20.2.0.7, user version 12, BS version 82
  C:\...\Skyrim Special Edition\Data\MuseumMod.bsa:meshes\mwl\wg_1.nif: NIF 20.2.0.7, user version 12, BS version 82
checked 4060 nif, 0 hkx, 188 dds (0 loose file(s), 1 archive(s)) in 0.1 s
  tier 4  AS-NIF-003         4  not a Skyrim NIF version
findings in tiers 4: 4 (1040 more in other tiers: --tier 1-4)
```

The whole load order, from a plugin and an asset database of one snapshot (about 11 seconds for 2,769 plugins and
360,000 meshes, Havok files and textures), the counts only:

```powershell
skqe-w check-assets --plugin-db C:\skqe-work\pair\2026-12-12_102145_plugin.db --assets-db C:\skqe-work\pair\2026-12-12_102145_assets.db --summary
```

```text
checked 137090 nif, 57971 hkx, 166692 dds winning file(s) in 11.1 s (used set 2.5 s, file graph 6.4 s, checks 1.6 s; 19035 read again; peak 1976 MB)
used forms: 4683818 of 4819172 winning (3989328 roots, 1720 fetched by script literal, 1011185 possibly fetched)
  tier 4  AS-NIF-001        26  Skyrim LE geometry (triangle strips)  [14 proven, 2 unused-records, 3 unreferenced, 7 not-winner]
  tier 4  AS-NIF-002        18  mesh cannot be read (damaged or not a NIF)  [2 proven, 16 unreferenced]
  tier 4  AS-NIF-003         8  not a Skyrim NIF version  [1 proven, 7 unreferenced]
  tier 4  AS-HKX-001         6  32-bit (Skyrim LE) Havok file  [6 unreferenced]
  tier 4  AS-HKX-002       424  not a binary Havok packfile (XML or damaged)  [419 proven, 5 unreferenced]
  tier 3  AS-DDS-001         4  texture cannot be read (damaged or not a DDS)  [1 possible-script, 3 unreferenced]
  tier 3  AS-DDS-003         3  format or size the game cannot load (unknown format, over 16384)  [3 not-winner]
  tier 3  AS-DDS-004        12  block-compressed size not a multiple of 4  [1 proven, 11 unreferenced]
  tier 1  AS-DDS-007       452  width or height not a power of two  [285 proven, 1 possible-script, 10 unused-records, 133 unreferenced, 23 not-winner]
  tier 1  AS-DDS-008     11774  not square  [6516 proven, 43 possible-script, 476 unused-records, 7 overridden-only, 2834 unreferenced, 1898 not-winner]
  tier 2  AS-DDS-009       607  24-bit RGB outside a tint mask folder  [275 proven, 4 possible-script, 20 unused-records, 238 unreferenced, 70 not-winner]
  tier 1  AS-HKX-003         7  Havok tagfile instead of a packfile  [1 proven, 6 unreferenced]
  tier 3  AS-NIF-004      7509  skinned mesh still in the LE layout (NiTriShape with a skin, no strips)  [2965 proven, 6 possible-script, 192 unused-records, 57 overridden-only, 2357 unreferenced, 1932 not-winner]
findings shown: 3677 (tiers 2-4, loaded: proven); 10371 not shown because the game does not provably load the file (--loaded possible | all); 6802 more in other tiers (--tier 1-4)
by level, every tier: proven 10479, possible-script 55, unused-records 700, overridden-only 64, unreferenced 5619, not-winner 3933
...
```

The same archive's four meshes of another NIF version: one is proven loaded (`1 proven`), the other three are
`unreferenced` (no record names them), which file mode cannot tell apart.

## Options

| Option | Meaning |
|---|---|
| `<folder \| file.nif\|.hkx\|.dds \| archive.bsa \| plugin>...` | file mode: what to check (several may be mixed; a file named twice is checked once) |
| `--data <Data folder>` | file mode: where a bare plugin name is looked for. With `--build`: the Data folder to build from (default: the `build.data` setting) |
| `--plugin-db <x_plugin.db>` | database mode: a [[skqe build-db|skqe-build-db]] database (schema 20) |
| `--assets-db <x_assets.db>` | database mode: a [[skqe build-assets|skqe-build-assets]] database (schema 7) of the same snapshot |
| `--build` | build the pair first (build-db and build-assets with one stamp), then check it: one heavy run |
| `--load-order <plugins.txt>` | with `--build`: the load order (default: the `build.load_order` setting) |
| `--out-dir <folder>` | with `--build`: where the two databases go (default: the `output.dir` setting); never inside the Data folder |
| `--loaded proven\|possible\|all` | database mode: which files to show. `proven` (default): the ones the game provably loads; `possible` adds `possible-script`; `all` every level |
| `--tier <tiers>` | which tiers to show: one (`3`), a list (`1,2,4`), a range (`2-4`) or a mix (`1,3-4`). Default `2-4` |
| `--strict` | a tier 3 finding sets exit code 1 too |
| `--json` | the report as one JSON object |
| `--csv <file>` | the shown findings as CSV (the only file written) |
| `--summary` | the counts only |
| `--threads <n>` | read threads (at most 16) |
| `--list-checks` | every check with its ID, tier and reason |

## Output

**Text:** the findings under their check (`tier`, name, ID, how many), each file with what was found; in database mode
each with its `loaded` level, records and `via` chain. Then the counts per check, how many findings were shown, how many
were left out by `--loaded` and `--tier`, and notes. A file in an archive is written `<archive>:<path in the archive>`.

**`--json`:** an object with `mode` (`files` or `database`), `tiers`, `checked`, `seconds`, `counts` (every check that
found something, with its counts per level), `findings`, `errors` and `notes`; database mode adds `loaded_filter`,
`plugin_db`, `assets_db`, `data_dir`, `graph` (the used-set and file-graph numbers) and `levels`. A finding has `id`,
`tier`, `tier_name`, `file`, `entry` (for a file in an archive), `path`, `detail`, and in database mode `loaded`, `via`,
`records`.

**`--csv <file>`:** one row per shown finding: `tier,id,file,entry,detail,what,loaded,via,records` (file mode: `loaded`
is `unknown`, `via` and `records` empty).

### How the game reaches a file (`loaded`)

| Level | Means | Tier |
|---|---|---|
| `proven` | a form the game uses names it: directly, through a mesh, through a Havok project → character → behaviour chain, or by a folder convention (FaceGen of an NPC, terrain LOD of a worldspace, interface textures, the DAR and OAR animation folders) | the check's |
| `possible-script` | only forms a script may fetch with a computed ID reach it | the check's (shown with `--loaded possible`) |
| `unused-records` | only winning records that nothing used names it: harmless | 1 |
| `overridden-only` | only record versions another plugin overrides name it | 1 |
| `unreferenced` | no record names it | 1 |
| `not-winner` | another copy of the path wins (a loose file over an archive, a later archive) | 1 |

**Used forms** are the roots and everything they reference (over the form references of the winning records): placed
objects (initially disabled ones included, deleted ones not) with their cells and worlds; `LSCR`, `COBJ`, `IDLE`, `SMBN`,
`SMQN`, `SMEN`, `EQUP`, `MOVT`, `DOBJ`, `CLFM`, `WOOP`; quests that start with the game (and the dialogue of used
quests); playable races and head parts; the engine's forms and every Skyrim.esm form below 0x800; forms a script
fetches by a literal (`GetFormFromFile`, `GetForm`, `GetFormEx`, `Quest.GetQuest`, `Keyword.GetKeyword`,
`GetFormFromEditorID`; the asset database's `pex_form_refs` and `pex_lookups`).

**`via`** is one shortest chain from a root to the file: record type, form, editor ID in brackets, the field that names
the next step. A chain that starts at a script says which call. **`records`** is how many used records reach the file
(`>=` when the search stopped at its cap).

A finding in a file that is not proven loaded counts as tier 1, so the default (`--loaded proven --tier 2-4`) lists the
proven findings of tiers 2 to 4. `--loaded all` lists every level; the ones not proven are tier 1, so add `--tier 1-4`
to see them. The counts per level are always given in full, whatever is shown.

The verdicts come from the facts the asset database holds (a mesh's NIF version and strips, a Havok file's pointer
size, a texture's header and size). A file the facts cannot settle (damaged, or a mesh that may hold a skinned
`NiTriShape`) is read again, whatever `--loaded` and `--tier` show, so a file gets the same verdict in every run.

## More examples

### A plugin, every tier

A plugin means the archives the game loads because of its name (`<name>.bsa`, `<name> - Textures.bsa` beside it) and
its own FaceGen folders. Other loose files belong to no plugin by any rule: give the mod's folder for them.

```powershell
skqe-w check-assets "C:\...\Skyrim Special Edition\Data\MyMod.esp" --tier 1-4
```

```text
tier 1 benign  AS-DDS-008  not square (12)
    normal: many of Bethesda's own textures are not square
  C:\...\Skyrim Special Edition\Data\MyMod.bsa:textures\armor\dwarvenpwr\oreiron01.dds: 512x256
  C:\...\Skyrim Special Edition\Data\MyMod.bsa:textures\armor\dwarvenpwr\oreiron01_g.dds: 512x256
...
checked 105 nif, 0 hkx, 150 dds (0 loose file(s), 1 archive(s)) in 0.1 s
  tier 1  AS-DDS-008        12  not square
findings in tiers 1-4: 12
```

### List the checks

```powershell
skqe-w check-assets --list-checks
```

```text
AS-NIF-001  tier 4 critical  Skyrim LE geometry (triangle strips)
    SE cannot use NiTriStrips shapes or strips in a skin partition; such a mesh is a known cause of crashes
AS-NIF-002  tier 4 critical  mesh cannot be read (damaged or not a NIF)
    the file is not a whole NIF; a mesh the game cannot load can crash it
...
AS-NIF-004  tier 3 serious   skinned mesh still in the LE layout (NiTriShape with a skin, no strips)
    reported to be invisible or to crash in SE until converted; not proven here
```

### The checks

| ID | Tier | Finds |
|---|---|---|
| `AS-NIF-001` | 4 | Skyrim LE geometry: a `NiTriStrips` shape, or strips in a skin partition |
| `AS-NIF-002` | 4 | a mesh that cannot be read (damaged, or not a NIF) |
| `AS-NIF-003` | 4 | a NIF of another version (not Skyrim's; the game cannot load it) |
| `AS-NIF-004` | 3 | a skinned mesh still in the LE layout (`NiTriShape` with a skin, no strips): not converted for SE |
| `AS-HKX-001` | 4 | a 32-bit (Skyrim LE) Havok file |
| `AS-HKX-002` | 4 | a Havok file that is XML or damaged |
| `AS-HKX-003` | 1 | a Havok tagfile instead of a packfile (Bethesda ships 6) |
| `AS-DDS-001` | 3 | a texture that cannot be read (damaged, or not a DDS) |
| `AS-DDS-002` | 3 | the file ends inside the largest mip |
| `AS-DDS-003` | 3 | a format Direct3D 11 does not have, or a side over 16384 |
| `AS-DDS-004` | 3 | a block-compressed (BC1-BC7) size that is not a multiple of 4 |
| `AS-DDS-005` | 2 | smaller mips missing from the end of the file |
| `AS-DDS-006` | 2 | more mips than the size allows |
| `AS-DDS-007` | 1 | width or height not a power of two (Bethesda ships 2) |
| `AS-DDS-008` | 1 | not square (normal; Bethesda ships 1,085) |
| `AS-DDS-009` | 2 | a 24-bit RGB texture outside a `tintmasks` folder (Bethesda's face tint masks are 24-bit and not reported) |

### Database mode: findings a script may reach

`--loaded possible` adds the files only a script that computes a form's ID may reach, flagged as such. The chain names
the script and the call (exit code 0: a tier 3 finding counts only with `--strict`):

```powershell
skqe-w check-assets --plugin-db C:\skqe-work\pair\2026-12-12_102145_plugin.db --assets-db C:\skqe-work\pair\2026-12-12_102145_assets.db --loaded possible --tier 3
```

```text
...
  C:\...\Skyrim Special Edition\Data\meshes\tavernmod\butterflies\crittermothblue02.nif: BS version 83
      loaded: possible-script (a script may fetch it), 1 record(s)
      via: script scripts\sbcs194.pex (game.GetFormFromFile in I1) takes a computed id of TavernMod.esp -> RFCT TavernMod.esp:10ABD5 (IW_VisualButterfly04) -> ARTO TavernMod.esp:10ABCF (IW_ArtButterfly04) MODL -> meshes\tavernmod\butterflies\crittermothblue02.nif
...
```

### Database mode: one proven finding, as JSON and CSV

```powershell
skqe-w check-assets --plugin-db C:\skqe-work\pair\2026-12-12_102145_plugin.db --assets-db C:\skqe-work\pair\2026-12-12_102145_assets.db --tier 4 --json
skqe-w check-assets --plugin-db C:\skqe-work\pair\2026-12-12_102145_plugin.db --assets-db C:\skqe-work\pair\2026-12-12_102145_assets.db --tier 4 --csv C:\skqe-work\assets_tier4.csv
```

```json
{"mode":"database","tiers":"4","loaded_filter":"proven", ... "findings":[ ...
{"id":"AS-NIF-003","tier":4,"tier_name":"critical","rule_tier":4,"file":"C:\\...\\Skyrim Special Edition\\Data\\museummod.bsa","entry":"meshes\\mwl\\wg_1.nif","path":"meshes\\mwl\\wg_1.nif","detail":"NIF 20.2.0.7, user version 12, BS version 82","loaded":"proven","via":"COBJ MuseumMod.esm:209288 (DBM_WraithguardTemper) -> ARMO MuseumMod.esm:1253E4 (DBM_Wraithguard) -> ARMA MuseumMod.esm:1253E3 (DBM_WraithguardAA) MOD2 -> meshes\\mwl\\wg_1.nif","records":1,"records_capped":false}
... ]}
```

A recipe (`COBJ`) makes the armour, so the game can load its mesh; the archive's other meshes of that NIF version are
named by no record.

### Build the pair and check it: `--build`

With the `build.data`, `build.load_order` and `output.dir` settings ([[Snapshots and Settings|Snapshots-and-Settings]]),
or `--data`, `--load-order` and `--out-dir`, `--build` runs build-db and build-assets with one stamp
(`<stamp>_plugin.db`, `<stamp>_assets.db`), then checks. On 2,769 plugins and 830,000 files it took under four minutes
(plugin database 79 s, asset database 134 s, the check 16 s). Keep the pair: later checks of it take seconds.

```powershell
skqe-w check-assets --build --out-dir C:\skqe-work\pair
```

```text
...
checked 137090 nif, 57971 hkx, 166692 dds winning file(s) in 16.4 s (used set 6.6 s, file graph 6.7 s, checks 2.6 s; 19035 read again; peak 15419 MB)
...
```

### A pair that does not belong together is refused

The two databases must be one snapshot: the same `--stamp`, the same Data folder and load order, schema 20 and 7, and
the same plugin files. build-assets records the load order's plugins (name, size, write time) in its `skqe_meta`, and
the check compares them, in order, with the plugin database's `plugins` table, so a pair built either side of a mod
update is refused, naming the first plugin that differs. A plugin database built with `--skip asset_refs`, or an asset
database without `nif_textures`, is refused too. Each refusal says what to rebuild:

```powershell
skqe-w check-assets --plugin-db C:\skqe-work\vanilla.db --assets-db C:\skqe-work\pair\2026-12-12_102145_assets.db
```

```text
check-assets: the two databases were built with different load orders (--plugins and ...\plugins.txt) (rebuild it with skqe build-db, and the assets database with skqe build-assets, both from the same Data folder and load order, with no plugin changed in between)
```

## Limits

- Script lookups through JSON files, INI distributors (SPID, KID, BOS) and MCM or JContainers data are not followed. A
  file only they reach shows as less than proven.
- A script whose mod is not known (a loose script, or one in an archive no plugin loads) does not count a computed
  lookup against any plugin; a note counts them.
- A script the Papyrus reader refuses loses its form lookups (`files.error` `pex calls: ...` in the asset database); a
  note counts them.
- A chain starts at a script only for a form nothing else reaches.

## Exit codes

| Code | When |
|---|---|
| 0 | no finding that counts |
| 1 | a tier 4 finding was reported (with `--strict`, a tier 3 one too). In database mode only a **proven** one counts. A tier left out by `--tier` does not count |
| 2 | a usage error, an input that is not there, a pair that does not belong together, or something that could not be read |

## See also
- [[check and rules|skqe-w-check]] — the plugins themselves
- [[skqe build-assets|skqe-build-assets]] — the asset database and its facts (`nif.game`, `hkx`, `dds`)
- [[Plugin Database Schema|Plugin-Database-Schema#asset-file-names]] — `asset_refs`, the file names records hold
- [[Load Order Health|Load-Order-Health]]
- [Asset files in the reference](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#asset-files-check-assets)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
