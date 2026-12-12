# Command Index

Every command and option of skqe and skqe-w (main after 0.98.1, for the next release), one line each, with the page that explains it.

## What it does

The tables follow the help texts (`skqe help <command>`, `skqe-w help`, `skqe-w ops`). Where a page has the
details, the command links to it. Tasks instead of commands: [[I want to ...|I-Want-To]].

## skqe

| Command | Does | Page |
|---|---|---|
| `skqe info <plugin>` | header, masters, record counts by type | [[skqe-info]] |
| `skqe fields <plugin> <TYPE>` | the fields a record type has | [[skqe-fields]] |
| `skqe export <plugin> ...` | chosen fields of chosen records; several plugins; across a load order | [[skqe-export]], [[Conflicts-and-Winners]] |
| `skqe diff <copy> <copy>...` | what differs between copies of a plugin | [[skqe-diff]] |
| `skqe dump-strings <plugin>...` | the text of every localized field as JSON, by form and by distinct text | [[skqe-dump-strings]] |
| `skqe corpus build\|cell\|who` | index a mod collection (many copies, no load order); which mods touch a cell or a form | [[skqe-corpus]] |
| `skqe bash-tags <input>` / `skqe --bash-tags` | Wrye Bash tags as BashTags.csv | [[skqe-bash-tags]] |
| `skqe invalid-refs [plugin..]` | references to forms that don't exist | [[skqe-invalid-refs]] |
| `skqe settings [list\|get\|set\|unset]` | saved settings | [[Snapshots-and-Settings]] |
| `skqe build-db` | a whole load order as SQLite | [[skqe-build-db]] |
| `skqe db build\|use\|add\|drop\|sync\|watch\|compare` | build both databases, remember them, add modules, keep current, compare | [[skqe-db]] |
| `skqe dbq ["question"]` | ask a database in plain English | [[skqe-dbq]], [[dbq-Questions]] |
| `skqe build-assets` | every asset file as SQLite | [[skqe-build-assets]] |
| `skqe assets sync\|compare` | update / compare an asset database | [[skqe-build-assets]] |
| `skqe search <text>` | files by name in Data, BSAs, staging | [[skqe-search]] |
| `skqe staging` | where the mod manager keeps the mods | [[skqe-staging]] |
| `skqe help [command]`, `skqe <command> --help` | the help texts | [[Installation]] |
| `skqe --version` | version and which data files are in use | [[Installation]] |

**On every command:** `--patterns <file>` (another pattern catalog), `--settings <file>` (another settings file).
**Environment variables:** `SKQE_DATA` (folder of the data files), `SKQE_SETTINGS_DIR` (folder of settings.json),
`SKQE_DBQ_STATE` (dbq's state folder), `SKQE_BUILD_STAMP` (snapshot stamp).

### skqe info

| Option | Meaning |
|---|---|
| `--json` | one JSON object |
| `--out <file>` | write to a file |

### skqe fields

| Option | Meaning |
|---|---|
| `--names` | xEdit's name for each field |

(Its help mentions `--fields` only as `skqe export --fields`.)

### skqe export

| Option | Meaning |
|---|---|
| `--form F,..` | only these forms (stored FormID or `Owner:ObjectID`) |
| `--type T,..` | only these record types |
| `--fields P,..` | only these field paths |
| `--request <file\|->` | plugins and forms from a file |
| `--data <folder>` | where plugins named alone are found |
| `--limit N`, `--random`, `--seed S` | at most N records per plugin; at random; repeatably |
| `--json`, `--csv`, `--psv` | output format |
| `--labels` | names beside coded values |
| `--display` | values as the Creation Kit shows them |
| `--out <file>` | write to a file |
| `--load-order <file>`, `--plugins a,b` | every copy across a load order |
| `--form-file <file\|->` | forms for a load order from a file |
| `--conflicts`, `--conflict-summary` | only what differs |
| `--active-only`, `--all-plugins` | active plugins (default), or every listed plugin |

### skqe diff

| Option | Meaning |
|---|---|
| `--name X.esp --in <folder>` | every copy of a name below folders |
| `--type`, `--form`, `--form-file`, `--fields` | what to compare |
| `--summary` | field names only |
| `--raw` | the bytes too |
| `--include-unknown` | unknown and unused fields too |
| `--out <file>` | write to a file |

(Its help mentions `export --conflicts` for comparison.)

### skqe dump-strings

| Option | Meaning |
|---|---|
| `<plugin>...` | one or more plugins |
| `--out-dir <folder>`, `--name <base>` | where the two JSON files go, and their base name |
| `--language <name>` | the string tables of localized plugins |
| `--similarity <r>` | how alike two texts must be to count as similar (default 0.95) |
| `--threads <n>` | threads for the similarity search |
| `--no-by-form`, `--no-by-string` | leave out one of the two files |
| `--no-forms`, `--no-similar` | in the by-string file: leave out the forms; leave out the similar texts (the slow part) |
| `--quiet` | no summary |

### skqe corpus

| Command / option | Meaning |
|---|---|
| `corpus build --in <folder> --out <db> [--threads N] [--reference <Data>] [--quiet]` | index every plugin copy under a folder (record headers) |
| `corpus build --full ... [--sample N]` | the complete dump of every field; `--sample N`: only N copies |
| `corpus cell <cell> --db <db> [--type T,..\|placed] [--summary] [--with-reference] [--json\|--csv] [--out <file>] [--explain]` | every copy that adds or edits records in a cell |
| `corpus who <Owner:ID> --db <db> [--type T,..] [--json\|--csv]` | every copy that adds or edits a form |
| `corpus pg-schema`, `corpus add <plugin> [--arch-out <id>] [--share-root <folder>]`, `corpus add-files [--share-root <folder>] [--kinds dds,nif,..] [--threads N]`, `--db <conninfo>` | the project's own PostgreSQL corpus; only in a source build with `SKQE_PG` ([[skqe-corpus#postgresql-commands-source-builds-only]]) |
| `--reference <Data>` | also index the Bethesda masters and Creation Club plugins as reference rows |
| `--explain` | with a `--full` database, print the query plan |

### skqe bash-tags

| Option | Meaning |
|---|---|
| `--data <folder>` | the Data folder |
| `--load-order <file>` | plugins.txt for picking the overridden copy |
| `--out <file>` | the CSV file (never in Data or the game folder) |
| `--tags-compat analyzer` | the earlier analyzer's rules |
| `--all-plugins` | every plugin a `.txt` lists |
| `--threads N`, `--pending-mb N` | threads; memory bound |
| `--include-bethesda` | scan the Bethesda plugins too |
| `--patterns <file>` | pattern catalog |

(Its help mentions `skqe-w profile --bash-tags-csv`, the same engine.)

### skqe invalid-refs

| Option | Meaning |
|---|---|
| `[plugin..]`, `--plugin a.esp;b.esp` | only these plugins' references |
| `--db <file>` | the database to read |
| `--json`, `--csv`, `--summary` | output |
| `--used-only` | only references held by used records |
| `--include-engine-ids` | keep Skyrim.esm IDs below 000800 |
| `--out <file>` | write to a file |

### skqe settings

| Command / key | Meaning |
|---|---|
| `skqe settings` / `list`, `get <key>`, `set <key> <v>`, `unset <key>` | list / read / change / remove |
| `output.dir`, `output.max_gb`, `diagnostic` | output folder, its size limit, the stats file |
| `build.data`, `build.load_order`, `build.threads`, `build.staging`, `build.mo2`, `build.profile`, `build.manager` | defaults for `--data`, `--load-order`, `--threads`, `--staging`, `--mo2`, `--profile`, `--manager` of build-db / build-assets |
| `watch.mode` | db watch: auto or ask |
| `data`, `staging` | the folders `skqe staging --set-data` / `--set-staging` saved |

(Its help also names `--settings`, `--diagnostic` / `--no-diagnostic`, `db build --in`, `--plugins`, `--out`.)

### skqe build-db

| Option | Meaning |
|---|---|
| `--out <file.db\|folder>` | the database (a folder or none: a standard name) |
| `--data <folder>` | the Data folder |
| `--load-order <file>`, `--plugins a,b` | the load order |
| `--mo2 <instance> --profile <name>` | an MO2 setup |
| `--language <name>` | strings language |
| `--with m1,m2`, `--skip e1,e2` | optional modules; leave out extras |
| `--threads <n>`, `--quiet` | threads; no progress |
| `--early`, `--no-early`, `--early-only` | the early database |
| `--desc`, `--stamp` | snapshot name |
| `--diagnostic`, `--no-diagnostic`, `--comment` | the stats file |

(Its help also names `--display`, `--db` from other commands.)

### skqe db

| Subcommand / option | Meaning |
|---|---|
| `db build [--in data\|local\|<folder>] [--threads n] [--plugins-only\|--assets-only]` | both databases for your game |
| `db use <file.db>.. [--only] [--clear]` | remember databases for dbq |
| `db add <module>,.. --db <file> [--threads n] [--quiet]` | add a module or extra |
| `db drop <extra>,.. --db <file>` | drop an extra |
| `db sync --db <file> [--data] [--load-order\|--plugins] [--dry-run] [--no-rebuild] [--max-share pct] [--analyze] [--json] [--threads n] [--quiet]` | bring up to date |
| `db watch --db <file>.. [--auto\|--ask] [--quiet-ms n] [--once] [--for seconds]`, `--set-mode auto\|ask` | keep current |
| `db compare <a.db> <b.db>` | same rows? |

(Its help also names `--mo2`, `--set-data`, `--skip` in passing.)

### skqe dbq

| Option | Meaning |
|---|---|
| `"question"`, none = console | ask |
| `--next`, `--prev`, `--page N`, `--all` | page |
| `<number>` | pick a choice |
| `--list [word]`, `--what <word>` | what it knows |
| `--db <file>` | a database for this question |
| `--limit N` | rows per page |
| `--json`, `--csv` | for scripts |
| `--sql`, `--new`, `--ascii`, `--selftest` | show SQL; not a follow-up; plain lines; self-test |

(Its help also names `db build --in`.) In the console: `/sql`, `/csv`, `/json`, `/good`, `/bad`, `/what <word>`, and
`teach <word> = key:value ...` ([[skqe-dbq#teach-it-your-own-words]]).

### skqe build-assets and skqe assets

| Option | Meaning |
|---|---|
| `--out <file.db\|folder>` | the database |
| `--data <folder>` | the Data folder |
| `--staging <root>\|auto`, `--manager vortex\|mo2` | staging folder |
| `--mo2 <instance> --profile <name>` | MO2 |
| `--load-order <file>` | plugins.txt |
| `--hash` | SHA-256 of every file |
| `--skip e1,e2` | leave out extras |
| `--threads <n>`, `--quiet` | threads; no progress |
| `--desc`, `--stamp`, `--diagnostic`, `--no-diagnostic`, `--comment` | snapshot name, stats file |
| `assets sync --db <file> [--data] [--staging\|--mo2 --profile] [--load-order] [--threads] [--dry-run] [--no-rebuild] [--quiet]` | update in place |
| `assets compare <a.db> <b.db>` | same contents? |

### skqe search

| Option | Meaning |
|---|---|
| `--regex` | a regular expression |
| `--all`, `--staging <folder>`, `--manager` | the staging folder too |
| `--winner`, `--load-order <f>` | the copy the game uses |
| `--anywhere`, `--bsa-only` | ignore the filters; only packed files |
| `--data <folder>` | the Data folder |
| `--limit N`, `--json`, `--threads n` | limit; JSON; threads |
| `--show-filters` | the filter file in use |

### skqe staging

| Option | Meaning |
|---|---|
| `--data <folder>`, `--manager vortex\|mo2`, `--json` | detect |
| `--set-data <folder>`, `--set-staging <folder>`, `--clear`, `--show` | saved folders |

(Its help mentions `--staging` on other commands.)

## skqe-w

| Command | Does | Page |
|---|---|---|
| `skqe-w <op> <plugin> --key value ...` | one op from flags | [[skqe-w-Overview]], [[skqe-w-Ops]] |
| `skqe-w apply <plugin> --ops ops.json` | a list of ops | [[skqe-w-Overview]] |
| `skqe-w ops` | every op with its arguments | [[skqe-w-Ops]] |
| `skqe-w check <plugin\|folder>...` | scan and advise | [[skqe-w-check]] |
| `skqe-w check <plugin> --fix [CODE,..]` | fix findings | [[skqe-w-Cleaning]] |
| `skqe-w check-assets <folder\|file\|archive\|plugin>...` | asset files the game cannot use (file mode) | [[skqe-w-check-assets]] |
| `skqe-w check-assets --plugin-db <x_plugin.db> --assets-db <x_assets.db>`, `check-assets --build` | the same, only for files the game provably loads, with the chain that loads each | [[skqe-w-check-assets]] |
| `skqe-w rules [--all] [--json]` | the validation rules | [[skqe-w-check]] |
| `skqe-w show <plugin> [--form F]` | bytes and offsets | [[skqe-w-Inspect]] |
| `skqe-w log [filters] [output]` | the operation journal: what the ops saved changed; `--rollback-plan` | [[skqe-w-Log]] |
| `skqe-w strings decompile\|compile` | localized string tables as editable JSON and back | [[skqe-w-Strings]] |
| `skqe-w describe <plugin> --form F [--field P] [--json] [--full]`, `describe --type T --field P` | what a value takes | [[skqe-w-Inspect]] |
| `skqe-w why <plugin> --form F` | why a reference must be persistent | [[skqe-w-Inspect]] |
| `skqe-w edit <plugin> --form F` | a terminal menu over one record | [[skqe-w-Inspect]] |
| `skqe-w tree <plugin>` | groups and records in file order | [[skqe-w-Inspect]] |
| `skqe-w nif inspect <mesh>`, `skqe-w nif version` | a mesh's facts | [[skqe-w-Inspect]] |
| `skqe-w new-plugin <file>` | a new empty plugin | [[skqe-w-Masters-and-Records]] |
| `skqe-w list-dependents <plugin> --load-order ...` | plugins that have it as a master | [[skqe-w-Masters-and-Records]] |
| `skqe-w eslify plan\|plan-check\|run\|verify\|scan\|patch\|check-headers` | ESLify workflow | [[skqe-w-Renumber-and-ESL]] |
| `skqe-w navmesh-report`, `skqe-w navmesh-world` | navmesh reports | [[skqe-w-Navmesh]] |
| `skqe-w profile`, `patch-decisions`, `bashed-patch compare`, `generate-seq`, `rebuild`, `mastercheck`, `selfcheck`, `roundtrip`, `placement-proof` | research tools | [[skqe-w-Analysis]] |
| `skqe-w --version` | version and NIF library | [[Installation]] |

### Options of every command that saves

| Option | Meaning |
|---|---|
| `--journal <folder>`, `--no-journal` | another journal folder; write nothing to the journal for this call ([[skqe-w-Log]]) |
| `--journal-records N` | an op that changes more than N records (default 2,000) is journaled record by record |

### Options of the ops and apply

| Option | Meaning |
|---|---|
| `--out <file>`, `--dry-run`, `--overwrite` | write / report / replace an existing output |
| `--data <folder>`, `--load-order <file>` | the masters' files; the order of independent masters |
| `--key value` | any op key (`--form`, `--field`, `--value`, `--type`, `--sig`, `--name`, `--item`, ...); every op has this flag form |
| `--condition '{...}'` | a nested value as JSON text (add-condition; likewise a property `--value` of the vmad ops) |
| `--text T` | a value that is text even if it looks like a number |
| `--confirm KIND,..` | answer a question (cell_crossing, unknown_area, persistence_needed, make_persistent) |
| `--force` | pass a refusal that says force |
| `--ops <file>` | (apply) the op list |
| `--map <file>`, `--map-doc <file>`, `--no-map-doc`, `--target-file <file>`, `--force-identity`, `--force-possible` | apply-map |
| `--dependents`, `--allow-missing`, `--accept-injections <patch>` | update dependents (apply-map, compact-light, renumber) |
| `--esl` | (compact-light) set the ESL flag |
| `--start <hex>` | (renumber) the first new ID |

### Options of the read-only commands

| Option | Of | Meaning |
|---|---|---|
| `--json`, `--csv <file>`, `--summary` | check | output |
| `--validation error\|warning\|info\|off`, `--no-validation`, `--rule ID,..`, `--strict` | check | validation rules |
| `--cycles-only`, `--fix` | check | cycles only; fix |
| `--tier 2-4`, `--strict`, `--json`, `--csv <file>`, `--summary`, `--threads N`, `--list-checks` | check-assets | tiers to show; exit 1 on tier 3 too; output; the checks |
| `--data <folder>` | check-assets | file mode: where a bare plugin name is looked for |
| `--plugin-db <x_plugin.db>`, `--assets-db <x_assets.db>`, `--loaded proven\|possible\|all` | check-assets | database mode; which `loaded` levels to show |
| `--build`, `--data <Data>`, `--load-order <plugins.txt>`, `--out-dir <folder>` | check-assets | build the pair first |
| `--all` | rules, patch-decisions, navmesh-world | everything |
| `--form F`, `--field P`, `--type T`, `--full` | show, describe | which record, which value |
| `--db <x.db>` | why, edit, patch-decisions, rebuild | a database |
| `--keep-going`, `--ascii`, `--no-color` | edit | script input; plain lines |
| `--what <sections>`, `--game-winner` | nif inspect | sections; the copy the game loads |
| `--version <1.70>`, `--master X`, `--esm`, `--esl`, `--localized`, `--author T`, `--description T` | new-plugin | the new header |
| `--plugin X.esp`, `--all-plugins`, `--overlay <folder>`, `--out-plan <dir>`, `--compacted <folder>`, `--report <file>`, `--pex <exe>`, `--no-scripts`, `--replace-catalog-map`, `--mod <folder>` | eslify | see [[skqe-w-Renumber-and-ESL]] |
| `--list <file>`, `--shard i/n`, `--no-overlap`, `--no-rules`, `--cap N` | navmesh-report | |
| `--plugins <list>`, `--member N`, `--mirrors`, `--flip` | navmesh-world | |
| `--bash-tags-csv <file>`, `--tag-lists`, `--tags-compat analyzer`, `--base-copy`, `--include-bethesda`, `--pending-mb`, `--no-itm`, `--no-tags`, `--tags <csv>`, `--itm-masters`, `--evidence N`, `--ccc <file>`, `--threads N` | profile | |
| `--csv-dir`, `--slice`, `--max-value-bytes`, `--append` | patch-decisions | |
| `--input <config.json>`, `--patch <file>`, `--winner-only`, `--no-carry-compression`, `--mergers 315\|dev` | bashed-patch compare | |
| `--out-dir <folder>` | generate-seq, rebuild | |
| `--name P`, `--smallest N`, `--offset N`, `--keep-all`, `--no-compare`, `--patterns` | rebuild | |
| `--recompress` | roundtrip | |
| `--last N`, `--since T`, `--until T`, `--op NAME`, `--op-id ID`, `--batch ID`, `--plugin P`, `--form F`, `--edid E`, `--type T`, `--field F`, `--cause asked\|ripple`, `--status refused\|saved`, `--code C` | log | filters |
| `--json`, `--csv`, `--entries`, `--raw`, `--rollback-plan [--out F] [--force]` | log | output; undo plan |
| `--language <name>`, `--out <file.json>`, `--out-dir <folder>`, `--name <base>`, `--overwrite` | strings | decompile / compile |

(`skqe-w help` also names `build-db --with rebuild`.)

## See also
- [[I want to ...|I-Want-To]] — by task
- [[Glossary]]
