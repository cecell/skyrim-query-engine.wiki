# Installation

Download, unzip, run in a terminal. skqe needs 64-bit Windows 10 or 11, or 64-bit Linux ([[Linux]]), and nothing else.

## What it does

skqe is one file, `skqe.exe`, with its data files built in. Get `skqe-<version>.zip` from
[Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198184) or the
[releases page](https://github.com/cecell/skyrim-query-engine/releases) and unzip it anywhere, for example
`C:\Tools\skqe` (any folder works; this one is only an example).

`skqe.exe` is a command-line program. **Double-clicking it only flashes a window.** Open a terminal and run it there.
We recommend **PowerShell 7** (`winget install Microsoft.PowerShell`, then start `pwsh`): the examples on this wiki
are written for it. Windows PowerShell 5.1 and Command Prompt work too, with a few quoting differences
([[Paths and Shells|Paths-and-Shells]]).

## Run it from its folder

Open PowerShell in the unzip folder (in Explorer: File > Open Windows PowerShell, or Shift + right-click > Open
PowerShell window here) and run it with `.\` in front:

```powershell
.\skqe.exe --version
```

## Put it on PATH

So that `skqe` works from any folder, which is how every example in this wiki writes it. For the current
PowerShell window only:

```powershell
$env:Path += ";C:\Tools\skqe"
```

For good: Start > "Edit environment variables for your account" > Path > New > `C:\Tools\skqe`, then open a new
terminal.

## Check that it works

```powershell
skqe --version
skqe help
skqe help export
skqe export --help
```

```text
skqe 0.98.1
GPL-3.0. Credits and third-party notices: THIRD_PARTY_NOTICES.md
data files (SKQE_DATA, next to the exe, then ...):
  patterns.json        ...
  ut_reference.sql     ...
  search_filters.txt   ...
  dbq_families.json    ...
```

`skqe --version` names the version and, for each data file, which copy is in use (trimmed above: the second
column is the file it read). `skqe help` lists every command;
`skqe help <command>` and `skqe <command> --help` print one command's details.

## Data files

| File | What it is |
|---|---|
| `patterns.json` | the pattern catalog: how every subrecord is decoded |
| `ut_reference.sql` | lookup tables: enum names, flag names, condition functions (`--labels`, the databases' `ut_*` tables) |
| `search_filters.txt` | which folders [[skqe search|skqe-search]] looks in for each file type |
| `dbq_families.json` | the question templates of [[skqe dbq|skqe-dbq]] |
| `localized_fields.csv` | the fields [[skqe dump-strings|skqe-dump-strings]] reads (`data\localized_fields.csv` in the repository) |

They are built into the released `skqe.exe`. A copy on disk wins: first in the folder the environment variable
`SKQE_DATA` names, then next to `skqe.exe`. To use another pattern catalog for one command, add
`--patterns <file>` (it works on every command).

```powershell
skqe info "<Data folder>\Skyrim.esm" --patterns "C:\Tools\my-patterns.json"
```

## Linux

skqe runs on 64-bit Linux with glibc 2.38 or newer (Ubuntu 24.04 and later, current SteamOS and Arch). Get
`skqe-<version>-linux-x86_64.zip` (or the `.tar.gz` from GitHub), unpack it and run `./skqe`. Everything about the Linux
build is on its own page: **[[Linux]]**.

## Check the download

Each release has `SHA256SUMS.txt` (the Windows files) and `SHA256SUMS-linux.txt` (the Linux zip and tar.gz). Compare with
`Get-FileHash <file>` in PowerShell, or `sha256sum -c SHA256SUMS.txt` in a Linux or Git Bash shell. The release
notes link each file's VirusTotal report.

## skqe-w

`skqe-w.exe`, the writer, is in the same zip, next to `skqe.exe` (on Linux: `skqe-w` next to `skqe`), with the data
files it reads beside it (`field_order.csv`, `catalog_open.csv`, `validation_rules.csv`, `persistence_reasons.csv`,
`patterns.json`) and its reference, `SKQE_W_REFERENCE.md`. Leave them together. Check it the same way:

```powershell
skqe-w --version
skqe-w help
```

The second line names the NIF library skqe-w reads meshes with ([[Inspect a record|skqe-w-Inspect]],
[[skqe-w check-assets|skqe-w-check-assets]]). A version before the next release is skqe-w's old name, `skqeedit.exe`,
and was only available as a source build.

```text
skqe-w 0.98.1
nif-ffi 1.5.0 (3581248c7fb9)
```

## See also
- [[Quick Start|Quick-Start]] — your first ten minutes
- [[Paths and Shells|Paths-and-Shells]] — how the examples write paths, PowerShell vs Git Bash
- [[Command Index|Command-Index]] — every command and option
- More tasks: [[I want to ...|I-Want-To]]
