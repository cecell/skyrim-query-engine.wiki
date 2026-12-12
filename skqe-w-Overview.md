# skqe-w Overview

skqe-w writes and edits Skyrim SE plugins: change values, add and remove subrecords and records, manage masters,
copy records between plugins, clean ITMs and deleted references, renumber and ESL-flag, check a plugin for errors, and
find asset files the game cannot use ([[check-assets|skqe-w-check-assets]]).

> **skqe-w was called skqeedit** before the next release. It comes in the same zip as skqe, on Windows and Linux
> ([[Installation]], [[Linux]]). The environment variables are `SKQE_W_JOURNAL` and `SKQE_W_JOURNAL_RECORDS`; the old
> `SKQEEDIT_*` names still work for at least one release, and the new name wins when both are set. The journal folder
> is `%LOCALAPPDATA%\skqe-w\journal` (Linux: `~/.local/share/skqe-w/journal`); an old `skqeedit\journal` is used
> as it is while there is no new one (nothing is moved). Rule IDs and the journal format did not change.

## What it does

**Safety rules.** skqe-w never writes into a game Data folder (any `...\Data` beside `SkyrimSE.exe`, and below
it) or into the game's folder itself, never replaces its input, and leaves every byte it was not asked to change as
it was. The same rule covers every file it writes: string tables, FormID map documents, CSV reports. Every op is
all or nothing.

**Saving.** The output goes to a temp file, which is read again, and only then renamed into place. skqe-w refuses
the input itself (judged by file ID, so a hard link to it counts), any `Skyrim Special Edition\Data` folder, and an
existing file without `--overwrite`.

**A separate program.** `skqe` only reads. `skqe-w` is a separate exe and library (`skqe_edit`), and nothing that
links `skqe` links it. It writes `.esm`, `.esp` and `.esl`.

**Bytes are the truth.** A plugin is a tree over its original bytes. Nothing is rebuilt from decoded values: an
unedited group or record is copied from the input, compressed ones included, and an edit changes the smallest run of
bytes. So what a Creation Kit save loses (`REFR.XLOC` lock counts, `WRLD.OFST`, `RNAM`, `NAM0` / `NAM9`, `TES4.ONAM`,
`XCLW` fractions) cannot be lost here: no code path rewrites them.

**One path for every caller.** Every op is a JSON object, so a script, the command line and a later UI share one entry
(`Editor::Apply` in `src/edit/ops.h`), with undo, redo and structured results. A compact reference for scripts and
assistants (the ops, the one input syntax of each value kind, the error codes, `describe`) is
[SKQE_W_REFERENCE.md](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md).

**Two ways to run ops:**

- **One op from flags:** `skqe-w <op> <plugin> --key value ... (--out <file> | --dry-run)`. Each `--key value`
  becomes the op's `"key": value`; values parse as JSON (numbers, lists, objects), else text. `form`, `field`, `sig`
  and similar keys are always text; `--text T` gives a value that is text even if it looks like a number.
- **A list of ops from a file:** `skqe-w apply <plugin> --ops ops.json (--out <file> | --dry-run)`. The first
  failure stops it and nothing is saved.

**`--out` or `--dry-run`**, always one of them. `--out` refuses an existing file unless `--overwrite`. `--data`
names the folder with the masters' files (needed to place a new master, copy a master's record, name a master's
cell...). `--load-order` orders masters that don't depend on one another as in that plugins.txt.

The ops: [[Ops Reference|skqe-w-Ops]]. Task pages: [[Masters and Records|skqe-w-Masters-and-Records]],
[[Renumber and ESL|skqe-w-Renumber-and-ESL]], [[Cleaning|skqe-w-Cleaning]], [[Navmesh|skqe-w-Navmesh]].
Read-only commands: [[check|skqe-w-check]], [[Inspect a record|skqe-w-Inspect]],
[[Analysis tools|skqe-w-Analysis]].

## Quick examples

```powershell
skqe-w set "<plugin>" --form MyMod.esp:000800 --field DATA.damage --value 9 --out "<out folder>\MyMod.esp"
```

```powershell
skqe-w help
skqe-w ops
```

```powershell
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value 9 --out C:\skqe-work\MyMod.esp
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value 9 --dry-run
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field EDID --text 1234 --out C:\skqe-work\MyMod.esp
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000800","what":"set","field":"DATA.damage","before":"17","after":"9"}]}],"ok":true,"saved":"C:\\skqe-work\\MyMod.esp","ms":69}
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000800","what":"set","field":"EDID","before":"\"DwarvenAetSword\"","after":"\"1234\""}]}],"ok":true,"ms":76}
```

(The second is the dry-run form of the third: without `--text`, `1234` would be a number, which EDID does not take.)

## Ops in a file: `apply`

`ops.json`, a JSON list of ops:

```json
[
  {"op":"set","form":"MyMod.esp:000800","field":"DATA.damage","value":9},
  {"op":"set","form":"MyMod.esp:000800","field":"DATA.value","value":3000},
  {"op":"add-master","name":"Dragonborn.esm"}
]
```

```powershell
skqe-w apply "C:\...\Skyrim Special Edition\Data\MyMod.esp" --ops C:\skqe-work\ops.json --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000800","what":"set","field":"DATA.damage","before":"17","after":"9"}]},{"ok":true,"changes":[{"form":"MyMod.esp:000800","what":"set","field":"DATA.value","before":"2750","after":"3000"}]},{"ok":true,"changes":[{"form":"MyMod.esp","what":"add-master","field":"Dragonborn.esm","after":"3"}]}],"ok":true,"ms":498}
```

```powershell
skqe-w apply "C:\...\Skyrim Special Edition\Data\MyMod.esp" --ops C:\skqe-work\ops.json --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\MyMod.esp
skqe-w apply "C:\...\Skyrim Special Edition\Data\MyMod.esp" --ops C:\skqe-work\ops.json --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out C:\skqe-work\MyMod.esp --overwrite
```

Without `--data` the `add-master` op is refused (`needs_data`: it needs the masters' files to place the new master by the
load order rules) and, since the first failure stops the list, nothing is saved:

```powershell
skqe-w apply "C:\...\Skyrim Special Edition\Data\MyMod.esp" --ops C:\skqe-work\ops.json --dry-run
```

## The journal

Every op that changes a **saved** plugin is also written to an operation journal (one JSON Lines file a month in
`%LOCALAPPDATA%\skqe-w\journal`): the op as given, the files with their SHA-256, and every value, subrecord and
record that changed, including what the op changed without being asked (a count kept in sync, ONAM, header counts).
A successful dry run writes nothing; a refused op or save is a group of its own with no entries. `--journal <folder>` (or `SKQE_W_JOURNAL`) names another folder and
`--no-journal` writes nothing for that call. Read it, and undo ops, with [[skqe-w log|skqe-w-Log]].

## The result

Every op prints one JSON object on stdout:

| Key | Meaning |
|---|---|
| `plugin` | the input |
| `results` | one entry per op: `ok`, `changes` (each with `form`, `what`, `field`, `before`, `after`), `warnings`, `counts`, or on a refusal `code` and `message` |
| `ok` | true when every op passed (and the file was saved) |
| `saved` | the file written (with `--out`) |
| `journal_ops` | the ids of the journal entries this call wrote ([[skqe-w log|skqe-w-Log]]) |
| `save_error` | why the file could not be written (an existing `--out` without `--overwrite`, a Data folder...) |
| `ms` | time taken |

## Refusals, `force` and questions

- A refusal has a `code` ([[Ops Reference|skqe-w-Ops#error-codes]]) and a `message` that says what to do.
- `force: true` (`--force true`) lets an op past a refusal whose message says "force"; it then writes a warning.
- A refusal that is a **question** carries `"confirm": KIND`. The same op with `"confirm": ["KIND"]` (on the command
  line `--confirm KIND[,KIND]`) is written, with a warning. Kinds: `cell_crossing` (an exterior reference moved 2 or
  more cells; an adjoining cell is not asked: the reference goes into it), `unknown_area` (to a position with no land),
  `persistence_needed` (clearing Persistent on a reference that has a reason; `force` does not pass it),
  `make_persistent` (a field now points at a temporary reference: written with a warning).

```powershell
skqe-w move-ref "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --position '[1024,2048,0]' --confirm cell_crossing --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"Skyrim.esm:01EE7A","what":"copy-as-override","field":"CELL"},{"form":"MyMod.esp:000801","what":"move-ref","field":"cell","before":"Skyrim.esm:023774","after":"Skyrim.esm:01EE7A"},{"form":"MyMod.esp:000801","what":"set","field":"DATA.position","before":"[13055.4, -7163.12, 2394.73]","after":"[1024, 2048, 0]"}]}],"ok":true,"ms":759}
```

A list on the command line (`'[1024,2048,0]'`) has no inner quotes, so it needs no special quoting. JSON objects with
quoted names do in Command Prompt and Windows PowerShell 5.1: [[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqe-w]].

## Exit codes

0 done; 1 an op or check failed; 2 bad usage or unreadable input.

## See also
- [[Ops Reference|skqe-w-Ops]] — every op
- [[Inspect a record|skqe-w-Inspect]] — `describe` tells you what a field takes before you set it
- [[Scripting with JSON|Scripting-with-JSON]] — reading the results from a script
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
