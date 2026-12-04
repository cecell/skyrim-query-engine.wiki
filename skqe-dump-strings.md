# skqe dump-strings

The text of every localized field of one or more plugins (names, descriptions, dialogue lines...) as two JSON
files: each form's texts, and each distinct text once with the texts that are nearly the same.

## What it does

`skqe dump-strings <plugin> [<plugin>...] [options]` reads every field that holds player-visible text (the fields
listed in `data/localized_fields.csv`: `FULL`, `DESC`, `INFO.NAM1` and so on) and writes two files you can translate,
proofread or normalize. `data/localized_fields.csv` holds 83 `RECORD.SIGNATURE` paths on 53 record types, each with
the string table it reads (names, descriptions, dialogue lines, messages, quest log entries...). Every string of the
80 Bethesda plugins' tables (all 9 languages) is reached by one of them, except a few orphans the Creation Kit left
in the tables (`lstring_audit` checks this). The two files, written to `--out-dir` and named after the first plugin,
are `<name>.strings_by_form.json` and `<name>.strings.json` (`<name>` is the base name; `--name` changes it). Where
the text comes from:

- a **localized plugin**'s text is read from its `.STRINGS`, `.DLSTRINGS` and `.ILSTRINGS` tables (loose, or in its
  `.bsa`);
- a plugin with the text **written into it** (not localized) is read as it is.

Masters are never opened and nothing is written but the two files.

## Quick examples

```powershell
skqe dump-strings "<Data folder>\HearthFires.esm" --out-dir "<out folder>"
```

```powershell
skqe dump-strings "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --out-dir C:\skqe-work\strings
```

```text
1 plugin(s): 2273 texts in 2070 forms, 1687 distinct (read 0.1 s, similar 0.0 s: 119 pairs, write 0.0 s)
wrote C:\skqe-work\strings\HearthFires.strings_by_form.json (0.3 MB)
wrote C:\skqe-work\strings\HearthFires.strings.json (0.3 MB)
```

## Options

| Option | Meaning |
|---|---|
| `<plugin>...` | one or more plugins |
| `--out-dir <folder>` | where to write (default: next to the first plugin; never use a Data folder) |
| `--name <base>` | the files' base name (default: the first plugin's name without its extension; `_and_N_more` is added when several are given) |
| `--language <name>` | the string tables of localized plugins (default `english`) |
| `--similarity <r>` | two texts are similar when 1 − distance / the longer length is at least `r` (Levenshtein distance in characters, capitals count); default 0.95 |
| `--threads <n>` | threads for the similarity search (default: one per core, at most 16) |
| `--no-by-form` | do not write `<base>.strings_by_form.json` |
| `--no-by-string` | do not write `<base>.strings.json` at all |
| `--no-forms` | in it: leave out each text's `forms` |
| `--no-similar` | in it: leave out each text's `similar` (this is the slow part) |
| `--quiet` | no summary |

`--no-by-form` together with `--no-by-string` leaves nothing to write: skqe says so and writes nothing. With
`--no-forms` and `--no-similar` the by-string file is the plain numbered list of texts. `skqe dump-strings --help`
has the details.

## Output

`<base>.strings_by_form.json`: one entry per form that has a text, in file order.

```json
{
"HearthFires.esm:008BD4":{"type":"GMST","edid":"sGenericCraftKeywordName10","fields":{"GMST.DATA":"AETHERIUM"}},
"HearthFires.esm:008BD3":{"type":"GMST","edid":"sGenericCraftKeywordName09","fields":{"GMST.DATA":"BOBS"}},
...
}
```

A field path is `RECORD.SIGNATURE`; `[N]` follows it when the record has the field more than once (`INFO.NAM1[2]`,
counting from 0). Empty texts are left out. When the same form comes from several plugins, the later plugin's texts
replace the earlier ones.

`<base>.strings.json`: each distinct text once, keyed by its number (1, 2, 3... in the order the texts are first met;
0 is never used).

```json
{
"54":{"text":"Room 12 Workbench Disable","forms":[{"form":"HearthFires.esm:007AA8","field":"MGEF.FULL"}],"similar":[58,62,94,98,102]},
"56":{"text":"Room 12 Workbench Enable","forms":[{"form":"HearthFires.esm:007AA7","field":"MGEF.FULL"}],"similar":[60,64,96,100,104]},
...
}
```

| Key | Meaning |
|---|---|
| `text` | the text |
| `forms` | every form and field the text is in (with `plugin` when several plugins are dumped) |
| `similar` | the numbers of the other texts that are at least `--similarity` like it: near-duplicates worth making the same |

The similarity search only compares texts whose lengths allow the ratio, and passes them through a cheap
character-count filter first, on up to 16 threads: Skyrim.esm's 56,000 distinct texts take a fraction of a second.
Plugins are numbered in the order given and records in file order.

## More examples

### Several plugins, one list

```powershell
skqe dump-strings "C:\...\Skyrim Special Edition\Data\Skyrim.esm" "C:\...\Skyrim Special Edition\Data\Update.esm" --similarity 0.9 --no-by-form --out-dir C:\skqe-work\strings --name Base
```

`--name Base` names the files `Base.strings.json`.

### Only the by-form file, fast

```powershell
skqe dump-strings "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --no-by-string --out-dir C:\skqe-work\strings --quiet
skqe dump-strings "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --no-similar --no-forms --out-dir C:\skqe-work\strings --name Plain
```

### A plugin whose text is written into it

```powershell
skqe dump-strings "C:\...\Skyrim Special Edition\Data\MyMod.esp" --no-by-form --out-dir C:\skqe-work\strings
```

```text
1 plugin(s): 138 texts in 111 forms, 98 distinct (read 0.0 s, similar 0.0 s: 0 pairs, write 0.0 s)
wrote C:\skqe-work\strings\MyMod.strings.json (0.0 MB)
```

## See also
- [[skqeedit strings|skqeedit-Strings]] — edit the string tables themselves (decompile / compile)
- [[Ops Reference|skqeedit-Ops]] — `localize`, `delocalize`, `convert-text-utf8`
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
