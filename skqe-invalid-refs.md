# skqe invalid-refs

Every reference to a form that doesn't exist: a FormID inside a record that names no form of the load order. For
the whole load order, or only the references held by some plugins' records.

## What it does

`skqe invalid-refs [plugin..] [--plugin a.esp;b.esp] [--db <plugins.db>] [--json | --csv] [options]` reads a plugin
database (build-db's `invalid_refs` extra, built by default) and lists each broken reference with the record that
holds it, the field, the FormID it points to, and why it is broken:

| Reason | Meaning |
|---|---|
| `missing_master` | the FormID's plugin is a master that isn't loaded |
| `undefined` | that plugin is loaded but has no record with that ID (and no other plugin adds one) |

References to Skyrim.esm object IDs below `000800` (the engine's own forms) are left out by default: they are not
errors. It only reads.

**Which database:** `--db`, else the one `skqe dbq` remembers (`skqe db use`), else the newest plugin snapshot in
the output folder (`skqe settings output.dir`). It says which one it read, and warns when the load order changed after
that build (`skqe db sync` brings the database up to date: [[skqe db|skqe-db]]).

## Quick examples

```powershell
skqe invalid-refs --summary
skqe invalid-refs
```

```text
752 invalid references in 79 plugins
database: D:\...\2026-11-26_160920_plugin.db (remembered, built 2026-11-26T22:10:56Z)
left out: 2 to Skyrim.esm object IDs below 000800 (engine forms; --include-engine-ids keeps them)

      56  Skyrim.esm
       7  Dawnguard.esm
       1  Dragonborn.esm
       2  cctwbsse001-puzzledungeon.esm
...
```

```text
...
Skyrim.esm (56)
  Skyrim.esm:01CD4A  NAVM  ONAM -> Skyrim.esm:003F00  no such record  (record unused)
  Skyrim.esm:01CD4A  NAVM  ONAM -> Skyrim.esm:020000  no such record  (record unused)
...
```

Each line: the record that holds the reference, its type, the field, `->` the FormID it points to, why, and
whether anything uses the record that holds it.

## Options

| Option | Meaning |
|---|---|
| `plugin..` | only references held by records of these plugins (names as in the database; `;` separates several in one argument) |
| `--plugin a.esp;b.esp` | the same, as an option (both can be combined) |
| `--db <plugins.db>` | read this database |
| `--json` | one JSON object (below) |
| `--csv` | one row per reference (or per plugin with `--summary`) |
| `--summary` | only the count per plugin |
| `--used-only` | only references held by records something else references (the count `plugin_facts.invalid_refs` keeps); the rest are leftovers nothing uses |
| `--include-engine-ids` | keep references to Skyrim.esm object IDs below 000800 |
| `--out <file>` | write there instead of the console |

## Output

`--json`: `database`, `database_source`, `built_at`, `schema_version`, `load_order_source`, `stale`,
`plugin_filter`, `total`, `skipped_engine_ids`, `skipped_unused`, `plugins` (count per plugin), and `refs`, each with:

| Key | Meaning |
|---|---|
| `plugin` | the plugin whose record holds the reference |
| `form`, `type`, `edid` | that record |
| `field` | the field the FormID is in |
| `points_to` | the FormID that names nothing |
| `target_plugin` | the plugin that FormID belongs to |
| `reason` | `missing_master` or `undefined` |
| `holder_used` | whether another form references the record that holds it |
| `holder_in_cell` | whether that record sits in a CELL, WRLD or DIAL (a placed object, a cell, a dialogue line) |

```json
{"database":"D:\\...\\2026-11-26_160920_plugin.db","database_source":"remembered","built_at":"2026-11-26T22:10:56Z","schema_version":"19","load_order_source":"...\\plugins.txt","stale":false,"plugin_filter":["FollowerMod.esp"],"total":310,"skipped_engine_ids":0,"skipped_unused":0,"plugins":[{"plugin":"FollowerMod.esp","load_order":2117,"count":310}],"refs":[{"plugin":"FollowerMod.esp","form":"FollowerMod.esp:000801","type":"NPC_","edid":"AAEMVilja","field":"VMAD","points_to":"FollowerMod.esp:000033","target_plugin":"FollowerMod.esp","reason":"undefined","holder_used":false,"holder_in_cell":false}, ...]}
```

## More examples

### Only some plugins

```powershell
skqe invalid-refs "MyMod.esp"
skqe invalid-refs "MyMod.esp" --json
skqe invalid-refs "Dawnguard.esm" --plugin "Update.esm;Dragonborn.esm"
```

```text
0 invalid references in 0 plugins (of MyMod.esp)
database: ...
```

### As CSV

```powershell
skqe invalid-refs --plugin "MyMod.esp;MyPatch.esp" --csv --out D:\skqe-work\refs.csv
skqe invalid-refs --csv --summary
skqe invalid-refs --json --out D:\skqe-work\invalid_refs.json
```

### Only what something uses; engine IDs too

```powershell
skqe invalid-refs --used-only --summary
skqe invalid-refs --include-engine-ids --summary
```

```text
154 invalid references in 29 plugins
database: ...
left out: 2 to Skyrim.esm object IDs below 000800 (engine forms; --include-engine-ids keeps them)
left out: 598 held by records nothing references (--used-only)
...
```

### A given database

```powershell
skqe invalid-refs --db D:\skqe-work\lo.db --summary
```

### Filter in PowerShell

```powershell
(skqe invalid-refs --json | ConvertFrom-Json).refs | Where-Object reason -eq 'missing_master' | Select-Object plugin, form, field, points_to
```

### A plugin that isn't in the database

```powershell
skqe invalid-refs "NoSuch.esp"
```

```text
invalid-refs: not in this database: NoSuch.esp
```

## Exit codes

0 (also when references are found); 1 refused (no database, a plugin not in it); 2 usage.

## See also
- [[Load Order Health|Load-Order-Health]] — the other checks
- [[SQL Cookbook|SQL-Cookbook#9-invalid-references-per-plugin]] — the same table in SQL
- [[skqe dbq|skqe-dbq]] — `skqe dbq "broken references"`
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
