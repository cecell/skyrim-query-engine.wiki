# skqeedit: Cleaning

Remove ITM (identical to master) records, undelete deleted references, and fix what `check` finds.

## At a glance

| Goal | Command |
|---|---|
| [ITMs and deleted references in one step](#clean-itms-and-deleted-references) | `skqeedit clean <plugin> --data "<Data folder>" --out <file>` |
| [only ITMs](#only-itms-clean-itm) | `skqeedit clean-itm <plugin> --data ... --out ...` |
| [only deleted references](#only-deleted-references-undelete-refs) | `skqeedit undelete-refs <plugin> --data ... --out ...` |
| [deleted navmeshes](#deleted-navmeshes) | `skqeedit undelete-navmesh` / `drop-navmesh` ([[Navmesh|skqeedit-Navmesh]]) |
| [what check found](#fix-what-check-found-check---fix) | `skqeedit check <plugin> --fix [CODE,..] --out <file>` |

All of them need the masters' files (`--data`): an ITM is judged against the master's copy, and a deleted reference
is restored from it. Each writes a new file (`--out`) or reports (`--dry-run`); the input is never changed.

## Clean: ITMs and deleted references

`clean` runs `undelete-refs`, then `clean-itm` on the result. With `--dry-run`: the report of what it would change.

```powershell
skqeedit clean "<Data folder>\MyMod.esp" --data "<Data folder>" --out "<out folder>\MyMod.esp"
```

```powershell
skqeedit clean "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
skqeedit clean "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyMod.esp
skqeedit clean "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyDirtyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

A plugin with 55 deleted references and 125 ITMs (the `counts` of the third line):

```json
"counts":{"deleted_land":0,"deleted_navm":0,"deleted_other":11,"itm_detections":2,"itm_kept":0,"itm_overrides_examined":1405,"itm_removed":125,"udr_base_ACTI":10,"udr_base_ALCH":10,"udr_base_FURN":5,"udr_base_INGR":1,"udr_base_LIGH":8,"udr_base_MISC":7,"udr_base_STAT":12,"udr_base_TREE":2,"udr_skipped":0,"udr_undeleted":55}
```

and each change, for example:

```json
{"form":"HouseMod.esm:0048EA","what":"undelete-ref","field":"REFR","before":"deleted","after":"initially disabled, enable parent player (opposite), z -30000, body from HouseMod.esm"}
```

| Count | Means |
|---|---|
| `udr_undeleted` | deleted references brought back (disabled) |
| `udr_skipped` | deleted references not touched (listed in `skipped` with the reason) |
| `udr_base_<TYPE>` | the undeleted references by their base object's type |
| `itm_overrides_examined` | overrides compared with their masters' copies |
| `itm_removed` | ITM records removed |
| `itm_kept` | ITMs found but kept |
| `itm_detections` | detection passes (it runs again on its result until nothing is listed, 3 at most) |
| `deleted_navm`, `deleted_land`, `deleted_other` | deleted records of other kinds: counted, never touched |

## Only ITMs: `clean-itm`

Removes every record skqe's ITM detection lists (compared as xEdit's Quick Auto Clean does, minus its known false
positives): children first, a parent only once no record is left under it, empty groups with them. HEDR's count,
INCC and ONAM follow; masters stay. Refused while a master is missing.

```powershell
skqeedit clean-itm "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyMod.esp
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"counts":{"itm_detections":1,"itm_kept":0,"itm_overrides_examined":12,"itm_removed":0}}],"ok":true, ...}
```

## Only deleted references: `undelete-refs`

Every deleted placed reference (REFR, ACHR and the other placed types) that overrides a master's reference comes back
as the latest master version that is not deleted, **initially disabled**, with the player as its enable parent
(opposite); `z` is set to -30000 unless the reference is persistent. Skipped and listed: injected references, a base
form that does not exist, the plugin's own references. Deleted NAVM, LAND and other records are counted, never touched.

```powershell
skqeedit undelete-refs "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyMod.esp
```

A restored reference keeps the position of its master copy. When that position lies 2 or more cells from the cell the
deleted copy sat in, the op asks `cell_crossing` like any other move and stops (`--confirm cell_crossing` writes
it): Update.esm's own deleted references do this.

## Deleted navmeshes

A deleted navmesh can't be undeleted like a reference: other navmeshes link into it. See `undelete-navmesh`,
`drop-navmesh` and `delete-navmesh` on [[Navmesh|skqeedit-Navmesh]].

## Fix what check found: `check --fix`

`skqeedit check <plugin> --fix [CODE,..] (--out <file> | --dry-run) [--overwrite]` runs the fixes of the findings (the
errors, or those codes of any severity), each listed with its before and after, saves, and checks the result. What
can't be fixed safely is listed as not fixed (Skyrim.esm is never removed, HEDR 0.94 never gets a 1.71 stamp). A code
no check has is refused (exit code 2, nothing done). Exit code 1 when errors are left in the saved result.

```powershell
skqeedit check "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --fix --out D:\skqe-work\MyMod.esp
skqeedit check "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --fix HEDR_170 --dry-run
```

```text
MyMod.esp: 417 records, 0 error(s), 0 warning(s), 2 note(s)
  note     HEDR_170  - TES4 HEDR.version: HEDR version 1.70. Game/CK: a Creation Kit save writes 1.71 and changes nothing else; 1.71 lets object IDs start at 0x001. Fix: set-header-171
  note     MASTER_UNUSED  - TES4 Update.esm: no FormID in the plugin points at Update.esm. Game/CK: the game still requires the file to be present. Fix: clean-masters
fix: nothing to fix
...
fix: {"ok":true,"changes":[{"form":"MyMod.esp","what":"set-header","field":"version","before":"1.70","after":"1.71"}]}
```

`--fix` alone fixes errors only (here there are none: "nothing to fix"); naming a code fixes it at any severity.

```powershell
skqeedit check "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --fix NOPE --dry-run
```

```text
--fix: no check has the code(s) NOPE; nothing done
```

## See also
- [[check and rules|skqeedit-check]] — the findings
- [[Load Order Health|Load-Order-Health]] — finding dirty plugins across the load order
- [[Ops Reference|skqeedit-Ops]] · [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
