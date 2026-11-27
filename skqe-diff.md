# skqe diff

What differs between copies of one plugin: two versions of a mod, or the same plugin name in several staging
folders. One JSON object.

## What it does

`skqe diff <copy> <copy> [<copy>...]` compares two or more files that are copies of one plugin, record by record
and field by field. `skqe diff --name X.esp --in <folder> [--in <folder>...]` finds every file of that name below
those folders (any depth; your mod staging folders, say) and compares them all.

Forms are matched by owner and object ID, so a reordered master list on its own is not a difference (it does show
under `"header"`). Text is compared with capitals, lists with their order. Fields named `unknown` or `unused`, and
whole subrecords xEdit labels so, are left out unless `--include-unknown`. Record Flags is compared, without
Compressed (only how a record is stored).

Masters are never opened, and nothing is written except `--out`.

## Quick examples

```powershell
skqe diff "<old copy>\MyMod.esp" "<new copy>\MyMod.esp" --summary
```

```powershell
skqe diff "D:\skqe-work\old\MyMod.esp" "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --summary
```

```json
{"copies":[{"copy":0,"path":"D:/skqe-work/old/MyMod.esp","size":89124,"identical_to":null},{"copy":1,"path":"D:/SteamLibrary/…/Data/MyMod.esp","size":89124,"identical_to":null}],
"header":{},
"summary":{"identical":false,"forms":417,"forms_with_different_fields":1,"forms_not_in_every_copy":0,"by_type":{"WEAP":{"different":1,"not_in_every_copy":0}},"by_field":{"DATA":1}},
"forms":[
{"form":"MyMod.esp:000800","type":"WEAP","edid":"DwarvenAetSword","fields":["DATA"]}
]}
```

(`old\MyMod.esp` is a copy with one weapon's damage changed.)

## Options

| Option | Meaning |
|---|---|
| `<copy> <copy>...` | two or more files to compare |
| `--name X.esp --in <folder>` | compare every file of that name below these folders (repeat `--in`) |
| `--type T,T` | only these record types |
| `--form F,F` | only these forms, as `Owner:ObjectID` |
| `--form-file <file>` | the same from a file (`-` = stdin): commas, spaces or lines |
| `--fields P,P` | only these field paths |
| `--summary` | name the fields that differ, without their values |
| `--raw` | also the bytes: for each form every subrecord whose bytes differ (hex, per copy), the record header facts that differ (`record_header`: flags, form_version, version-control bytes `vc1`/`vc2`), forms whose bytes differ but compared fields don't (`summary.forms_with_only_byte_differences`), and the TES4 header's differing subrecords (`header_raw`) |
| `--include-unknown` | also compare fields named unknown or unused |
| `--out <file>` | write to a file instead of the console |
| `--patterns <file>` | use another pattern catalog |

## Output

| Key | Meaning |
|---|---|
| `copies` | each copy: `copy` (its number), `path`, `size`, `identical_to` (an earlier copy with exactly the same bytes) |
| `header` | header facts that differ, one value per copy (`"version":[1.7,1.71]`) |
| `summary` | `identical`, `forms`, `forms_with_different_fields`, `forms_not_in_every_copy`, `by_type`, `by_field` |
| `forms` | each form that differs: `form`, `type`, `edid`, `fields` (each field a list with one value per copy, in the order of `copies`; `null` = that copy lacks it). With `--summary` `fields` is the list of field names |
| `in_copies` | on a form that isn't in every copy: which copies have it; fields are compared only among those |

## More examples

### One form, one field, with values

```powershell
skqe diff "D:\skqe-work\old\MyMod.esp" "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --fields DATA
```

```json
...
"forms":[
{"form":"MyMod.esp:000800","type":"WEAP","fields":{"DATA":[{"value":2750,"weight":9.0,"damage":12},{"value":2750,"weight":9.0,"damage":17}]}}
]}
```

### Only some record types

```powershell
skqe diff "D:\skqe-work\old\MyMod.esp" "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --type WEAP,ARMO
```

### The bytes too

```powershell
skqe diff "D:\skqe-work\old\MyMod.esp" "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --raw --out D:\skqe-work\mymod_diff.json
```

```json
...
{"form":"MyMod.esp:000800","type":"WEAP","edid":"DwarvenAetSword","fields":{"DATA":[{"value":2750,"weight":9.0,"damage":12},{"value":2750,"weight":9.0,"damage":17}]},"raw":{"DATA":[["BE0A0000000010410C00"],["BE0A0000000010411100"]]}}
...
```

### Unknown and unused fields as well

```powershell
skqe diff "D:\skqe-work\old\MyMod.esp" "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --include-unknown --summary
```

### Every copy of a plugin name in your mod folders

Your mod manager's staging folder holds one folder per mod; two mods (or two versions) shipping a plugin of the same
name are found by name. [[skqe staging|skqe-staging]] tells you where the staging folder is.

```powershell
skqe diff --name MyMod.esp --in "<staging folder>" --in D:\skqe-work\old --summary
```

```json
{"copies":[{"copy":0,"path":"<staging folder>\\…\\MyMod.esp","size":89124,"identical_to":null},{"copy":1,"path":"D:\\skqe-work\\old\\MyMod.esp","size":89124,"identical_to":null}],
...
```

```powershell
skqe diff --name MyMod.esp --in "<staging folder>" --in D:\skqe-work\old --out D:\skqe-work\x_diff.json
```

With only one copy found it says `skqe diff needs at least 2 copies; found 1`.

## Exit codes

0 the comparison ran (whether or not the copies differ); 1 fewer than two copies could be read; 2 bad arguments.

## See also
- [[Conflicts and Winners|Conflicts-and-Winners]] — differences between *different* plugins that hold the same form
- [[skqe staging|skqe-staging]] — where your staging folder is
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
