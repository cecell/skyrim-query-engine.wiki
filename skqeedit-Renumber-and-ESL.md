# skqeedit: Renumber and ESL

Renumber a plugin's own records (into the light range, or from a start ID), update every plugin that depends on it,
and the `eslify` workflow that does all of it safely into a mod folder of its own: plan, check, run, verify, and later
patches.

## At a glance

| Goal | Command |
|---|---|
| [compact to the light range and flag ESL](#compact-a-plugin-to-the-light-range) | `skqeedit compact-light <plugin> --esl --out <file>` |
| [... and update its dependents](#update-the-plugins-that-depend-on-it) | `... --dependents --load-order "<plugins.txt>" --data "<Data folder>" --out <folder>\<plugin>` |
| [renumber from a start ID](#renumber-from-a-start-id) | `skqeedit renumber <plugin> --start 000900 --out <file>` |
| [apply a map to a dependent](#apply-a-map-to-a-dependent) | `skqeedit apply-map <dependent> --map <map> --target-file <compacted> --out <file>` |
| [list the dependents](#which-plugins-depend-on-it) | `skqeedit list-dependents <plugin> --load-order ... --data ...` |
| [ESLify safely, start to finish](#eslify-plan-run-verify) | `skqeedit eslify plan` / `run` / `verify` |
| [check earlier ESLify maps](#check-earlier-maps-eslify-scan) | `skqeedit eslify scan --data ...` |
| [fix a patch installed later](#a-patch-installed-later-eslify-patch) | `skqeedit eslify patch --data ... --plugin <patch> --out <folder>` |
| [plugins whose header makes low IDs read as Skyrim.esm](#old-headers-eslify-check-headers) | `skqeedit eslify check-headers --data ...` |

## Ranges

- **2,048 own records or fewer** always take `0x800`-`0xFFF`.
- **2,049 to 4,095** take `0x001`-`0xFFF`, only with HEDR 1.71 and at least one master (an older header: refused,
  resave in the Creation Kit first).
- **More** are refused (`too_many_records`). A plugin that already has the ESL flag is refused (`already_light`;
  `--force true` passes only that).
- With HEDR below 1.71, or no master, records below 0x800 are not own records (they read as Skyrim.esm's): neither
  counted nor moved. IDs that patches inject are not kept free.

Every renumbering writes a **FormID map document** (`skqe-ESLification\<plugin>.json` and `.csv` beside the output;
`--map-doc <file>` elsewhere; `--no-map-doc` skips it, not recommended): later runs (apply-map on dependents,
`--dependents`, undo) follow the renumbering through it.

More rules of the ranges:

- The range follows the number of own records, even when the header would allow `0x001`: 2,048 or fewer take
  `0x800`-`0xFFF`, so no dependent needs `HEDR` 1.71. For 2,049 to 4,095 records, an older header is refused with
  "resave in the Creation Kit first (header 1.71)", and a plugin with no master with "does not fit".
- Own records: records injected under a master's index are not own. With `HEDR` below 1.71 (or with no master),
  records below 0x800 are not own either (Skyrim.esm forms, or the engine's own), so they are neither counted nor
  moved.
- Own IDs that references name but no record holds (broken references) are never given out. If they leave too little
  room in `0x800`-`0xFFF`, the range falls back to `0x001`-`0xFFF` when `HEDR` 1.71 and a master allow it (`0x800`-`0xFFF`
  is filled first and only the overflow goes below `0x800`), else the run is refused.
- `already_light`: `--force true` passes that refusal and nothing else. `--force-identity` and `--force-possible` are
  separate flags.
- With `--dependents`, IDs that patches of the load order inject into the plugin are not kept free: such a patch is
  anomalous, reported and never honoured.
- The next object ID of a light plugin (`HEDR` 1.71, a master) is always set, also when nothing moved: the lowest free
  ID from 0x800 (from 0x001 when the plugin holds IDs below 0x800), past IDs that broken references name, so a new
  record stays in `0x800`-`0xFFF` (0x1000 and a warning when the range is full). `refresh-header` and `check` use the
  same rule.
- `NAVI` navmesh info entries keep their order.
- `--esl` without a successful compact sets no flag.

## Compact a plugin to the light range

```powershell
skqeedit compact-light "<Data folder>\MyMod.esp" --esl --out "<out folder>\MyMod.esp"
```

```powershell
skqeedit compact-light "C:\...\Skyrim Special Edition\Data\MyMod.esp" --esl --dry-run
skqeedit compact-light "C:\...\Skyrim Special Edition\Data\MyMod.esp" --out C:\skqe-work\esl\MyMod_compact.esp
skqeedit compact-light "C:\...\Skyrim Special Edition\Data\MyMod.esp" --esl --out C:\skqe-work\esl\MyMod.esp
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp","what":"apply-map","field":"HEDR next object ID","before":"08EEB4","after":"000D64"},{"form":"MyMod.esp","what":"apply-map","field":"MyMod.esp","after":"403 record(s) renumbered"},{"form":"MyMod.esp","what":"compact-light","field":"range","after":"000800-000FFF, 403 of 405 record(s) renumbered"},{"form":"MyMod.esp","what":"compact-light","field":"esl","after":"true"}, ...]}], ...}
```

`--esl` sets the ESL flag on the output after a successful compact (never on a file named `.esl`, which needs none).
Records already in range keep their IDs; the rest, lowest old ID first, take the lowest free IDs upward. With
`--load-order` and `--data` but no `--dependents`, the result lists the plugins that have it as a master
(`dependents_not_updated`): they still point at the old IDs.

## Update the plugins that depend on it

`--dependents --load-order --data`: the plugin, then every plugin of the load order that has it as a master, all
checked first (every op and output path), nothing written if any is refused. `--out` names the compacted plugin's
file; the dependents are written beside it (the folder is made). A dependent that injects records into the plugin is
an anomalous patch: left as it was and reported (`--accept-injections <patch>` renumbers its injected records too,
after you have looked at them). Plugins of the load order that are missing or unreadable refuse it unless
`--allow-missing`. A dependent with HEDR below 1.71 that would receive an ID below 0x800 refuses the whole run.

```powershell
skqeedit compact-light "C:\...\Skyrim Special Edition\Data\MyMod.esp" --esl --dependents --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\compacted\MyMod.esp
```

```text
C:\skqe-work\compacted\
  MyMod.esp
  MyMod_Patch.esp
  ... (every dependent that needed an update)
  skqe-ESLification\MyMod.esp.json, MyMod.esp.csv
```

`--dependents` takes no `--dry-run`: use `eslify plan` for a report first.

## Renumber from a start ID

Renumbers the plugin's own records to IDs from `--start` up (new IDs may pass 0xFFF: for a full plugin). Records
already in that range keep their IDs. With `--dependents`, IDs patches inject into the plugin are reserved.

```powershell
skqeedit renumber "C:\...\Skyrim Special Edition\Data\MyMod.esp" --start 000900 --out C:\skqe-work\renumbered\MyMod.esp
```

`renumber --start <hex>` works for a full (not light) plugin too, and is otherwise as `compact-light`: the same map
document (map source `skqeedit renumber`), `--dependents`, cells moved to their new block.

- N is the number of records it renumbers plus the IDs patches inject into it (with `--dependents`).
- With `HEDR` 1.70 or no masters, records below 0x800 are left alone and not counted, and the start must be 0x800 or
  more.
- Records already at start through start + N keep their IDs. The rest, lowest old ID first, take the free IDs from the
  start upward.
- Refused when start + N - 1 would pass 0xFFFFFF (0xFFF for a light plugin).
- The next object ID follows the last new ID (from 0x800 again past 0xFFFFFF) and is past every own record the map
  keeps.
- An own object ID that references point at but no record holds is never given out: renumbered, they would name the
  record that takes it.

## What a renumbering does to the rest of the plugin

- **Interior cells follow their new ID.** An interior `CELL` lives in the block (object ID mod 10) and sub-block
  ((object ID / 10) mod 10) of its object ID. A renumbered cell moves to the block and sub-block of its new ID, its
  child group (references, navmeshes) with it, in the renumbered plugin and in every dependent that overrides it.
  Blocks and sub-blocks are made in ascending order and removed when left empty; `HEDR`'s count follows.
- **Duplicate FormIDs are refused.** A plugin with two records of one FormID (`duplicate_formids`) is not renumbered by
  `apply-map` or `compact-light`: both would take one new ID.
- **Files named by FormIDs are not renamed.** Renumbered `NPC_` (FaceGen `.nif` / `.dds` under `facegendata`), `INFO`
  (voice files under `sound\voice\<plugin>`) and `QUST` (`seq\<plugin without extension>.seq`) records leave those
  files on the old IDs. The result (`files_to_rename`, a warning) and the map document list them, old and new path.
  Renaming them, and regenerating the seq file, is up to you. A dependent that overrides a renumbered `NPC_` or `INFO`
  is told the same.
- **Map rows are checked.** A renumbered record's new ID is never 0, never past 0xFFF, and not below 0x800 when the
  plugin's `HEDR` is 1.70 or it has no masters (1.71 with a master allows 0x001 up). A map that renumbers rather than
  compacts says so (`renumber` in its map source or in the row's `how`): its new IDs may go past 0xFFF, unless the
  plugin is light (ESL flag or `.esl`). After a renumbering `HEDR`'s next object ID is past every own ID that a broken
  reference names (no record holds it), so no new record takes one. IDs are hex, 1 to 6 digits (7 to 8 only with the
  top byte 00), no sign, no spaces.

## The map document

The map document is always written. `--no-map-doc` skips it, which is not recommended: without it later runs
(`apply-map` on dependents, `--dependents` updates, undo) cannot follow the renumbering, and the result carries a note
saying so.

- It is `skqe-ESLification\<plugin>.json` and `.csv` beside the output plugin (`--map-doc <file>` puts it elsewhere);
  the result says where.
- The map document, the string tables and the plugin move into place together. When any of them can't, none is
  replaced (an earlier map document, tables and plugin stay as they were) and no output is left behind.
- It holds the map with the size, time and CRC32 of the file before and after, and for each dependent updated its own
  before and after and the part of the map it uses, and the anomalous patches with what they hold.
- Keep it and publish it with the plugin: it is what updates plugins made against the old IDs later.
- An existing document is added to only when it renumbers the same records to the same IDs. One of another map is
  refused (move it away, or use `--map-doc`).
- Editor IDs are written as UTF-8 (the plugin's Windows-1252 converted). An older document with the raw bytes reads
  the same.

## Apply a map to a dependent

`apply-map` applies a FormID map document (`.json` or `.csv`) to a plugin: on the map's own plugin its records take
their new IDs; on a plugin that has it as a master every reference to a renumbered record is rewritten. A dependent
checks your copy of the map's plugin: `--target-file <the compacted plugin>` (or `--data`) must be the compacted copy,
else `target_mismatch`. It also reads the catalog's own map text (`<plugin>_FormIDMap.txt`, as ESLify tools write it):
`--map X.esp_FormIDMap.txt`.

```powershell
skqeedit apply-map "C:\...\Skyrim Special Edition\Data\MyMod_Patch.esp" --map C:\skqe-work\esl\skqe-ESLification\MyMod.esp.json --target-file C:\skqe-work\esl\MyMod.esp --out C:\skqe-work\esl\MyMod_Patch.esp
```

```json
{"plugin":"C:\\...\\Data\\MyMod_Patch.esp","results":[{"ok":true,"changes":[{"form":"MyMod_Patch.esp","what":"apply-map","field":"MyMod.esp","after":"223 renumbered record(s) of MyMod.esp now pointed at by their new IDs"}]}],"ok":true, ...}
```

Against the uncompacted copy in Data it is refused:

```powershell
skqeedit apply-map "C:\...\Skyrim Special Edition\Data\MyMod_Patch.esp" --map C:\skqe-work\esl\skqe-ESLification\MyMod.esp.json --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod_Patch.esp","results":[{"ok":false,"code":"target_mismatch","message":"your MyMod.esp (CRC32 1F16F7A1) is not the compacted copy this map describes (CRC32 61386E80): it is the copy the map was made from, not renumbered yet: apply the map to it first. Updated against it, this plugin would point at the wrong records; force-identity applies it anyway"}],"ok":false, ...}
```

With the catalog's map text, a patch that injects a record into the plugin is refused as anomalous:

```powershell
skqeedit apply-map "C:\...\Skyrim Special Edition\Data\MyMod_Patch.esp" --map C:\skqe-work\plan-mymod\MyMod.esp_FormIDMap.txt --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod_Patch.esp","results":[{"ok":false,"code":"injected_records","message":"MyMod_Patch.esp injects 1 record(s) into MyMod.esp (records with its index that are none of its records in the map): an anomalous patch, most likely out of date for this version of MyMod.esp, and it should be replaced. ..."}], ...}
```

Other options: `--force-identity true`, `--force-possible true` (values holding a renumbered ID where the catalog marks
no FormID), `--map-doc`, `--no-map-doc`, `--dependents` (as above), `--allow-missing`, `--accept-injections <patch>`.

### What `apply-map` does and checks

- Applied to the plugin itself, a map renumbers its records and sets `HEDR`'s next object ID after the last new ID (at
  least 0x800, past any ID a record already holds). Applied to a plugin that has it as a master, it points every
  reference and override at the new IDs.
- With `--dependents --load-order <plugins.txt> --data <folder>` it does both in one go: the plugin (the one given must
  be the map's plugin), then every plugin of the load order that has it as a master.
- **All is checked first:** the ops, and every file that would be written (an existing output without `--overwrite`, an
  output over an input, a game Data folder, a folder that can't be made). If any is refused, nothing is written.
- Plugins the load order lists that are missing from `--data`, or don't read, refuse the run too (their dependents
  would stay on the old IDs) unless `--allow-missing`. The result lists them either way.
- A copy of the map's plugin that already holds the map's records at their new IDs (with the map's types and editor
  IDs) is taken as renumbered and left alone. Partly renumbered, a new ID holding another record, or a map without
  types to confirm it: refused (`map_mismatch`), never renumbered a second time.

**Which copy.**

- The plugin itself must be the copy the map was made from (CRC32), else it is refused unless `force-identity`. The
  renumbered copy is left alone.
- A dependent is checked against your copy of the renumbered plugin (`--target-file <file>`, or the one in `--data`).
  It must be the compacted copy the map names (CRC32), or hold every renumbered record at its new ID with the map's type
  and editor ID. In the second case a warning says it is not the file the map names and lists the records the map
  doesn't know: an edited compacted copy.
- Compactions of one plugin differ (which plugins were loaded changes which IDs are free), so a map fits only the
  compacted file it was made with. A mismatch (`target_mismatch`) is refused unless `force-identity`.
- Values holding a renumbered record's ID where the catalog marks no FormID (a field that does not belong in that
  record, or a gap in the catalog: report it) are refused unless `force-possible`.
- `force` alone means `force-identity` only. With `--dependents` the force flags given apply to the plugin and to every
  dependent alike, so what was checked is what is written.

**What a dependent may hold of the renumbered plugin** (its index on a record or in a field). An old ID of the map (one
of the plugin's records) is rewritten. Anything else did not exist in the copy the map was made from:

- A record at an ID the map doesn't list as an old ID is injected. That includes an ID that is only a *new* ID of the
  map, with one exception, which is the rule: when the record has the type and editor ID the map gives the record at
  that new ID, the dependent was made for a compacted copy of the plugin (it overrides that record at its new place).
  It is reported as `made_for_compacted_copy`, not as an injection. A copy the map lists as already updated (by CRC32)
  holds new IDs by right and is left alone.
- A reference to an ID that is only a new ID (`new_id_references`), or to an ID the map doesn't list inside the range
  of its new IDs (`dangling_references`), is refused: once renumbered it would name whatever record the map puts there.
  Outside that range it is a warning (a record this version of the plugin doesn't have).
- An injected record on an ID the map gives one of the plugin's records is listed with that record (the two would
  collide).
- These plugins are anomalous patches, almost always made for another version. They are left as they were and
  reported, in the result and in the map document, as patches to replace. With `--dependents` the other plugins are
  still updated.

**`--accept-injections <patch>`** (once per patch). If you review an injecting patch and decide the injections are
valid, this gives the injected records IDs counting down from 0xFFF, lowest old ID first, provided every one of those
IDs is free in the renumbered plugin (else nothing is written).

- They join the map as rows marked `injected by <patch>; accepted by the user`, so the patch and everything that points
  at those records follow the same map.
- They don't count for the plugin's next object ID. The result and the map document say how many IDs the next object ID
  has left before it reaches them.
- With `compact-light`, the patch's injections are found against the plugin as it is (what the run without the flag
  reports), not against the new map.

## Which plugins depend on it

```powershell
skqeedit list-dependents "C:\...\Skyrim Special Edition\Data\MyMod.esp" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data"
```

## ESLify: plan, run, verify

`eslify` wraps the steps above so that a run is checked before anything is written, writes into an **out folder
that is a mod of its own** (never into Data), and can be undone.

### 1. Plan (read-only)

Is the plugin eligible (not light already, the records fit a light range, no dependent that needs a Creation Kit
resave first), and what would it touch in every dependent of Data, active or not? The plan lists records to visit,
overrides, expected changes, injected records (anomalous patches) and CRITICAL references no record answers (told
apart from patches made for the compacted copy when the catalog holds the map). Writes `<dir>\plan.json` (a stamp of every plugin read: size, CRC32,
SHA-256) and the map as `X.esp.json`, `X.esp.csv` and `X.esp_FormIDMap.txt`. Exit 0 eligible, 2 with the STOP
reasons (`already_light`, `too_many_records`, `bad_master_index`, `dependent_header`, `dependent_unreadable`).

```powershell
skqeedit eslify plan --data "C:\...\Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out-plan C:\skqe-work\plan-mymod
skqeedit eslify plan-check C:\skqe-work\plan-mymod
```

```text
eslify plan: MyMod.esp
  data C:\...\Skyrim Special Edition\Data; load order ...\Skyrim Special Edition\plugins.txt
  range 0x800-0xFFF; 405 own record(s): 403 renumbered, 2 kept; next object ID 000D64; the ESL flag will be set
  MyMod.esp itself: 404 record(s) to visit, 880 expected change(s)
  dependents in Data: 5 (4 to update, 1 need no change, 0 anomalous, 2 not active)

  MyMod_Patch.esp
    218 record(s) to visit: 164 override(s), 522 expected change(s)
  ...
  eligible
plan-check: C:\skqe-work\plan-mymod\plan.json still describes Data
```

`plan-check <dir>` (read-only) says whether the plan still describes Data. It checks every stamped plugin, the listing of Data's plugins,
plugins.txt, patterns.json, the exe and the plan's own map files. Exit 0 yes, 2 with what changed.

### 2. Run

`eslify run` compacts the plugin into the out folder: `<out>\X.esp` and every dependent that needed an update,
`<out>\ESLification\X.esp_FormIDMap.txt` (the catalog map) and the map documents, and a project folder
`<out>\ESLification\projects\X.esp_<stamp>\` (plan.json, verify.txt, run.txt, out_manifest.json, backup\). Everything
is staged and verified first; a failure leaves the out folder as it was. A file it replaces goes to the project's
`backup\` first: undoing a run is putting the backup back. `--out` is a folder that does not exist, an empty one, or
one that has an `ESLification\` folder; never one inside Data. `--dry-run` writes the plan and the list of what it
would write (`would_write.txt`), nothing outside the project folder.

```powershell
skqeedit eslify run --data "C:\...\Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out C:\skqe-work\eslified --dry-run
```

```text
...
eslify run --dry-run: 9 file(s) would be written (see C:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170341_dry-run\would_write.txt); nothing was written outside the project folder
  run it for real with: eslify run C:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170341_dry-run --out C:\skqe-work\eslified
```

The real run also renumbers the plugin's **outside files**: FaceGen, voice, config files and scripts that name the
renumbered forms. The script step uses a separate tool (`--pex <exe>`) and refuses while the game is running;
`--no-scripts` skips it (the run then says `scripts: not checked`).

```powershell
skqeedit eslify run --data "C:\...\Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out C:\skqe-work\eslified
```

```powershell
skqeedit eslify run --data "C:\...\Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out C:\skqe-work\eslified --no-scripts
```

```text
...
skqeedit eslify verify  2026-11-26T23:05:00Z
...
ok    MyMod.esp: 404 listed record(s) correct (403 renumbered), 13 other record(s) untouched, ESL flag set, next object ID 000D64
ok    MyMod_Patch.esp: 218 listed record(s) correct (164 renumbered), 140 other record(s) untouched
...
RESULT: PASSED
  note: scripts: not checked (--no-scripts)
  re-read: 8 file(s) ok (SHA-256 equal to the staged bytes; ...)

eslify run: MyMod.esp done: 8 file(s) written into C:\skqe-work\eslified (0 replaced, 0 unchanged; the replaced files are in C:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170516\backup)
```

To run the plan a dry run left (after `plan-check`; a plan made for another out folder is refused), give its project
folder, as the dry run prints it:

```powershell
skqeedit eslify run C:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170341_dry-run --out C:\skqe-work\eslified
```

Then deploy the out folder as a mod (after the original mod, so its plugins win), and check with `eslify scan`.

### 3. Verify (read-only)

`eslify verify <plan dir> --compacted <folder>`: first `plan-check`, then every plugin of the folder against the
originals the plan stamped: records the plan did not list byte-identical, listed ones decode to the planned values,
no old FormID left, the groups as they were, all of TES4, the ESL flag on the target. Writes `<plan dir>\verify.txt`;
exit 0 passed, 2 failed. It also checks the subrecord order of the listed records, that every plugin of the plan is
accounted for, that nothing was added, lost or taken twice, and the next object ID. The folder can come from
`compact-light --esl --dependents --out` as well as from `eslify run`. (`apply-map --map` also reads the catalog's own
`X.esp_FormIDMap.txt`.)

```powershell
skqeedit eslify verify C:\skqe-work\plan-mymod --compacted C:\skqe-work\eslified
```

```text
...
ok    MyMod.esp: 404 listed record(s) correct (403 renumbered), 13 other record(s) untouched, ESL flag set, next object ID 000D64
ok    MyMod_Patch.esp: 218 listed record(s) correct (164 renumbered), 140 other record(s) untouched
...
RESULT: PASSED with 1 warning(s)
```

(The warning lists the files of the out folder that are neither plugins nor strings: the ESLification folder.)

## Check earlier maps: `eslify scan`

Read-only. For every compaction map of the catalog (`<Data>\ESLification\*_FormIDMap.txt`, and the out folder's), or
only `--plugin`'s: does it fit the compacted plugin? For a fitting map, every plugin that names it as a master is
checked for records still on old IDs, CRITICAL references no record answers, injecting patches, scripts, FaceGen and
voice files with an old name, config files. `--out` is an overlay (its plugins and maps count, its files win).
`--report <file>` writes the same as tagged lines (MAP, PLUGIN, ANOMALOUS, CRITICAL, SCRIPT, FACEGEN, VOICE, CONFIG,
...). Exit 0 always, 2 when it cannot run.

```powershell
skqeedit eslify scan --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out C:\skqe-work\eslified --report C:\skqe-work\eslify-scan.txt --no-scripts
```

```text
...
Summary: 28 eslification(s) in effect, 3 with something to change, 4 not in effect. 1 more mapped, not in Data. 56.3 s
  CRITICAL references: 0 plugin(s); anomalous patches: 0
Plugins: eslify patch --data <Data> --plugin <the plugin> --out <folder> renumbers one against every compacted master it names.
```

## A patch installed later: `eslify patch`

A patch installed after its master was ESLified still points at the old IDs. `eslify patch` applies every map in
effect for the patch's masters, in master order, staged and verified, into the out folder (project folder
`<out>\ESLification\projects\<patch>_patch_<stamp>`). A patch that injects records under one of those masters is
refused as ANOMALOUS; one with no old ID: "nothing to do". `--mod <folder>` (the patch mod's own folder) renumbers its
FaceGen, voice, config and script files too.

```powershell
skqeedit eslify patch --data "C:\...\Skyrim Special Edition\Data" --plugin MyMod_Patch.esp --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out C:\skqe-work\eslified --dry-run --no-scripts
```

```text
eslify patch: refused: MyMod_Patch.esp names MyMod.esp, whose catalog map is not in effect [out copy not deployed / overridden in Data]: the out folder's copy fits the map, but Data holds another copy that wins in the game and does not (the plugin is the original, uncompacted one): the out copy is not deployed, or Data's was reinstalled over it
```

(Here the out folder was never deployed, so Data still has the original MyMod.esp: the map is not in effect, and
`eslify patch` says so instead of guessing.)

## Old headers: `eslify check-headers`

Read-only. A plugin whose HEDR is below 1.709 reads each object ID below 0x800 as a Skyrim.esm form, whatever index the
FormID carries. Lists those plugins' values below 0x800 under another index, BROKEN where the index names a plugin with
HEDR 1.709 or higher that has a record of its own at that ID. `--csv` writes one row per value.

```powershell
skqeedit eslify check-headers --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --csv C:\skqe-work\headers.csv
```

## Options of the eslify commands

| Option | Of | Meaning |
|---|---|---|
| `--data <Data>` | all but verify / plan-check | the Data folder (never written) |
| `--plugin X.esp` | plan, run, scan, patch | the plugin (scan: only its map) |
| `--load-order <plugins.txt>` | plan, run, scan, patch, check-headers | default: the game's plugins.txt |
| `--all-plugins` | plan, run, scan, patch, check-headers | inactive plugins too |
| `--out-plan <dir>` | plan | where the plan goes (`--overwrite` replaces one) |
| `--overlay <folder>` | plan | a plugin in this folder (earlier runs' out folder) is read instead of Data's |
| `--out <folder>` | run, scan, patch | the out folder (scan: an overlay) |
| `--dry-run` | run, patch | everything but the commit |
| `--replace-catalog-map` | run | replace an existing catalog map |
| `--pex <exe>`, `--no-scripts` | run, scan, patch | the script pass |
| `--mod <folder>` | patch | the patch mod's own folder |
| `--report <file>` | scan | tagged lines |
| `--compacted <folder>` | verify | the folder to check |
| `--csv <file>` | check-headers | one row per value |

## See also
- [[Load Order Health|Load-Order-Health#plugins-that-could-be-esl-flagged]] — which plugins are candidates
- [[Masters and Records|skqeedit-Masters-and-Records]] — `change-formid` for one record
- [[Ops Reference|skqeedit-Ops]] · [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
