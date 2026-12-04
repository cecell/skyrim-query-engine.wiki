# skqeedit strings

Localized string tables as an editable JSON file, and back: `skqeedit strings decompile` and
`skqeedit strings compile`.

## What it does

A localized plugin keeps its names, descriptions and dialogue in three tables beside it: `.STRINGS`, `.DLSTRINGS` and
`.ILSTRINGS` (in a `Strings` folder, or inside the plugin's `.bsa`). They are binary files. `strings decompile` turns
them into one JSON file you can edit in any text editor; `strings compile` writes the tables back.

- **decompile** finds a plugin's tables the way the game does: loose `Strings\<name>_<language>.<EXT>` beside the
  plugin, then `<name>.bsa`, then `Skyrim - Interface.bsa`. Or give it one table file.
- **compile** writes `<folder>\Strings\<name>_<language>.<EXT>` for each table the JSON holds. Never into a game Data
  folder; an existing file is kept unless `--overwrite`.

To change the text *in a plugin* (a record's name) use the ops instead ([[Ops Reference|skqeedit-Ops]]); to read all
the text for translation, [[skqe dump-strings|skqe-dump-strings]].

## Quick examples

```powershell
skqeedit strings decompile "<Data folder>\HearthFires.esm" --out "<out folder>\HearthFires.json"
```

```powershell
skqeedit strings decompile "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --out C:\skqe-work\strings\HearthFires.json
skqeedit strings compile C:\skqe-work\strings\HearthFires.json --out-dir C:\skqe-work\strings\compiled
```

```text
written to C:\skqe-work\strings\HearthFires.json
written C:\skqe-work\strings\compiled\Strings\HearthFires_english.STRINGS
written C:\skqe-work\strings\compiled\Strings\HearthFires_english.DLSTRINGS
written C:\skqe-work\strings\compiled\Strings\HearthFires_english.ILSTRINGS
```

## Options

| Option | Meaning |
|---|---|
| `decompile <plugin \| table file>` | the plugin (its tables are found) or one `.STRINGS` / `.DLSTRINGS` / `.ILSTRINGS` file |
| `--out <file.json>` | (decompile) the JSON file to write |
| `--language <name>` | (decompile) the language of the tables (default `english`) |
| `compile <file.json>` | the JSON file to turn back into tables |
| `--out-dir <folder>` | (compile) where `Strings\` is written |
| `--name <base>` | (compile) the base name of the tables (default: `plugin` in the JSON, without its extension) |
| `--overwrite` | replace an existing output file |

## The JSON

```json
{
"plugin":"HearthFires.esm",
"language":"english",
"tables":{
"strings":{
"2":"Remove all furniture from entryway and remodel it to match the main hall.",
"5":"Greenhouse, Roof",
...
},
"dlstrings":{ ... },
"ilstrings":{ ... }
},
"sources":[ ... ],
"notes":[ ... ]
}
```

| Key | Meaning |
|---|---|
| `plugin`, `language` | what the tables belong to |
| `tables` | `strings`, `dlstrings`, `ilstrings`: each the decimal ID, in numeric order, and its text, one entry per line |
| `sources` | where each table was read from |
| `notes` | damage in a table, repeated IDs, IDs whose entries disagree |

Text that is valid UTF-8 is a JSON string; any other bytes are written as `{"hex":"..."}`, so `compile` gives the same
bytes back: tables written by skqe come back byte for byte. `compile` refuses a non-numeric ID, ID 0, text with a NUL, and (without `--overwrite`) an existing file.

## More examples

### Overwrite, and another language

```powershell
skqeedit strings decompile "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --out C:\skqe-work\strings\HearthFires.json
```

```text
strings decompile: C:\skqe-work\strings\HearthFires.json: the output exists (overwrite to replace it)
```

```powershell
skqeedit strings decompile "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --out C:\skqe-work\strings\HearthFires.json --overwrite --language english
```

### Edit, then compile and install as a mod

1. `skqeedit strings decompile` the plugin's tables to JSON.
2. Edit the texts you want in the JSON (keep the IDs).
3. `skqeedit strings compile ... --out-dir "<mod folder>"` writes `<mod folder>\Strings\<name>_<language>.<EXT>`.
4. Install the mod folder with your mod manager; loose string tables win over the plugin's archive.

## Exit codes

0 done; 2 a usage problem or a refusal (an existing output without `--overwrite`, a non-numeric ID, ID 0, text with a
NUL, an output in a game Data folder).

## See also
- [[skqe dump-strings|skqe-dump-strings]] — read all of a plugin's text for translation or proofreading
- [[Ops Reference|skqeedit-Ops]] — `localize`, `delocalize`, `convert-text-utf8`
- [[skqeedit Overview|skqeedit-Overview]] — the safety rules (never into Data)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
