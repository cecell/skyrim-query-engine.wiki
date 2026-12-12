# skqe-w Ops Reference

Every op skqe-w has, with its JSON form (for `skqe-w apply --ops`) and its flag form (`skqe-w <op> ...`),
the value kinds `set` takes, and the common error codes. `skqe-w ops` prints the full rules of each op.

## What it does

An op is a JSON object with `"op"` and its keys. `skqe-w apply <plugin> --ops ops.json` runs a list of them; the
flag form runs one: each `--key value` becomes `"key": value` (values parse as JSON, else text; `--text` forces text).

```powershell
skqe-w ops
```

Every op has both forms, the script (`vmad-*`) and condition ops included; a nested value (a condition, a property
value) goes in as JSON text after its flag.

`F` is a form, `Owner.esm:XXXXXX` (or a stored FormID as eight hex digits).

## Quick examples (flag form)

All with `--dry-run`: drop it and add `--out <file>` to write.

```powershell
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value 9 --dry-run
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA --value '{"value":3000,"weight":8.5}' --dry-run
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field KWDA[0] --value Skyrim.esm:01E718 --dry-run
skqe-w add-sub "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --sig FULL --value "New name" --dry-run
skqe-w remove-sub "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --sig FULL --dry-run
skqe-w add-record "C:\...\Skyrim Special Edition\Data\MyMod.esp" --type WEAP --edid MySword --dry-run
skqe-w set-flags "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --set 0x20000 --dry-run
skqe-w set-form-version "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --version 43 --dry-run
skqe-w refresh-header "C:\...\Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqe-w localize "C:\...\Skyrim Special Edition\Data\MyMod.esp" --language english --dry-run
skqe-w add-item "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --sig KWDA --item Skyrim.esm:0A8668 --data "C:\...\Skyrim Special Edition\Data" --dry-run
skqe-w convert-text-utf8 "C:\...\Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqe-w regenerate "C:\...\Skyrim Special Edition\Data\MyMod.esp" --what cell-fields --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000800","what":"set","field":"DATA.value","before":"2750","after":"3000"},{"form":"MyMod.esp:000800","what":"set","field":"DATA.weight", ...}]}], ...}
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"newForm":"MyMod.esp:08EEB4","changes":[{"form":"MyMod.esp:08EEB4","what":"add-record","field":"WEAP"}],"warnings":["WEAP: the Creation Kit always writes these and th..."]}], ...}
```

(JSON values as PowerShell 7 and Git Bash take them; in Command Prompt and Windows PowerShell 5.1 the quotes
need escaping: [[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqe-w]].)

Refusals you will meet, and what they say:

```powershell
skqe-w rebuild-onam "C:\...\Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqe-w delocalize "C:\...\Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqe-w upgrade-le "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```text
"code":"bad_op","message":"MyMod.esp has no ONAM and is not a master (no ESM flag, not .esm or .esl): the game reads ONAM only from master files, so there is nothing to rebuild"
"code":"not_localized","message":"MyMod.esp is not localized"
"code":"not_le","message":"HEDR version 1.70: upgrade-le converts Skyrim LE plugins (HEDR 0.94) only"
```

## Scripts and conditions

Script and condition ops take their nested values as JSON text after the flag (`--condition '{...}'`,
`--value` of an Object property as `Owner.esm:XXXXXX`):

```powershell
skqe-w vmad-add-script "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --script MyWeaponScript --dry-run
skqe-w vmad-add-property "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --script AetherialWeapon --property Bonus --type Int --value 5 --dry-run
skqe-w add-condition "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000803 --condition '{"type_flags":0,"comp_value":1,"func_idx":448,"param1":"Skyrim.esm:0CB40D"}' --data "C:\...\Skyrim Special Edition\Data" --dry-run
skqe-w move-condition "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000803 --condition 1 --to 0 --dry-run
```

```powershell
skqe-w add-condition "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000803 --condition '{"type_flags":0,"comp_value":1,"func_idx":448,"param1":"Skyrim.esm:0CB40D"}' --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\MyMod.esp
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000803","what":"add-condition","field":"the record's conditions [2]","after":"\"000000000000803FC00100000DB40C00000000000000000000000000FFFFFFFF\""}]}], ...}
```

(Each line is a separate dry run: the property goes onto `AetherialWeapon`, a script the weapon already has.
`MyMod.esp:000803` is a constructible object with two conditions; function 448 is HasPerk, `Skyrim.esm:0CB40D`
the SteelSmithing perk. In Command Prompt and Windows PowerShell 5.1 the JSON needs escaping:
[[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqe-w]].)

The same ops from a file:

`ops_scripts.json`:

```json
[
  {"op":"vmad-add-script","form":"MyMod.esp:000800","script":"MyWeaponScript"},
  {"op":"vmad-add-property","form":"MyMod.esp:000800","script":"MyWeaponScript","property":"Bonus","type":"Int","value":5},
  {"op":"vmad-set-property","form":"MyMod.esp:000800","script":"MyWeaponScript","property":"Bonus","value":7}
]
```

`ops_conditions.json` (`MyMod.esp:000803` is a constructible object with two conditions; function 448 is HasPerk,
`Skyrim.esm:0CB40D` the SteelSmithing perk):

```json
[
  {"op":"add-condition","form":"MyMod.esp:000803","condition":{"type_flags":0,"comp_value":1,"func_idx":448,"param1":"Skyrim.esm:0CB40D"}},
  {"op":"move-condition","form":"MyMod.esp:000803","condition":2,"to":0}
]
```

```powershell
skqe-w apply "C:\...\Skyrim Special Edition\Data\MyMod.esp" --ops C:\skqe-work\ops_scripts.json --dry-run
skqe-w apply "C:\...\Skyrim Special Edition\Data\MyMod.esp" --ops C:\skqe-work\ops_conditions.json --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000803","what":"add-condition","field":"the record's conditions [2]","after":"\"000000000000803FC00100000DB40C00000000000000000000000000FFFFFFFF\""}]},{"ok":true,"changes":[{"form":"MyMod.esp:000803","what":"move-condition","field":"the list of CTDA[2]","before":"2","after":"0"}]}],"ok":true,"ms":912}
```

### The byte order of Object values: `vmad-set-object-format`

An Object value in a script's VMAD is stored in one of two byte orders: format 1 is FormID, alias, unused; format 2 is
unused, alias, FormID. `vmad-set-object-format --format 1|2` sets the order for every Object value of the record and
rewrites the scripts' Object values, `Object[]` elements and the alias entries' objects to it; every value keeps its
FormID and alias. With `--alias ID` it sets that QUST alias entry's own format and its scripts' values instead.

```powershell
skqe-w vmad-set-object-format "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --format 1 --dry-run
skqe-w vmad-set-object-format "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --format 2 --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000800","what":"vmad-set-object-format","field":"VMAD object format","before":"\"0500020001000F00...\"","after":"\"0500010001000F00...\""}]}], ...}
```

(The record is at format 2: the second command answers `"what":"unchanged"`.)

## Every op

| Op | JSON keys (required first) | What it does | Page |
|---|---|---|---|
| `set` | `form` or `type`, `field`, `value` or `raw` (`language`, `string_id`) | one value, several of one subrecord (`"value":{...}`), a whole subrecord's bytes; `type`: every record of that type | here |
| `add-sub` | `form`, `sig`, `value` or `raw` (`after`, `before`, `occurrence`) | a new subrecord, placed where the Creation Kit writes it | here |
| `remove-sub` | `form`, `sig` (`occurrence`) | a subrecord, with its followers; list counts follow | here |
| `move-sub` | `form`, `sig`, `occurrence`, `to` | reorder subrecords of one signature | here |
| `add-item` / `remove-item` | `form`, `sig`, `item` (`occurrence`) | a FormID in or out of a list held in one subrecord (KWDA...); its count follows | here |
| `add-record` | `type` (`edid`, `subs`, `parent`, `flags`, `objectId`, `grid`, `persistentCell`) | a new record at the next free object ID | here |
| `copy-as-override` | `from`, `form` (`replace`, `language`) | another plugin's record as an override, with its parents | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `copy-as-new` | `from`, `form` (`edid`, `objectId`) | another plugin's record as a new form | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `duplicate` | `form` (`edid`, `objectId`) | a copy of a record of this plugin | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `change-formid` | `form`, `objectId` (`force`) | one own record to a new object ID; writes a map document | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `delete-record` | `form` (`withChildren`, `force`) | an own form goes; an override stays, marked deleted | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `remove-override` | `form` (`withChildren`) | the record leaves the plugin; the master's shows through | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `move-record` | `form`, `before` / `after` / `to` | a record's place within its group | here |
| `set-flags` | `form`, `set` / `clear` | record header flags (`"0x400"`); Persistent regroups a placed reference | here |
| `set-form-version` | `form`, `version` | the record header's form version only (for tests) | here |
| `move-ref` | `form`, `cell` and/or `position` (`world`) | a placed reference to another cell | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `add-master` | `name` (`data`, `at`, `fileSize`) | a master, placed by the load order rules | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `remove-master` | `name` (`redirect`, `data`, `force`) | a master leaves (or is redirected to another) | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `clean-masters` | (`keep`, `force`, `winners`, `winners_among_masters`) | every master the plugin doesn't need | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `sort-masters` | (`data`) | masters into load order | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `set-header` | any of `author`, `description`, `version`, `esm`, `esl`, `nextObjectId` | the TES4 header | [[Masters and Records|skqe-w-Masters-and-Records]] |
| `refresh-header` | (`count`, `next`, `onam`) | record count, next object ID, ONAM recomputed | here |
| `rebuild-onam` | | ONAM made again from the records (masters only) | here |
| `regenerate` | `what` (`world-bounds`, `cell-fields`, `info-chain`, `location-lists`, `all`) (`keep_rnam_ofst`, `data`) | data the Creation Kit rewrites on every save | here |
| `regenerate-locations` | (`form`) | the location lists, as `regenerate location-lists` | here |
| `localize` / `delocalize` | (`language`, `ids`, `force`) | text into / out of string tables | here |
| `convert-text-utf8` | (`language`, `codepage`, `codepages`) | text that is not UTF-8 rewritten as UTF-8 | here |
| `upgrade-le` | (`ck_drops`, `keep_order`, `data`) | a Skyrim LE plugin converted to SE form 44 | here |
| `undelete-refs` | (`data`) | deleted placed references restored, disabled | [[Cleaning|skqe-w-Cleaning]] |
| `clean-itm` | (`data`) | ITM records removed | [[Cleaning|skqe-w-Cleaning]] |
| `clean` | (`data`) | undelete-refs, then clean-itm | [[Cleaning|skqe-w-Cleaning]] |
| `apply-map` | `map` (`target`, `target_file`, `force-identity`, `force-possible`) | a FormID map applied | [[Renumber and ESL|skqe-w-Renumber-and-ESL]] |
| `compact-light` | (`reserve`, `esl`, `force`) | own records into the light range | [[Renumber and ESL|skqe-w-Renumber-and-ESL]] |
| `renumber` | `start` (`reserve`, `force`) | own records from a start ID | [[Renumber and ESL|skqe-w-Renumber-and-ESL]] |
| `add-condition` | `form`, `condition` (`raw`, `cis1`, `cis2`, `list`, `index`) | one condition (CTDA) and its CIS1 / CIS2 | here |
| `move-condition` | `form`, `condition`, `to` | a condition within its list | here |
| `vmad-add-script`, `vmad-set-script`, `vmad-remove-script`, `vmad-move-script` | `form`, `script` (`name`, `flags`, `at`, `to`, `alias`) | scripts on a record | here |
| `vmad-add-property`, `vmad-set-property`, `vmad-remove-property`, `vmad-move-property` | `form`, `script`, `property` (`type`, `value`, `status`, `name`, `at`, `to`) | script properties | here |
| `vmad-array-add`, `vmad-array-remove`, `vmad-array-set`, `vmad-array-move` | `form`, `script`, `property`, `value` / `index` (`at`, `to`) | array property items | here |
| `vmad-add-fragment`, `vmad-remove-fragment`, `vmad-set-fragment-file` | `form` (`fragment`, `file`, `script`, `event`, `phase`, `index`, `stage`, `log`, `dropEmpty`) | script fragments of INFO, PACK, SCEN, PERK, QUST | here |
| `vmad-add-alias`, `vmad-remove-alias` | `form`, `alias` | a quest alias's script entry | here |
| `vmad-set-object-format` | `form`, `format` (1 or 2; `alias`) | the byte order of every Object value in the VMAD | [above](#the-byte-order-of-object-values-vmad-set-object-format) |
| `restore` | `actions` | what `skqe-w log --rollback-plan` writes: [below](#restore) | [[skqe-w log|skqe-w-Log]] |
| `move-vertex`, `move-edge`, `snap-edge-to-cell-border` | `form`, ... | navmesh geometry | [[Navmesh|skqe-w-Navmesh]] |
| `finalize-navmesh` | `cell` (...) | what the Creation Kit's Finalize Cell does | [[Navmesh|skqe-w-Navmesh]] |
| `drop-navmesh`, `undelete-navmesh`, `delete-navmesh` | `navmesh` (...) | a navmesh dropped, restored or removed | [[Navmesh|skqe-w-Navmesh]] |
| `repair-nvpp` | (`navmesh`) | the road path list mended | [[Navmesh|skqe-w-Navmesh]] |
| `add-triangles`, `remove-triangles`, `flip-triangle`, `set-navmesh-geometry`, `add-navmesh`, `trim-navi`, `remove-navi` | ... | primitive navmesh ops | [[Navmesh|skqe-w-Navmesh]] |

The flag form of a list or object key is JSON: `--reserve '["000800"]'`, `--keep '["Skyrim.esm"]'` (in Command Prompt
and Windows PowerShell 5.1 escape the quotes: [[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqe-w]]).

## Value kinds

`set` (and `add-sub` / `add-record` with `value`) reads every value by its kind, the same way for every field of that
kind. `skqe-w describe` tells you a field's kind, range and options ([[Inspect a record|skqe-w-Inspect]]).

| Kind | Takes | Refused (`bad_value`) |
|---|---|---|
| `enum` | a label in any case (`"Concentration"`), or the number (`2`) | an unknown label (the message lists every option), a label several values share (give the number), a number past the field's width |
| `flags` | `{"add":[..],"remove":[..]}`, or a list that replaces the named bits, or the whole number; items are names in any case, bit numbers (0 = lowest) or `"0x.."` masks | an unknown name (the message lists the names), a name several bits share, a bit past the width |
| `int` | a number (`9`, `"9"`, `"0x1F"`; `"010"` is ten, never octal); also `{"add","remove"}` with bits | out of range (the message states it), `true` / `false` |
| `float` | a number, or text parsed exactly (`"1.5"`); `"Default"` where the field has one | NaN, infinity, out of the type's range |
| `bool` | `true` / `false`, `"true"` / `"false"`, `1` / `0` | another number (only with `force`) |
| `formid` | `Owner.esm:XXXXXX`; `""` or `0` for none | a form of the wrong record type (`wrong_type`), an owner that is no master |
| `string` / `lstring` | text (UTF-8); a localized plugin's text field takes text or a string ID | |
| any | `"raw:<hex>"` for one value's exact bytes; `"raw":"<hex>"` in the op for a whole subrecord | |

Asking for the value a field already holds changes nothing (`"what":"unchanged"`).

## Rules worth knowing

- **EDID**: printable ASCII, unique in the plugin (`duplicate_edid`); `""` removes it.
- **Counts follow lists**: `KSIZ` follows `KWDA`, `COCT` follows `CNTO`...; a count itself is read-only
  (`linked_subrecord`).
- **Layout**: a change that would give later data another layout (a union's key, a size) is refused
  (`layout_dependency`); `force` accepts it.
- **Cycles**: a leveled list that reaches itself, an NPC template loop, a world / location / perk parent loop is
  refused (`cycle`, the cycle named); `force` writes it with a warning.
- **Leveled lists** stay sorted by level (`order_semantic`); an entry added to a list that is not sorted goes to the
  end, and the op says so.
- **Counted lists never outgrow their count** ([below](#counted-lists-and-their-counts)): `count_overflow`, forced or
  not.
- **Enumerations** take the values they list: another number is refused (`bad_value`, the allowed values named; `force`
  writes it with a warning), in `set` and in `add-sub` with a value.
- **Fields the Creation Kit reads but never writes** (INFO QSTI, NPC_ ENAM / HEAD, RACE INAM / JNAM / XNAM) are
  refused (`load_only`).
- **Placed references**: moving an exterior reference 2 or more cells asks `cell_crossing`; a position with no land
  asks `unknown_area` ([[skqe-w Overview|skqe-w-Overview#refusals-force-and-questions]]).
- **Localized text** goes into the plugin's string tables, written beside the output in its `Strings` folder.
- **Text encoding** follows xEdit: translatable text (`FULL`, `DESC` and the other lstring fields, the header's author and
  description, QUST `FLTR`) and VMAD String values are UTF-8; every other text (file paths such as `MODL` / `ICON`,
  editor IDs, VMAD script, fragment-file and property names, `MODS` / `DMDS` 3D names, `CIS1` / `CIS2`) is Windows-1252,
  and a character with no code there is refused (`bad_value`: "has no Windows-1252 code"). Text that is not UTF-8 (an
  ops file saved as ANSI) or holds a NUL is refused. Text a field already holds keeps its bytes; a copy keeps its
  source's.
- **Raw bytes have the size of the value:** a value of a set size (a number, flags, a byte run of a set length) takes
  exactly that many bytes: `raw:` of another length is refused (`bad_value`, or `force`), also as the last value of a
  subrecord. A byte run that runs to the end of its subrecord still takes any length.
- **Text in a fixed-length slot** (STAT `MNAM`: four LOD paths of 260 bytes each) is written into its slot followed by
  zeros; text longer than the slot is refused (`bad_value`).
- **Readback:** a value whose bytes would then read through another kind of value at the same place (a union that picks
  its arm from the bytes: PACK `PNAM` holding `0x55555555` reads as the text "UUUU") is refused (`readback`); `raw:` or
  `force` write it.
- **Float kinds:** a colour channel stored as a float takes 0 to 255 (256, -1 and 1000 are refused, the range stated);
  radians shown as degrees take -360 to 360 as given, rounded once from the exact double; `-0.0` over `0.0` is a write.
- **add-record:** a subrecord the type holds at several places (PACK `ANAM`) in `subs` goes in the order the list gives;
  `after` / `before` still place it.
- **Warnings** are given once per result.

Refusals as the tool words them:

```powershell
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value raw:0A0B0C --dry-run
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field MODL --value 'weapons\武器.nif' --dry-run
```

```text
"code":"bad_value","message":"DATA.damage is 2 bytes; the value gives 3; use raw on the whole subrecord, or force"
"code":"bad_value","message":"MODL: a character (U+6B66) has no Windows-1252 code: this text is read in the system code page, not as UTF-8"
```

(`FULL`, a translatable field, takes the same character as UTF-8.)

## Counted lists and their counts

No op (`add-sub`, `add-item`, `set` raw, `add-record`, a copy, ...) leaves a list longer than the count that holds its
length can say, forced or not: a leveled list's `LVLO` past 255 under the one-byte `LLCT` (counted as the slots the
game's loader makes: an unsorted list can need more slots than it has entries), `IDLA` under `IDLC`, `DSTD` under
`DEST.count`, `XLRM` under `XRMR`, an MGEF's `ESCE` over 32,767. The refusal is `count_overflow`, naming the record, the
list, the count, its width and the length.

- A list that is already over its limit may only shrink. An edit that does not lengthen it carries it; a removal that
  leaves it over works and warns. A forced change or removal of its count is refused at the save.
- Every op that leaves a record holding such a list warns once for that record: the form, the list, its length, the
  limit and what the game does (for a leveled list the count byte wraps and entries are lost; the Creation Kit keeps
  only the last ones). A shrink that reaches the limit does not warn.
- `apply` warns once per record for the whole run (the last op's warning), and lists the over-long lists of records it
  did not change under `plugin_warnings` in its result, beside `results` (and on stderr).
- [[check|skqe-w-check]] reports a plugin that already has one (`R-SHARED-002`).

**Encounter zones.** An op that writes a max level on an `ECZN` below form version 39 (where the game reads it as 0)
raises that record's form version to 44, or 43 in an HEDR 0.94 plugin, with a warning; the journal has the header
change as a ripple. Nothing else changes.

## What every `set` checks

- Bytes outside the value are unchanged, every other subrecord decodes as before, and the value reads back. A failure
  refuses the edit.
- **FormIDs are checked.** A `set` or `add-sub` FormID must name a record that exists (this plugin's, or a master's,
  read from `--data`; without `--data` it is a warning), of the kind the field holds where that is known (`ETYP` takes
  `EQUP`).
- **Fields the Creation Kit reads but never writes** (`INFO.QSTI`, `NPC_` `ENAM` / `HEAD`, `RACE` `INAM` / `JNAM` /
  `XNAM`): `add-sub` and `add-record` refuse them (`load_only`). `force` adds one with a warning.
- **Refused rather than guessed:** a change of a value that later data depends on (a union's key, a count) and that
  gives that data another layout; a field whose catalog layout is an open question (`data/catalog_open.csv`); object
  IDs that a light plugin, or a `HEDR` below 1.71, cannot hold. `force` accepts the ones that can be accepted.
  `"raw":"<hex>"` replaces a whole subrecord with no catalog involved.
- **One layout per write.** Some fields have two layouts by form version under the same names (a perk's quest stage is
  one byte below form version 43 and two from 43 on; an effect's magnitude is a whole number below 22 and a float from
  22 on). Reading, either serves. Writing (`set` by name, `add-sub` with values, every op that encodes a named value),
  an existing record takes the layout its own form version selects, and a new record is form version 44 and takes that
  layout. A value the layout cannot hold is refused, never written in the other layout's bytes. Only
  `set-form-version` changes the version, and with it the layout later writes use (the bytes stay as they are).
- **A damaged header refuses every op** (`bad_header`, `force` or not): `HEDR` missing, twice, not first or not 12
  bytes; a `MAST` empty, without its NUL, listed twice (case does not count), naming the plugin itself, or without an
  8-byte `DATA` after it; a `DATA` not after a `MAST`; two `CNAM` or `SNAM`, or one without its NUL. `upgrade-le` still
  repairs what the Creation Kit's conversion repairs in a 2011-game header (a missing or odd master `DATA`, a second
  `DATA`, `CNAM` / `SNAM` without NUL). [[check|skqe-w-check]] reports it as `HEADER_DAMAGED`.

## Several values at once, flag bits, every record of a type

**Several values of one field.** A `set` with an object value, or a list by position, is one set per value, each with
every check. One failure refuses the whole op, and it is one undo step:

```json
{"op":"set","field":"QNAM","value":{"Red":198,"Green":176,"Blue":168}}
{"op":"set","field":"OBND","value":[-1,-2,-3,1,2,3]}
```

`add-sub` takes the same object for a structured subrecord. It writes the smallest layout that has every named value
(`BODT` is 8 bytes without `armor_type` and 12 with it); the rest stays zero and a warning names it. With no value at
all it writes the smallest layout, all zero (a text field: the empty text, one NUL, as the Creation Kit writes it). One
component of a colour is `CNAM[2]`. Enum names are taken in any case; an unknown name lists the names.

**Flag bits by name.** `{"add":[..],"remove":[..]}` on an integer value sets and clears bits given by name (where the
data dictionary links the field to a flag list: in any case, spelled as the dictionary labels them), by bit number
(0 = lowest) or as a `"0x.."` mask. A field with no flag list takes numbers and masks only. Every other bit, named or
not, stays. An unknown name is `bad_value` and lists the names. Removing a bit that is already clear changes nothing.

**Every record of a type.** `set` with `"type"` in place of `"form"` (flag form `--type`) makes the same set on every
record of that type in the plugin, overrides of a master's forms included. The result lists only the records whose
value changed, with counts. Clearing "Is CharGen Face Preset" (bit 2 of `NPC_` `ACBS.flags`) on every NPC of a plugin:

```powershell
skqe-w set X.esp --type NPC_ --field ACBS.flags --value '{"remove":["Is CharGen Face Preset"]}' --out Y.esp
```

## Where new subrecords go

New subrecords go where the Creation Kit writes them (`data/field_order.csv`, taken from the Creation Kit's machine
code). A new list item goes after the last one of its run. Nothing already there moves.

- **Counts and followers come along:** `KSIZ`, `COCT`, `SPCT`, `LLCT`, `PRKZ`, `IDLC`, an MGEF's `ESCE` (in
  `DATA.counter_effect_count`), `CNTO` + `COED`, `CTDA` + `CIS1`, an effect's `EFIT` and conditions, a furniture
  marker's parts, a faction rank, a quest stage, log entry, objective or alias, a dialogue response, a perk entry, a
  scene's phases, actions and actors, a package's data inputs, procedure branches and event blocks, a race's body and
  head parts, tints, tint presets and morphs, and more. A count that would overflow is refused.
- **Marker pairs.** A scene's phases and actions are marker pairs (`HNAM` .. `HNAM`, `ANAM` .. `ANAM`): the closing
  marker is no item of its own.
- **A field written at several places** (a package's `PDTO` / `CNAM`, a quest's conditions) is placed by the copy
  each existing field is, read in file order.
- **A field of a group** goes into its group at its rank (`NAM1` of an INFO response before `NAM2`, `MODT` before
  `MODS`).
- **A placed reference's members** (map marker, patrol data, room marker, water currents) stay with their leader: the
  game reads them by place. A cell's `FULL` is its name, after `EDID`.
- **A follower** (`CIS1`, `COED`, an effect's `CTDA`) goes into the last item of its leader. `"after":"<leader>","occurrence":n`
  names another.
- **A leveled list's `COED` names its entry.** Give `"entry":"<its item's FormID>"` (the `LVLO` that references it;
  refused `ambiguous_position` when several do), or `after` / `occurrence`. Without either (or with `after` / `before`
  but no `occurrence`) it is refused when the list has more than one entry. `entry` anywhere else (another signature, a
  container's `COED`), or together with `after` / `before` / `occurrence`, is refused (`bad_op`).
- **A member an item holds once** (an effect's `EFIT`, a tint layer's `TINC`, an `LVLO`'s `COED`, ...) is not added to
  an item that has it (`duplicate_member`, with or without `after`). `force` writes it, with a warning.
- **A new item's first subrecord** (a new alias `ALST` / `ALLS`) goes after the last item's end marker, never inside an
  item. It is written alone, with a warning that its end marker (`ALED`) is still to come: add the item's fields, then
  the end marker with `after` naming its last field.
- **`remove-sub` of a group's first subrecord** takes the group, by the same table. A follower alone can still be
  removed.

## `move-sub`

`move-sub` moves the n-th item of a run of repeated subrecords (with its followers, or its whole item) to another
place in the same run.

- Lists the game reads as a set move freely: inventory `CNTO`, `SPLO`, `XLKR`, an NPC's factions, perks and head
  parts, `ARMA` models, `LTEX` grass.
- Leveled `LVLO` entries move within their level. Every Bethesda leveled list is sorted by level; moving across levels
  needs `force`. `add-sub` puts a new `LVLO` after the entries of its level, and an `after` / `before`, or a `set` of a
  level, that would unsort the list is refused the same way.
- For any other list the order may mean something the catalog cannot tell, so it needs `force` (`order_semantic`).
- Quest log entries, scene phases and package data inputs are never moved (other data names them by their place).
  Conditions move with `move-condition`.

## No edit makes a cycle

An edit that would make a cycle is refused (`cycle`; `force` writes it with a warning that names it): an entry that
leads a leveled list back to itself (`set` or `add-sub` of an `LVLO`, `add-record`, `duplicate`, `copy-as-new` and
`copy-as-override` of a list), an `NPC_` template (`TPLT`) that returns to the actor, a world's `PNAM` use-parent bits
that close a loop of parents (a `WNAM` that makes a loop is `circular_parent`, whatever the bits), a location's `PNAM`,
a perk's `NNAM`. The op is judged on the entries it added, in the graph of the plugin and its masters' files
(`--data`; a note says when a master's file cannot be read), in time linear in the graph. `remove-override` is judged on
the master's copy it uncovers.

## Removing a list item keeps what names it true

Removing a list item keeps what names it true, or is refused (`linked_subrecord`; `force` removes the item and leaves
the rest).

- **Quest stage:** its `VMAD` fragments go with it (fragments name a stage by number). A log entry's fragment goes too
  and the stage's later log entries move up.
- **Alias:** its `VMAD` alias entry goes (script properties that still name the alias are a warning). An alias that an
  objective target (`QSTA`), another alias (`ALCA`, `ALFA`, `ALNA`) or a condition of the quest names is refused.
- **Perk entry:** its fragment goes and the higher fragment indexes move down, in the fragments and in the other
  entries' `EPF3`.
- **Scene phase:** its fragments go and later phases move down, in the actions' start / end phases and in the
  fragments. A phase an action starts or ends in is refused. An action's `Action` fragments go. An actor an action
  names is refused.
- **Package data input:** takes its ID (`UNAM`), its name entry and one off `PKCU`'s count. Refused while a procedure
  (`PKC2`) or a condition (run on package data, or the package data flag 0x08) uses it, or when the package fills a
  template's inputs.
- **Procedure branch:** takes its subtree and one off its parent's `PRCB` count. The root is refused.
- A `VMAD` that does not read refuses these removals (`vmad_opaque`).

## Scripts (VMAD) and conditions in detail

- **Scripts.** The `vmad-*` ops add, remove and move scripts and properties (every type, arrays included), set a
  property's value, type, name or status, edit array elements, add and remove fragments of `INFO`, `PACK`, `PERK`,
  `QUST` and `SCEN` with their flags and counts in step, and handle a quest's alias entries. The VMAD is read into a
  structure that writes back to its own bytes (checked on the 233,651 VMADs of 23,000 plugins), so what an op does not
  touch stays byte for byte, unknown bytes included. Nothing is sorted.
- **`add-condition`** builds a condition with its `CIS1` / `CIS2` in one op, in the list it names (the conditions after
  a stage's `QSDT`, an objective target's `QSTA`, a perk entry's `PRKC`, a package branch's `CITC`, after or before
  `NEXT`, ...), at any place in it. `move-condition` reorders a list.
- FormID parameters take the record types of the function's parameter (`src/edit/ctda_param_types.inc`, from UESP's
  function data, checked against every condition of the five base masters). A run-on reference takes a placed
  reference, a global comparison a `GLOB`.
- A change of the Use Global bit, or of run on, carries the value it changes with it, or is refused. A reference goes
  with run on 2 (Reference) only.
- **`CITC`** follows as in Bethesda's records: `FACT` and `MUST` have it only while they have conditions, `SMBN`, `SMEN`
  and `SMQN` always.
- **`add-item`** takes only real FormID lists, and only a record that exists (this plugin's, or a master's, read from
  `--data`) and, where the list's kind is known, of that kind (`KWDA` takes `KYWD`).

## Text in localized plugins and its encoding

**Localized text** (TES4 flag 0x80). `set` and `add-sub` take text for a text field and write it to the plugin's
string tables, in the table the catalog names for the field (`STRINGS`, `DLSTRINGS` or `ILSTRINGS`).

- An entry no other field shares is changed in place. Otherwise the field gets a new ID, one above the highest ID in
  the three tables of every language found. The same text again is "unchanged" (compared as text).
- Save writes that language's three tables beside the output, in its `Strings` folder and named after it, every other
  entry kept byte for byte. Other languages, the input's tables and archives are never written.
- A number (or `[LSTRING:0x..]`) sets the ID itself, and must have text in the field's own table.
- Refused rather than guessed: empty text, no tables while the plugin holds string IDs, a damaged table, an ID listed
  twice with different text.
- `localize` and `delocalize` turn a plain plugin's inline text into tables and back, all or nothing. With `ids` (a
  `.strings.json` from [[skqe dump-strings|skqe-dump-strings]]) `localize` takes each text's number from that file, so
  fields with the same text share one ID, as Bethesda's tables do; a text the file lacks refuses the op (`not_in_ids`),
  and so does a text listed under two numbers.
- **Damaged localized plugins:** text written inline under the localized flag (a text subrecord that is not a 4-byte
  ID, or four bytes of text that are no ID of its table) is what a Creation Kit save of a localized plugin leaves.
  `skqe-w selfcheck` reports it, and the editor refuses ops on such a plugin (`force` lets ops that touch no text
  through).

**Which text is UTF-8 and which is Windows-1252.** The split is the catalog's string kinds (`lstring` leaves are
translatable, `zstring` and counted-string leaves are not), with three zstring fields as the exceptions.

- UTF-8: the catalog's `lstring` fields (`FULL`, `DESC`, ... left inline in a plain plugin, and the string tables of a
  localized one), the zstring fields xEdit marks translatable (the header's author and description, QUST's `FLTR`), and
  a VMAD String property value (and the elements of a String array).
- Windows-1252 (xEdit writes a string that is not translatable in the general code page, 1252 by default): file paths
  (`MODL`, `MOD2` .. `MOD5`, `ICON`, `MICO`, `TX00` .. `TX07`, `DMDL`, ...), editor IDs, a `VMAD`'s script, fragment
  file and property names, the 3D names of `MODS` / `DMDS` and their kin, condition strings (`CIS1`, `CIS2`), and PERK's
  `EPFD` of case 6 (an animation variable name, an identifier). Editor IDs are printable ASCII.
- A character with no Windows-1252 code is refused there (`bad_value`), never written as UTF-8 or `?`. Text that is not
  UTF-8 (an ops file saved in an ANSI code page) or holds a NUL is refused everywhere (`bad_value`; `raw` writes exact
  bytes).
- Text a field already holds keeps its bytes: asking for the text it shows changes nothing, a copy carries its
  source's bytes, and no op re-encodes a field it does not change. A `set` to a new text writes it by the rule of its
  kind, so a path that held UTF-8 bytes becomes Windows-1252 (it may then name another file than the mod shipped; `raw`
  keeps such bytes).
- Reading takes both: a text that is not valid UTF-8 is read as Windows-1252. A table that holds entries that are not
  UTF-8 (the Creation Kit's and other editors' saves hold Windows-1252) takes new UTF-8 text with a warning that counts
  them.

**`convert-text-utf8`** converts what is there, to the same bytes a new text gets: a plain plugin's inline translatable
text, or a localized plugin's string tables (every language found, or `language`).

- Each language is read in its own code page: 1252 western, 1250 polish / czech / hungarian, 1251 russian, 1253 greek,
  1254 turkish, 932 japanese. A language with none known (chinese) is refused unless named.
- Inline text is read as Windows-1252, unless `codepage` (or `codepages` per language, e.g. `{"polish":1250}`) names
  another.
- ASCII and UTF-8 are left alone and IDs stay. Each converted text is listed with its bytes before and after. A byte
  the code page leaves undefined refuses it.

## Converting a Skyrim LE plugin: `upgrade-le`

`skqe-w upgrade-le X.esp --data "<Skyrim>\Data" --out Y.esp` converts a plugin saved by the LE Creation Kit (HEDR
0.94, records at form 43 or 40) to form 44 the way the SE Creation Kit converts it when it saves, without the Creation
Kit. Each record is converted by its own form version. Anything else is refused (`not_le`): a plugin whose `HEDR` is
not 0.94, or one with no record below form 44.

- Every converted record goes to form 44 and `HEDR` to 1.71. A record whose layout is not converted keeps its form
  version and is listed (a body that cannot be read, a record below form 40, a `BODT` that is not 12 bytes).
- **Layouts change to SE's:** `BODT` becomes `BOD2` (the non-playable bit becomes record flag 0x4), and `WEAP.CRDT`
  goes to 24 bytes. `STAT.DNAM`, `WRLD.MNAM`, `AMMO.DATA` and `WATR.DNAM` get their SE sizes and defaults.
- **Fields an SE save always has are added:** `MGEF.SNDD`, `WTHR.HNAM`, `LTEX.INAM`, `WATR.NAM5`, `ENCH.ENIT`.
- **Values SE reads another way are rewritten:** the `DIAL` subtype, `BOOK` type 255, the `QUST` version byte (an
  override's only when its master is loaded; otherwise it is left and listed), negative Z rotations, `LAND` opacity
  (1/255 steps), flat portal boxes. Script and property names lose a trailing NUL. Unused bytes become zero.
- FormIDs whose index is past the master list become the plugin's own, in every record, group label and `ONAM`. When
  that would give two records one FormID, the op is refused (`duplicate_form`).
- The lists a Creation Kit save reverses are reversed (`keep_order` keeps them).
- With `--data` it also reads the masters: master names get their file's case, masters of masters are added
  (`Update.esm` before `HearthFires.esm`), and overrides are checked against the masters. It never writes there.
- Where a Creation Kit save writes leftover memory or a hash-table order, the op writes zero or keeps the input's
  order.
- What a Creation Kit save drops is kept and listed unless `ck_drops` is given: deleted records the plugin owns,
  references to a missing or deleted base, list entries pointing at nothing, overrides of another record type, `LAND`
  in a world that uses its parent's land, a sixth landscape layer's alpha, and `REFR.XPTL` (LE portal data an SE save
  never writes).
- What a save refreshes from the loaded masters or the whole load order is listed and never done: templated records,
  `NAVI`, navmesh grids, `LCTN` lists.
- The result lists each rule with its count and examples.

## restore

`{"op":"restore","actions":[{"do":"replace-record","id":"..","hex":".."},{"do":"remove-node",...},{"do":"insert-node",...}]}`:
what `skqe-w log --rollback-plan` writes, one op for each journaled op: records (and groups) put back as the journal
kept their bytes, what the op added taken out, what it removed inserted again. Nothing follows (no count, no header),
and no edit rule is checked: it restores a state that was whole once. Not for writing by hand
([[skqe-w log|skqe-w-Log#undo-a-rollback-plan]]).

## Error codes

| Code | Means |
|---|---|
| `bad_op` | the op's shape: a missing or unknown key, two keys that exclude each other |
| `bad_value` | the value does not fit the field's kind or range (the message says what it takes) |
| `bad_field`, `not_found`, `ambiguous_field` | no such field or form; a field that occurs several times needs `SIG[n]` |
| `wrong_type`, `form_missing`, `index_past_masters` | a FormID of the wrong type, of a missing form, or of no master |
| `cell_crossing`, `unknown_area`, `persistence_needed`, `make_persistent` | questions: answer with `--confirm KIND` |
| `split_tjunction`, `empty_navmesh`, `navmesh_patch`, `patch_scope`, `patch_name_numbered`, `nvpp_route` | navmesh questions ([[Navmesh|skqe-w-Navmesh]]) |
| `cell_placement` | a CELL edit that disagrees with where the cell sits |
| `layout_dependency`, `readback` | the write would change how later values decode, or does not read back as asked |
| `linked_subrecord` | a list's count: edit the list instead; a follower subrecord without its leader |
| `count_overflow` | the list would be longer than its count can say |
| `cycle` | the write would make a form lead back to itself |
| `catalog_open` | the catalogue's layout of these bytes is in question: use `raw`, or `force` |
| `no_pattern`, `not_decodable`, `not_a_leaf` | the subrecord can only be set with `raw` |
| `load_only` | a field the Creation Kit reads but never writes |
| `needs_data` | the masters' files are needed: give `--data` |
| `no_cell` | `move-ref` to a grid with no cell |
| `localized_damage`, `strings_missing` | a localized plugin's text and its string tables disagree |
| `duplicate_edid`, `id_in_use`, `duplicate_form` | the editor ID or FormID is taken |
| `edid_too_long`, `edid_number_too_large` | `duplicate`'s automatic name doesn't fit: give `edid` |
| `same_name_source` | `copy-as-new` from another file with the edited plugin's name |
| `master_missing`, `master_in_use`, `master_order`, `base_master` | master list problems |
| `not_localized`, `not_le`, `already_light`, `too_many_records`, `target_mismatch`, `injected_records`, `has_children` | an op's own refusals (the message says why) |
| `bad_header` | the TES4 header is damaged |

## See also
- [[skqe-w Overview|skqe-w-Overview]] — running ops, results, `force` and questions
- [Full reference in the repository](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#ops)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
