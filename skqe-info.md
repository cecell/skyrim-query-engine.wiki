# skqe info

The header of a plugin, its masters, and how many records of each type it holds.

## What it does

`skqe info <plugin> [--json] [--out file]` prints:

- the plugin name, and `(localized)` when its strings live in separate files;
- the facts from its TES4 header: version (HEDR), form version, flags, next object ID, the header's record count,
  the number of overrides listed in ONAM, INTV and INCC when present, author and description when present;
- its masters, each with its **index** (the first byte of a FormID stored in this plugin) and the size stored for it;
- the number of records of each type that the file really holds.

Plain text for reading, or one JSON object with `--json` for scripts. It only reads.

## Quick examples

```powershell
skqe info "<Data folder>\Update.esm"
```

```powershell
skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Update.esm"
skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Update.esm" --json
```

```text
plugin: Update.esm (localized)
version: 1.71
form version: 44
flags: 0x00000081 (ESM, Localized)
next object id: 0xFF003289
header record count: 21385
overrides listed (ONAM): 2486
INTV: 404
INCC: 91
author: bnesmith
masters: 1
  [00] Skyrim.esm (size 0)
records: 16487
  ACHR 44
  ...
```

## Options

| Option | Meaning |
|---|---|
| `<plugin>` | the plugin file (`.esm`, `.esp`, `.esl`), by path |
| `--json` | one JSON object instead of text |
| `--out <file>` | write to this file instead of the console |
| `--patterns <file>` | use another pattern catalog (every command has it) |

## Output

The JSON object (`--json`), trimmed:

```json
{"plugin":"Update.esm","version":1.71,"form_version":44,"flags":"0x00000081","flag_names":["ESM","Localized"],
 "localized":true,"loads_as_master":true,"loads_light":false,"next_object_id":"0xFF003289",
 "header_record_count":21385,"overrides_listed":2486,"intv":404,"incc":91,"author":"bnesmith","description":"",
 "masters":[{"index":0,"name":"Skyrim.esm","size":"0"}],"records":16487,
 "records_by_type":{"ACHR":44,"ACTI":28, ...}}
```

(Reformatted across lines here; skqe prints it on one line.)

| Field | Meaning |
|---|---|
| `version` | HEDR version: 0.94 (Skyrim LE), 1.70 or 1.71 (SE). With 1.71 a plugin may use object IDs below 0x800 |
| `form_version` | the header record's form version (44 for SE, 43 or 40 for LE) |
| `flags`, `flag_names` | the header flags; ESM, Localized and ESL are named |
| `localized` | its names and descriptions are in string tables (`Strings\`) |
| `loads_as_master` | ESM flag, or a `.esm` / `.esl` file |
| `loads_light` | ESL flag, or a `.esl` file (a `.esl` loads light even without the flag) |
| `next_object_id` | the object ID the Creation Kit gives the next new record |
| `header_record_count` | the count the header stores (as the Creation Kit counted it, groups included) |
| `records`, `records_by_type` | what the file really holds |
| `overrides_listed` | entries in ONAM (overrides of temporary placed records, LAND, NAVM...) |
| `intv`, `incc` | INTV and INCC; `null` when the plugin has none |
| `author`, `description` | `""` when absent |
| `masters` | `index` (the first byte of stored FormIDs), `name`, `size` (the size stored in the header, usually 0) |

## More examples

### A mod plugin

```powershell
skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp"
```

```text
plugin: MyMod.esp
version: 1.70
form version: 44
flags: 0x00000000
next object id: 0x0008EEB4
header record count: 476
overrides listed (ONAM): 0
INTV: 1
author: ModAuthor
description: ...
masters: 3
  [00] Skyrim.esm (size 0)
  [01] Update.esm (size 0)
  [02] Dawnguard.esm (size 0)
records: 417
  AMMO 2
  ...
```

### The header as a JSON file

```powershell
skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Dawnguard.esm" --json --out D:\skqe-work\dawnguard_info.json
```

### Masters and record counts in PowerShell

```powershell
(skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Dawnguard.esm" --json | ConvertFrom-Json).masters
(skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --json | ConvertFrom-Json).records_by_type
```

```text
index name       size
----- ----       ----
    0 Skyrim.esm 0
    1 Update.esm 0

AMMO : 2
ARMA : 14
ARMO : 29
...
WEAP : 31
WRLD : 1
```

### Is it ESM, ESL or localized?

```powershell
skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyPatch.esp" --json | ConvertFrom-Json | Select-Object plugin, flag_names, loads_as_master, loads_light, localized
```

## Exit codes

0 ok; 1 the plugin could not be opened or is not a plugin (the reason is printed); 2 bad arguments or the pattern
catalog could not be loaded.

## See also
- [[skqe fields|skqe-fields]] — the fields a record type has
- [[Concepts]] — master indexes, ESM / ESL / localized
- [[Command Index|Command-Index]]
- More tasks: [[I want to ...|I-Want-To]]
