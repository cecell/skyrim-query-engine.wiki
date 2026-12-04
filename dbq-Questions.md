# dbq Question List

Every question family [[skqe dbq|skqe-dbq]] knows in 0.98, grouped as `skqe dbq --list` groups them, each with a
worked example that answers on a typical setup, and the database it needs.

## What it does

A family is a sentence with slots: `which meshes use {texture}`. Put a name in the slot and ask. Slots take names,
not exact paths, where that makes sense (`femalehead.dds` finds every file of that name); when a name matches
several things dbq asks which one you meant ([[skqe dbq|skqe-dbq#pick-one-of-several-readings]]).

**Needs:** (`skqe dbq --list` prints it after each family, as `(needs the plugins db)`) *plugins* = a plugin database ([[skqe build-db|skqe-build-db]]); *assets* = an asset database
([[skqe build-assets|skqe-build-assets]]); *both*. Remember them with `skqe db use` or pass `--db`.

`skqe dbq --list` prints this list, with an example of each, from your copy of `dbq_families.json`; the families may
grow between versions.

Your own words: at the console, `teach greatsword = type:WEAP kywd:WeapTypeGreatsword` makes a word stand for a
filter (`type:`, `kywd:`, `name:`, `sex:`, `race:`, `material:`, `word:`). Taught words go to
`%LOCALAPPDATA%\skqe\dbq\taught.json`, and `/what <word>` shows what a word means
([[Teach it your own words|skqe-dbq#teach-it-your-own-words]]). `kywd:A,B` means A or B; `kywd:A kywd:B` means both.

## Quick examples

```powershell
skqe dbq --list
skqe dbq "which meshes use femalehead.dds"
```

## Files (assets)

| Family | Example |
|---|---|
| find {file} | `skqe dbq "find femalehead.dds"` |
| every copy of {file} | `skqe dbq "every copy of femalehead.dds"` |
| which copy of {file} wins | `skqe dbq "which copy of femalehead.dds wins"` |
| mods with file {file} | `skqe dbq "mods with file femalehead.dds"` |
| file conflicts | `skqe dbq "file conflicts"` |
| largest {filekind} | `skqe dbq "largest textures"` |
| what is in {folder} | `skqe dbq "what is in meshes\armor\iron"` |
| how many files of each kind | `skqe dbq "how many files of each kind"` |
| broken files | `skqe dbq "broken files"` |

```powershell
skqe dbq "find femalehead.dds"
skqe dbq "every copy of femalehead.dds"
skqe dbq "which copy of femalehead.dds wins"
skqe dbq "mods with file femalehead.dds"
skqe dbq "file conflicts"
skqe dbq "largest textures"
skqe dbq "what is in meshes\armor\iron"
skqe dbq "how many files of each kind"
skqe dbq "broken files"
```

```text
● files named "femalehead.dds"
  358 files named femalehead.dds
  358 rows, showing 1-10
  ╭─────────────────────────────────────────────────────┬─────────┬────────┬─────────────────╮
  │ path                                                │ kind    │ copies │ game_loads_from │
  ├─────────────────────────────────────────────────────┼─────────┼────────┼─────────────────┤
  │ textures\skinmod\skin\female\elderly\femalehead.dds │ texture │      1 │                 │
  ...
```

## Meshes and textures (assets; "records using texture": both)

| Family | Example |
|---|---|
| which meshes use {texture} | `skqe dbq "which meshes use femalehead.dds"` |
| records using texture {texture} | `skqe dbq "records using texture femalehead.dds"` (both) |
| textures of {mesh} | `skqe dbq "textures of meshes\armor\iron\f\cuirasslightgnd.nif"` |
| which textures are missing | `skqe dbq "which textures are missing"` |
| which meshes have missing textures | `skqe dbq "which meshes have missing textures"` |
| details of {mesh} | `skqe dbq "details of meshes\armor\iron\f\cuirasslightgnd.nif"` |
| meshes with more than {number} triangles | `skqe dbq "meshes with more than 100000 triangles"` |
| heaviest meshes | `skqe dbq "heaviest meshes"` |
| which meshes are {game} | `skqe dbq "which meshes are le"` (`se`, `le`, `both`) |
| details of {texture} | `skqe dbq "details of femalehead.dds"` |
| {number} textures | `skqe dbq "4096 textures"` |
| {format} textures | `skqe dbq "bc7 textures"` |
| textures without mipmaps | `skqe dbq "textures without mipmaps"` |

```powershell
skqe dbq "which meshes use femalehead.dds"
skqe dbq "records using texture femalehead.dds"
skqe dbq "textures of meshes\armor\iron\f\cuirasslightgnd.nif"
skqe dbq "which textures are missing"
skqe dbq "which meshes have missing textures"
skqe dbq "details of meshes\armor\iron\f\cuirasslightgnd.nif"
skqe dbq "meshes with more than 100000 triangles"
skqe dbq "heaviest meshes"
skqe dbq "which meshes are le"
skqe dbq "details of femalehead.dds"
skqe dbq "4096 textures"
skqe dbq "bc7 textures"
skqe dbq "textures without mipmaps"
```

## Archives (assets)

| Family | Example |
|---|---|
| details of {archive} | `skqe dbq "details of Skyrim - Textures3.bsa"` |
| what is in {archive} | `skqe dbq "what is in Skyrim - Textures3.bsa"` |
| archive load order | `skqe dbq "archive load order"` |
| loose files that override bsas | `skqe dbq "loose files that override bsas"` |

```powershell
skqe dbq "details of Skyrim - Textures3.bsa"
skqe dbq "what is in Skyrim - Textures3.bsa"
skqe dbq "archive load order"
skqe dbq "loose files that override bsas"
```

## Sound and voice (assets)

| Family | Example |
|---|---|
| details of {sound} | `skqe dbq "details of music\mus_explore_dlc2solstheim_01.xwm"` |
| voice files for {text} | `skqe dbq "voice files for FemaleEvenToned"` (a voice type) |
| facegen for {plugin} | `skqe dbq "facegen for Dawnguard.esm"` |

```powershell
skqe dbq "details of music\mus_explore_dlc2solstheim_01.xwm"
skqe dbq "voice files for FemaleEvenToned"
skqe dbq "facegen for Dawnguard.esm"
```

## Animations and scripts (assets)

| Family | Example |
|---|---|
| details of {animation} | `skqe dbq "details of meshes\actors\icewraith\animations\idle.hkx"` |
| animations with event {text} | `skqe dbq "animations with event attack"` |
| details of {script} | `skqe dbq "details of scripts\dlc1bloodpotioneffectscript.pex"` |
| scripts that extend {script} | `skqe dbq "scripts that extend ObjectReference"` |
| morphs in {tri} | `skqe dbq "morphs in meshes\actors\character\character assets\hair\femaledarkelfhair01.tri"` |
| tri files with morph {text} | `skqe dbq "tri files with morph blink"` |

A bare script name (`details of dlc1bloodpotioneffectscript`) could be a texture, archive or sound too: dbq asks.
Give the path to skip the question.

```powershell
skqe dbq "details of meshes\actors\icewraith\animations\idle.hkx"
skqe dbq "animations with event attack"
skqe dbq "details of scripts\dlc1bloodpotioneffectscript.pex"
skqe dbq "scripts that extend ObjectReference"
skqe dbq "morphs in meshes\actors\character\character assets\hair\femaledarkelfhair01.tri"
skqe dbq "tri files with morph blink"
```

## Plugins (plugins)

| Family | Example |
|---|---|
| details of {plugin} | `skqe dbq "details of Dawnguard.esm"` |
| record types in {plugin} | `skqe dbq "record types in Dawnguard.esm"` |
| masters of {plugin} | `skqe dbq "masters of Dawnguard.esm"` |
| dependents of {plugin} | `skqe dbq "dependents of Dawnguard.esm"` |
| missing masters | `skqe dbq "missing masters"` |
| load order | `skqe dbq "load order"` |
| light plugins | `skqe dbq "light plugins"` |
| eslable plugins | `skqe dbq "eslable plugins"` |
| plugins with form version {number} | `skqe dbq "plugins with form version 44"` (43: Oldrim-era records) |
| le plugins | `skqe dbq "le plugins"` |
| dirty plugins | `skqe dbq "dirty plugins"` |
| biggest plugins | `skqe dbq "biggest plugins"` |
| plugins by {text} | `skqe dbq "plugins by Bethesda"` (author) |

```powershell
skqe dbq "details of Dawnguard.esm"
skqe dbq "record types in Dawnguard.esm"
skqe dbq "masters of Dawnguard.esm"
skqe dbq "dependents of Dawnguard.esm"
skqe dbq "missing masters"
skqe dbq "load order"
skqe dbq "light plugins"
skqe dbq "eslable plugins"
skqe dbq "plugins with form version 44"
skqe dbq "le plugins"
skqe dbq "dirty plugins"
skqe dbq "biggest plugins"
skqe dbq "plugins by Bethesda"
```

"le plugins" and "plugins with form version 43" answer "Nothing found." on a load order with no Skyrim LE
plugins: that is the good answer.

## Records (plugins)

| Family | Example |
|---|---|
| find {form} | `skqe dbq "find IronSword"` |
| details of {form} | `skqe dbq "details of IronSword"` |
| who overrides {form} | `skqe dbq "who overrides IronSword"` |
| who wins {form} | `skqe dbq "who wins IronSword"` |
| conflicts of {form} | `skqe dbq "conflicts of IronSword"` |
| {field} of {form} | `skqe dbq "DATA.damage of IronSword"` |
| what uses {form} | `skqe dbq "what uses IronSword"` |
| what does {form} use | `skqe dbq "what does IronSword use"` |
| {type} in {plugin} | `skqe dbq "WEAP in Dawnguard.esm"` |
| what does {plugin} override | `skqe dbq "what does Dawnguard.esm override"` |
| do {plugin} and {plugin2} conflict | `skqe dbq "do Update.esm and Dawnguard.esm conflict"` |
| all {type} | `skqe dbq "all weapons"` |
| fields of {type} | `skqe dbq "fields of WEAP"` |
| {type} with the flag {text} | `skqe dbq 'NPC_ with the flag "Unique"'` (see below) |
| flags of {type} | `skqe dbq "flags of NPC_"` |
| deleted records in {plugin} | `skqe dbq "deleted records in Update.esm"` |
| itms in {plugin} | `skqe dbq "itms in Update.esm"` (needs the `itm` extra) |
| broken references | `skqe dbq "broken references"` |
| everything named {text} | `skqe dbq 'everything named "iron sword"'` |
| strings containing {text} | `skqe dbq "strings containing Ulfric"` |
| conditions using {text} | `skqe dbq "conditions using GetStageDone"` |

```powershell
skqe dbq "find IronSword"
skqe dbq "details of IronSword"
skqe dbq "who overrides IronSword"
skqe dbq "who wins IronSword"
skqe dbq "conflicts of IronSword"
skqe dbq "DATA.damage of IronSword"
skqe dbq "what uses IronSword"
skqe dbq "what does IronSword use"
skqe dbq "WEAP in Dawnguard.esm"
skqe dbq "what does Dawnguard.esm override"
skqe dbq "do Update.esm and Dawnguard.esm conflict"
skqe dbq "all weapons"
skqe dbq "fields of WEAP"
skqe dbq 'NPC_ with the flag "Unique"'
skqe dbq "flags of NPC_"
skqe dbq "deleted records in Update.esm"
skqe dbq "broken references"
skqe dbq 'everything named "iron sword"'
skqe dbq "strings containing Ulfric"
skqe dbq "conditions using GetStageDone"
```

```text
● fields a WEAP record has
  WEAP
  106 rows, showing 1-10
  ╭───────┬────────┬────────────────────┬────────┬──────────────────────────╮
  │ table │ column │ field (xEdit path) │ kind   │ description              │
  ├───────┼────────┼────────────────────┼────────┼──────────────────────────┤
  │ weap  │ anam   │ ANAM               │ int    │                          │
  │ weap  │ bamt   │ BAMT               │ formid │ Alternate Block Material │
  ...
```

**Quote a phrase** when a word in it could also be read as a name: `everything named iron sword` makes dbq ask
(is "iron" a type?), `everything named "iron sword"` doesn't. In PowerShell 7 put the whole question in single quotes
then, as above (Command Prompt: `"everything named \"iron sword\""`). `NPC_ with the flag Unique` likewise asks whether you meant the flag list; quoting `"Unique"`
answers it.

"itms in {plugin}" needs ITM data: without it dbq says `This database has no ITM data. Add it with: skqe db add itm
--db <file.db>`.

```powershell
skqe dbq "itms in Update.esm" --db C:\skqe-work\lo_itm.db
```

## Places: worlds and cities (plugins)

| Family | Example |
|---|---|
| cells in {place} | `skqe dbq "cells in Solitude"` |
| how many cells are in the city of {place} | `skqe dbq "how many cells are in the city of Windhelm"` |
| interior cells of {place} | `skqe dbq "interior cells of Windhelm"` |
| npcs in {place} | `skqe dbq "npcs in Solitude"` |
| how many {type} in the city of {place} | `skqe dbq "how many REFR in the city of Whiterun"` |
| what is placed in the city of {place} | `skqe dbq "what is placed in the city of Markarth"` |

A place is a worldspace's name (Solitude, Windhelm, Whiterun, Riften, Markarth, Blackreach, Giant's Grove...) or a
city. dbq tells you which reading it took ([[skqe dbq|skqe-dbq#places-worlds-and-cities]]).

```powershell
skqe dbq "cells in Solitude"
skqe dbq "how many cells are in the city of Windhelm"
skqe dbq "interior cells of Windhelm"
skqe dbq "npcs in Solitude"
skqe dbq "how many REFR in the city of Whiterun"
skqe dbq "what is placed in the city of Markarth"
skqe dbq "what is in Blackreach"
```

## A field's value (plugins)

| Family | Example |
|---|---|
| {type} with {field} {value} | `skqe dbq "weapons with damage 99"` |
| {field} of {form} | `skqe dbq "what is the damage of IronSword"` |

One row per record with the field and its value ([[skqe dbq|skqe-dbq#a-fields-value-one-row-per-record]]).

```powershell
skqe dbq "weapons with damage 99"
skqe dbq "what is the damage of IronSword"
```

## What a record carries: inventory (plugins)

| Family | Example |
|---|---|
| how many {type} have {item} in their inventory | `skqe dbq "how many npcs have IronSword in their inventory"` |
| which {type} have {a kind of item} in their inventory | `skqe dbq "which npcs have a weapon in their inventory"` |
| how many {filter} {type} in {plugin} have {a kind of item} in their inventory | `skqe dbq "how many female npcs in Skyrim.esm have a weapon in their inventory"` |

One row per record: how many items, whether they are held directly or only through leveled lists, and an example item. The first line gives the counts (directly / only through leveled lists).

```powershell
skqe dbq "how many npcs have IronSword in their inventory"
skqe dbq "which npcs have a weapon in their inventory"
skqe dbq "how many female npcs in Skyrim.esm have a weapon in their inventory"
```

## Plugins and files

| Family | Example | Needs |
|---|---|---|
| which records use {file} | `skqe dbq "which records use meshes\weapons\iron\longsword.nif"` | plugins |
| what files is {plugin} missing | `skqe dbq "what files is Dawnguard.esm missing"` | both |
| which plugins have missing files | `skqe dbq "which plugins have missing files"` | both |
| archives of {plugin} | `skqe dbq "archives of CommunityPatch.esp"` | both |

```powershell
skqe dbq "which records use meshes\weapons\iron\longsword.nif"
skqe dbq "what files is Dawnguard.esm missing"
skqe dbq "which plugins have missing files"
skqe dbq "archives of CommunityPatch.esp"
```

## See also
- [[skqe dbq|skqe-dbq]] — paging, follow-ups, JSON, the console
- [[SQL Cookbook|SQL-Cookbook]] — when a question isn't on the list
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
