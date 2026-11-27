# Glossary

Short definitions of the words these pages use.

## What it does

| Word | Means |
|---|---|
| **asset** | a file the game loads besides plugins: meshes (`.nif`), textures (`.dds`), sounds, scripts (`.pex`), animations (`.hkx`)... |
| **bash tag** | a word Wrye Bash reads to know which kinds of changes of a plugin to merge into its Bashed Patch (`Names`, `Stats`, `Relev`...). [[skqe bash-tags|skqe-bash-tags]] |
| **BSA** | a Bethesda archive: many asset files packed in one file. A plugin's own BSA loads with it |
| **deleted reference** | a placed reference an override marks deleted; it can crash the game when something still points at it. [[Cleaning|skqeedit-Cleaning]] |
| **ESL / light plugin** | a plugin with the ESL flag (or a `.esl` file): it shares one load-order slot with other light plugins and may hold at most 4,095 own records (2,048 in the usual 0x800-0xFFF range) |
| **ESM** | the master flag: the plugin loads with the masters, before other plugins |
| **extra** (database) | a part of a plugin database built from the database itself (name search, plugin facts, invalid references, asset references, indexes); on by default, `--skip` to leave out |
| **field / field path** | a subrecord, and the path to a value in it: `DATA.damage`. [[Concepts#field-paths|Concepts]] |
| **form** | anything a plugin defines: a weapon, an NPC, a cell, a placed object... identified by a FormID |
| **form_key** | a plugin database's number for a form: owner `plugin_no` × 16777216 + object ID |
| **form version** | the version of a record's layout, in its header: 44 for SE, 43 or older for LE |
| **FormID** | a form's ID. skqe writes it `Owner.esm:XXXXXX`, never as the raw stored number. [[Concepts#formids-ownerexxxxxx|Concepts]] |
| **HEDR** | the plugin header's version: 0.94 (LE), 1.70, 1.71 (1.71 allows object IDs below 0x800) |
| **ITM** | identical to master: an override that changes nothing, which can still undo another mod's change. [[Load Order Health|Load-Order-Health]] |
| **load order** | the order the game loads plugins: base masters, `Skyrim.ccc`, plugins.txt's active plugins, masters first |
| **localized** | a plugin whose names and descriptions are in string tables (`Strings\`) instead of the plugin |
| **master** | a plugin another plugin depends on (lists in its header); its forms can be overridden |
| **module** (database) | an optional part of a plugin database read from the plugins (navmesh, landscape, large references); `--with` or `skqe db add` |
| **navmesh** | the walkable surface actors path on, per cell (NAVM records), and its index (NAVI). [[Navmesh|skqeedit-Navmesh]] |
| **object ID** | the low 24 bits of a FormID (12 in a light plugin): `012EB7` |
| **override** | a plugin's own copy of a form another plugin owns |
| **persistent reference** | a placed reference the game keeps loaded everywhere (record flag 0x400); some reasons require it. [[Inspect a record|skqeedit-Inspect#why-a-reference-must-be-persistent]] |
| **placed reference** | an object placed in a cell (REFR, ACHR and the other placed types) |
| **plugin_no** | a plugin's number in one database (not its load order position) |
| **record / record type** | one form's data in a plugin; its type is a 4-letter signature (`WEAP`, `NPC_`) |
| **snapshot** | a database built into the output folder with a dated standard name. [[Snapshots and Settings|Snapshots-and-Settings]] |
| **staging folder** | where your mod manager keeps each mod's files before deploying them into Data. [[skqe staging|skqe-staging]] |
| **subrecord** | one field of a record, with a 4-letter signature (`EDID`, `FULL`, `DATA`) |
| **winner** | the copy of a form (or the copy of a file) the game uses: the one loaded last |

## See also
- [[Concepts]] — the ideas in more detail
- [[Command Index|Command-Index]]
