# skqe staging

Where your mod manager (Vortex or Mod Organizer 2) keeps this game's mods, and the saved Data and staging folders
other commands use.

## What it does

`skqe staging` finds the game's Data folder and the mod manager's staging folder for it. It only reads.
`--set-data` and `--set-staging` save folders for every later command (they beat detection); `--clear` forgets
them, `--show` lists them. `--data` and `--staging` on a single command beat the saved folders. A `--manager` asks
for detection of that manager, ignoring a saved staging folder.

[[skqe search|skqe-search]] (`--all`), [[skqe build-assets|skqe-build-assets]] (`--staging auto`),
[[skqe db build|skqe-db#build-both-for-your-game-db-build]] and [[skqe bash-tags|skqe-bash-tags]] use what it finds.

**How it detects**

- **Vortex:** the `stagingPath` in `Data\vortex.deployment.json`, written when Vortex deploys. Vortex's default
  folder is used only when that doesn't exist and the folder has mods in it.
- **MO2:** global instances in `%LOCALAPPDATA%\ModOrganizer`, and portable ones next to a `ModOrganizer.exe` named
  in `nxmhandler.ini`, when the instance's game folder is this Data folder's. Custom mod folders in
  `ModOrganizer.ini` are followed.
- If both manage this game, Vortex wins when it has files deployed (MO2 leaves nothing in Data); otherwise MO2 wins.
  Between MO2 instances, MO2's current one wins. If it can't tell, it lists them and exits with 1.
- The Data folder: `--data`, else the saved one, else the installed game (from the registry).

## Quick examples

```powershell
skqe staging --manager vortex
skqe staging --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --manager vortex --json
```

```text
manager: vortex
staging: <staging folder>\
found by: Vortex's deployment manifest in Data
deployed: yes
```

```json
{"data":"D:\\SteamLibrary\\steamapps\\common\\play-Skyrim Special Edition\\Data\\","manager":"vortex","staging":"<staging folder>\\","deployed":true,"source":"Vortex's deployment manifest in Data","also_found":[]}
```

## Options

| Option | Meaning |
|---|---|
| `--data <folder>` | the game's Data folder. Default: the saved one, else the installed game, from the registry |
| `--manager vortex\|mo2` | only look for that manager (a saved staging folder is ignored) |
| `--json` | one JSON object: `data`, `manager`, `staging`, `instance`, `profile`, `source`, `deployed`, and `also_found` for anything else found |
| `--set-data <folder>` | save the Data folder for every later command |
| `--set-staging <folder>` | save the staging folder for every later command |
| `--clear` | forget the saved folders |
| `--show` | list the saved folders |

## More examples

### What it finds, as other commands will see it

```powershell
skqe staging
skqe staging --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"
skqe staging --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --json
```

With a saved staging folder the answer says so:

```text
manager: manual
staging: <staging folder>\
found by: your saved setting
```

### Look only for MO2

```powershell
skqe staging --manager mo2
```

```text
staging: no mo2 staging folder found for D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\
Give the folder with --staging <folder> or --mo2 <instance>
```

(Exit code 1: nothing found.)

### Save your folders

```powershell
skqe staging --show
skqe staging --set-data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data"
skqe staging --set-staging "<staging folder>"
skqe staging --clear
```

```text
data: D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data
staging: <staging folder>
```

The folders are the settings `data` and `staging`, kept in `%LOCALAPPDATA%\skqe\settings.json` with every other
setting; `--set-data`, `--set-staging` and `--clear` change only those two, and `skqe settings` lists them
([[Snapshots and Settings|Snapshots-and-Settings#settings]]).

## Exit codes

0 found (or saved); 1 nothing found, or more than one candidate and it can't tell which.

## See also
- [[skqe search|skqe-search]] — find a file in Data, BSAs and the staging folder
- [[skqe build-assets|skqe-build-assets]] — `--staging auto`
- [[Snapshots and Settings|Snapshots-and-Settings]] — the other saved settings
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
