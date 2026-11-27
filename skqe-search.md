# skqe search

Find files by name in Data and inside its BSAs, and (with `--all`) in your mod manager's staging folder: which mod
has a file, and which copy the game loads. No database needed.

## What it does

`skqe search <text or wildcard> [options]` looks through the loose files and the files packed in every BSA. Case
never matters. It only reads.

- **Plain text** matches anywhere in the path, folders included (`femalehead.dds` also finds
  `argonianfemalehead.dds`).
- **A wildcard** (`*`, `?`) matches the file name, or, if it has a `\` or `/`, the path from any folder down:
  `armor\iron*` finds `textures\armor\iron.dds`.
- **`--regex`**: a regular expression searched for in the whole path; use `/` between folders.

Each path is listed once, with its distinct copies (where each copy is: loose in Data, in a BSA, in a mod folder). A
file hardlinked between Data and a mod is one copy found in both; separate files stay separate, even with the same
contents. The counts go to stderr, so the output stays clean.

**Filters:** a file type is looked for only in its usual folders (`.dds` in `textures`, `.pex` in `scripts`, plugins
directly in Data), which is much faster; a type with no rule is searched everywhere. A file in an unusual place needs
`--anywhere`.

## Quick examples

```powershell
skqe search "barenziah"
skqe search "barenziah" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"
```

```text
meshes\clutter\books\book02\character assets\realbarenziah01ca.nif
  in MuseumMod.bsa: Data
meshes\clutter\books\book02\character assets\realbarenziah02ca.nif
  in MuseumMod.bsa: Data
...
```

On stderr: `70 paths, 71 distinct copies; 0 hardlinks merged; searched 868543 loose files and 658962 packed in 829
BSAs in 0.58 s`.

## Options

| Option | Meaning |
|---|---|
| `<text>` | plain text, a wildcard, or with `--regex` a regular expression |
| `--regex` | the text is a regular expression, searched for in the whole path (use `/` between folders) |
| `--all` | also search the staging folder: every mod folder and the BSAs directly inside each |
| `--winner` | Data only: for each path, the one copy the game uses (a loose file wins, else the last-loaded archive holding it). A path only in archives the game doesn't load isn't listed |
| `--load-order <f>` | with `--winner`: plugins.txt. Default: the game's own, else every plugin in Data |
| `--anywhere` | ignore the filters |
| `--bsa-only` | only files packed in BSAs, ignoring the filters; loose folders aren't walked |
| `--data <folder>` | the Data folder. Default: the saved one ([[skqe staging|skqe-staging]]), else the installed game |
| `--staging <folder>` | the staging folder for this search; implies `--all`. Default: the saved one, else `skqe staging` finds it |
| `--manager vortex\|mo2` | with `--all`: which manager, if detection picks the wrong one |
| `--limit N` | stop after N paths (the first N by name) |
| `--json` | one object per path: `{"path":..,"copies":[{"archive":..,"in":[..],"size":..}]}` |
| `--threads n` | default: one per logical core |
| `--show-filters` | say which filter file is in use |

## Output

```text
textures\armor\iron\cuirass.dds
  loose: Data, Some Armor Mod
  in Skyrim - Textures3.bsa: Data
```

A path, then one line per distinct copy: `loose:` or `in <archive>:`, and where that copy is (`Data`, a mod folder's
name). (Shape from `skqe help search`.)

## More examples

### Wildcards and regular expressions

```powershell
skqe search "*.hkx" --all --limit 50
skqe search "armor\iron*.dds" --json
skqe search "armor/iron.*_[nm]\.dds$" --regex
```

```json
[
{"path":"textures\\armor\\iron\\f\\cuirassplate.dds","copies":[{"archive":"Skyrim - Textures2.bsa","in":["Data"]}]},
{"path":"textures\\armor\\iron\\f\\cuirassplate_n.dds","copies":[{"archive":"Skyrim - Textures2.bsa","in":["Data"]}]},
...
]
```

In Git Bash put a regular expression in single quotes (`$` inside double quotes would be expanded):

```bash
skqe search 'armor/iron.*_[nm]\.dds$' --regex
```

### Which mod a file comes from

```powershell
skqe search "femalehead.dds" --all
skqe search "femalehead.dds" --all --staging "<staging folder>" --manager vortex
```

```text
textures\creaturemod\skin\draconic\female\argonianfemalehead.dds
  in CreatureMod - Textures.bsa: Data, CreatureModPatch-10001-2-03-1776291057
  in CreatureMod - Textures.bsa: CreatureMod 10002 2.02.3 2026-09-06T21-11Z Ae46W7U1Z
...
```

Here two mods ship a BSA of the same name: the deployed one is in Data (and hardlinked from its mod folder), the
other only in its own mod folder.

### Which copy the game loads

```powershell
skqe search "femalehead.dds" --winner
skqe search "femalehead.dds" --winner --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt"
```

### Only packed files, or everywhere

```powershell
skqe search "*.pex" --bsa-only --limit 20
skqe search "readme" --anywhere --limit 20
skqe search "*.nif" --limit 10 --threads 4
```

### The filter file

```powershell
skqe search --show-filters
```

The rules are in `search_filters.txt`, built into `skqe.exe`. To change them, put your own copy in
`%LOCALAPPDATA%\skqe\search_filters.txt` (start from the one in the source, `data\search_filters.txt`).
`--show-filters` says which is in use, and how many rules it has.

## See also
- [[skqe build-assets|skqe-build-assets]] — every file in a database, for many questions at once
- [[dbq Question List|dbq-Questions]] — "every copy of {file}", "mods with file {file}" from that database
- [[skqe staging|skqe-staging]] — where the staging folder is
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
