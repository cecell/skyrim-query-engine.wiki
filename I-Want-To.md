# I want to ...

Find your goal, run the command, follow the link for options and copy-paste examples. Paths in angle brackets are
yours to fill in ([[Paths and Shells|Paths-and-Shells]]): `"<Data folder>"` is the Data folder next to SkyrimSE.exe,
`"<plugins.txt>"` usually `$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt`.

## Contents

- [A. Get started](#a-get-started)
- [B. Read one plugin](#b-read-one-plugin)
- [C. Compare and find conflicts](#c-compare-and-find-conflicts)
- [D. Build and maintain databases](#d-build-and-maintain-databases)
- [E. Snapshots and settings](#e-snapshots-and-settings)
- [F. Ask questions in plain English (dbq)](#f-ask-questions-in-plain-english-dbq)
- [G. Files, meshes, textures, mods](#g-files-meshes-textures-mods)
- [H. Load order health](#h-load-order-health)
- [I. Bash tags](#i-bash-tags)
- [J. Edit plugins with skqeedit](#j-edit-plugins-with-skqeedit)
- [K. Scripting and automation](#k-scripting-and-automation)

## A. Get started

- **Check that skqe works and which version / data files it uses** — `skqe --version` → [[Installation|Installation#check-that-it-works]]
- **See every command** — `skqe help` → [[Command Index|Command-Index]]
- **Get help on one command** — `skqe help export` / `skqe export --help` → [[Command Index|Command-Index]]
- **Install skqe and put it on PATH** — unzip, `$env:Path += ";C:\Tools\skqe"` → [[Installation|Installation#put-it-on-path]]
- **Find my game's Data folder and mod manager** — `skqe staging` → [[skqe staging|skqe-staging]]
- **Save my Data / staging folder so I don't type it every time** — `skqe staging --set-data "<Data folder>"` → [[skqe staging|skqe-staging#save-your-folders]]
- **Save default build inputs (Data, plugins.txt, threads)** — `skqe settings set build.data "<Data folder>"` → [[Snapshots and Settings|Snapshots-and-Settings#settings]]
- **Use another pattern catalog** — `--patterns <file>` on any command → [[Installation|Installation#data-files]]
- **Build skqeedit (not in the release zip yet)** — `build.cmd` → [[Building from Source|Building-from-Source]]
- **Learn what FormIDs, field paths and winners mean** — → [[Concepts]]

## B. Read one plugin

- **See a plugin's header (version, flags, next object ID, author)** — `skqe info <plugin>` → [[skqe info|skqe-info]]
- **List a plugin's masters and their indexes** — `skqe info <plugin>` (masters section) → [[skqe info|skqe-info#output]]
- **Count a plugin's records by type** — `skqe info <plugin>` → [[skqe info|skqe-info]]
- **Know whether a plugin is ESM, ESL (light) or localized** — `skqe info <plugin> --json` (`flag_names`, `loads_light`) → [[skqe info|skqe-info#is-it-esm-esl-or-localized]]
- **Get the header as JSON for a script** — `skqe info <plugin> --json --out info.json` → [[skqe info|skqe-info#the-header-as-a-json-file]]
- **See which fields a record type has** — `skqe fields <plugin> WEAP` → [[skqe fields|skqe-fields]]
- **See xEdit's names for those fields** — `skqe fields <plugin> BOOK --names` → [[skqe fields|skqe-fields]]
- **Read one record (every field)** — `skqe export <plugin> --form Skyrim.esm:012EB7` → [[skqe export|skqe-export]]
- **Read chosen fields of every record of a type** — `skqe export <plugin> --type WEAP --fields EDID,FULL,DATA.damage` → [[skqe export|skqe-export]]
- **Export to CSV for a spreadsheet** — `... --csv --out weapons.csv` → [[skqe export|skqe-export#every-weapon-to-a-csv-file]]
- **Export long text (book pages) safely** — `... --psv` → [[skqe export|skqe-export#book-text---psv]]
- **Show names beside coded values (enums, flags, condition functions)** — `... --labels` → [[skqe export|skqe-export#names-beside-coded-values---labels]]
- **Show numbers as the Creation Kit displays them** — `... --display` → [[skqe export|skqe-export#numbers-as-the-creation-kit-shows-them---display]]
- **Read one element of a list field (first keyword)** — `--fields KWDA[0]` → [[skqe export|skqe-export#field-paths]]
- **Read a sub-field across every occurrence (all factions)** — `--fields SNAM.Faction` → [[skqe export|skqe-export#field-paths]]
- **Read every condition of a record** — `--fields CTDA` or `CTDA.func_idx` → [[skqe export|skqe-export#field-paths]]
- **Read records from several plugins at once** — `skqe export A.esm --form .. B.esp --form ..` → [[skqe export|skqe-export#several-plugins-at-once]]
- **Read a long list of forms from a file** — `skqe export --request req.txt --data "<Data folder>"` → [[skqe export|skqe-export#a-long-list-from-a-file]]
- **Take a random sample of records** — `skqe export <plugin> --type NPC_ --limit 25 --random` → [[skqe export|skqe-export#a-random-sample-and-the-same-sample-again]]
- **Repeat the same random sample** — `... --random --seed 42` → [[skqe export|skqe-export#a-random-sample-and-the-same-sample-again]]
- **Read placed references and their positions** — `skqe export <plugin> --type REFR --fields NAME,DATA.pos_x,...` → [[skqe export|skqe-export#placed-references-and-their-positions]]
- **Read leveled list entries** — `skqe export <plugin> --type LVLI --fields EDID,LVLO.reference,LVLO.level` → [[skqe export|skqe-export#leveled-list-entries]]
- **See a record's raw bytes, offsets and sizes** — `skqeedit show <plugin> --form F` → [[Inspect a record|skqeedit-Inspect#bytes-and-offsets-show]]
- **See what a value is, its range, options or flag names** — `skqeedit describe <plugin> --form F --field P` → [[Inspect a record|skqeedit-Inspect#what-a-value-takes-describe]]
- **List a plugin's groups and record headers in file order** — `skqeedit tree <plugin>` → [[Inspect a record|skqeedit-Inspect#groups-and-records-in-file-order-tree]]

## C. Compare and find conflicts

- **Compare two versions of a mod's plugin** — `skqe diff <old> <new> --summary` → [[skqe diff|skqe-diff]]
- **Find every copy of a plugin name in my staging folders and compare them** — `skqe diff --name X.esp --in "<staging folder>"` → [[skqe diff|skqe-diff#every-copy-of-a-plugin-name-in-your-mod-folders]]
- **See the byte-level differences too** — `skqe diff <a> <b> --raw` → [[skqe diff|skqe-diff#the-bytes-too]]
- **Compare unknown/unused fields as well** — `skqe diff <a> <b> --include-unknown` → [[skqe diff|skqe-diff#unknown-and-unused-fields-as-well]]
- **See every copy of a form across my load order and which one wins** — `skqe export --load-order "<plugins.txt>" --data "<Data folder>" --form F` → [[Conflicts and Winners|Conflicts-and-Winners#every-copy-of-a-form-and-the-winner]]
- **See only the fields that differ between those copies** — `... --conflicts` → [[Conflicts and Winners|Conflicts-and-Winners#only-what-differs---conflicts]]
- **Get just the names of the conflicting fields (or "no conflicts")** — `... --conflict-summary` → [[Conflicts and Winners|Conflicts-and-Winners#only-the-names---conflict-summary]]
- **Sweep a whole record type for conflicts** — `... --type NPC_ --conflict-summary` → [[Conflicts and Winners|Conflicts-and-Winners#a-whole-record-type]]
- **Look up many forms across the load order from a file** — `... --form-file forms.txt` → [[Conflicts and Winners|Conflicts-and-Winners#many-forms-from-a-file]]
- **Include inactive plugins** — `... --all-plugins` → [[Conflicts and Winners|Conflicts-and-Winners#inactive-plugins-too]]
- **Use an explicit plugin list instead of plugins.txt** — `skqe export --plugins a.esm,b.esp --data "<Data folder>" --form F` → [[Conflicts and Winners|Conflicts-and-Winners#an-explicit-plugin-list]]
- **Ask who wins / who overrides a form in plain English** — `skqe dbq "who wins IronSword"` → [[skqe dbq|skqe-dbq]]
- **Ask whether two plugins conflict** — `skqe dbq "do A.esp and B.esp conflict"` → [[dbq Question List|dbq-Questions#records-plugins]]
- **List what a plugin overrides** — `skqe dbq "what does A.esp override"` → [[dbq Question List|dbq-Questions#records-plugins]]
- **Find winners and overrides in SQL** — `SELECT ... FROM forms_v` → [[Conflicts and Winners|Conflicts-and-Winners#in-sql]]
- **Compare two databases (same rows?)** — `skqe db compare a.db b.db` → [[skqe db|skqe-db#compare-two-databases-db-compare]]

## D. Build and maintain databases

- **Build both databases for my game in one step** — `skqe db build` → [[skqe db|skqe-db#build-both-for-your-game-db-build]]
- **Build a plugin database of my load order** — `skqe build-db --out lo.db --data "<Data folder>" --load-order "<plugins.txt>"` → [[skqe build-db|skqe-build-db]]
- **Build from an MO2 profile** — `skqe build-db --out mo2.db --data "<Data folder>" --mo2 "<MO2 instance>" --profile <name>` → [[skqe build-db|skqe-build-db#a-mod-organizer-2-profile]]
- **Build from an explicit plugin list** — `skqe build-db --plugins a.esm,b.esp ...` → [[skqe build-db|skqe-build-db#only-the-base-game]]
- **Get a usable database in seconds while the full build runs** — `--early` / `--early-only` → [[skqe build-db|skqe-build-db#a-usable-database-in-seconds]]
- **Build with navmesh / landscape / large-reference tables** — `--with navmesh,landscape` or `skqe db add navmesh --db x.db` → [[skqe build-db|skqe-build-db#navmesh-landscape-and-itm-tables]]
- **Detect ITM records in the database** — `--with itm` or `skqe db add itm --db x.db` → [[skqe build-db|skqe-build-db#navmesh-landscape-and-itm-tables]]
- **Make a smaller database (skip extras or indexes)** — `--skip fts_names,asset_refs` → [[skqe build-db|skqe-build-db#a-smaller-database]]
- **Read strings in another language** — `--language <name>` → [[skqe build-db|skqe-build-db#strings-in-another-language]]
- **Build what skqeedit rebuild needs** — `--with rebuild` → [[skqe build-db|skqe-build-db#what-skqeedit-rebuild-needs]]
- **Bring a database up to date after installing mods** — `skqe db sync --db x.db` → [[skqe db|skqe-db#bring-it-up-to-date-db-sync]]
- **See what a sync would do without doing it** — `skqe db sync --db x.db --dry-run` → [[skqe db|skqe-db#bring-it-up-to-date-db-sync]]
- **Keep databases current automatically while I mod** — `skqe db watch --db x.db --db assets.db` → [[skqe db|skqe-db#keep-it-current-while-you-mod-db-watch]]
- **Add a module or an extra to an existing database** — `skqe db add navmesh --db x.db` → [[skqe db|skqe-db#add-a-module-or-an-extra-later-db-add]]
- **Add or drop an optional index** — `skqe db add idx_ref_base --db x.db` / `skqe db drop ...` → [[skqe db|skqe-db#drop-an-extra-db-drop]]
- **Catalogue every asset file (Data, staging, BSAs)** — `skqe build-assets --out assets.db --data "<Data folder>" --staging auto` → [[skqe build-assets|skqe-build-assets]]
- **Hash every asset file** — `skqe build-assets ... --hash` → [[skqe build-assets|skqe-build-assets#with-file-hashes]]
- **Update an asset database in place** — `skqe assets sync --db assets.db` → [[skqe build-assets|skqe-build-assets#keep-it-up-to-date-skqe-assets-sync]]
- **Compare two asset databases** — `skqe assets compare a.db b.db` → [[skqe build-assets|skqe-build-assets#compare-two-asset-databases-skqe-assets-compare]]
- **Query a database with SQL** — `sqlite3 lo.db "SELECT ..."` → [[SQL Cookbook|SQL-Cookbook]]
- **Join the plugin and asset databases** — `ATTACH` → [[SQL Cookbook|SQL-Cookbook#both-databases-together]]
- **Find out what a column means** — `SELECT ... FROM st_columns` → [[Plugin Database Schema|Plugin-Database-Schema#the-data-dictionary-st_tables-st_columns]]
- **Understand the database's tables and keys** — → [[Plugin Database Schema|Plugin-Database-Schema]]

## E. Snapshots and settings

- **See all my settings and what they mean** — `skqe settings` → [[Snapshots and Settings|Snapshots-and-Settings#settings]]
- **Send builds to one folder automatically** — `skqe settings set output.dir "<folder>"` → [[Snapshots and Settings|Snapshots-and-Settings#settings]]
- **Cap that folder's size (oldest snapshots to the Recycle Bin)** — `skqe settings set output.max_gb 300` → [[Snapshots and Settings|Snapshots-and-Settings#size-limit-old-snapshots-to-the-recycle-bin]]
- **Label a snapshot ("before-patch")** — `skqe build-db --desc "before patch"` → [[Snapshots and Settings|Snapshots-and-Settings#standard-names]]
- **Give the plugin and asset snapshot the same stamp** — `--stamp 2026-11-23_141500` (or `SKQE_BUILD_STAMP`) → [[Snapshots and Settings|Snapshots-and-Settings#one-stamp-for-both-databases]]
- **Write a stats file next to each build** — `skqe settings set diagnostic on` or `--diagnostic` → [[Snapshots and Settings|Snapshots-and-Settings#the-stats-file]]
- **Add a comment to the stats file** — `--comment "<text>"` → [[Snapshots and Settings|Snapshots-and-Settings#the-stats-file]]
- **Use a separate settings file (testing, a second setup)** — `--settings <file>` / `SKQE_SETTINGS_DIR` → [[Snapshots and Settings|Snapshots-and-Settings#another-settings-file]]
- **Reset one setting to its default** — `skqe settings unset <key>` → [[Snapshots and Settings|Snapshots-and-Settings#settings]]

## F. Ask questions in plain English (dbq)

- **Tell dbq which databases to use** — `skqe db use x.db assets.db` → [[skqe db|skqe-db#remember-databases-for-dbq-db-use]]
- **Ask one question** — `skqe dbq "which meshes use femalehead.dds"` → [[skqe dbq|skqe-dbq]]
- **Open the interactive console** — `skqe dbq` → [[skqe dbq|skqe-dbq#the-interactive-console]]
- **Page through a long answer** — `skqe dbq --next` / `--page 3` / `--all` → [[skqe dbq|skqe-dbq]]
- **Narrow the last answer** — `skqe dbq "only missing"` → [[skqe dbq|skqe-dbq]]
- **Pick one of several matches** — `skqe dbq 2` → [[skqe dbq|skqe-dbq#pick-one-of-several-readings]]
- **See every question dbq knows** — `skqe dbq --list` → [[dbq Question List|dbq-Questions]]
- **Find what a word means to dbq** — `skqe dbq --what weapon` → [[skqe dbq|skqe-dbq#what-it-knows]]
- **Get an answer as JSON / CSV** — `skqe dbq "<question>" --json` → [[skqe dbq|skqe-dbq#for-scripts-json-or-csv]]
- **See the SQL behind an answer** — `--sql` → [[skqe dbq|skqe-dbq#the-sql-behind-an-answer]]
- **Test every question against my databases** — `skqe dbq --selftest` → [[skqe dbq|skqe-dbq#test-every-family-against-your-databases]]
- **Find a record by EditorID or name** — `skqe dbq "find IronSword"` / `'everything named "iron sword"'` → [[dbq Question List|dbq-Questions#records-plugins]]
- **Find what uses a record, and what it uses** — `skqe dbq "what uses IronSword"` → [[dbq Question List|dbq-Questions#records-plugins]]
- **Find strings or conditions containing a text** — `skqe dbq "strings containing Ulfric"` → [[dbq Question List|dbq-Questions#records-plugins]]
- **Find records of one type with a flag** — `skqe dbq 'NPC_ with the flag "Unique"'` → [[dbq Question List|dbq-Questions#records-plugins]]

## G. Files, meshes, textures, mods

- **Find a file by name, including inside BSAs** — `skqe search "barenziah"` → [[skqe search|skqe-search]]
- **Find files by wildcard or regex** — `skqe search "armor\iron*.dds"` / `--regex` → [[skqe search|skqe-search#wildcards-and-regular-expressions]]
- **Find which mod a file comes from** — `skqe search "<name>" --all` → [[skqe search|skqe-search#which-mod-a-file-comes-from]]
- **See which copy of a file the game loads** — `skqe search "<name>" --winner` → [[skqe search|skqe-search#which-copy-the-game-loads]]
- **List only files packed in BSAs** — `skqe search "*.hkx" --bsa-only` → [[skqe search|skqe-search#only-packed-files-or-everywhere]]
- **Search outside the usual folders** — `--anywhere` (and `--show-filters`) → [[skqe search|skqe-search#only-packed-files-or-everywhere]]
- **Change where search looks for each file type** — `%LOCALAPPDATA%\skqe\search_filters.txt` → [[skqe search|skqe-search#the-filter-file]]
- **Find every copy of a file / which mods have it (database)** — `skqe dbq "every copy of <file>"` / `"mods with file <file>"` → [[dbq Question List|dbq-Questions#files-assets]]
- **Find which meshes use a texture** — `skqe dbq "which meshes use femalehead.dds"` → [[dbq Question List|dbq-Questions#meshes-and-textures-assets-records-using-texture-both]]
- **Find missing textures and the meshes that need them** — `skqe dbq "which meshes have missing textures"` → [[dbq Question List|dbq-Questions#meshes-and-textures-assets-records-using-texture-both]]
- **List a mesh's textures, triangles, LE/SE type** — `skqe dbq "details of <mesh>"` / `skqeedit nif inspect <mesh>` → [[dbq Question List|dbq-Questions#meshes-and-textures-assets-records-using-texture-both]] / [[Inspect a record|skqeedit-Inspect#a-meshs-facts-nif-inspect]]
- **Find LE-only meshes** — `skqe dbq "which meshes are le"` → [[dbq Question List|dbq-Questions#meshes-and-textures-assets-records-using-texture-both]]
- **List loose files that override BSAs / file conflicts** — `skqe dbq "loose files that override bsas"` → [[dbq Question List|dbq-Questions#archives-assets]]
- **Find which records use a file** — `skqe dbq "which records use <file>"` → [[dbq Question List|dbq-Questions#plugins-and-files]]
- **Find files a plugin needs but nobody provides** — `skqe dbq "what files is <plugin> missing"` → [[dbq Question List|dbq-Questions#plugins-and-files]]
- **Find voice or FaceGen files of a plugin** — `skqe dbq "facegen for <plugin>"` → [[dbq Question List|dbq-Questions#sound-and-voice-assets]]
- **Find which winning file each record's mesh comes from (SQL)** — `ATTACH` + `winning_files` → [[SQL Cookbook|SQL-Cookbook#28-the-winning-file-of-every-mesh-ironsword-names]]

## H. Load order health

- **Find every reference to a form that doesn't exist** — `skqe invalid-refs` → [[skqe invalid-refs|skqe-invalid-refs]]
- **... only in some plugins** — `skqe invalid-refs "a.esp" --plugin "b.esp;c.esp"` → [[skqe invalid-refs|skqe-invalid-refs#only-some-plugins]]
- **... as JSON or CSV** — `--json` / `--csv --out refs.csv` → [[skqe invalid-refs|skqe-invalid-refs#as-csv]]
- **... count per plugin only** — `--summary` → [[skqe invalid-refs|skqe-invalid-refs]]
- **... only the ones something actually uses** — `--used-only` → [[skqe invalid-refs|skqe-invalid-refs#only-what-something-uses-engine-ids-too]]
- **Find plugins with missing masters** — `skqe dbq "missing masters"` → [[Load Order Health|Load-Order-Health#missing-masters]]
- **Find ITM (identical to master) records** — `skqe dbq "itms in <plugin>"` (needs `--with itm`) → [[Load Order Health|Load-Order-Health#itm-records-and-dirty-plugins]]
- **Find dirty plugins** — `skqe dbq "dirty plugins"` → [[Load Order Health|Load-Order-Health#itm-records-and-dirty-plugins]]
- **Find deleted references** — `skqe dbq "deleted records in <plugin>"` → [[Load Order Health|Load-Order-Health#deleted-references-and-navmeshes]]
- **Find plugins that can be ESL-flagged** — `skqe dbq "eslable plugins"` → [[Load Order Health|Load-Order-Health#plugins-that-could-be-esl-flagged]]
- **Check whether one plugin can be compacted to ESL, and what it touches** — `skqeedit eslify plan ...` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#1-plan-read-only]]
- **Find LE plugins / old form versions** — `skqe dbq "le plugins"` / `"plugins with form version 43"` → [[Load Order Health|Load-Order-Health#old-plugins-le-headers-form-versions]]
- **Find leveled-list / template / parent cycles** — `skqeedit check --load-order "<plugins.txt>" --data "<Data folder>" --cycles-only` → [[check and rules|skqeedit-check#cycles]]
- **Scan plugins for errors with advice** — `skqeedit check <plugin> --data "<Data folder>"` → [[check and rules|skqeedit-check]]
- **Find plugins whose HEDR makes low IDs read as Skyrim.esm** — `skqeedit eslify check-headers --data "<Data folder>"` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#old-headers-eslify-check-headers]]
- **List plugins that depend on a plugin** — `skqeedit list-dependents <plugin> --load-order "<plugins.txt>"` / `skqe dbq "dependents of <plugin>"` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#which-plugins-depend-on-it]]
- **See all the checks in one place** — → [[Load Order Health|Load-Order-Health]]

## I. Bash tags

- **Compute a plugin's Wrye Bash tags** — `skqe bash-tags <plugin> --data "<Data folder>"` → [[skqe bash-tags|skqe-bash-tags]]
- **Tag my whole load order into BashTags.csv** — `skqe bash-tags "<plugins.txt>" --data "<Data folder>" --out tags.csv` → [[skqe bash-tags|skqe-bash-tags#the-whole-load-order]]
- **Tag a hand-picked list** — `skqe bash-tags "a.esp;b.esp" --data "<Data folder>"` → [[skqe bash-tags|skqe-bash-tags#a-hand-picked-list]]
- **Use the earlier analyzer's rules** — `--tags-compat analyzer` → [[skqe bash-tags|skqe-bash-tags#a-list-file-with-the-earlier-analyzers-rules]]
- **Include inactive or Bethesda plugins** — `--all-plugins` / `--include-bethesda` → [[skqe bash-tags|skqe-bash-tags#a-bethesda-plugin]]
- **See tags with their evidence (profile)** — `skqeedit profile <plugin> --data "<Data folder>" --json` → [[Analysis tools|skqeedit-Analysis#profile-what-a-mod-does]]

## J. Edit plugins with skqeedit

- **Change one value** — `skqeedit set <plugin> --form F --field DATA.damage --value 9 --out <file>` → [[Ops Reference|skqeedit-Ops]]
- **Change several values of one subrecord at once** — `--field DATA --value '{"value":3000,"weight":8.5}'` → [[Ops Reference|skqeedit-Ops#quick-examples-flag-form]]
- **Change a flag on every record of a type** — `skqeedit set <plugin> --type NPC_ --field ACBS.flags --value '{"remove":[..]}'` → [[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqeedit]]
- **Try an edit without writing** — `--dry-run` → [[skqeedit Overview|skqeedit-Overview]]
- **Run a list of edits from a file** — `skqeedit apply <plugin> --ops ops.json --out <file>` → [[skqeedit Overview|skqeedit-Overview#ops-in-a-file-apply]]
- **Answer a question an op asks (cell_crossing...)** — `--confirm cell_crossing` → [[skqeedit Overview|skqeedit-Overview#refusals-force-and-questions]]
- **Edit a record from a menu** — `skqeedit edit <plugin> --form F` → [[Inspect a record|skqeedit-Inspect#edit-a-record-from-a-menu-edit]]
- **Add a master** — `skqeedit add-master <plugin> --name Dawnguard.esm --data "<Data folder>" --out <file>` → [[Masters and Records|skqeedit-Masters-and-Records#add-a-master]]
- **Remove a master (or redirect its records to another)** — `skqeedit remove-master <plugin> --name X.esm [--redirect Y.esm]` → [[Masters and Records|skqeedit-Masters-and-Records#remove-a-master]]
- **Remove unused masters** — `skqeedit clean-masters <plugin> --data ... --out <file>` → [[Masters and Records|skqeedit-Masters-and-Records#remove-masters-it-doesnt-need]]
- **Sort masters into load order** — `skqeedit sort-masters <plugin> --data "<Data folder>" --out <file>` → [[Masters and Records|skqeedit-Masters-and-Records#sort-masters-into-load-order]]
- **Copy a record into my plugin as an override** — `skqeedit copy-as-override <plugin> --from <source> --form F --data ... --out <file>` → [[Masters and Records|skqeedit-Masters-and-Records#copy-a-record-into-your-plugin]]
- **Copy a record as a new record** — `skqeedit copy-as-new <plugin> --from <source> --form F --edid New ...` → [[Masters and Records|skqeedit-Masters-and-Records#copy-a-record-into-your-plugin]]
- **Duplicate a record / change its FormID** — `skqeedit duplicate ...` / `change-formid ...` → [[Masters and Records|skqeedit-Masters-and-Records#duplicate-a-record-or-give-it-another-formid]]
- **Delete a record or remove an override** — `skqeedit delete-record ...` / `remove-override ...` → [[Masters and Records|skqeedit-Masters-and-Records#delete-a-record-or-remove-an-override]]
- **Add a new record** — `skqeedit add-record <plugin> --type WEAP --edid MySword` → [[Ops Reference|skqeedit-Ops#quick-examples-flag-form]]
- **Add or remove a subrecord, or a keyword** — `add-sub`, `remove-sub`, `add-item` → [[Ops Reference|skqeedit-Ops#quick-examples-flag-form]]
- **Move a placed reference** — `skqeedit move-ref <plugin> --form F --position '[x,y,z]'` → [[Masters and Records|skqeedit-Masters-and-Records#move-a-placed-reference]]
- **Create a new empty plugin** — `skqeedit new-plugin <file> --master Skyrim.esm --esl` → [[Masters and Records|skqeedit-Masters-and-Records#a-new-empty-plugin]]
- **Set author / description / ESM / ESL flags in the header** — `skqeedit set-header <plugin> --author "<text>" ...` → [[Masters and Records|skqeedit-Masters-and-Records#set-the-header]]
- **Renumber a plugin's records** — `skqeedit renumber <plugin> --start 000900 --out <file>` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#renumber-from-a-start-id]]
- **Compact a plugin to the light range and flag it ESL** — `skqeedit compact-light <plugin> --esl --out <file>` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#compact-a-plugin-to-the-light-range]]
- **... and update every plugin that depends on it** — `--dependents --load-order "<plugins.txt>" --data "<Data folder>"` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#update-the-plugins-that-depend-on-it]]
- **Update a patch after its master was renumbered** — `skqeedit apply-map <patch> --map <map> --target-file <compacted>` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#apply-a-map-to-a-dependent]]
- **ESLify safely into a mod folder of its own** — `skqeedit eslify run --data "<Data folder>" --plugin X.esp --out "<out folder>"` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#2-run]]
- **Fix a patch installed after ESLifying its master** — `skqeedit eslify patch --data "<Data folder>" --plugin <patch> --out "<out folder>"` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#a-patch-installed-later-eslify-patch]]
- **Check old ESLify maps still fit** — `skqeedit eslify scan --data "<Data folder>"` → [[Renumber and ESL|skqeedit-Renumber-and-ESL#check-earlier-maps-eslify-scan]]
- **Clean a plugin (ITMs, deleted references)** — `skqeedit clean <plugin> --data "<Data folder>" --out <file>` → [[Cleaning|skqeedit-Cleaning#clean-itms-and-deleted-references]]
- **Remove only ITMs / only undelete references** — `skqeedit clean-itm ...` / `undelete-refs ...` → [[Cleaning|skqeedit-Cleaning#only-itms-clean-itm]]
- **Fix what check found** — `skqeedit check <plugin> --fix --out <file>` → [[Cleaning|skqeedit-Cleaning#fix-what-check-found-check---fix]]
- **Find why a reference must stay persistent** — `skqeedit why <plugin> --form F --load-order "<plugins.txt>" --data "<Data folder>"` → [[Inspect a record|skqeedit-Inspect#why-a-reference-must-be-persistent]]
- **Move a navmesh vertex / finalize a cell's navmesh** — `skqeedit move-vertex ...` / `finalize-navmesh ...` → [[Navmesh|skqeedit-Navmesh#move-vertices-and-edges]]
- **Drop or delete a navmesh in a patch** — `skqeedit drop-navmesh ...` / `delete-navmesh ...` → [[Navmesh|skqeedit-Navmesh#drop-undelete-or-delete-a-navmesh]]
- **Report navmesh problems over many plugins** — `skqeedit navmesh-report <folder> --out <folder>` → [[Navmesh|skqeedit-Navmesh#reports-over-many-plugins]]
- **Add or change a script property** — `skqeedit vmad-add-property <plugin> --form F --script S --property P --type Int --value 5` → [[Ops Reference|skqeedit-Ops#scripts-and-conditions]]
- **Add or move a condition** — `skqeedit add-condition <plugin> --form F --condition '{...}'` / `move-condition` → [[Ops Reference|skqeedit-Ops#scripts-and-conditions]]
- **Localize / delocalize a plugin's strings** — `skqeedit localize ...` / `delocalize ...` → [[Ops Reference|skqeedit-Ops]]
- **Convert a plugin's text to UTF-8** — `skqeedit convert-text-utf8 <plugin> --out <file>` → [[Ops Reference|skqeedit-Ops]]
- **Upgrade an LE plugin's header and records** — `skqeedit upgrade-le <plugin> --data "<Data folder>" --out <file>` → [[Ops Reference|skqeedit-Ops]]
- **Rebuild what the Creation Kit rewrites on save (world bounds, INFO order...)** — `skqeedit regenerate <plugin> --what all --data ...` → [[Ops Reference|skqeedit-Ops#every-op]]
- **Write a plugin's .seq file** — `skqeedit generate-seq <plugin> --out-dir <folder>` → [[Analysis tools|skqeedit-Analysis#generate-seq-a-plugins-seq-file]]
- **Profile what a mod does** — `skqeedit profile <plugin> --data "<Data folder>"` → [[Analysis tools|skqeedit-Analysis#profile-what-a-mod-does]]
- **See what a patch's author decided per field** — `skqeedit patch-decisions <plugin> --data "<Data folder>" --db out.db` → [[Analysis tools|skqeedit-Analysis#patch-decisions-what-a-patchs-author-decided]]
- **Compare a predicted bashed patch with the real one** — `skqeedit bashed-patch compare ...` → [[Analysis tools|skqeedit-Analysis#bashed-patch-compare]]
- **Self-test the reader and writer on a plugin** — `skqeedit selfcheck` / `roundtrip` / `mastercheck` → [[Analysis tools|skqeedit-Analysis#rebuild-mastercheck-selfcheck-roundtrip]]
- **Look up an error code** — → [[Ops Reference|skqeedit-Ops#error-codes]]

## K. Scripting and automation

- **Read any command's output in PowerShell** — `skqe info <plugin> --json | ConvertFrom-Json` → [[Scripting with JSON|Scripting-with-JSON#powershell]]
- **Filter JSON with jq in Git Bash** — `skqe export ... | jq ...` → [[Scripting with JSON|Scripting-with-JSON#git-bash-with-jq]]
- **Call skqe from Python** — `subprocess.run([...])` + `json.loads` → [[Scripting with JSON|Scripting-with-JSON#python]]
- **Feed forms from stdin** — `--request -` / `--form-file -` → [[Scripting with JSON|Scripting-with-JSON#feed-forms-from-standard-input]]
- **Keep counts and progress out of my data** — they go to stderr → [[Scripting with JSON|Scripting-with-JSON]]
- **Check success in a script** — exit codes 0 / 1 / 2 → [[Scripting with JSON|Scripting-with-JSON]]
- **Get dbq answers as data** — `skqe dbq "<q>" --json` → [[Scripting with JSON|Scripting-with-JSON]]
- **Get skqeedit results as data** — every op prints JSON (`ok`, `changes`, `code`) → [[skqeedit Overview|skqeedit-Overview#the-result]]
- **Fix accented letters in PowerShell output** — `[Console]::OutputEncoding = [Text.Encoding]::UTF8` → [[Scripting with JSON|Scripting-with-JSON#accented-text-in-powershell]]
- **Pass JSON to skqeedit (PowerShell 7, Command Prompt, PowerShell 5.1)** — `'{"remove":["Unique"]}'` in PowerShell 7 → [[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqeedit]]
- **Run the examples in Command Prompt (cmd.exe)** — `%LOCALAPPDATA%`, double quotes → [[Paths and Shells|Paths-and-Shells#command-prompt-cmdexe]]
- **Get around the command-line length limit** — `--request` / `--form-file` → [[Paths and Shells|Paths-and-Shells#long-lists-the-command-line-limit]]
- **Fix a problem** — → [[Troubleshooting and FAQ|Troubleshooting]]
