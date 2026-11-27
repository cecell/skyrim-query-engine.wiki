# Scripting with JSON

Using skqe and skqeedit from scripts: what each command's JSON looks like, where counts and progress go, exit codes,
and examples for PowerShell, Git Bash with jq, and Python.

## What it does

- **JSON on stdout.** `skqe info --json`, `skqe export` (JSON by default), `skqe diff`, `skqe search --json`,
  `skqe invalid-refs --json`, `skqe dbq --json`, `skqe staging --json`, `skqe db sync --json`, and every skqeedit op
  (always JSON) print one JSON document on stdout. `--out <file>` writes it to a file instead (UTF-8).
- **Counts and progress on stderr.** Build progress, search counts (`70 paths, 71 distinct copies; ...`), "no such
  form" notices, bash-tags summaries: stderr, so stdout stays clean data.
- **Exit codes.** skqe: 0 ok; 1 a plugin could not be opened (or the command refused: no database...); 2 bad
  arguments. skqeedit: 0 done; 1 an op or check failed; 2 bad usage or unreadable input. Some commands say more
  (`skqeedit check` exits 1 on structural errors; `skqe settings get` exits 1 when a key is not set).
- **Output is UTF-8.**

| Command | JSON shape |
|---|---|
| `skqe info --json` | one object ([[skqe info|skqe-info#output]]) |
| `skqe export` | an array, one object per record: `form`, `type`, `in`, `deleted`, `fields` (+ `plugin`, `load_order`, `winner`, `active` in load-order mode) ([[skqe export|skqe-export#output]]) |
| `skqe export --conflict-summary` | an array: `form`, `type`, `plugins`, `conflicts` |
| `skqe diff` | one object: `copies`, `header`, `summary`, `forms` ([[skqe diff|skqe-diff#output]]) |
| `skqe search --json` | one object per path: `path`, `copies` (`archive`, `in`, `size`) |
| `skqe invalid-refs --json` | one object: `database`, `stale`, `total`, `plugins`, `refs` ([[skqe invalid-refs|skqe-invalid-refs#output]]) |
| `skqe dbq --json` | one object: `interpreted`, `result`, `total`, `columns`, `rows` |
| `skqe staging --json` | one object: `data`, `manager`, `staging`, `source`, `deployed`, `also_found` |
| `skqe db sync --json` | one object: `action`, `added`, `changed`, `removed`, `moved`, `seconds` |
| skqeedit ops | one object: `plugin`, `results` (`ok`, `changes`, `warnings`, `code`, `message`), `ok`, `saved` ([[skqeedit Overview|skqeedit-Overview#the-result]]) |

## Quick examples

### PowerShell

```powershell
$info = skqe info "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --json | ConvertFrom-Json; $info.records_by_type.WEAP
skqe export "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" --type WEAP --fields EDID,DATA.damage --json | ConvertFrom-Json | Sort-Object { $_.fields.'DATA.damage' } -Descending | Select-Object -First 10
skqe export --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --form Skyrim.esm:012EB7 | ConvertFrom-Json | Where-Object winner
skqe invalid-refs --json | ConvertFrom-Json | Select-Object -ExpandProperty plugins
skqe dbq "eslable plugins" --json | ConvertFrom-Json
skqeedit set "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --value 9 --dry-run | ConvertFrom-Json | Select-Object ok
$LASTEXITCODE
```

`ConvertFrom-Json` on a large export is slow: keep it small with `--type` and `--fields`.

### Accented text in PowerShell

skqe writes UTF-8. If names with accents look wrong after `ConvertFrom-Json`, tell PowerShell to read the program's
output as UTF-8 first (Windows PowerShell 5.1, and PowerShell 7 on some consoles, use the console's code page):

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
```

### Git Bash with jq

jq is not part of skqe (get it from jqlang.org).

```bash
skqe export 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm' --type WEAP --fields EDID,DATA.damage | jq -r '.[] | [.fields.EDID, .fields["DATA.damage"]] | @tsv'
skqe info 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm' --json | jq '.records_by_type.WEAP'
skqe invalid-refs --json | jq -r '.refs[] | select(.reason=="undefined") | .plugin' | sort | uniq -c
```

Exit codes in Git Bash:

```bash
skqe info 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm' --json > /dev/null; echo "exit $?"
skqe info 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\NoSuch.esp'; echo "exit $?"
```

```text
exit 0
D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\NoSuch.esp: cannot open the file
exit 1
```

### Python

```python
import json, subprocess
data = r"D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"
p = subprocess.run(["skqe", "export", data + r"\Skyrim.esm", "--type", "WEAP", "--fields", "EDID,DATA.damage"],
                   capture_output=True, text=True, encoding="utf-8")
if p.returncode != 0:
    raise SystemExit(p.stderr)
weapons = json.loads(p.stdout)
best = sorted(weapons, key=lambda r: r["fields"]["DATA.damage"] or 0, reverse=True)[:5]
for r in best:
    print(r["form"], r["fields"]["EDID"], r["fields"]["DATA.damage"])
```

```text
Skyrim.esm:0461DA CrGiantClub 60
Skyrim.esm:0C334F DA06GiantClub 40
Skyrim.esm:10EC8A crDwarvenSphereCrossbow02 35
...
```

```python
import json, subprocess
p = subprocess.run(["skqe", "dbq", "eslable plugins", "--json"], capture_output=True, text=True, encoding="utf-8")
answer = json.loads(p.stdout)
print(answer["interpreted"], answer["total"])
for row in answer["rows"]:
    print(dict(zip(answer["columns"], row)))
```

```python
import sqlite3
con = sqlite3.connect(r"D:\skqe-work\lo.db")
for form, plugin, winner in con.execute(
        "SELECT form, recorded_in, is_winner FROM forms_v WHERE edid = ?", ("IronSword",)):
    print(form, plugin, "wins" if winner else "")
```

## Feed forms from standard input

`--request -` (several plugins) and `--form-file -` (with `--load-order`) read standard input
([[Paths and Shells|Paths-and-Shells#standard-input]]):

```bash
printf 'Skyrim.esm:012EB7\nSkyrim.esm:013BB9\n' | skqe export --load-order "$LOCALAPPDATA/play-Skyrim Special Edition/plugins.txt" --data 'D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data' --form-file - --conflict-summary
```

## CSV for spreadsheets

`skqe export --csv` / `--psv`, `skqe dbq --csv`, `skqe invalid-refs --csv`, `skqeedit check --csv`, and
`skqe bash-tags` write CSV (UTF-8). Lists and objects in an export cell are JSON text.

## See also
- [[skqe export|skqe-export]] · [[skqe dbq|skqe-dbq]] · [[skqeedit Overview|skqeedit-Overview]]
- [[SQL Cookbook|SQL-Cookbook]] — query the databases directly
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
