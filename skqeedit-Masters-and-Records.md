# skqeedit: Masters and Records

Add, remove, redirect, clean and sort masters; copy records between plugins, duplicate, renumber one, delete or
remove; move a placed reference; set the header; make a new empty plugin.

## At a glance

| Goal | Command |
|---|---|
| [add a master](#add-a-master) | `skqeedit add-master <plugin> --name X.esm --data "<Data folder>" --out <file>` |
| [remove a master, or redirect it](#remove-a-master) | `skqeedit remove-master <plugin> --name X.esm [--redirect Y.esm] --data ... --out ...` |
| [remove unneeded masters](#remove-masters-it-doesnt-need) | `skqeedit clean-masters <plugin> --data ... --out ...` |
| [sort masters](#sort-masters-into-load-order) | `skqeedit sort-masters <plugin> --data ... --load-order ... --out ...` |
| [copy a record as an override](#copy-a-record-into-your-plugin) | `skqeedit copy-as-override <plugin> --from <source> --form F --data ... --out ...` |
| [copy a record as a new one](#copy-a-record-into-your-plugin) | `skqeedit copy-as-new <plugin> --from <source> --form F --edid New ...` |
| [duplicate / renumber one record](#duplicate-a-record-or-give-it-another-formid) | `skqeedit duplicate ...` / `change-formid ...` |
| [delete a record / remove an override](#delete-a-record-or-remove-an-override) | `skqeedit delete-record ...` / `remove-override ...` |
| [move a placed reference](#move-a-placed-reference) | `skqeedit move-ref <plugin> --form F --cell C` or `--position '[x,y,z]'` |
| [set the header](#set-the-header) | `skqeedit set-header <plugin> --author "..." ...` |
| [a new empty plugin](#a-new-empty-plugin) | `skqeedit new-plugin <file> --master Skyrim.esm [--esl]` |
| [plugins that depend on a plugin](#which-plugins-depend-on-a-plugin) | `skqeedit list-dependents <plugin> --load-order ... --data ...` |

Every op writes a new file (`--out`) or reports (`--dry-run`); see [[skqeedit Overview|skqeedit-Overview]]. Each op's
full rules: `skqeedit ops` and [[Ops Reference|skqeedit-Ops]].

## Add a master

Placed by the load order rules, from the masters' own files (`--data`): every `.esm`, `.esl` or ESM-flagged plugin
before every `.esp` without the ESM flag, and every master before the plugins that depend on it (with
`--load-order`, masters that don't depend on one another follow that order). The indexes from its position up move,
so every FormID pointing at them is rewritten. Adding a master it already has is "unchanged".

```powershell
skqeedit add-master "<Data folder>\MyMod.esp" --name Dawnguard.esm --data "<Data folder>" --out "<out folder>\MyMod.esp"
```

```powershell
skqeedit add-master "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --name Dragonborn.esm --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyMod.esp
skqeedit add-master "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --name Dragonborn.esm --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp","what":"add-master","field":"Dragonborn.esm","after":"3"}]}],"ok":true,"ms":446}
```

`after` is the new master's index. Without `--data` it is refused (`needs_data`); `--at end` appends without reading
anything (for tests: it can break the rules above).

## Remove a master

One master leaves the list and the indexes above it move down. Refused while anything points at it
(`master_in_use`, with the first 50 uses listed). `--redirect` first points every FormID of it at the same object ID
in another master (overrides of its forms become overrides of the other's); with `--data` each such form must exist
there as the same record type. Redirecting a base master (Skyrim.esm, Update.esm, the DLCs) is refused unless
`--force true` (`base_master`).

```powershell
skqeedit remove-master "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --name Update.esm --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyMod.esp
```

```powershell
skqeedit remove-master "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --name Dawnguard.esm --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":false,"code":"master_in_use","message":"139 record(s) or group(s) of MyMod.esp point at Dawnguard.esm (see uses, the first 50); remove those uses, or give redirect to point them at another master","uses":["ARMO MyMod.esp:00BA87: FormIDs in KWDA", ...]}],"ok":false, ...}
```

Redirect a mod master's records to another master (for example after two mods were merged into one):

```powershell
skqeedit remove-master "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyPatch.esp" --name QuestModAddon.esp --redirect MyMaster.esm --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --force true --dry-run
```

## Remove masters it doesn't need

A master is needed when a FormID points at it, when the plugin overrides a record that master also holds and the
plugin's copy differs from it, or for navmesh links. Masters named with `--keep` stay. It needs the masters' files
(`--data`, refused `needs_data` without); `--winners false` judges by FormIDs only.

```powershell
skqeedit clean-masters "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyMod.esp
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp","what":"clean-masters","field":"Update.esm","before":"1"}]}],"ok":true,"ms":180}
```

## Sort masters into load order

```powershell
skqeedit sort-masters "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out D:\skqe-work\MyMod.esp
```

The masters group first, every master before the plugins that depend on it, then `--load-order` (or the current
order). FormIDs pointing at moved masters are rewritten. Masters in a circle are refused (`master_order`). Already in
order: `"what":"unchanged"`.

## Copy a record into your plugin

`copy-as-override` copies a record from another plugin with its group chain and parent records (a REFR brings its
CELL, a CELL its WRLD); FormIDs are remapped where the master lists differ and masters are added as needed.
`copy-as-new` copies it as a **new** form of your plugin, at the next free object ID (or `--objectId`), with
`--edid` for its editor ID. Text from a localized source into a plain plugin is written inline.

```powershell
skqeedit copy-as-override "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyPatch.esp" --from "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:012EB7 --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyPatch_new.esp
skqeedit copy-as-new "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyPatch.esp" --from "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:012EB7 --edid MyIronSword --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyPatch_new2.esp
```

```json
{"plugin":"D:\\...\\Data\\MyPatch.esp","results":[{"ok":true,"newForm":"MyPatch.esp:000800","changes":[{"form":"MyPatch.esp:000800","what":"copy-as-new","field":"WEAP","before":"Skyrim.esm:012EB7"}]}],"ok":true, ...}
```

## Duplicate a record, or give it another FormID

`duplicate` copies a record of this plugin as a new form in the same group. Without `--edid` it is named as the
Creation Kit names a duplicate (`IronDagger` → `IronDaggerDUPLICATE001`). `change-formid` gives an own record a new
object ID and updates every FormID in the plugin that points at it; it writes a FormID map document beside the output
for the plugins that depend on it ([[Renumber and ESL|skqeedit-Renumber-and-ESL#apply-a-map-to-a-dependent]]).

```powershell
skqeedit duplicate "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --edid MyCopy --out D:\skqe-work\MyMod.esp
skqeedit change-formid "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --objectId 000900 --out D:\skqe-work\MyMod.esp
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"newForm":"MyMod.esp:000900","changes":[{"form":"MyMod.esp:000900","what":"change-formid","field":"WEAP","before":"MyMod.esp:000800","after":"MyMod.esp:000900"}],"warnings":["plugins that have MyMod.esp as a ..."]}], ...}
```

## Delete a record, or remove an override

`delete-record` removes a form this plugin owns; an override stays, marked deleted, as the Creation Kit writes it.
`remove-override` takes the record out of the plugin entirely (no deleted stub: the master's record shows through).
A CELL / WRLD / DIAL with a child group needs `--withChildren true`.

```powershell
skqeedit delete-record "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --out D:\skqe-work\MyMod.esp
skqeedit remove-override "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form Skyrim.esm:0AF227 --withChildren true --out D:\skqe-work\MyMod.esp
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"Skyrim.esm:0AF227","what":"remove-override","field":"CELL"},{"form":"Skyrim.esm:0AF227","what":"remove-children","field":"CELL","after":"17 record(s)"}],"warnings":["17 own record(s) of its child group removed with it ..."]}], ...}
```

(`Skyrim.esm:0AF227` is a vanilla cell the example mod overrides; without `--withChildren true` it is refused,
`has_children`.)

## Move a placed reference

To another cell (an interior cell, or a world's cell), or to a position (the grid cell that holds it, copied from a
master when the plugin lacks it: needs `--data`). An exterior move of 2 or more cells is a question
(`--confirm cell_crossing`, [[skqeedit Overview|skqeedit-Overview#refusals-force-and-questions]]).

```powershell
skqeedit move-ref "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --cell Skyrim.esm:0AF227 --dry-run
skqeedit move-ref "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --position '[1024,2048,0]' --confirm cell_crossing --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

## Set the header

```powershell
skqeedit set-header "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --author "Me" --description "My mod" --out D:\skqe-work\MyMod.esp
```

Keys: `author`, `description`, `version` (1.71, 1.70 or 0.94), `esm`, `esl` (true sets the flag, false clears it),
`nextObjectId`. `esl true` is refused while an object ID is past 0xFFF (compact first). Any other key is refused:
INTV, INCC, the record count and ONAM follow the records.

## A new empty plugin

The header the Creation Kit writes: HEDR 1.71 (or `--version 1.70`), next object ID 0x800 (0x001 for a light plugin
with HEDR 1.71 and a master), INTV 1, the masters placed by the load order rules from their files with `--data` (which
also gives each master's file size). An existing file is kept unless `--overwrite`. Without `--author` the author is
`DEFAULT`, as the Creation Kit writes it.

```powershell
skqeedit new-plugin D:\skqe-work\MyNew.esp --master Skyrim.esm --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"
skqeedit new-plugin D:\skqe-work\MyNew2.esp --master Skyrim.esm --master Update.esm --esl --author "Me" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt"
skqe info D:\skqe-work\MyNew2.esp
```

```text
plugin: MyNew2.esp
version: 1.71
form version: 44
flags: 0x00000200 (ESL)
next object id: 0x00000001
header record count: 0
overrides listed (ONAM): 0
INTV: 1
author: Me
masters: 2
  [00] Skyrim.esm (size 249752131)
  [01] Update.esm (size 19121864)
records: 0
```

Options: `--version 1.70`, `--master X.esm` (repeat), `--esm`, `--esl`, `--localized`, `--author T`,
`--description T`, `--data`, `--load-order`, `--overwrite`.

## Which plugins depend on a plugin

Read-only. The plugins of the load order that have it as a master, with how many of their records carry its index:
overrides of its records, and injected ones.

```powershell
skqeedit list-dependents "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMaster.esm" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"
```

```json
{"plugin":"MyMaster.esm","dependents":[{"plugin":"MapMod.esp","records_with_its_index":6,"overrides":6,"injected":0},{"plugin":"QuestModTweak.esp","records_with_its_index":1,"overrides":1,"injected":0},{"plugin":"MyPatch.esp","records_with_its_index":2,"overrides":2,"injected":0}],"missing_plugins":[],"unreadable_plugins":[],"ok":true}
```

## See also
- [[Ops Reference|skqeedit-Ops]] · [[skqeedit Overview|skqeedit-Overview]]
- [[Renumber and ESL|skqeedit-Renumber-and-ESL]] — renumber many records, and update the plugins that depend on them
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
