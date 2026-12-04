# skqe bash-tags

The Wrye Bash tags of plugins, computed from their records, as a `BashTags.csv`.

## What it does

`skqe bash-tags <input> [--data <Data>] [--load-order <plugins.txt>] [--out <file.csv>] [options]` compares each
plugin's overrides with the copy they override and writes the tags that describe what it changes: the columns
`"Plugin","Bash Tags"`, one row per plugin that has tags, the tags in one quoted cell separated by `", "`. It only
reads. `skqe --bash-tags ...` is the same command. `skqeedit profile --bash-tags-csv` is the same engine and writes the
same bytes ([[skqeedit Analysis|skqeedit-Analysis#profile-what-a-mod-does]]). It is a thin wrapper over the tag
engine of `skqeedit profile`: the same code, the same tag table and the same writer, so `skqeedit profile --no-itm
--bash-tags-csv` and this command write the same bytes.

The tags are the Wrye Bash tag names (`Names`, `Stats`, `Delev`, `C.Water`...). The tag table is
`data/bash_tags.csv`: one rule per row (`tag`, `record`, `field`, `flag_bit`, `mode`, `fid`), saying which record
type and field a tag looks at and how it compares them (the `mode` column: against any master's copy, against the
winning copy, list entries added, removed or changed, and so on). `Delev`, for example, looks at the leveled list
entries only. With `--tags-compat analyzer` the rules come from `data/bash_tags_analyzer.csv` instead.

**The input** is one of:

| Input | Means |
|---|---|
| a plugin path | `X.esp`, `X.esm` or `X.esl` |
| a `.txt` file | plugins.txt layout (`*` marks an active plugin, `#` starts a comment; blank lines and CR LF are fine). Its active plugins are tagged (every listed one with `--all-plugins`). Lines are plugin names, found in the Data folder, or paths. The file is also the load order, unless `--load-order` is given |
| a `;`-separated list | `a.esp;D:\Mods\B\b.esm;c.esl`: each item a path or a name (a name is looked up in `--data`) |

An item with a `\`, `/` or `:` in it is a path; anything else is a name. Plugins of the same name in different
folders are fine by path. A name is refused as ambiguous when the same input also lists another file of that name by
path. A master found as two different files is reported on stderr (the first is used).

**Skipped plugins** (never scanned; the summary on stderr counts them by reason):

- the 80 Bethesda plugins (the 5 base masters and the Creation Club plugins): no row; they stay usable as masters
  (`--include-bethesda` scans them);
- a Bashed Patch (TES4 author exactly `BASHED PATCH`, whatever the file is called): no row;
- a plugin whose description holds a `{{BASH:Tag1,Tag2}}` block: the author's tags win and its row is those tags,
  put through what Wrye Bash does with a description: a removed tag (Merge, ScriptContents) and unknown names are
  dropped; an old name with one successor is renamed; an old name Wrye Bash split into several tags (Invent,
  Factions, Actors.Factions, Relations, ...) is not carried forward: the plugin is scanned for those successors only.

Identical-to-master checking is off.

## Quick examples

```powershell
skqe bash-tags "<Data folder>\MyMod.esp" --data "<Data folder>"
```

```powershell
skqe bash-tags "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data"
```

```text
"Plugin","Bash Tags"
"MyMod.esp","C.Water"
```

On stderr: `bash-tags: 1 plugin(s) read, 0 not, 0 skipped, 1.4 s`.

## Options

| Option | Meaning |
|---|---|
| `--data <folder>` | the Data folder: for names, and for the masters of a plugin (after the plugin's own folder). Default: the saved one, else the installed game's, else the plugin's own folder |
| `--load-order <file>` | plugins.txt, for picking the copy of a record a plugin overrides (the last in load order among its masters). Default: the input `.txt`, else the game's own plugins.txt (5 vanilla + `Skyrim.ccc` + plugins.txt), else the masters' own list order. Needs the Data folder |
| `--out <file>` | write the CSV there (default: the console). Refused in the game's folder or a Data folder |
| `--tags-compat analyzer` | the rules of the earlier analyzer (`data/bash_tags_analyzer.csv`) instead of Wrye Bash's meanings (the default, `data/bash_tags.csv`); a tag that is a substring of an earlier one is left out of the row, as that analyzer's writer does |
| `--all-plugins` | with a `.txt`: every plugin it lists, active or not |
| `--threads N` | default: one per core, at most 16 |
| `--include-bethesda` | also scan the Bethesda plugins |
| `--pending-mb N` | memory bound on finished results waiting for an earlier plugin (default 1536 MiB; only matters when a slow plugin holds up many) |
| `--patterns <file>` | pattern catalog |

## More examples

### A hand-picked list

```powershell
skqe bash-tags "C:\...\Skyrim Special Edition\Data\MyMod.esp;MyPatch.esp" --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\tags.csv
```

### A list file, with the earlier analyzer's rules

`mylist.txt` in plugins.txt layout:

```text
# my plugins
*MyMaster.esm
*MyMod.esp
*MyPatch.esp
```

```powershell
skqe bash-tags C:\skqe-work\mylist.txt --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --tags-compat analyzer --out C:\skqe-work\tags.csv
```

### A Bethesda plugin

```powershell
skqe bash-tags "C:\...\Skyrim Special Edition\Data\Dawnguard.esm" --data "C:\...\Skyrim Special Edition\Data" --include-bethesda
skqe --bash-tags "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data"
```

```text
"Plugin","Bash Tags"
"Dawnguard.esm","Graphics, Relations.Add, Stats, Keywords, EffectStats, EnchantmentStats, SpellStats, Text, Names, ObjectBounds, Sound, Actors.Factions.Add, ...
```

### The whole load order

```powershell
skqe bash-tags "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\BashTags.csv
skqe bash-tags "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data" --all-plugins --out C:\skqe-work\BashTags_all.csv
skqe bash-tags "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data" --threads 8 --pending-mb 2048 --out C:\skqe-work\BashTags.csv
```

### Never into Data

```powershell
skqe bash-tags "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --out "C:\...\Skyrim Special Edition\Data\BashTags.csv"
```

```text
bash-tags --out C:\...\Skyrim Special Edition\Data\BashTags.csv: refused: never writes into the game folder (beside SkyrimSE.exe) or a game Data folder
```

Write it elsewhere and copy it where Wrye Bash or your mod manager wants it yourself.

## Exit codes

0; 1 when no plugin could be read; 2 for a refused command line.

`skqe bash-tags --help` has the details.

## See also
- [[skqeedit Analysis|skqeedit-Analysis]] — `skqeedit profile`: the tags with their evidence
- [[Load Order Health|Load-Order-Health]]
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
