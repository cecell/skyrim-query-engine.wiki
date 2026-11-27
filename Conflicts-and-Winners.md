# Conflicts and Winners

Every copy of a form across your load order, which one wins, and which fields differ between the copies: from the
plugins directly (`skqe export --load-order`), in plain English (`skqe dbq`), or in SQL.

## At a glance

| Goal | Command | More |
|---|---|---|
| every copy of a form, winner marked | `skqe export --load-order "<plugins.txt>" --data "<Data folder>" --form F` | [below](#every-copy-of-a-form-and-the-winner) |
| only the fields that differ | `... --conflicts` | [below](#only-what-differs---conflicts) |
| just the names of those fields | `... --conflict-summary` | [below](#only-the-names---conflict-summary) |
| a whole record type | `... --type NPC_ --conflict-summary` | [below](#a-whole-record-type) |
| include inactive plugins | `... --all-plugins` | [below](#inactive-plugins-too) |
| an explicit plugin list | `skqe export --plugins a.esm,b.esp --data "<Data folder>" --form F` | [below](#an-explicit-plugin-list) |
| ask in plain English | `skqe dbq "who wins IronSword"` | [below](#in-plain-english-dbq) |
| in SQL | `forms_v`, `winning_*` | [below](#in-sql) |

The **winner** is the copy loaded last: the one the game uses. The load order is the game's: the five base masters,
then `Skyrim.ccc`'s Creation Club plugins, then plugins.txt's active plugins, ESM-flagged plugins first
([[Concepts#the-load-order|Concepts]]). Plugins are only opened, never written; masters missing from the list don't
matter.

**This is not xEdit's conflict status.** skqe compares every field as it reads (capitals and list order included)
and leaves out only fields named unknown or unused and the subrecords xEdit labels so. Record Flags is compared
(without Compressed); Data Size, Form Version and Version Control Info are not fields here. xEdit ignores a longer
list of fields, so it may call a copy "identical" where skqe lists a difference.

## Every copy of a form and the winner

```powershell
skqe export --load-order "<plugins.txt>" --data "<Data folder>" --form Skyrim.esm:013BB9 --fields EDID,PNAM
```

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:013BB9 --fields EDID,PNAM
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:012EB7
```

```json
[
{"plugin":"Skyrim.esm","load_order":0,"winner":false,"form":"Skyrim.esm:013BB9","type":"NPC_","fields":{"EDID":"AdrianneAvenicci","PNAM":["Skyrim.esm:0E4DA0","Skyrim.esm:0EAA71","Skyrim.esm:0EC1B2"]}},
{"plugin":"NPCOverhaul.esp","load_order":212,"winner":false,"form":"Skyrim.esm:013BB9","type":"NPC_","fields":{"EDID":"AdrianneAvenicci","PNAM":["Skyrim.esm:0E4DA0","Skyrim.esm:0EAA71","Skyrim.esm:0EC1B2"]}},
{"plugin":"NPCReplacerMod.esp","load_order":299,"winner":false,"form":"Skyrim.esm:013BB9","type":"NPC_","fields":{"EDID":"AdrianneAvenicci","PNAM":["NPCReplacerMod.esp:0002D2", ...]}},
{"plugin":"TestPatch.esp","load_order":2648,"winner":true,"form":"Skyrim.esm:013BB9","type":"NPC_","fields":{"EDID":"AdrianneAvenicci","PNAM":["Skyrim.esm:0E4DA0","Skyrim.esm:0EAA71","Skyrim.esm:0EC1B2"]}}
]
```

Rows are grouped by form, in load order. Each says `plugin`, `load_order` (its position) and `winner` (true on the
last copy). Forms must be written `Owner:ObjectID`. `--load-order` needs `--data` and one of `--form`,
`--form-file` or `--type`.

As CSV (`plugin,load_order,winner` lead):

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:012EB7 --fields EDID,DATA.damage --csv
```

```text
plugin,load_order,winner,form,type,in,EDID,DATA.damage
Skyrim.esm,0,false,Skyrim.esm:012EB7,WEAP,,IronSword,7
CommunityPatch.esp,80,false,Skyrim.esm:012EB7,WEAP,,IronSword,7
TestPatch.esp,2648,true,Skyrim.esm:012EB7,WEAP,,IronSword,99
```

## Only what differs: `--conflicts`

The master and every override, with only the fields whose value differs between any two copies, and those fields
on every copy (an ITM copy included; `null` where a copy lacks one). A form named with `--form` always answers, with
empty `fields` if nothing differs. `--fields` limits what is compared. JSON only.

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:013BB9 --conflicts
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:013BB9 --conflicts --fields ACBS,PNAM
```

```json
[
{"plugin":"Skyrim.esm","load_order":0,"winner":false,"form":"Skyrim.esm:013BB9","type":"NPC_","fields":{"VMAD":[5,2,1,[["WIDeadBodyCleanupScript", ...]],null],"SNAM":[{"Faction":"Skyrim.esm:0267EA","Rank":0}, ...], ...}},
{"plugin":"NPCOverhaul.esp","load_order":212,"winner":false,"form":"Skyrim.esm:013BB9","type":"NPC_","fields":{"VMAD":[5,2,1,[["WIDeadBodyCleanupScript", ...]],null],"SNAM":[{"Faction":"Skyrim.esm:0267EA","Rank":0},{"Faction":"Skyrim.esm:028172", ...}], ...}},
...
]
```

## Only the names: `--conflict-summary`

One row per form, no values: which plugins have a copy, and which fields differ (or `"no conflicts"`).

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:013BB9 --conflict-summary
```

```json
[
{"form":"Skyrim.esm:013BB9","type":"NPC_","plugins":["Skyrim.esm","NPCOverhaul.esp","NPCReplacerMod.esp","TestPatch.esp"],"conflicts":["VMAD","SNAM","COCT","CNTO","PKID","PNAM","FTST","TINI","TINC","TINV","TIAS","SPOR","ECOR"]}
]
```

## A whole record type

A `--type` sweep leaves out forms with no difference. It reads every plugin that holds records of that type.

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --type NPC_ --conflict-summary --out D:\skqe-work\npc_conflicts.json
```

## Many forms from a file

`forms.txt`: forms separated by commas, spaces or lines (`-` reads standard input; see
[[Paths and Shells|Paths-and-Shells#standard-input]]).

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form-file D:\skqe-work\forms.txt --conflict-summary
```

## Inactive plugins too

`--all-plugins` takes every plugin plugins.txt lists, active or not, in its order, if its file is in Data. Rows
also say `active`. `winner` stays the game's winner: the last *active* copy. `--active-only` is the default.

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:012EB7 --all-plugins
```

```json
[
{"plugin":"Skyrim.esm","load_order":0,"winner":false,"active":true,"form":"Skyrim.esm:012EB7", ...},
{"plugin":"CommunityPatch.esp","load_order":80,"winner":false,"active":true, ...},
{"plugin":"TestPatch.esp","load_order":4551,"winner":true,"active":true, ...},
{"plugin":"Bashed Patch, 0.esp","load_order":4852,"winner":false,"active":false, ...}
]
```

## An explicit plugin list

`--plugins` instead of plugins.txt: the order given, ESM-flagged plugins first.

```powershell
skqe export --plugins Skyrim.esm,Update.esm,MyMod.esp --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:012EB7
```

## In plain English (dbq)

With a plugin database ([[skqe build-db|skqe-build-db]], remembered with `skqe db use`):

```powershell
skqe dbq "who wins IronSword"
skqe dbq "who overrides IronSword"
skqe dbq "conflicts of IronSword"
skqe dbq "do MyMod.esp and MyPatch.esp conflict"
skqe dbq "what does MyMod.esp override"
skqe dbq "do Update.esm and Dawnguard.esm conflict"
```

```text
● every plugin that has a copy of "IronSword"
  3 rows
  ╭────────────┬────────────────────┬────────┬──────────┬───────────┬─────────╮
  │ load_order │ plugin             │ winner │ kind     │ edid      │ deleted │
  ├────────────┼────────────────────┼────────┼──────────┼───────────┼─────────┤
  │          0 │ Skyrim.esm         │        │ original │ IronSword │         │
  │         80 │ CommunityPatch.esp │        │ override │ IronSword │         │
  │       2648 │ TestPatch.esp      │ Yes    │ override │ IronSword │         │
  ╰────────────┴────────────────────┴────────┴──────────┴───────────┴─────────╯
```

```text
● fields that differ between the copies of "IronSword"
  8 rows
  ╭──────────────────────────────────┬────────────┬────────────────────┬────────────────────────────────────────╮
  │ field                            │ Skyrim.esm │ CommunityPatch.esp │ TestPatch.esp (wins)                   │
  ├──────────────────────────────────┼────────────┼────────────────────┼────────────────────────────────────────┤
  │ CRDT.pct_mult                    │ 0          │ 1                  │ 0                                      │
  │ DATA.damage                      │ 7          │ 7                  │ 99                                     │
  │ DNAM.rumble_left_motor_strength  │ 0          │ 0.5                │ 0                                      │
  │ DNAM.rumble_right_motor_strength │ 0          │ 1                  │ 0                                      │
  │ DNAM.rumble_duration             │ 0          │ 0.33               │ 0                                      │
  │ FULL                             │ Iron Sword │ Iron Sword         │ Iron Sword, Sharpened                  │
  │ KSIZ                             │ 3          │ 3                  │ 4                                      │
  │ KWDA[3]                          │            │                    │ KWDA[]=Skyrim.esm:06BBE8 ArmorClothing │
  ╰──────────────────────────────────┴────────────┴────────────────────┴────────────────────────────────────────╯
```

dbq's "conflicts of" lists sub-fields; like `export --conflicts` it leaves out fields named unknown or unused. With
two plugins that share no record, "do A and B conflict" says so: `The two plugins share no records, so they can't
conflict.` More questions:
[[dbq Question List|dbq-Questions]].

## In SQL

In the plugin database every copy is a row of `forms_v`, with `is_winner`; `winning_forms` and the per-type
`winning_<type>` views hold the winners only ([[Plugin Database Schema|Plugin-Database-Schema]]).

```sql
SELECT recorded_in, is_winner FROM forms_v WHERE edid = 'IronSword';
```

```text
Skyrim.esm|0
CommunityPatch.esp|0
TestPatch.esp|1
```

## See also
- [[skqe export|skqe-export]] — all export options
- [[skqe diff|skqe-diff]] — copies of the *same* plugin (two versions)
- [[Load Order Health|Load-Order-Health]] — ITMs, missing masters, broken references
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
