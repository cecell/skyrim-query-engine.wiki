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

## Compact a plugin to the light range

```powershell
skqeedit compact-light "<Data folder>\MyMod.esp" --esl --out "<out folder>\MyMod.esp"
```

```powershell
skqeedit compact-light "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --esl --dry-run
skqeedit compact-light "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --out D:\skqe-work\esl\MyMod_compact.esp
skqeedit compact-light "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --esl --out D:\skqe-work\esl\MyMod.esp
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp","what":"apply-map","field":"HEDR next object ID","before":"08EEB4","after":"000D64"},{"form":"MyMod.esp","what":"apply-map","field":"MyMod.esp","after":"403 record(s) renumbered"},{"form":"MyMod.esp","what":"compact-light","field":"range","after":"000800-000FFF, 403 of 405 record(s) renumbered"},{"form":"MyMod.esp","what":"compact-light","field":"esl","after":"true"}, ...]}], ...}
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
skqeedit compact-light "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --esl --dependents --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\compacted\MyMod.esp
```

```text
D:\skqe-work\compacted\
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
skqeedit renumber "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --start 000900 --out D:\skqe-work\renumbered\MyMod.esp
```

## Apply a map to a dependent

`apply-map` applies a FormID map document (`.json` or `.csv`) to a plugin: on the map's own plugin its records take
their new IDs; on a plugin that has it as a master every reference to a renumbered record is rewritten. A dependent
checks your copy of the map's plugin: `--target-file <the compacted plugin>` (or `--data`) must be the compacted copy,
else `target_mismatch`. It also reads the catalog's own map text (`<plugin>_FormIDMap.txt`, as ESLify tools write it):
`--map X.esp_FormIDMap.txt`.

```powershell
skqeedit apply-map "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod_Patch.esp" --map D:\skqe-work\esl\skqe-ESLification\MyMod.esp.json --target-file D:\skqe-work\esl\MyMod.esp --out D:\skqe-work\esl\MyMod_Patch.esp
```

```json
{"plugin":"D:\\...\\Data\\MyMod_Patch.esp","results":[{"ok":true,"changes":[{"form":"MyMod_Patch.esp","what":"apply-map","field":"MyMod.esp","after":"223 renumbered record(s) of MyMod.esp now pointed at by their new IDs"}]}],"ok":true, ...}
```

Against the uncompacted copy in Data it is refused:

```powershell
skqeedit apply-map "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod_Patch.esp" --map D:\skqe-work\esl\skqe-ESLification\MyMod.esp.json --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\MyMod_Patch.esp","results":[{"ok":false,"code":"target_mismatch","message":"your MyMod.esp (CRC32 1F16F7A1) is not the compacted copy this map describes (CRC32 61386E80): it is the copy the map was made from, not renumbered yet: apply the map to it first. Updated against it, this plugin would point at the wrong records; force-identity applies it anyway"}],"ok":false, ...}
```

With the catalog's map text, a patch that injects a record into the plugin is refused as anomalous:

```powershell
skqeedit apply-map "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod_Patch.esp" --map D:\skqe-work\plan-mymod\MyMod.esp_FormIDMap.txt --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\MyMod_Patch.esp","results":[{"ok":false,"code":"injected_records","message":"MyMod_Patch.esp injects 1 record(s) into MyMod.esp (records with its index that are none of its records in the map): an anomalous patch, most likely out of date for this version of MyMod.esp, and it should be replaced. ..."}], ...}
```

Other options: `--force-identity true`, `--force-possible true` (values holding a renumbered ID where the catalog marks
no FormID), `--map-doc`, `--no-map-doc`, `--dependents` (as above), `--allow-missing`, `--accept-injections <patch>`.

## Which plugins depend on it

```powershell
skqeedit list-dependents "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"
```

## ESLify: plan, run, verify

`eslify` wraps the steps above so that a run is checked before anything is written, writes into an **out folder
that is a mod of its own** (never into Data), and can be undone.

### 1. Plan (read-only)

Is the plugin eligible, and what would it touch? Writes `<dir>\plan.json` (a stamp of every plugin read: size, CRC32,
SHA-256) and the map as `X.esp.json`, `X.esp.csv` and `X.esp_FormIDMap.txt`. Exit 0 eligible, 2 with the STOP
reasons (`already_light`, `too_many_records`, `bad_master_index`, `dependent_header`, `dependent_unreadable`).

```powershell
skqeedit eslify plan --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out-plan D:\skqe-work\plan-mymod
skqeedit eslify plan-check D:\skqe-work\plan-mymod
```

```text
eslify plan: MyMod.esp
  data D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data; load order ...\play-Skyrim Special Edition\plugins.txt
  range 0x800-0xFFF; 405 own record(s): 403 renumbered, 2 kept; next object ID 000D64; the ESL flag will be set
  MyMod.esp itself: 404 record(s) to visit, 880 expected change(s)
  dependents in Data: 5 (4 to update, 1 need no change, 0 anomalous, 2 not active)

  MyMod_Patch.esp
    218 record(s) to visit: 164 override(s), 522 expected change(s)
  ...
  eligible
plan-check: D:\skqe-work\plan-mymod\plan.json still describes Data
```

`plan-check` (read-only): does the plan still describe Data (every stamped plugin, the listing of Data's plugins,
plugins.txt, patterns.json, the exe and the plan's own map files)? Exit 0 yes, 2 with what changed.

### 2. Run

`eslify run` compacts the plugin into the out folder: `<out>\X.esp` and every dependent that needed an update,
`<out>\ESLification\X.esp_FormIDMap.txt` (the catalog map) and the map documents, and a project folder
`<out>\ESLification\projects\X.esp_<stamp>\` (plan.json, verify.txt, run.txt, out_manifest.json, backup\). Everything
is staged and verified first; a failure leaves the out folder as it was. A file it replaces goes to the project's
`backup\` first: undoing a run is putting the backup back. `--out` is a folder that does not exist, an empty one, or
one that has an `ESLification\` folder; never one inside Data. `--dry-run` writes the plan and the list of what it
would write (`would_write.txt`), nothing outside the project folder.

```powershell
skqeedit eslify run --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out D:\skqe-work\eslified --dry-run
```

```text
...
eslify run --dry-run: 9 file(s) would be written (see D:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170341_dry-run\would_write.txt); nothing was written outside the project folder
  run it for real with: eslify run D:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170341_dry-run --out D:\skqe-work\eslified
```

The real run also renumbers the plugin's **outside files**: FaceGen, voice, config files and scripts that name the
renumbered forms. The script step uses a separate tool (`--pex <exe>`) and refuses while the game is running;
`--no-scripts` skips it (the run then says `scripts: not checked`).

```powershell
skqeedit eslify run --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out D:\skqe-work\eslified
```

```powershell
skqeedit eslify run --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out D:\skqe-work\eslified --no-scripts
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

eslify run: MyMod.esp done: 8 file(s) written into D:\skqe-work\eslified (0 replaced, 0 unchanged; the replaced files are in D:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170516\backup)
```

To run the plan a dry run left (after `plan-check`; a plan made for another out folder is refused), give its project
folder, as the dry run prints it:

```powershell
skqeedit eslify run D:\skqe-work\eslified\ESLification\projects\MyMod.esp_20261126_170341_dry-run --out D:\skqe-work\eslified
```

Then deploy the out folder as a mod (after the original mod, so its plugins win), and check with `eslify scan`.

### 3. Verify (read-only)

`eslify verify <plan dir> --compacted <folder>`: first `plan-check`, then every plugin of the folder against the
originals the plan stamped: records the plan did not list byte-identical, listed ones decode to the planned values,
no old FormID left, the groups as they were, all of TES4, the ESL flag on the target. Writes `<plan dir>\verify.txt`;
exit 0 passed, 2 failed.

```powershell
skqeedit eslify verify D:\skqe-work\plan-mymod --compacted D:\skqe-work\eslified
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
skqeedit eslify scan --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out D:\skqe-work\eslified --report D:\skqe-work\eslify-scan.txt --no-scripts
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
skqeedit eslify patch --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --plugin MyMod_Patch.esp --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out D:\skqe-work\eslified --dry-run --no-scripts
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
skqeedit eslify check-headers --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --csv D:\skqe-work\headers.csv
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
