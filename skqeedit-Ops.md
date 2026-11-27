# skqeedit Ops Reference

Every op skqeedit 0.97 has, with its JSON form (for `skqeedit apply --ops`) and its flag form (`skqeedit <op> ...`),
the value kinds `set` takes, and the common error codes. `skqeedit ops` prints the full rules of each op.

## What it does

An op is a JSON object with `"op"` and its keys. `skqeedit apply <plugin> --ops ops.json` runs a list of them; the
flag form runs one: each `--key value` becomes `"key": value` (values parse as JSON, else text; `--text` forces text).

```powershell
skqeedit ops
```

Every op has both forms, the script (`vmad-*`) and condition ops included; a nested value (a condition, a property
value) goes in as JSON text after its flag.

`F` is a form, `Owner.esm:XXXXXX` (or a stored FormID as eight hex digits).

## Quick examples (flag form)

All with `--dry-run`: drop it and add `--out <file>` to write.

```powershell
skqeedit set "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value 9 --dry-run
skqeedit set "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA --value '{"value":3000,"weight":8.5}' --dry-run
skqeedit set "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field KWDA[0] --value Skyrim.esm:01E718 --dry-run
skqeedit add-sub "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --sig FULL --value "New name" --dry-run
skqeedit remove-sub "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --sig FULL --dry-run
skqeedit add-record "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --type WEAP --edid MySword --dry-run
skqeedit set-flags "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --set 0x20000 --dry-run
skqeedit set-form-version "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --version 43 --dry-run
skqeedit refresh-header "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqeedit localize "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --language english --dry-run
skqeedit add-item "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --sig KWDA --item Skyrim.esm:0A8668 --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
skqeedit convert-text-utf8 "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqeedit regenerate "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --what cell-fields --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000800","what":"set","field":"DATA.value","before":"2750","after":"3000"},{"form":"MyMod.esp:000800","what":"set","field":"DATA.weight", ...}]}], ...}
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"newForm":"MyMod.esp:08EEB4","changes":[{"form":"MyMod.esp:08EEB4","what":"add-record","field":"WEAP"}],"warnings":["WEAP: the Creation Kit always writes these and th..."]}], ...}
```

(JSON values as PowerShell 7 and Git Bash take them; in Command Prompt and Windows PowerShell 5.1 the quotes
need escaping: [[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqeedit]].)

Refusals you will meet, and what they say:

```powershell
skqeedit rebuild-onam "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqeedit delocalize "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --dry-run
skqeedit upgrade-le "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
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
skqeedit vmad-add-script "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --script MyWeaponScript --dry-run
skqeedit vmad-add-property "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --script AetherialWeapon --property Bonus --type Int --value 5 --dry-run
skqeedit add-condition "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000803 --condition '{"type_flags":0,"comp_value":1,"func_idx":448,"param1":"Skyrim.esm:0CB40D"}' --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
skqeedit move-condition "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000803 --condition 1 --to 0 --dry-run
```

```powershell
skqeedit add-condition "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000803 --condition '{"type_flags":0,"comp_value":1,"func_idx":448,"param1":"Skyrim.esm:0CB40D"}' --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\MyMod.esp
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000803","what":"add-condition","field":"the record's conditions [2]","after":"\"000000000000803FC00100000DB40C00000000000000000000000000FFFFFFFF\""}]}], ...}
```

(Each line is a separate dry run: the property goes onto `AetherialWeapon`, a script the weapon already has.
`MyMod.esp:000803` is a constructible object with two conditions; function 448 is HasPerk, `Skyrim.esm:0CB40D`
the SteelSmithing perk. In Command Prompt and Windows PowerShell 5.1 the JSON needs escaping:
[[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqeedit]].)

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
skqeedit apply "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --ops D:\skqe-work\ops_scripts.json --dry-run
skqeedit apply "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --ops D:\skqe-work\ops_conditions.json --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp:000803","what":"add-condition","field":"the record's conditions [2]","after":"\"000000000000803FC00100000DB40C00000000000000000000000000FFFFFFFF\""}]},{"ok":true,"changes":[{"form":"MyMod.esp:000803","what":"move-condition","field":"the list of CTDA[2]","before":"2","after":"0"}]}],"ok":true,"ms":912}
```

## Every op

| Op | JSON keys (required first) | What it does | Page |
|---|---|---|---|
| `set` | `form` or `type`, `field`, `value` or `raw` (`language`, `string_id`) | one value, several of one subrecord (`"value":{...}`), a whole subrecord's bytes; `type`: every record of that type | here |
| `add-sub` | `form`, `sig`, `value` or `raw` (`after`, `before`, `occurrence`) | a new subrecord, placed where the Creation Kit writes it | here |
| `remove-sub` | `form`, `sig` (`occurrence`) | a subrecord, with its followers; list counts follow | here |
| `move-sub` | `form`, `sig`, `occurrence`, `to` | reorder subrecords of one signature | here |
| `add-item` / `remove-item` | `form`, `sig`, `item` (`occurrence`) | a FormID in or out of a list held in one subrecord (KWDA...); its count follows | here |
| `add-record` | `type` (`edid`, `subs`, `parent`, `flags`, `objectId`, `grid`, `persistentCell`) | a new record at the next free object ID | here |
| `copy-as-override` | `from`, `form` (`replace`, `language`) | another plugin's record as an override, with its parents | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `copy-as-new` | `from`, `form` (`edid`, `objectId`) | another plugin's record as a new form | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `duplicate` | `form` (`edid`, `objectId`) | a copy of a record of this plugin | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `change-formid` | `form`, `objectId` (`force`) | one own record to a new object ID; writes a map document | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `delete-record` | `form` (`withChildren`, `force`) | an own form goes; an override stays, marked deleted | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `remove-override` | `form` (`withChildren`) | the record leaves the plugin; the master's shows through | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `move-record` | `form`, `before` / `after` / `to` | a record's place within its group | here |
| `set-flags` | `form`, `set` / `clear` | record header flags (`"0x400"`); Persistent regroups a placed reference | here |
| `set-form-version` | `form`, `version` | the record header's form version only (for tests) | here |
| `move-ref` | `form`, `cell` and/or `position` (`world`) | a placed reference to another cell | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `add-master` | `name` (`data`, `at`, `fileSize`) | a master, placed by the load order rules | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `remove-master` | `name` (`redirect`, `data`, `force`) | a master leaves (or is redirected to another) | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `clean-masters` | (`keep`, `force`, `winners`, `winners_among_masters`) | every master the plugin doesn't need | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `sort-masters` | (`data`) | masters into load order | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `set-header` | any of `author`, `description`, `version`, `esm`, `esl`, `nextObjectId` | the TES4 header | [[Masters and Records|skqeedit-Masters-and-Records]] |
| `refresh-header` | (`count`, `next`, `onam`) | record count, next object ID, ONAM recomputed | here |
| `rebuild-onam` | | ONAM made again from the records (masters only) | here |
| `regenerate` | `what` (`world-bounds`, `cell-fields`, `info-chain`, `location-lists`, `all`) (`keep_rnam_ofst`, `data`) | data the Creation Kit rewrites on every save | here |
| `regenerate-locations` | (`form`) | the location lists, as `regenerate location-lists` | here |
| `localize` / `delocalize` | (`language`, `force`) | text into / out of string tables | here |
| `convert-text-utf8` | (`language`, `codepage`, `codepages`) | text that is not UTF-8 rewritten as UTF-8 | here |
| `upgrade-le` | (`ck_drops`, `keep_order`, `data`) | a Skyrim LE plugin converted to SE form 44 | here |
| `undelete-refs` | (`data`) | deleted placed references restored, disabled | [[Cleaning|skqeedit-Cleaning]] |
| `clean-itm` | (`data`) | ITM records removed | [[Cleaning|skqeedit-Cleaning]] |
| `clean` | (`data`) | undelete-refs, then clean-itm | [[Cleaning|skqeedit-Cleaning]] |
| `apply-map` | `map` (`target`, `target_file`, `force-identity`, `force-possible`) | a FormID map applied | [[Renumber and ESL|skqeedit-Renumber-and-ESL]] |
| `compact-light` | (`reserve`, `esl`, `force`) | own records into the light range | [[Renumber and ESL|skqeedit-Renumber-and-ESL]] |
| `renumber` | `start` (`reserve`, `force`) | own records from a start ID | [[Renumber and ESL|skqeedit-Renumber-and-ESL]] |
| `add-condition` | `form`, `condition` (`raw`, `cis1`, `cis2`, `list`, `index`) | one condition (CTDA) and its CIS1 / CIS2 | here |
| `move-condition` | `form`, `condition`, `to` | a condition within its list | here |
| `vmad-add-script`, `vmad-set-script`, `vmad-remove-script`, `vmad-move-script` | `form`, `script` (`name`, `flags`, `at`, `to`, `alias`) | scripts on a record | here |
| `vmad-add-property`, `vmad-set-property`, `vmad-remove-property`, `vmad-move-property` | `form`, `script`, `property` (`type`, `value`, `status`, `name`, `at`, `to`) | script properties | here |
| `vmad-array-add`, `vmad-array-remove`, `vmad-array-set`, `vmad-array-move` | `form`, `script`, `property`, `value` / `index` (`at`, `to`) | array property items | here |
| `vmad-add-fragment`, `vmad-remove-fragment`, `vmad-set-fragment-file` | `form` (`fragment`, `file`, `script`, `event`, `phase`, `index`, `stage`, `log`, `dropEmpty`) | script fragments of INFO, PACK, SCEN, PERK, QUST | here |
| `vmad-add-alias`, `vmad-remove-alias` | `form`, `alias` | a quest alias's script entry | here |
| `move-vertex`, `move-edge`, `snap-edge-to-cell-border` | `form`, ... | navmesh geometry | [[Navmesh|skqeedit-Navmesh]] |
| `finalize-navmesh` | `cell` (...) | what the Creation Kit's Finalize Cell does | [[Navmesh|skqeedit-Navmesh]] |
| `drop-navmesh`, `undelete-navmesh`, `delete-navmesh` | `navmesh` (...) | a navmesh dropped, restored or removed | [[Navmesh|skqeedit-Navmesh]] |
| `repair-nvpp` | (`navmesh`) | the road path list mended | [[Navmesh|skqeedit-Navmesh]] |
| `add-triangles`, `remove-triangles`, `flip-triangle`, `set-navmesh-geometry`, `add-navmesh`, `trim-navi`, `remove-navi` | ... | primitive navmesh ops | [[Navmesh|skqeedit-Navmesh]] |

The flag form of a list or object key is JSON: `--reserve '["000800"]'`, `--keep '["Skyrim.esm"]'` (in Command Prompt
and Windows PowerShell 5.1 escape the quotes: [[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqeedit]]).

## Value kinds

`set` (and `add-sub` / `add-record` with `value`) reads every value by its kind, the same way for every field of that
kind. `skqeedit describe` tells you a field's kind, range and options ([[Inspect a record|skqeedit-Inspect]]).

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
- **Leveled lists** stay sorted by level (`order_semantic`).
- **Fields the Creation Kit reads but never writes** (INFO QSTI, NPC_ ENAM / HEAD, RACE INAM / JNAM / XNAM) are
  refused (`load_only`).
- **Placed references**: moving an exterior reference 2 or more cells asks `cell_crossing`; a position with no land
  asks `unknown_area` ([[skqeedit Overview|skqeedit-Overview#refusals-force-and-questions]]).
- **Localized text** goes into the plugin's string tables, written beside the output in its `Strings` folder.

## Error codes

| Code | Means |
|---|---|
| `bad_op` | the op's shape: a missing or unknown key, two keys that exclude each other |
| `bad_value` | the value does not fit the field's kind or range (the message says what it takes) |
| `bad_field`, `not_found`, `ambiguous_field` | no such field or form; a field that occurs several times needs `SIG[n]` |
| `wrong_type`, `form_missing`, `index_past_masters` | a FormID of the wrong type, of a missing form, or of no master |
| `cell_crossing`, `unknown_area`, `persistence_needed`, `make_persistent` | questions: answer with `--confirm KIND` |
| `split_tjunction`, `empty_navmesh`, `navmesh_patch`, `patch_scope`, `patch_name_numbered`, `nvpp_route` | navmesh questions ([[Navmesh|skqeedit-Navmesh]]) |
| `cell_placement` | a CELL edit that disagrees with where the cell sits |
| `layout_dependency`, `readback` | the write would change how later values decode, or does not read back as asked |
| `linked_subrecord` | a list's count: edit the list instead |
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
- [[skqeedit Overview|skqeedit-Overview]] — running ops, results, `force` and questions
- [Full reference in the repository](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#ops)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
