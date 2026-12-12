# Skyrim Query Engine

**skqe** reads Skyrim Special Edition plugins (`.esm`, `.esp`, `.esl`) and gives you any field of any record as
JSON or CSV, or a whole load order and every asset file as SQLite databases. It is a command-line tool for people
and for scripts and AI assistants, so nobody has to parse plugin bytes by hand.

## What it does

- **skqe only reads.** It never changes a plugin. It decodes every subrecord with a catalog of 2,010 patterns
  across 134 record types, and handles compressed records, master-relative FormIDs, localized strings (loose or in
  BSAs) and fields whose layout depends on context.
- **One plugin or a whole load order.** Read one plugin's records ([[skqe export|skqe-export]]), every copy of a
  form across your load order with the winner marked ([[Conflicts and Winners|Conflicts-and-Winners]]), or build
  the whole order as one SQLite database ([[skqe build-db|skqe-build-db]]).
- **A whole collection.** Index many mods and many copies of one plugin name and ask which mods touch a cell or
  a form ([[skqe corpus|skqe-corpus]]); dump all of a plugin's text for translation ([[skqe dump-strings|skqe-dump-strings]]).
- **Assets too.** Every file in Data, your mod manager's staging folder and every BSA, with the copy the game loads
  ([[skqe build-assets|skqe-build-assets]], [[skqe search|skqe-search]]).
- **Plain-English questions.** `skqe dbq "which meshes use femalehead.dds"` answers from those databases with
  tested SQL ([[skqe dbq|skqe-dbq]]).
- **skqe-w** is the companion that *writes* plugins: change a value, add or clean masters, copy records, clean
  ITMs, compact to ESL, check a plugin for errors ([[skqe-w Overview|skqe-w-Overview]]), and find meshes, Havok
  files and textures the game cannot use ([[skqe-w check-assets|skqe-w-check-assets]]). It never writes into
  your Data folder. It comes in the same download as skqe.
- **Windows and Linux.** skqe and skqe-w run on 64-bit Windows 10 and 11 ([[Installation]]) and on 64-bit Linux,
  SteamOS included ([[Linux]]).

## Three-line quick start

```powershell
skqe info "<Data folder>\Skyrim.esm"
skqe fields "<Data folder>\Skyrim.esm" WEAP
skqe export "<Data folder>\Skyrim.esm" --type WEAP --fields EDID,FULL,DATA.damage --csv
```

```text
form,type,in,EDID,FULL,DATA.damage
Skyrim.esm:017288,WEAP,,DA14DremoraGreatswordFire03,Steel Greatsword of Scorching,17
...
Skyrim.esm:012EB7,WEAP,,IronSword,Iron Sword,7
...
```

`<Data folder>` is the `Data` folder next to `SkyrimSE.exe`. See [[Paths and Shells|Paths-and-Shells]] for how the
examples in this wiki write paths.

## Where next

| If you want to ... | Go to |
|---|---|
| find the command for a task | **[[I want to ...|I-Want-To]]** (216 tasks, one line each) |
| get going in ten minutes | [[Quick Start|Quick-Start]] |
| see every command and option | [[Command Index|Command-Index]] |
| install it | [[Installation]] (Windows), [[Linux]] |
| understand FormIDs, winners and field paths | [[Concepts]] |
| fix a problem | [[Troubleshooting and FAQ|Troubleshooting]] |

## See also
- [Repository](https://github.com/cecell/skyrim-query-engine) — source, README, releases
- [Nexus Mods page](https://www.nexusmods.com/skyrimspecialedition/mods/198184) — downloads
- [[Changelog]] — what changed in each release
