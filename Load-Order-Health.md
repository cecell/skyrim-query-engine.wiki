# Load Order Health

The checks that find trouble in a load order: references to forms that don't exist, missing masters, ITM records,
deleted references and navmeshes, plugins that could be ESL-flagged, old (LE) plugins, loops in leveled lists and
templates, and structural errors. For each: the read command, the dbq question, the SQL, and the skqeedit fix.

## At a glance

| Check | Read it | Ask it | Fix it |
|---|---|---|---|
| [invalid references](#references-to-forms-that-dont-exist) | `skqe invalid-refs` | `skqe dbq "broken references"` | edit the record, or add the missing master |
| [missing masters](#missing-masters) | SQL `missing_masters` | `skqe dbq "missing masters"` | install the master, or `skqeedit remove-master` |
| [ITM records](#itm-records-and-dirty-plugins) | SQL `itm_forms` (`--with itm`) | `skqe dbq "itms in MyMod.esp"`, `"dirty plugins"` | `skqeedit clean-itm` / `clean` |
| [deleted references](#deleted-references-and-navmeshes) | SQL `plugin_facts.deleted_refs` | `skqe dbq "deleted records in MyMod.esp"` | `skqeedit undelete-refs` / `clean` |
| [ESL candidates](#plugins-that-could-be-esl-flagged) | SQL `plugin_facts.eslable` | `skqe dbq "eslable plugins"` | `skqeedit eslify` / `compact-light --esl` |
| [old headers](#old-plugins-le-headers-form-versions) | SQL `plugins.hedr_version` | `skqe dbq "le plugins"`, `"plugins with form version 43"` | `skqeedit upgrade-le`; `eslify check-headers` |
| [cycles](#leveled-list-template-and-parent-cycles) | `skqeedit check --load-order ... --cycles-only` | | edit the list or template |
| [structural errors](#scan-a-plugin-for-errors) | `skqeedit check <plugin>` | | `skqeedit check --fix` |

The **read** and **ask** columns need a plugin database ([[skqe build-db|skqe-build-db]]); the skqeedit checks read
the plugins directly. Nothing here changes a plugin: the fixes write a new file ([[skqeedit Overview|skqeedit-Overview]]).

## References to forms that don't exist

```powershell
skqe invalid-refs --summary
skqe dbq "broken references"
```

```text
752 invalid references in 79 plugins
database: ... (remembered, built 2026-11-26T22:10:56Z)
...
```

Details, options and reasons: [[skqe invalid-refs|skqe-invalid-refs]].

## Missing masters

```powershell
skqe dbq "missing masters"
```

```text
● active plugins with masters that are missing or not active
  1 plugins
  ╭────────────┬──────────────────┬─────────────┬────────────╮
  │ load_order │ plugin           │ master      │ status     │
  ├────────────┼──────────────────┼─────────────┼────────────┤
  │       2429 │ DoorModPatch.esp │ DoorMod.esp │ Not active │
  ╰────────────┴──────────────────┴─────────────┴────────────╯
```

SQL: [[SQL Cookbook|SQL-Cookbook#8-plugins-with-missing-masters]]. build-db also warns about them while it builds
(`master(s) not in the load order`).

## ITM records and dirty plugins

An ITM (identical to master) record is an override that changes nothing; it can still undo another mod's change to
that record. ITM detection is an extra that is off by default: build with `--with itm`, or add it:

```powershell
skqe db add itm --db D:\skqe-work\lo_small.db
```

```powershell
skqe dbq "dirty plugins"
skqe dbq "itms in MyMod.esp" --db D:\skqe-work\lo_itm.db
```

To remove them from a plugin: `skqeedit clean-itm` ([[Cleaning|skqeedit-Cleaning]]). A dry run reports what it
would do:

```powershell
skqeedit clean "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\MyMod.esp","results":[{"ok":true,"counts":{"deleted_land":0,"deleted_navm":0,"deleted_other":0,"itm_detections":1,"itm_kept":0,"itm_overrides_examined":12,"itm_removed":0,"udr_skipped":0,"udr_undeleted":0}}],"ok":true,"ms":465}
```

## Deleted references and navmeshes

A deleted placed reference that overrides a master's can crash the game when something still points at it; the
usual fix undeletes it and disables it instead. Deleted navmeshes need a navmesh fix of their own
([[Navmesh|skqeedit-Navmesh]]).

```powershell
skqe dbq "deleted records in MyMod.esp"
skqe dbq "deleted records in Update.esm"
```

SQL: [[SQL Cookbook|SQL-Cookbook#12-deleted-references-and-navmeshes]]. Fix: `skqeedit undelete-refs` or `clean`
([[Cleaning|skqeedit-Cleaning]]).

## Plugins that could be ESL-flagged

```powershell
skqe dbq "eslable plugins"
```

```text
● plugins that could be flagged ESL
  2 rows
  ...
```

`eslable` is `True` when the plugin's own records already sit in the light range its header allows; `Save in CK`
when they fit 0x001-0xFFF but the header is older than 1.71 (a save in the current Creation Kit writes 1.71);
`False` when they would need renumbering (compacting) or are too many; `Already` for light plugins; `Corrupted`
when the plugin could not be read. To compact one and
update every plugin that depends on it:

```powershell
skqeedit eslify plan --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --plugin MyMod.esp --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --out-plan D:\skqe-work\plan-mymod
```

```text
eslify plan: MyMod.esp
  ...
  range 0x800-0xFFF; 405 own record(s): 403 renumbered, 2 kept; next object ID 000D64; the ESL flag will be set
  MyMod.esp itself: 404 record(s) to visit, 880 expected change(s)
  dependents in Data: 5 (4 to update, 1 need no change, 0 anomalous, 2 not active)
  ...
  eligible
```

The whole workflow: [[Renumber and ESL|skqeedit-Renumber-and-ESL]].

## Old plugins: LE headers, form versions

```powershell
skqe dbq "le plugins"
skqe dbq "plugins with form version 43"
```

A plugin with HEDR below 1.71 reads every object ID below 0x800 as a Skyrim.esm form, whatever master index the
FormID carries. `eslify check-headers` lists the values that are affected:

```powershell
skqeedit eslify check-headers --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --csv D:\skqe-work\headers.csv
```

```text
check-headers  D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data
  2769 plugins read, 1965 of them with a header older than 1.71 (active plugins only), 11.7 s

0 plugin(s) hold such values; 0 with BROKEN references (0 value(s))
CSV: D:\skqe-work\headers.csv
```

An LE plugin (HEDR 0.94) is converted with `skqeedit upgrade-le` ([[Ops Reference|skqeedit-Ops]]).

## Leveled list, template and parent cycles

A leveled list that contains itself, an NPC template chain that loops, a world, location or perk parent chain that
comes back to its start: the game recurses or loops. Checked across the whole load order, each form's winning copy:

```powershell
skqeedit check --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --cycles-only
```

```text
Skyrim.esm: 0 records, 0 error(s), 0 warning(s), 0 note(s)
Update.esm: 0 records, 0 error(s), 0 warning(s), 0 note(s)
...
```

One line per plugin (5 seconds for 2,769 plugins); a cycle is an error listed under the plugin whose copy wins one of
its members. [[check and rules|skqeedit-check#cycles]].

## Scan a plugin for errors

```powershell
skqeedit check "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --summary
```

```text
MyMod.esp: 417 records, 0 error(s), 0 warning(s), 2 note(s)
  note     HEDR_170  - TES4 HEDR.version: HEDR version 1.70. Game/CK: a Creation Kit save writes 1.71 and changes nothing else; 1.71 lets object IDs start at 0x001. Fix: set-header-171
  note     MASTER_UNUSED  - TES4 Update.esm: no FormID in the plugin points at Update.esm. Game/CK: the game still requires the file to be present. Fix: clean-masters
plugins: 1   without findings: 0   with errors: 0
  note     HEDR_170                              1 findings in 1 plugin(s)
  note     MASTER_UNUSED                         1 findings in 1 plugin(s)
```

Severities, validation rules and `--fix`: [[check and rules|skqeedit-check]].

## In SQL

Missing masters, invalid references, ESL candidates, ITMs and deleted references are recipes 8-12 of the
[[SQL Cookbook|SQL-Cookbook]].

## See also
- [[skqe invalid-refs|skqe-invalid-refs]] · [[check and rules|skqeedit-check]] · [[Cleaning|skqeedit-Cleaning]]
- [[Renumber and ESL|skqeedit-Renumber-and-ESL]]
- [[Conflicts and Winners|Conflicts-and-Winners]]
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
