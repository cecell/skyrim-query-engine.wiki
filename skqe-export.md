# skqe export

The main read command: the fields you choose, of the records you choose, from one plugin, several plugins, or
every copy across a load order. JSON (default), CSV or pipe-separated.

## What it does

- **One plugin:** `skqe export <plugin> [--type T] [--form F,..] [--fields P,..]`. Every record of the plugin, or
  only some types or forms, with every field or only the field paths you name.
- **Several plugins at once:** each `--form` list belongs to the plugin before it; `--request <file>` reads plugins
  and forms from a file for long lists. Each row then says `"plugin"`.
- **Across a load order:** `--load-order <plugins.txt>` (or `--plugins a,b,..`) with `--data` gives every copy of a
  form, in load order, with the winner marked; `--conflicts` / `--conflict-summary` show only what differs. That mode
  has its own page: [[Conflicts and Winners|Conflicts-and-Winners]].

Only the plugins you name are opened. A plugin's masters are never needed, whatever its forms refer to, because a
reference comes out as `Owner:ObjectID` from the plugin's own header. It only reads.

## Quick examples

```powershell
skqe export "<Data folder>\Skyrim.esm" --type WEAP --fields EDID,FULL,DATA.damage,DATA.value --csv
```

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WEAP --fields EDID,FULL,DATA.damage,DATA.value --csv
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:012EB7
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form 00012EB7 --fields EDID,DATA
```

```text
form,type,in,EDID,FULL,DATA.damage,DATA.value
Skyrim.esm:017288,WEAP,,DA14DremoraGreatswordFire03,Steel Greatsword of Scorching,17,90
Skyrim.esm:017009,WEAP,,EnchDaedricGreatswordDremoraFire06,Daedric Greatsword of the Inferno,24,2500
...
```

```json
[
{"form":"Skyrim.esm:012EB7","type":"WEAP","fields":{"EDID":"IronSword","DATA":{"value":25,"weight":9.0,"damage":7}}}
]
```

## Options

| Option | Meaning |
|---|---|
| `<plugin>` | a plugin to read (a path, or a name found in `--data`). Several may be given, each followed by its own `--form` list |
| `--form F,F,...` | only these forms. `F` is the FormID as stored in this plugin (`00012EB7`) or `Owner:ObjectID` (`Skyrim.esm:012EB7`), which works in any plugin. Missing forms are reported on stderr |
| `--type WEAP,ARMO` | only records of these types (default: every type) |
| `--fields P,P,...` | only these field paths ([[skqe fields|skqe-fields]] lists them). Omitted or `*` = every field (JSON only) |
| `--request <file>` | read plugins and forms from a file (`-` = stdin): `[plugin]` lines, then its forms; a plugin with no forms means all of them. For long lists: a Windows command line stops at 32,767 characters, at 8,191 through a `.cmd` file |
| `--data <folder>` | where plugins given by name alone are found (default: the current folder). A path is used as it is |
| `--limit N` | at most N records of each plugin named, after `--type` and `--form`: the first N in the file. Not with a load order |
| `--random` | with `--limit`: N records picked at random (the operating system's random source), none twice, in random order |
| `--seed S` | with `--random`: the same S and the same plugin give the same N records |
| `--json` | (default) a JSON array, one object per record |
| `--csv` | one row per record: `form,type,in,<your fields>`. Needs `--fields`. Lists and objects are JSON text inside the cell |
| `--psv` | like `--csv`, separated by `\|`. Text with a `\|`, a `"` or a line break is quoted. For long text such as book pages |
| `--labels` | (JSON) names beside coded values: an enum field gets `<field>_label`, a flag field the names of its set bits, a condition `function` |
| `--display` | numbers as the Creation Kit shows them, where the catalog gives a field a display transform (a colour x255, a frequency as 1/x, a time /24...). Without it every value is as stored |
| `--out <file>` | write to a file (UTF-8) instead of the console |
| `--load-order <file>`, `--plugins a.esm,b.esp` | every copy of each form across a load order: see [[Conflicts and Winners|Conflicts-and-Winners]] |
| `--form-file <file>` | forms for `--load-order` from a file (`-` = stdin) |
| `--conflicts`, `--conflict-summary` | with a load order: only what differs |
| `--active-only`, `--all-plugins` | with a load order: active plugins only (default), or every plugin plugins.txt lists |
| `--patterns <file>` | use another pattern catalog |

## Output

JSON, one object per record:

| Key | Meaning |
|---|---|
| `form` | `Owner.esm:XXXXXX`: the owning plugin and the object ID ([[Concepts]]) |
| `type` | the record signature |
| `in` | the WRLD / CELL / DIAL it sits in (placed objects in their cell, cells in their worldspace, INFO in their topic); missing for top-level records |
| `deleted` | `true` when the record carries the deleted flag (it then has no fields) |
| `fields` | keyed by the paths you asked for; with every field, by subrecord signature |
| `plugin` | with several plugins (or `--request`): which plugin the row is from |

A subrecord that repeats gives a list of its occurrences; one that occurs once gives its value; an absent one or a
path that matches nothing gives `null`. FormIDs inside values look like `form`. CSV: `form,type,in` then your
fields (with several plugins a leading `plugin` column).

## Field paths

| Path | Gives |
|---|---|
| `EDID` | the whole value of that subrecord |
| `DATA.damage` | a named sub-field |
| `CTDA` | every condition (CTDA repeats: a list of its occurrences) |
| `CTDA[0]` | the first occurrence of a subrecord that repeats (the first condition; also `LVLO[0]`, `SNAM[1]`) |
| `CTDA[0].func_idx` | a sub-field of that occurrence |
| `CTDA.func_idx` | one sub-field of every occurrence |
| `SNAM.Faction` | a sub-field name applied to a repeating subrecord gives it for every occurrence: every faction |
| `KWDA[0]` | element 0 of a value that is itself a list (the first keyword). For such a subrecord (`KWDA`, `CNTO`) `[n]` indexes inside its value, in every occurrence: `CNTO[0]` is each entry's item |

Sub-field names are as `skqe fields` lists them (`SNAM.Faction`); another case finds the same field when there is no
exact match (`SNAM.faction` works too, and the output keeps the name you asked for). A path that matches nothing
gives `null`.

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:000F60 --fields EDID,CTDA[0].func_idx,CTDA[1]
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:01367B --fields EDID,SNAM.Faction,SNAM[1].Faction
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:012EB7 --fields KWDA[0],KWDA[1]
```

```json
[
{"form":"Skyrim.esm:000F60","type":"COBJ","fields":{"EDID":"TemperWeaponSkyforgeSteelSword","CTDA[0].func_idx":659,"CTDA[1]":{"type_flags":1,"unused_1":"000000","comp_value":1.0,"func_idx":448,"unused_2":"5400","param1":"Skyrim.esm:05218E","param2":0,"run_on":0,"reference":0,"param3":"none"}}}
]
[
{"form":"Skyrim.esm:01367B","type":"NPC_","fields":{"EDID":"Hern","SNAM.Faction":["Skyrim.esm:028170","Skyrim.esm:094393","Skyrim.esm:0C13BE","Skyrim.esm:051595","Skyrim.esm:029DB2"],"SNAM[1].Faction":"Skyrim.esm:094393"}}
]
[
{"form":"Skyrim.esm:012EB7","type":"WEAP","fields":{"KWDA[0]":"Skyrim.esm:01E718","KWDA[1]":"Skyrim.esm:01E711"}}
]
```

Brackets need no quoting in PowerShell or Git Bash.

## More examples

### Every weapon to a CSV file

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WEAP --fields EDID,FULL,DATA.damage --csv --out D:\skqe-work\weapons.csv
```

### A vanilla record your mod overrides

Name the form by its owner: `Skyrim.esm:0AF227` is a vanilla cell that the example mod overrides.

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form Skyrim.esm:0AF227 --fields EDID
```

```json
[
{"form":"Skyrim.esm:0AF227","type":"CELL","fields":{"EDID":"Mzulft04z"}}
]
```

A form the plugin doesn't hold is reported on stderr (`no such form in MyMod.esp: ...`) and the rest still comes out.

### Several plugins at once

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:0132AA,Skyrim.esm:01367B "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Dawnguard.esm" --form Dawnguard.esm:002B74 --fields EDID,PNAM
```

```json
[
{"plugin":"Skyrim.esm","form":"Skyrim.esm:0132AA","type":"NPC_","fields":{"EDID":"SybilleStentor","PNAM":["Skyrim.esm:0EC1B2","Skyrim.esm:0EAA77","Skyrim.esm:0E4D7C"]}},
{"plugin":"Skyrim.esm","form":"Skyrim.esm:01367B","type":"NPC_","fields":{"EDID":"Hern","PNAM":["Skyrim.esm:051508","Skyrim.esm:08555F","Skyrim.esm:0510B4","Skyrim.esm:051507"]}},
{"plugin":"Dawnguard.esm","form":"Dawnguard.esm:002B74","type":"ACHR","in":"Dawnguard.esm:000EB7","fields":{"EDID":"DLC1SeranaRef","PNAM":null}}
]
```

### A long list from a file

```powershell
skqe export --request D:\skqe-work\npcs.txt --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --fields EDID,PNAM --out D:\skqe-work\headparts.json
```

`npcs.txt` (plugin names are found in `--data`; a path is used as it is):

```text
[Skyrim.esm]
Skyrim.esm:0132AA, Skyrim.esm:01367B
# comments are fine; a list can span lines
[D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp]
MyMod.esp:000800 Skyrim.esm:0AF227
```

### A random sample, and the same sample again

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type NPC_ --limit 25 --random --fields EDID,PNAM
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type NPC_ --limit 25 --random --seed 42 --fields EDID,PNAM
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WEAP --limit 5
```

### Leveled list entries

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type LVLI --fields EDID,LVLO.reference,LVLO.level --limit 10
```

```json
[
{"form":"Skyrim.esm:000F53","type":"LVLI","fields":{"EDID":"SublistEnchArmorShield06Dragonscale05","LVLO.reference":["Skyrim.esm:0FDA17", ... ,"Skyrim.esm:0FDA0D"],"LVLO.level":[1,1, ... ,1]}},
...
]
```

`LVLO` and its `COED` come out as separate lists, not paired ([[Limits and Trust|Limits-and-Trust]]). One entry:
`--fields LVLO[0]`.

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type LVLI --fields EDID,LVLO[0] --limit 1
```

```json
[
{"form":"Skyrim.esm:000F53","type":"LVLI","fields":{"EDID":"SublistEnchArmorShield06Dragonscale05","LVLO[0]":{"level":1,"unused1":"0000","reference":"Skyrim.esm:0FDA17","count":1,"unused2":"0000"}}}
]
```

### Every faction of every NPC

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type NPC_ --fields EDID,SNAM.Faction --limit 10
```

### Names beside coded values: `--labels`

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type PACK --fields EDID,PKDT --labels --limit 5
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type COBJ --fields EDID,CTDA --labels --limit 5
```

```json
[
{"form":"Skyrim.esm:000F8D","type":"PACK","fields":{"EDID":"ThievesGuildSapphireSandboxMultiPackage0x0","PKDT":{"general_flags":0,"general_flags_label":[],"type":18,"type_label":"Package","interrupt_override":0,"interrupt_override_label":"None","preferred_speed":2,"preferred_speed_label":"Run", ...}}},
...
]
[
{"form":"Skyrim.esm:000F61","type":"COBJ","fields":{"EDID":"TemperWeaponSkyforgeSteelWarAxe","CTDA":[{"type_flags":33, ... ,"func_idx":659,"function":"EPTemperingItemIsEnchanted", ... ,"run_on":0,"run_on_label":"Subject", ...},{ ... ,"func_idx":448,"function":"HasPerk","param1":"Skyrim.esm:05218E", ...}]}},
...
]
```

### Numbers as the Creation Kit shows them: `--display`

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WTHR --fields EDID,DATA.wind_speed,DATA.sun_damage --limit 5
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WTHR --fields EDID,DATA.wind_speed,DATA.sun_damage --display --limit 5
```

```json
{"form":"Skyrim.esm:10FE7E","type":"WTHR","fields":{"EDID":"RiftenOvercastFog","DATA.wind_speed":25,"DATA.sun_damage":76}}
{"form":"Skyrim.esm:10FE7E","type":"WTHR","fields":{"EDID":"RiftenOvercastFog","DATA.wind_speed":0.0980392157,"DATA.sun_damage":0.298039216}}
```

(The second row of each answer; stored 25 and 76, shown /255.) `st_columns.disp_transform` in a plugin database
lists every field that has one ([[Plugin Database Schema|Plugin-Database-Schema]]).

### Book text: `--psv`

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type BOOK --fields EDID,FULL,DESC --psv --out D:\skqe-work\books.psv
```

```text
form|type|in|EDID|FULL|DESC
Skyrim.esm:10FD60|BOOK||SpellTomeConjureDremoraLord|Spell Tome: Conjure Dremora Lord|"<font face'$HandwrittenFont'><font size='40'><p align='center'>
Conjure Dremora Lord"
...
```

### Placed references and their positions

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --type REFR --fields NAME,DATA.pos_x,DATA.pos_y,DATA.pos_z --out D:\skqe-work\refs.json
```

```json
[
{"form":"MyMod.esp:00BA7B","type":"REFR","in":"Skyrim.esm:0AF227","fields":{"NAME":"MyMod.esp:009295","DATA.pos_x":452.599609375,"DATA.pos_y":-2153.865478515625,"DATA.pos_z":-52.06343078613281}},
...
]
```

### Two types at once

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WEAP,ARMO --fields EDID,FULL --csv --limit 20
```

`--limit` counts records of the plugin in file order, whatever their type.

## Exit codes

0 ok (also when some forms are missing: they are reported on stderr); 1 a plugin could not be opened (the others
still come out); 2 bad arguments or the pattern catalog could not be loaded.

## See also
- [[Conflicts and Winners|Conflicts-and-Winners]] — every copy across the load order
- [[skqe fields|skqe-fields]] — which paths exist
- [[Scripting with JSON|Scripting-with-JSON]] — read the output from PowerShell, jq, Python
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
