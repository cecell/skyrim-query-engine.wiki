# Quick Start

Ten minutes from zero: read a plugin's header, see a record type's fields, export some of them, look one form up
across your whole load order, build a database and ask it a question.

## What it does

Each step is one command. The examples use one author's setup (see [[Paths and Shells|Paths-and-Shells]]):

- Data folder: `D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data`
- plugins.txt: `$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt`
- a scratch folder for output: `D:\skqe-work`

Use your own: your Data folder is next to `SkyrimSE.exe`, your plugins.txt is usually
`$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt`. Output is trimmed (`...`).

## 1. The header of a plugin

```powershell
skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm"
```

```text
plugin: Skyrim.esm (localized)
version: 1.71
form version: 44
flags: 0x00000081 (ESM, Localized)
next object id: 0xFF000F93
header record count: 920181
overrides listed (ONAM): 0
INTV: 75461
INCC: 590
author: mcarofano
masters: 0
records: 869687
  AACT 69
  ACHR 10504
  ...
```

More: [[skqe info|skqe-info]].

## 2. Which fields a record type has

```powershell
skqe fields "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" WEAP
```

```text
WEAP: 2484 records
  BAMT  (in 2459)
  BIDS  (in 2428)
  CNAM  (in 2210)
  CRDT  (in 2484)
    CRDT.damage
    ...
  DATA  (in 2484)
    DATA.damage
    DATA.value
    DATA.weight
  ...
```

Every indented path is something you can pass to `--fields`. More: [[skqe fields|skqe-fields]].

## 3. Export chosen fields to a spreadsheet

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WEAP --fields EDID,FULL,DATA.damage,DATA.value --csv --out D:\skqe-work\weapons.csv
```

`weapons.csv` (open it in any spreadsheet program):

```text
form,type,in,EDID,FULL,DATA.damage,DATA.value
Skyrim.esm:017288,WEAP,,DA14DremoraGreatswordFire03,Steel Greatsword of Scorching,17,90
Skyrim.esm:017009,WEAP,,EnchDaedricGreatswordDremoraFire06,Daedric Greatsword of the Inferno,24,2500
...
```

## 4. One record, every field

```powershell
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:012EB7
```

```json
[
{"form":"Skyrim.esm:012EB7","type":"WEAP","fields":{"EDID":"IronSword","OBND":[-6,-11,-1,6,63,1],"FULL":"Iron Sword","MODL":"Weapons\\Iron\\LongSword.nif", ... ,"KWDA":["Skyrim.esm:01E718","Skyrim.esm:01E711","Skyrim.esm:08F958"], ... ,"DATA":{"value":25,"weight":9.0,"damage":7}, ...}}
]
```

`Skyrim.esm:012EB7` is a FormID written as *owner plugin : object ID*; [[Concepts]] explains why.
More: [[skqe export|skqe-export]].

## 5. The same form across your whole load order

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:012EB7 --conflict-summary
```

```json
[
{"form":"Skyrim.esm:012EB7","type":"WEAP","plugins":["Skyrim.esm","CommunityPatch.esp","TestPatch.esp"],"conflicts":["FULL","KSIZ","KWDA","DATA","DNAM","CRDT"]}
]
```

Three plugins hold a copy; the last one wins; these fields differ between them. More:
[[Conflicts and Winners|Conflicts-and-Winners]].

## 6. Build a database of the whole load order

```powershell
skqe build-db --out D:\skqe-work\lo.db --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt"
```

A few seconds in, an *early* database is ready (names, winners, search); the full one replaces it when done
(about two minutes for 2,700 plugins). More: [[skqe build-db|skqe-build-db]].

## 7. Ask it a question

```powershell
skqe db use D:\skqe-work\lo.db
skqe dbq "who wins IronSword"
```

```text
● the plugin that wins for "IronSword"
  1 rows
  ╭───────────────────┬──────┬───────────┬────────────────┬────────────┬──────────────╮
  │ form              │ type │ edid      │ winning_plugin │ load_order │ other_copies │
  ├───────────────────┼──────┼───────────┼────────────────┼────────────┼──────────────┤
  │ Skyrim.esm:012EB7 │ WEAP │ IronSword │ TestPatch.esp  │       2648 │            2 │
  ╰───────────────────┴──────┴───────────┴────────────────┴────────────┴──────────────╯
```

`skqe db use` remembers the database, so later questions need no `--db`. More: [[skqe dbq|skqe-dbq]] and the
[[dbq Question List|dbq-Questions]].

## Next steps

- **Everything else, by task:** [[I want to ...|I-Want-To]]
- Both databases in one step for your game: `skqe db build` ([[skqe db|skqe-db]])
- Find a file in Data and BSAs: [[skqe search|skqe-search]]
- Check your load order: [[Load Order Health|Load-Order-Health]]

## See also
- [[Concepts]] — FormIDs, field paths, winners
- [[Command Index|Command-Index]]
