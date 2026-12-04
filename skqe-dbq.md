# skqe dbq

Ask a database a question in plain English: "which meshes use femalehead.dds", "who wins IronSword",
"missing masters". One question at a time, or an interactive console.

## What it does

`skqe dbq "question"` reads the question, picks the matching **question family**, fills in the names you gave, and
runs that family's **tested SQL template** against the plugin database ([[skqe build-db|skqe-build-db]]), the asset
database ([[skqe build-assets|skqe-build-assets]]) or both. It never generates SQL. When a question or a name is
ambiguous, it lists the readings and asks you to pick one.

- **Which databases:** the ones `skqe db use` remembers ([[skqe db|skqe-db#remember-databases-for-dbq-db-use]]), or
  `--db` for one question. With no database at all, dbq offers to build them (`skqe db build`, in the background with
  half the cores) or answers each question by reading the plugins it needs, which is slow.
- **Paging:** long answers come a page at a time (10 rows); `--next`, `--prev`, `--page N`, `--all` page through
  the last answer.
- **Follow-ups:** "only missing" narrows the last question; `skqe dbq 2` picks choice 2 of the last answer.
- **History:** every question is saved in `%LOCALAPPDATA%\skqe\dbq\history.jsonl` so the wording can be tuned;
  nothing leaves your PC.

The question families are listed on [[dbq Question List|dbq-Questions]] (`skqe dbq --list`).

You don't need to know the tables. dbq finds the names in the question (files, paths, plugins, `Plugin.esm:XXXXXX`,
8-digit load-order FormIDs, editor IDs, display names), picks the question it matches and runs that question's
tested SQL template, read-only. Each answer starts with how it read the question (`● meshes using texture
"femalehead.dds"`), so a misreading shows at once. When a name matches several things it asks; for a record name like
"Lydia" it uses the NPC and lists the hair part and the others to pick by number.

The questions cover every column and details pane of the
[WHAM](https://github.com/cecell/wham-asset-manager) shell extension (plugins, BSAs, meshes, textures, sounds,
animations, scripts) and what the other skqe commands return: a plugin's header, masters, dependents and record
counts; every copy of a record with the winner, the fields that differ between copies, one field across copies;
references to and from a record; the files a record names and which of them the game can't find; textures a mesh
needs and which are missing; loose files that override archives, and more.

## Quick examples

```powershell
skqe dbq "which meshes use femalehead.dds"
skqe dbq "which meshes use femalehead.dds" --limit 25
skqe dbq --next
skqe dbq --prev
skqe dbq --page 3
skqe dbq "only missing"
```

```text
● meshes using texture "femalehead.dds"
  358 textures named femalehead.dds
  9,208 meshes, showing 1-10
  ╭──────────────────────────────────────────────────────┬──────┬─────────────────────────────────────────────────┬────────┬───────────╮
  │ mesh                                                 │ slot │ texture                                         │ status │ mesh_from │
  ├──────────────────────────────────────────────────────┼──────┼─────────────────────────────────────────────────┼────────┼───────────┤
  │ meshes\followermod\head\femalehead.nif               │    0 │ textures\actors\character\female\femalehead.dds │ ok     │ loose     │
  │ meshes\followermod2\body\highpolyhead\femalehead.nif │    0 │ textures\actors\character\female\femalehead.dds │ ok     │ loose     │
  ...
  skqe dbq --next for more
```

```text
● meshes using texture "femalehead.dds" (missing only)  (refining the last question)
  358 textures named femalehead.dds
  1 meshes
  ...
```

## Options

| Option | Meaning |
|---|---|
| `"question"` | the question; none = the interactive console |
| `--next`, `--prev`, `--page N`, `--all` | page through the last answer |
| `<number>` | pick that choice of the last answer (`skqe dbq 2`) |
| `--list [word]` | every question it knows, each with an example (with a word: only the groups that match) |
| `--what <word>` | what a word means to it (a type, a keyword, a synonym, a value...) |
| `--db <file.db>` | use this database for this question (repeat for both) |
| `--limit N` | rows per page (default 10) |
| `--json` / `--csv` | the whole answer, for scripts (no paging state) |
| `--sql` | also print the SQL that ran |
| `--new` | don't treat this as a follow-up |
| `--ascii` | plain `+ - \|` lines instead of box drawing |
| `--selftest` | run every family's tests against the database(s) |

## Output

A title line (how it read your question), what it matched (`358 textures named femalehead.dds`), the row count and
the page, then a table. `--json` gives one object: `interpreted`, `interpretation`, `result`, `total`, `offset`,
`columns`, `rows`.

## More examples

### The interactive console

```powershell
skqe dbq
```

The console pages with Enter, takes follow-ups, and has `/help`. It keeps follow-ups and paging: Enter shows the next
page, a number picks a choice. Slash commands:

| Command | Does |
|---|---|
| `/sql` | show the SQL of the last answer |
| `/csv`, `/json` | the whole last answer as CSV or JSON |
| `/good`, `/bad` | mark the last answer as right or wrong |
| `/what <word>` | what a word means to dbq (same as `skqe dbq --what <word>`) |

Scripts don't use the console: `skqe dbq "..." --db x.db --json` keeps no state.

Other follow-ups: `skqe dbq "only the ones in bsas"` narrows the last question, `skqe dbq "how many"` counts it, and
`skqe dbq "same for malehead.dds"` asks the same question about another name.

### Pick one of several readings

```powershell
skqe dbq "all WEAP"
skqe dbq 2
```

```text
  Two readings fit. Which did you mean?
   1  records named "WEAP"
   2  WEAP in the load order
  skqe dbq <number> to pick one
● WEAP in the load order
  WEAP
  13,709 records, showing 1-10
  ...
```

### Every row at once

```powershell
skqe dbq "eslable plugins"
skqe dbq --all
```

### What it knows

```powershell
skqe dbq --list
skqe dbq --list texture
skqe dbq --what weapon
```

```text
  Files
   find {file}                           e.g. find femalehead.dds
   every copy of {file}                  e.g. every copy of femalehead.dds
   which copy of {file} wins             e.g. which copy of femalehead.dds wins
   mods with file {file}                 e.g. mods with file femalehead.dds
   file conflicts
   ...
```

```text
weapon = type:WEAP  (built in)
```

### For scripts: JSON or CSV

```powershell
skqe dbq "eslable plugins" --json
skqe dbq "missing masters" --csv
```

```json
{"interpreted":"plugins that could be flagged ESL","interpretation":"{\"family\":\"p_eslable_plugins\",\"options\":[],\"slots\":[]}","result":"rows","total":2,"offset":0,"columns":["load_order","plugin","eslable","master_forms","note"],"rows":[["88","MountainMod.esm","True","0",""],["172","HeadMeshMod.esm","True","218",""]]}
```

```text
load_order,plugin,master,status
2429,DoorModPatch.esp,DoorMod.esp,Not active
```

### The SQL behind an answer

```powershell
skqe dbq "who wins IronSword" --sql
```

```text
...
  SQL: SELECT o.name || ':' || printf('%06X', f.form_key & 16777215) AS form, f.type, f.edid, r.name AS winning_plugin, r.load_order, (SELECT count(*) - 1 FROM forms c WHERE c.form_key = f.form_key) AS other_copies FROM forms f JOIN plugins o ON o.plugin_no = f.form_key >> 24 JOIN plugins r ON r.plugin_no = f.plugin_no WHERE f.is_winner AND f.form_key IN (SELECT id FROM s_form)
```

### A fresh question, plain lines

```powershell
skqe dbq "find IronSword" --new
skqe dbq "load order" --ascii --limit 3
```

```text
* the load order
  2,769 rows, showing 1-3
  +------------+-----------+---------------+-------+---------+---------+
  | load_order | mod_index | plugin        | flags | records | masters |
  +------------+-----------+---------------+-------+---------+---------+
  |          0 | 00        | Skyrim.esm    | ESM   | 869,687 |       0 |
  |          1 | 01        | Update.esm    | ESM   |  16,487 |       1 |
  |          2 | 02        | Dawnguard.esm | ESM   |  95,717 |       2 |
  +------------+-----------+---------------+-------+---------+---------+
  skqe dbq --next for more
```

### Places: worlds and cities

A name of a worldspace or a city works as a place. `"cells in Solitude"` lists every cell of the city's worldspace,
`"npcs in Solitude"` the NPCs placed in it, `"how many REFR in the city of Whiterun"` counts the placed references
there, and `"what is placed in the city of Markarth"` summarizes them by type. dbq says which reading it took (the
worldspace, not the location of the same name) and which cells it searched.

```powershell
skqe dbq "cells in Solitude" --limit 2
skqe dbq "how many REFR in the city of Whiterun" --limit 2
skqe dbq "interior cells of Windhelm" --limit 2
skqe dbq "what is placed in the city of Markarth" --limit 2
```

```text
* cells of Solitude (worldspace SolitudeWorld Skyrim.esm:037EDF); the world was used, not the location Skyrim.esm:018A5A SolitudeLocation "Solitude"
  63 cells of Solitude (worldspace SolitudeWorld Skyrim.esm:037EDF): every cell of the worldspace; 34 of them hold no placed REFR or NAVM
  63 rows, showing 1-2
  ╭───────────────────────────────────────────────┬─────────┬──────────┬────────────────────╮
  │ cell                                          │ grid    │ location │ placed REFR + NAVM │
  ├───────────────────────────────────────────────┼─────────┼──────────┼────────────────────┤
  │ Skyrim.esm:037EE1 SolitudeRow02               │ -13, 25 │          │                 69 │
  │ Skyrim.esm:037EE2 SolitudeBluePalaceCourtyard │ -13, 24 │          │                362 │
  ╰───────────────────────────────────────────────┴─────────┴──────────┴────────────────────╯
  ...
```

```text
* references placed in Whiterun (worldspace WhiterunWorld Skyrim.esm:01A26F); the world was used, not the location Skyrim.esm:016772 WhiterunHoldLocation "Whiterun"
  5150 placed references in Whiterun (worldspace WhiterunWorld Skyrim.esm:01A26F)
  5,150 rows, showing 1-2
  ...
```

### A field's value: one row per record

"which / how many <records> with <field> <value>" gives one row per record, with the field and its value:

```powershell
skqe dbq "weapons with damage 99"
skqe dbq "what is the damage of IronSword"
```

```text
* weapons with damage 99
  1 WEAP with Damage exactly 99
  1 rows
  ╭──────────────────────────────────────────┬────────┬───────┬──────╮
  │ record                                   │ field  │ value │ note │
  ├──────────────────────────────────────────┼────────┼───────┼──────┤
  │ Skyrim.esm:012EB7 IronSword "Iron Sword" │ Damage │    99 │      │
  ╰──────────────────────────────────────────┴────────┴───────┴──────╯
```

(99 is the winning copy's damage in the example setup: a plugin there raises IronSword's damage.)

### Which database a question needs

Every family needs the plugin database, the asset database or both. `skqe dbq --list` says which, and a question
asked without the database it needs says so instead of guessing:

```powershell
skqe dbq --list texture
skqe dbq "which meshes use femalehead.dds" --db C:\skqe-work\lo.db
```

```text
  Meshes and textures
   which meshes use {texture}  (needs the assets db)
   ...
```

```text
  That needs an asset database: skqe build-assets, then skqe db use <assets.db>. (It reads as: meshes using texture {texture}.)
```

### Another database for one question

```powershell
skqe dbq "broken references" --db C:\skqe-work\lo.db
skqe dbq "which records use meshes\weapons\iron\longsword.nif" --db C:\skqe-work\lo.db --db C:\skqe-work\assets.db
```

### Test every family against your databases

```powershell
skqe dbq --selftest
```

```text
...
ok      1540 ms  p_search_names  "everything named dragonbone"
ok      1831 ms  p_conditions_with_function  "conditions using GetIsID"
ok        35 ms  b_records_using_file  "which records use meshes\actors\character\character assets\malehead.nif"
ok       457 ms  b_missing_files_of_plugin  "what files is Dawnguard.esm missing"
ok      1166 ms  b_missing_files  "which plugins have missing files"
ok         8 ms  a_archives_of_plugin  "archives of Dawnguard.esm"
75 of 75 tests passed
```

## Teach it your own words

At the console prompt, teach dbq a word in plain English or exactly with keys:

```text
teach women = female                          a word for a word or value it knows
draw a connection between "person", "actor" -> NPC_
teach greatsword = type:WEAP kywd:WeapTypeGreatsword
teach shieldmaidens = race:nord sex:female    (race: and sex: alone mean NPC_)
teach iron gear = type:WEAP,ARMO material:iron
teach pack = word:archive
```

The `draw a connection` line makes both words mean the record type `NPC_`. The keys (a `key:value` filter each):

| Key | Means |
|---|---|
| `type:` | record codes or a type word (`type:WEAP,ARMO`) |
| `kywd:` | a keyword. `kywd:A,B` = A or B; `kywd:A kywd:B` = both |
| `name:` | the name or editor ID contains the text (quote text with spaces) |
| `sex:`, `race:`, `material:` | an NPC's sex or race; a material |
| `word:` | on its own: the word means another word |

`race:` and `sex:` alone mean `NPC_`. Taught words are saved in `%LOCALAPPDATA%\skqe\dbq\taught.json`; edit or delete
entries there to forget them. `/what <word>` (or `skqe dbq --what <word>`) shows what a word means to dbq, in the same
`key:value` form, and whether it is built in or taught:

```text
weapon = type:WEAP  (built in)
```

## History and self-test

Every question is saved, with how it was read, in `%LOCALAPPDATA%\skqe\dbq\history.jsonl`, so the wording can be tuned
from real questions. Nothing leaves your PC. `skqe dbq --selftest` runs every question family's tests against the
databases. The families are `dbq_families.json` next to `skqe.exe` (built into releases).

## Where its files are

| File | In `%LOCALAPPDATA%\skqe\dbq` (or the folder `SKQE_DBQ_STATE` names) |
|---|---|
| `state.json` | the databases `skqe db use` remembers, the last answer and its choices |
| `history.jsonl` | every question asked |
| `taught.json` | words you taught it (`%LOCALAPPDATA%\skqe\dbq\taught.json`) |
| `build.log` | the log of a background `db build` |

The question families and their SQL are in `dbq_families.json` (built into `skqe.exe`, or the copy on disk:
[[Installation#data-files|Installation]]).

## See also
- [[dbq Question List|dbq-Questions]] — every family with a worked example
- [[skqe db|skqe-db]] — `db build`, `db use`
- [[SQL Cookbook|SQL-Cookbook]] — the same questions in SQL
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
