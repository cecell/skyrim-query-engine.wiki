# Concepts

The few ideas every other page relies on: records and fields, field paths, FormIDs, the load order and its
winners, light plugins, localized strings, and how to read odd values.

## What it does

This page has no command of its own. It explains what skqe's output means.

## Plugins, records and fields

```text
plugin -> records grouped by type (WEAP, NPC_, CELL, ...)
       -> one record per form, keyed by FormID
       -> fields = subrecords (EDID, FULL, DATA, ...), each decoded into a value:
          text, number, list, or an object of named sub-fields
```

A **record type** is a 4-letter signature (`WEAP` weapon, `NPC_` actor, `CELL`, `REFR` placed object...). A
**field** is a subrecord, also named by a 4-letter signature (`EDID` the editor ID, `FULL` the name, `DATA`...).
[[skqe fields|skqe-fields]] lists the fields a type has in a plugin.

## Field paths

A field path is the subrecord's signature, then a dotted path inside its value. You pass paths to `--fields`
(skqe export, skqe diff) and `--field` (skqeedit).

| Path | Means |
|---|---|
| `EDID` | the whole value of that subrecord |
| `DATA.damage` | a named sub-field |
| `CTDA[0]` | the first occurrence of a subrecord that repeats (the first condition) |
| `CTDA[0].func_idx` | a sub-field of that occurrence |
| `SNAM.Faction` | a name applied to a list applies to every element: the faction of every `SNAM` |
| `KWDA[0]` | element 0 of a value that is itself a list (the first keyword) |

Sub-field names are as [[skqe fields|skqe-fields]] lists them; another case finds the same field when there is no
exact match.

A subrecord that repeats within a record (factions, leveled list entries, conditions, keywords) gives a list of its
occurrences; one that occurs once gives its value; one that is absent gives `null`. Subrecords that belong together
(`LVLO` + `COED`, `CTDA` + `CIS1`/`CIS2`, NPC tint layers) come out as separate lists in file order, not paired.

## FormIDs: `Owner.esm:XXXXXX`

skqe writes every FormID as **the plugin that owns the form, a colon, and its 6-digit object ID**:
`Skyrim.esm:012EB7` is IronSword. That is the same in every plugin, whichever plugin you read it from.

The raw 32-bit FormID stored in a file is never shown, because its first byte is an index into *that plugin's*
master list: `00012EB7` in Skyrim.esm and `01012EB7` in a plugin whose second master is Skyrim.esm can be the same
form, and `01000800` means a different master in every plugin. The help texts put it this way: the raw number's
first byte "means a different master in every plugin". A null FormID (`00000000`) comes out as `null`.

Reading Update.esm's copy of a Skyrim.esm weapon still gives `Skyrim.esm:...`:

```powershell
skqe export "C:\...\Skyrim Special Edition\Data\Update.esm" --form Skyrim.esm:0139B0 --fields EDID
```

```json
[
{"form":"Skyrim.esm:0139B0","type":"WEAP","fields":{"EDID":"EbonyMace"}}
]
```

Where a command takes a form you can give `Owner.esm:XXXXXX` (works in any plugin) or, in single-plugin commands,
the FormID as stored in that plugin (`00012EB7`).

The **object ID** is the low 24 bits (`012EB7`). In a **light plugin** (ESL) only the low 12 bits count
(`000800` to `000FFF`), as the game reads it.

## The load order

skqe works out the load order as the game does (and as `skqe build-db`, `skqe export --load-order`,
`skqeedit check --load-order` all share it):

1. the five base masters, always first, in this order: `Skyrim.esm`, `Update.esm`, `Dawnguard.esm`,
   `HearthFires.esm`, `Dragonborn.esm` (plugins.txt never lists them);
2. the Creation Club plugins listed in `Skyrim.ccc` (next to `SkyrimSE.exe`), in that file's order;
3. the active (`*`) lines of `plugins.txt`, in order;
4. and every ESM-flagged plugin (`.esm`, `.esl`, or a plugin with the ESM flag) before the others.

`--all-plugins` (where a command has it) adds plugins.txt's inactive lines too.

## Overrides and winners

A form is **owned** by one plugin and can be **overridden** by any plugin that has the owner as a master: the later
plugin holds its own copy of the record. The copy loaded **last** is the **winner**: the one the game uses.
[[Conflicts and Winners|Conflicts-and-Winners]] shows every copy with the winner marked.

## The plugin database's keys

In a database from [[skqe build-db|skqe-build-db]], every plugin gets a number (`plugin_no`) and every form a
`form_key`:

```text
form_key = owner plugin_no * 16777216 + object ID
owner    = form_key >> 24
object ID = form_key & 0xFFFFFF
```

It is computed from the bytes, and it is the same in every table whichever plugin a reference was read from, so
joins are plain integer joins. `plugin_no` is a stable id, not a position: after a `db sync` it no longer follows
load order (`plugins.load_order` does).

```powershell
sqlite3 C:\skqe-work\lo.db "SELECT form, form_key, form_key >> 24 AS owner_no, printf('%06X', form_key & 0xFFFFFF) AS object_id, recorded_in FROM forms_v WHERE edid = 'IronSword';"
```

```text
Skyrim.esm:012EB7|77495|0|012EB7|Skyrim.esm
Skyrim.esm:012EB7|77495|0|012EB7|CommunityPatch.esp
Skyrim.esm:012EB7|77495|0|012EB7|TestPatch.esp
```

(sqlite3 is any SQLite client; it is not part of skqe. See [[SQL Cookbook|SQL-Cookbook]].)

## Plugin flags: ESM, ESL, localized

```powershell
skqe info "C:\...\Skyrim Special Edition\Data\Update.esm" --json
```

```json
{"plugin":"Update.esm","version":1.71,"form_version":44,"flags":"0x00000081","flag_names":["ESM","Localized"],"localized":true,"loads_as_master":true,"loads_light":false,"next_object_id":"0xFF003289","header_record_count":21385,"overrides_listed":2486,"intv":404,"incc":91,"author":"bnesmith","description":"","masters":[{"index":0,"name":"Skyrim.esm","size":"0"}],"records":16487,"records_by_type":{"ACHR":44, ...}}
```

- **ESM** (`0x1`): loads with the masters. A `.esm` file loads as a master whatever its flag.
- **ESL** (`0x200`): a **light plugin**: it shares one load-order slot with other light plugins and may hold at most
  2,048 own records in the usual range 0x800-0xFFF (up to 4,095 from 0x001 with HEDR 1.71 and a master; see
  [[Renumber and ESL|skqeedit-Renumber-and-ESL]]). A `.esl` file loads light even without the flag.
- **Localized** (`0x80`): names and descriptions are not in the plugin but in string tables (`Strings\`).

## Localized strings

skqe reads a localized plugin's names and descriptions from its `Strings\` folder, its `.bsa`, or
`Skyrim - Interface.bsa`, so `FULL` comes out as `"Iron Sword"`. If the strings can't be found the value stays
`"[LSTRING:0xXXXXXXXX]"`. Each field reads only its own table (STRINGS, DLSTRINGS or ILSTRINGS), as the game does.
Strings are read in English (skqe build-db: `--language`).

## Reading odd values

| You see | It means |
|---|---|
| `"[LSTRING:0x00012345]"` | a localized string whose table wasn't found |
| `"#0A1B2C..."` | raw bytes in hex: the subrecord had no pattern, or its bytes did not fit it |
| `unknown1`, `unused` | fields whose meaning is not documented |
| `null` | the field (or the FormID) is absent |
| `"in": "Skyrim.esm:00003C"` | the WRLD / CELL / DIAL the record sits in |
| `"deleted": true` | the record carries the deleted flag and has no fields |

## See also
- [[Glossary]] — short definitions
- [[skqe export|skqe-export]] — field paths in use
- [[Limits and Trust|Limits-and-Trust]] — what the decoder can and can't promise
- More tasks: [[I want to ...|I-Want-To]]
