# Snapshots and Settings

skqe's saved settings (`skqe settings`), and how builds become dated **snapshots** in one folder: standard names,
labels, one stamp for a plugin and an asset database, the stats file, and a size limit that sends the oldest
snapshots to the Recycle Bin.

## What it does

- **Settings** live in `%LOCALAPPDATA%\skqe\settings.json`. They supply defaults for build-db and build-assets
  (Data, load order, threads, staging, MO2), the output folder and its size limit, diagnostic mode, and db watch's
  mode. A flag on the command line always beats a setting; a setting beats the built-in default.
- **Snapshots:** a build with no `--out`, or an `--out` that is an existing folder, gets a standard name
  `<stamp>_<kind>[_<desc>].db`, so a folder of builds sorts by time.

## Quick examples

```powershell
skqe settings
skqe settings list
skqe settings get output.dir
```

```text
settings file: ...\skqe\settings.json
watch.mode         (not set)
    db watch: auto (sync a change at once) or ask (confirm first)
output.dir         C:\skqe-work\snapshots
    folder builds go to when --out is not given (or names a folder): <stamp>_plugin|assets[_desc].db
output.max_gb      (not set)
    size limit of that folder in GB (fractions ok; 0 or unset = none); after a build the oldest snapshot sets go to the Recycle Bin
diagnostic         (not set)
    on | off (default off): write a stats .txt next to each built database
build.data         C:\...\Skyrim Special Edition\Data
    default --data of build-db and build-assets (the Data folder)
...
```

(The first line names your settings file in full; trimmed here.)

## Settings

```text
skqe settings [list] | get <key> | set <key> <value> | unset <key>
```

| Command | Does |
|---|---|
| `skqe settings` / `skqe settings list` | every key with its value and what it means |
| `skqe settings get <key>` | the value (exit code 1 when not set) |
| `skqe settings set <key> <value>` | set it (a bad value is refused, exit code 2) |
| `skqe settings unset <key>` | remove it (the default applies again) |

| Key | Meaning |
|---|---|
| `output.dir` | the folder builds go to when `--out` is not given, and the folder `output.max_gb` limits |
| `output.max_gb` | that folder's size limit in GB (fractions ok; 0 or not set: no limit) |
| `diagnostic` | `on` or `off` (default off): write a stats `.txt` next to each database build-db and build-assets make |
| `build.data` | `--data` of build-db and build-assets |
| `build.load_order` | `--load-order` of build-db and build-assets (`--plugins` on the command line leaves it unused; with `--mo2` on the command line the profile's plugins.txt beats it, in both) |
| `build.threads` | `--threads` of build-db and build-assets |
| `build.staging` | `--staging` of build-assets (a folder, or `auto`) |
| `build.mo2` | `--mo2` of build-db and build-assets (build-db: not used when `--mo2`, `--profile`, `--load-order` or `--plugins` is given; build-assets: not used when `--staging` or `--mo2` is) |
| `build.profile` | `--profile` of build-db and build-assets (needs `build.mo2` for build-db) |
| `build.manager` | `--manager` of build-assets (`vortex` or `mo2`) |
| `watch.mode` | db watch: `auto` or `ask` |
| `data` | the Data folder `skqe staging --set-data` saved; beats the game folder from the registry |
| `staging` | the staging folder `skqe staging --set-staging` saved; beats detection |

```powershell
skqe settings set output.dir "C:\skqe-work\snapshots"
skqe settings set output.max_gb 300
skqe settings set diagnostic on
skqe settings set build.data "C:\...\Skyrim Special Edition\Data"
skqe settings set build.load_order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt"
skqe settings set build.threads 16
skqe settings set build.staging auto
skqe settings set build.manager vortex
skqe settings set watch.mode auto
skqe settings unset output.max_gb
```

```text
output.dir = C:\skqe-work\snapshots
output.max_gb = 300
...
```

Numbers and true / false written by hand in the file are read too (20 as "20", true as "on").

**Saved Data and staging folders.** `skqe staging --set-data` / `--set-staging` ([[skqe staging|skqe-staging]]) save
the settings `data` and `staging` in the same file; they change only those two keys.

## Another settings file

`--settings <file>`, accepted by every command, makes skqe read and write that file instead (for tests, or a second
setup). The environment variable `SKQE_SETTINGS_DIR` moves the folder of `settings.json`.

```powershell
skqe settings --settings C:\skqe-work\test-settings.json
```

```powershell
skqe build-db --settings C:\skqe-work\test-settings.json --out C:\skqe-work\vanilla.db --data "C:\...\Skyrim Special Edition\Data" --plugins Skyrim.esm,Update.esm,Dawnguard.esm,HearthFires.esm,Dragonborn.esm
```

Only the settings file moves with `--settings` / `SKQE_SETTINGS_DIR`. The dbq state (`history.jsonl`, `state.json`
= the databases `skqe db use` remembers, `taught.json`, `build.log`) is in `%LOCALAPPDATA%\skqe\dbq`, or in the
folder `SKQE_DBQ_STATE` names; `skqe db build --in local` puts databases in `%LOCALAPPDATA%\skqe\db`.

## Standard names

With no `--out` (the file goes to `output.dir`) or an `--out` that is an existing folder, the file is named
`<stamp>_<kind>[_<desc>].db`:

```text
2026-11-26_160920_plugin.db
2026-11-26_160920_plugin.txt              (the stats file, with --diagnostic)
2026-11-26_160920_assets.db
2026-11-26_160920_plugin_before-patch.db
```

- **stamp** = `YYYY-MM-DD_HHMMSS`, local time when the build started;
- **kind** = `plugin` (build-db) or `assets` (build-assets);
- **desc** only with `--desc`: lowercased, spaces become `-`, only `[a-z0-9-]` kept, at most 40 characters.

An `--out` that is a file path works as it always did.

```powershell
skqe build-db --desc "before patch"
skqe build-db --stamp 2026-11-26_120000 --desc "before patch"
skqe build-assets --stamp 2026-11-26_120000 --desc "before patch"
```

### One stamp for both databases

Build the plugin and the asset database of one snapshot with the same stamp and they sort together: `--stamp`, or
the environment variable `SKQE_BUILD_STAMP` (the flag wins). A script that builds both gives them the same stamp, so
the two databases and their stats files sort together. A malformed stamp is refused. Both databases record the stamp
(`skqe_meta.build_stamp`), and [[skqe-w check-assets|skqe-w-check-assets]] checks a pair of one snapshot only (its
`--build` makes such a pair).

```powershell
$env:SKQE_BUILD_STAMP = "2026-11-26_120001"; skqe build-db; skqe build-assets
```

```bash
SKQE_BUILD_STAMP=2026-11-26_120002 skqe build-db && SKQE_BUILD_STAMP=2026-11-26_120002 skqe build-assets
```

(In PowerShell `$env:SKQE_BUILD_STAMP` stays set for the rest of the session: `Remove-Item Env:SKQE_BUILD_STAMP`.)

## The stats file

`--diagnostic` (or the `diagnostic` setting) writes `<name>.txt` next to the database: skqe version and commit,
command line, settings file, inputs, threads, total and per-phase times, file size, every table with its row count,
total rows, indexes, what was moved to the Recycle Bin, and comments. `--comment <text>` adds a comment line
(repeatable). `--no-diagnostic` turns it off for one run.

The file also gives the file name, kind and stamp. For a plugin database the inputs are the Data folder and load order
file with the plugin count; for an asset database they are the roots, archives and files counts. The row counts are
read from the finished database with one read connection. The plugin and the asset database each get their own stats
file. Progress lines still go to stderr as always; the builders have no other profiling output.

```powershell
skqe build-db --diagnostic --comment "after installing the armor pack"
skqe build-db --no-diagnostic
```

```text
file: 2026-11-26_160920_plugin.db
kind: plugin
stamp: 2026-11-26_160920
skqe: 0.98 (commit ...)
command line: build-db
settings file: ...
data: ...
load order file: ...
plugins in the load order: 2769
threads: 16
build time: 99.73 s
  [  2.41s] load order: 2769 plugins (257 full, 2512 light), 1 missing masters
  ...
file size: 3175268352 bytes (2.96 GB)
# tables
asset_refs 616601
form_names 729744
forms 5180794
...
# indexes
...
moved to the Recycle Bin: none
# comments
```

## Size limit: old snapshots to the Recycle Bin

After a build, when `output.max_gb` is set and the `output.dir` folder is over it, the oldest snapshot sets (all files
of one stamp) go to the **Recycle Bin** until it fits. The set just written, the newest set in the folder and any file
without a standard name stay. A `<stamp>_*.db.building` / `.early` file an interrupted build left (over an hour old,
not in use) goes with its set; it is listed on stderr and in the stats file. Only files with a standard name are ever
candidates; the stats file also says how many bytes of the folder skqe never removes (other names, subfolders, young
temp files). The removal is the shell's undoable delete, never a permanent one. A file the Recycle Bin cannot take (no
bin on the drive, the bin set to delete at once, a file over the bin's size limit, which Windows would delete for
good, a NoRecycleFiles policy, a path over about 250 characters) is left alone: a warning is printed and the pruning
stops. What was moved is reported on stderr and in the stats file.

## See also
- [[skqe build-db|skqe-build-db]] · [[skqe build-assets|skqe-build-assets]]
- [[skqe staging|skqe-staging]] — the saved Data and staging folders
- [[skqe db|skqe-db]] — `watch.mode`, dbq state
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
