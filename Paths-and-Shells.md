# Paths and Shells

How the examples in this wiki write paths, and what changes between PowerShell, Git Bash and Command Prompt.

## What it does

This page sets the conventions every other page follows:

- **One author's setup, written out in full.** Examples use the folders of one real setup, so that every example on
  this wiki could be run and its output shown. Those folders are called `play-Skyrim Special Edition`:
  - Data: `D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data`
  - plugins.txt: `$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt`
  - output and scratch files: `D:\skqe-work\...`

  **Use your own folders.** Your plugins.txt is usually `%LOCALAPPDATA%\Skyrim Special Edition\plugins.txt`
  (PowerShell: `$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt`). Your Data folder is next to `SkyrimSE.exe`.
- **A generic form first.** The first block of a page shows placeholders: `"<Data folder>"`, `"<plugins.txt>"`,
  `<plugin>`, `"<out folder>"`, `<file.db>`, `<assets.db>`, `"<staging folder>"`, `"<MO2 instance>"`, `<profile>`,
  `<TYPE>`, `<field path>`, and forms as `Owner.esm:XXXXXX`.
- **Example plugins.** Vanilla plugins and forms where the output matters (`Skyrim.esm:012EB7` is IronSword). A mod
  is always `MyMod.esp` (a second one `MyPatch.esp`, a master `MyMaster.esm`), its own forms
  `MyMod.esp:000800`, `MyMod.esp:000801`... Put your plugin's name there.
- **Never write into Data.** Files skqeedit and skqe write go to `D:\skqe-work` in the examples. skqeedit refuses to
  write into a Data folder or the game folder anyway.
- **PowerShell 7 first.** Every example is written for **PowerShell 7** (`pwsh`; install it with
  `winget install Microsoft.PowerShell`), which we recommend. Most examples work unchanged in Windows PowerShell 5.1
  (the one Windows ships) and in Command Prompt; where they don't, this page says how
  ([JSON values](#json-in-a-flag-value-skqeedit), [Command Prompt](#command-prompt-cmdexe)). A Git Bash block is added
  where quoting differs.
- **One line per command.** No line continuations; long lines are fine.
- `skqe` and `skqeedit` are on PATH ([[Installation]]).

## Quick examples

The same command, generic and with the example setup:

```powershell
skqe export --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "<Data folder>" --form Skyrim.esm:013BB9 --fields EDID,PNAM
```

```powershell
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:013BB9 --fields EDID,PNAM
```

```json
[
{"plugin":"Skyrim.esm","load_order":0,"winner":false,"form":"Skyrim.esm:013BB9","type":"NPC_","fields":{"EDID":"AdrianneAvenicci","PNAM":[...]}},
...
]
```

Tired of typing the paths? Put them in variables for the session:

```powershell
$D = "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"; $LO = "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt"; skqe export --load-order $LO --data $D --form Skyrim.esm:013BB9 --fields EDID
```

## Environment variables

| Shell | Write |
|---|---|
| PowerShell | `$env:LOCALAPPDATA` |
| Git Bash | `$LOCALAPPDATA` |
| Command Prompt (cmd) | `%LOCALAPPDATA%` |

The help texts (`skqe help ...`) use the cmd form, `%LOCALAPPDATA%`. In PowerShell it is not expanded: write
`$env:LOCALAPPDATA` instead.

```bash
skqe export --load-order "$LOCALAPPDATA/play-Skyrim Special Edition/plugins.txt" --data 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data' --form Skyrim.esm:013BB9 --fields EDID,PNAM
```

## Paths in Git Bash

In Git Bash write a Windows path in **single quotes**, or with forward slashes. Inside double quotes a backslash
before `$`, `` ` ``, `"` or `\` is eaten.

```bash
skqe info 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Update.esm'
skqe info "/d/SteamLibrary/steamapps/common/play-Skyrim Special Edition/Data/Update.esm"
```

`;` inside a quoted argument (`"a.esp;b.esp"`) is safe in both shells.

## JSON in a flag value (skqeedit)

skqeedit takes JSON values on the command line. In **PowerShell 7** (7.3 and later) and **Git Bash**, put the JSON
in single quotes, as written:

```powershell
skqeedit set "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMaster.esm" --type NPC_ --field ACBS.flags --value '{"remove":["Is CharGen Face Preset"]}' --dry-run
```

```bash
skqeedit set 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMaster.esm' --type NPC_ --field ACBS.flags --value '{"remove":["Is CharGen Face Preset"]}' --out /d/skqe-work/MyMaster_fixed.esm
```

| Shell | The value `{"remove":["Is CharGen Face Preset"]}` |
|---|---|
| PowerShell 7.3+, Git Bash | `--value '{"remove":["Is CharGen Face Preset"]}'` |
| Command Prompt (cmd.exe) | `--value "{\"remove\":[\"Is CharGen Face Preset\"]}"` |
| Windows PowerShell 5.1 | `--% --value "{\"remove\":[\"Is CharGen Face Preset\"]}"` at the end of the line; without spaces in the value also `'{\"remove\":[\"Unique\"]}'` |
| any shell | put the op in a file: `skqeedit apply --ops ops.json` |

**Windows PowerShell 5.1** strips the double quotes inside an argument when it starts a program, so
`'{"remove":["Unique"]}'` arrives as `{remove:[Unique]}` and is refused (`bad_value`). Backslash-escaped quotes work
there only when the value has no space (with a space the argument is split and skqeedit reports `cannot open file`);
`--%` (stop parsing) passes the rest of the line as written, so it must come after every argument that uses a
variable.

## Command Prompt (cmd.exe)

The PowerShell examples work in Command Prompt with these changes:

| In PowerShell | In cmd.exe |
|---|---|
| `$env:LOCALAPPDATA` | `%LOCALAPPDATA%` |
| `'single quotes'` | `"double quotes"` (cmd does not treat single quotes as quotes) |
| `'{"remove":["Unique"]}'` (JSON) | `"{\"remove\":[\"Unique\"]}"` |
| `Get-Content forms.txt \| skqe ... --form-file -` | `skqe ... --form-file - < forms.txt` |
| `$D = "..."` (a variable) | `set "D=..."`, then `"%D%"` |
| `... \| ConvertFrom-Json` | not available: use `--csv`, `--out`, or PowerShell |

In a `.bat` / `.cmd` file write `%%` for a literal `%` (for example in `sqlite3 ... "printf('%%06X', ...)"`).

```bat
skqe export --load-order "%LOCALAPPDATA%\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:013BB9 --fields EDID,PNAM
skqe export --load-order "%LOCALAPPDATA%\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form-file - --fields EDID < D:\skqe-work\forms.txt
skqeedit set "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMaster.esm" --type NPC_ --field ACBS.flags --value "{\"remove\":[\"Is CharGen Face Preset\"]}" --dry-run
skqe dbq "NPC_ with the flag \"Unique\""
```

A command line run through a `.cmd` file (such as a `skqe.cmd` wrapper) stops at 8,191 characters
([below](#long-lists-the-command-line-limit)).

## Standard input

`--request -` (skqe export) and `--form-file -` read from standard input:

```powershell
Get-Content D:\skqe-work\forms.txt | skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form-file - --fields EDID
```

```bash
skqe export --load-order "$LOCALAPPDATA/play-Skyrim Special Edition/plugins.txt" --data 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data' --form-file - --fields EDID < /d/skqe-work/forms.txt
```

`forms.txt` holds forms separated by commas, spaces or lines:

```text
Skyrim.esm:013BB9
Skyrim.esm:0132AA, Skyrim.esm:01367B
Skyrim.esm:012EB7
```

## Long lists: the command-line limit

A Windows command line stops at 32,767 characters, and at 8,191 when a program is started through a `.cmd` file.
For long lists of forms use a file: `--form-file` with `--load-order`, `--request` for several plugins at once.

```powershell
skqe export --request D:\skqe-work\req.txt --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --fields EDID,PNAM --out D:\skqe-work\headparts.json
```

`req.txt`: a `[plugin]` line (a name found in `--data`, or a path), then its forms; a plugin with no forms means all
of its forms.

```text
[Skyrim.esm]
Skyrim.esm:0132AA, Skyrim.esm:01367B
# comments are fine; a list can span lines
[D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp]
MyMod.esp:000800 Skyrim.esm:0AF227
```

## Accented text

Output is always UTF-8. A plugin's text that isn't valid UTF-8 is read as Windows-1252, which is what Skyrim's
English text uses; text in another code page (a Russian mod's, say) reads as the wrong letters. When a PowerShell
script reads skqe's output (`| ConvertFrom-Json`), set the console to UTF-8 first; see
[[Scripting with JSON|Scripting-with-JSON#accented-text-in-powershell]].

## See also
- [[Scripting with JSON|Scripting-with-JSON]] — PowerShell, jq and Python
- [[skqeedit Overview|skqeedit-Overview]] — ops in a file (`apply --ops`)
- [[Troubleshooting and FAQ|Troubleshooting]]
- More tasks: [[I want to ...|I-Want-To]]
