# skqe-w log

The operation journal: what every saved op changed, found by comparing bytes, and a rollback plan that puts the old
bytes back.

## What it does

Every skqe-w op that **changes a saved plugin** is written to a journal once its save has succeeded. A successful
dry run writes nothing. A refused op or a refused save gets a group of its own with no entries
([below](#refused-ops-and-saves)). One group per op:

- the op as given, the input and output files with their SHA-256;
- one **entry** for every value, subrecord and record that changed: form, type, editor ID, field (as `set` takes it),
  the value before and after, and the raw bytes of every changed subrecord and record.

Entries are found by **comparing the bytes before and after** the op, so a change the op made without saying so is
there too, tagged `ripple`: a count kept in sync, a reference cleared, ONAM, header counts, FormIDs renumbered.
What the op was asked to change is tagged `asked`.

`skqe-w log` filters the journal and prints it as text, JSON or CSV, and `--rollback-plan` writes an ops file
for `skqe-w apply` that puts the before bytes of the selected ops back. It never applies anything by itself.

## The journal

| | |
|---|---|
| Where | `%LOCALAPPDATA%\skqe-w\journal` (an older `skqeedit\journal` is used while it is the only one), JSON Lines, one file a month |
| Another folder | `--journal <folder>` on any command that saves, or the environment variable `SKQE_W_JOURNAL` |
| Not for this call | `--no-journal` |
| Many records | an op that changes more than 2,000 records (`--journal-records N`, `SKQE_W_JOURNAL_RECORDS`) is kept record by record, with a compressed snapshot of the file before it |
| Failures | a journal that cannot be written is a warning in the result, never a failed save |
| Crashes | a group without its commit line is listed as **torn** and never planned |
| Not journaled | `rebuild`, `generate-seq` and `bashed-patch` (they write no edited plugin) |

The result of an op names its journal entries (`"journal_ops":["o2026..."]`).

## Quick examples

First two ops that save (the examples below read what they left in the journal):

```powershell
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value 9 --out C:\skqe-work\jlog\a\MyMod.esp
skqe-w add-item C:\skqe-work\jlog\a\MyMod.esp --form MyMod.esp:000800 --sig KWDA --item Skyrim.esm:0A8668 --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\jlog\b\MyMod.esp
```

```powershell
skqe-w log --op add-item --last 1
```

```text
op o20261202T172849480Z-48484-1-9bc1  2026-12-02 11:28:49.511 (local)  add-item  [flag]  batch b20261202T172849511Z-48484-2-54e6 #1
  plugin MyMod.esp: C:\skqe-work\jlog\a\MyMod.esp  ->  C:\skqe-work\jlog\b\MyMod.esp
  op {"op":"add-item","form":"MyMod.esp:000800","sig":"KWDA","item":"Skyrim.esm:0A8668"}
  5 entries: 3 asked, 2 ripple
  [asked ] MyMod.esp:000800 WEAP DwarvenAetSword  record changed [KSIZ,KWDA]
  [ripple] MyMod.esp:000800 WEAP DwarvenAetSword  subrecord KSIZ changed  (count kept in sync with its list)
  [ripple] MyMod.esp:000800 WEAP DwarvenAetSword  KSIZ: 5 -> 6  (count kept in sync with its list)
  [asked ] MyMod.esp:000800 WEAP DwarvenAetSword  subrecord KWDA changed
  [asked ] MyMod.esp:000800 WEAP DwarvenAetSword  KWDA[5]: (none) -> [000A8668]
```

The op asked for one thing (a keyword) and the journal also shows what followed from it: `KSIZ`, the keyword count,
went 5 → 6. (The form shown is the op's own `MyMod.esp:000800`; your ids differ.)

## Options

| Option | Meaning |
|---|---|
| `--last N` | only the last N ops (after the other filters) |
| `--since T`, `--until T` | a time range: `2026-12-02`, `"2026-12-02 15:30"`, `2026-12-02T15:30:00.5Z` (no `Z`: local time; a date alone for `--until` takes the whole day). Times are shown in local time |
| `--op NAME` | the op's name (`set`, `add-item`...) |
| `--op-id ID`, `--batch ID` | one op; the ops of one call |
| `--plugin P` | the plugin: a path (relative to the current folder, or absolute) of its input or output, or a bare name; a name that names files in more than one folder is refused, with the paths listed |
| `--form Owner.esm:XXXXXX`, `--edid X`, `--type NPC_`, `--field DATA.value` | entry filters (`DATA` matches `DATA.value` too) |
| `--cause asked\|ripple` | only what the op asked for, or only what followed |
| `--json` | the groups as a JSON list: `{"op":{header},"entries":[..]}` |
| `--csv` | one row per op |
| `--entries` | one row per entry (with `--json`: a list of entries with their op's id, time and name) |
| `--raw` | text: the bytes of subrecords and records too |
| `--rollback-plan [--out F] [--force]` | write the ops file that undoes the selected ops |

Filters combine (all must hold; a filter given twice takes either value). An op is listed when it passes the op
filters and has an entry passing the entry filters; with entry filters only the entries that pass are shown.

## More examples

### One plugin's history

```powershell
skqe-w log --plugin C:\skqe-work\jlog\b\MyMod.esp
skqe-w log --plugin C:\skqe-work\jlog\b\MyMod.esp --entries
skqe-w log --op add-item --json
skqe-w log --plugin C:\skqe-work\jlog\b\MyMod.esp --csv
```

```text
op_id,time,op,plugin,how,batch,seq,entries,asked,ripple,input,output,input_sha256,output_sha256,torn,status,code,dry_run,message
o20261212T163320827Z-41028-1-ec31,2026-12-12T16:33:20.856Z,add-item,MyMod.esp,flag,b2026...,1,5,3,2,C:\skqe-work\jlog\a\MyMod.esp,C:\skqe-work\jlog\b\MyMod.esp,9601A106...,10BE57F4...,,saved,,,
```

```json
[
  {"op":{"line":"op","op_id":"o2026...","status":"saved","batch":"b2026...","seq":1,"time":"2026-12-12T16:33:20.856Z","skqe_w":"0.98.1","commit":"d30ad2d7b8","how":"flag","op_name":"add-item","op":{"op":"add-item","form":"MyMod.esp:000800","sig":"KWDA","item":"Skyrim.esm:0A8668"},"plugin":"MyMod.esp","input":"C:\\skqe-work\\jlog\\a\\MyMod.esp", ...},"entries":[ ... ]}
]
```

### Only the side effects, since a date

```powershell
skqe-w log --cause ripple --since 2026-12-02 --entries
```

### The bytes

`--raw` adds the before and after bytes of every changed subrecord and record:

```powershell
skqe-w log --op add-item --last 1 --entries --raw
```

```text
o2026... [asked ] MyMod.esp:000800 WEAP DwarvenAetSword  subrecord KWDA changed
        before 1AE7010011E7010058F9080099E20002BD270C00
        after  1AE7010011E7010058F9080099E20002BD270C0068860A00
```

### Refused ops and saves

A refused op is journaled as a group of its own: status `refused`, its code and message, the op as given, the input
with its SHA-256, `"dry_run":true` when the call was a dry run, and `not_saved`, the ops of the call applied before it
(a call stops at its first refusal and saves nothing). A refused save is a group with status `save_refused` and every
op of the call in `not_saved`. They have no entries and no output file. The text shows them with `REFUSED`, JSON and
CSV have `status` and `code`, and `--rollback-plan` ignores them (nothing to undo).

- `--status refused` lists refused ops and saves (`save_refused` alone: only the refused saves); `--status saved` the
  others.
- `--code <code>` the refusals with that code (`bad_value`, `linked_subrecord`, `readback`...; a refused save has
  `save_refused`).

```powershell
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value -5 --out C:\skqe-work\refused\MyMod.esp
```

```powershell
skqe-w log --status refused --last 1
skqe-w log --code bad_value --csv
```

```text
op o2026...  2026-12-12 10:33:22.026 (local)  set  [flag]  batch b2026... #1  [REFUSED bad_value]
  plugin MyMod.esp: C:\...\Skyrim Special Edition\Data\MyMod.esp
  op {"op":"set","form":"MyMod.esp:000800","field":"DATA.damage","value":-5}
  refused (bad_value): DATA.damage: -5 is out of range: uint16 takes 0 to 65535
```

### Nothing matches

```powershell
skqe-w log --form NoSuch.esp:000001
```

```text
log: no op in the journal matches
```

Exit code: 0 when something was found, 1 when nothing was, 2 for a usage problem.

## Undo: a rollback plan

`--rollback-plan` writes an `apply` ops file with one `restore` op per journaled op, last first: changed records back
whole, added ones removed, removed ones inserted again, the order of children and group headers back (or, for an op that
changed many records, the snapshot). It is **never applied by itself**: you run it, on the file the ops left.

```powershell
skqe-w log --plugin C:\skqe-work\jlog\b\MyMod.esp --rollback-plan --out C:\skqe-work\jlog\undo.json
skqe-w apply C:\skqe-work\jlog\b\MyMod.esp --ops C:\skqe-work\jlog\undo.json --out C:\skqe-work\jlog\restored\MyMod.esp
```

```text
log: rollback plan of 1 op(s), last first, written to C:\skqe-work\jlog\undo.json; it is not applied. Run it on C:\skqe-work\jlog\b\MyMod.esp.
```

The restored file is byte for byte the file before the op (`restored\MyMod.esp` equals `a\MyMod.esp`). Safety rules:

- the plan is refused unless the output file is the one the last selected op wrote (SHA-256), the selected ops are the
  latest of that file in the journal with no other op between them, none is torn, and they wrote one file;
- the plan carries the SHA-256s too, so `apply` refuses a file that is not as the journal left it;
- `--force` (and `"force":true` in an op) turns each of these into a warning;
- the `restore` op ([[Ops Reference|skqe-w-Ops#restore]]) is not for writing by hand.

### Leaving an op out of the journal

```powershell
skqe-w set C:\skqe-work\jlog\a\MyMod.esp --form MyMod.esp:000800 --field DATA.damage --value 11 --no-journal --out C:\skqe-work\jlog\c\MyMod.esp
```

## Exit codes

`skqe-w log`: 0 something was found; 1 nothing matched; 2 usage.

## See also
- [[skqe-w Overview|skqe-w-Overview]] — the result of an op (`journal_ops`)
- [[Ops Reference|skqe-w-Ops]] — every op; `restore`
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
