# Linux

skqe and skqe-w run on 64-bit Linux, the Steam Deck (SteamOS) included. Every command works as on Windows. This page
covers what is different: download, paths, where it finds the game, and what isn't there yet.

## What it does

The Linux download holds `skqe`, with its data files built in, like `skqe.exe` on Windows, and `skqe-w`, the writer,
with the data files it reads next to it (keep them together) and NIF support built in. They read the same plugins,
BSAs and strings files, from the game folder Steam installed under Proton.

**Requirements:** 64-bit x86 Linux with **glibc 2.38 or newer**. Nothing else is needed: the C++ runtime is built in.

| System | Works? |
|---|---|
| Ubuntu 24.04 and later (and Mint 22, Pop!_OS 24.04, ...) | yes |
| SteamOS 3 (Steam Deck, stable) | yes (glibc 2.39) |
| Arch, Manjaro, EndeavourOS (current) | yes |
| Fedora 39 and later, openSUSE Tumbleweed, Debian 13 | yes (glibc 2.38+) |
| Ubuntu 22.04, Debian 12 | no: glibc too old. [Build it yourself](#build-it-yourself) on that system. |

Not sure? `ldd --version` prints the glibc version on its first line.

## Download and run

Get it from [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198184) (the file named "Skyrim Query
Engine (Linux)", under Main files) or the [releases page](https://github.com/cecell/skyrim-query-engine/releases). The
same folder comes two ways: `skqe-<version>-linux-x86_64.zip` (Nexus and GitHub; Nexus takes no `.tar.gz`) and
`skqe-<version>-linux-x86_64.tar.gz` (GitHub). Then:

```sh
unzip skqe-<version>-linux-x86_64.zip          # or: tar xzf skqe-<version>-linux-x86_64.tar.gz
cd skqe-<version>-linux-x86_64
./skqe --version
./skqe-w --version
```

`unzip` and `tar` both keep `skqe` and `skqe-w` executable. If a graphical archive tool loses that, run
`chmod +x skqe skqe-w`.

So that `skqe` works from any folder, which is how every example on this wiki writes it, add the folder to your
PATH, for example at the end of `~/.bashrc`:

```sh
export PATH="$PATH:$HOME/skqe-<version>-linux-x86_64"
```

To check the download, compare it with `SHA256SUMS-linux.txt` from the GitHub release (it lists both files):
`sha256sum -c --ignore-missing SHA256SUMS-linux.txt`.

**Steam Deck:** switch to Desktop Mode and use Konsole. The home folder is writable, so unpack skqe there; no
developer mode or `pacman` is needed.

## Running the examples

The examples on this wiki are written for PowerShell on Windows. On Linux:

- write paths with `/` (`"$HOME/.steam/steam/steamapps/common/Skyrim Special Edition/Data/Skyrim.esm"`);
- quote paths with spaces, as on Windows;
- `skqe.exe` is `skqe`, `skqe-w.exe` is `skqe-w`.

Inside skqe, names from the game (plugin names in `plugins.txt`, a master's name, `Strings\...`, paths inside a BSA)
still use `\` and may differ in case from the files on disk. skqe handles that, see [Case](#case).

## Where it finds the game and your load order

skqe looks for Skyrim Special Edition (Steam app 489830) in your Steam libraries:
- `~/.steam/steam`, `~/.local/share/Steam`, and the Flatpak Steam;
- every extra library listed in `steamapps/libraryfolders.vdf` (an SD card on a Steam Deck included).

| | Windows | Linux |
|---|---|---|
| the game | from the registry | `steamapps/common/Skyrim Special Edition` in a Steam library |
| `plugins.txt` | `%LOCALAPPDATA%\Skyrim Special Edition` | the Proton prefix: `steamapps/compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim Special Edition` |
| My Games (`Skyrim.ini`) | Documents | the Proton prefix's `drive_c/users/steamuser/Documents` |
| `Skyrim.ccc` | next to `SkyrimSE.exe` | next to `SkyrimSE.exe` |

The game must have been run once under Proton, so that the prefix exists. `--data <folder>` and
`--load-order <plugins.txt>` always work and override the search, for example for a game installed outside Steam
or a mod manager's profile.

**Mod managers:** MO2 or Vortex running under Proton or Wine keeps a profile's `plugins.txt` inside its own
prefix. Pass that file with `--load-order`.

## Where skqe keeps its own files

skqe follows the XDG folders, so `$XDG_CONFIG_HOME` and `$XDG_DATA_HOME` move these:

| | Windows | Linux |
|---|---|---|
| settings (`settings.json`) | `%LOCALAPPDATA%\skqe` | `~/.config/skqe` |
| dbq state (history, taught answers, build log) | `%LOCALAPPDATA%\skqe\dbq` | `~/.local/share/skqe/dbq` |
| local databases (`skqe db build --in local`) | `%LOCALAPPDATA%\skqe\db` | `~/.local/share/skqe/db` |
| your own `search_filters.txt` | `%LOCALAPPDATA%\skqe` | `~/.local/share/skqe` |
| the Recycle Bin (old snapshots) | the Windows Recycle Bin | the desktop trash (`~/.local/share/Trash`, or `.Trash-<uid>` on another drive) |
| skqe-w's operation journal | `%LOCALAPPDATA%\skqe-w\journal` | `~/.local/share/skqe-w/journal` (an old `skqeedit/journal` there is used while it is the only one) |

Where this wiki writes `%LOCALAPPDATA%\skqe\...`, read the Linux column. `SKQE_SETTINGS_DIR`, `SKQE_DBQ_STATE` and
`SKQE_DATA` work as on Windows.

## Case

Skyrim's paths ignore case; Linux file systems don't. skqe matches every name it opens the way the game does,
ignoring case:
- plugins and masters;
- `Strings` files;
- BSAs;
- loose assets;
- the folders on the way to them.

So `skyrim.esm`, `Skyrim.ESM` and `SKYRIM.esm` on disk are all found as `Skyrim.esm`. If two files differ only in
case, the first in byte order wins.

## What's different or missing

- **skqe-w** works as on Windows ([[skqe-w Overview|skqe-w-Overview]]). It never writes into the game's folder or
  `--data`; a path is judged the way the system reads it (a link under the output folder, `<link>/..`). The paths it
  writes into plugins, plans and manifests keep Skyrim's backslashes; the paths it prints are the system's own.
  `eslify` runs `pex` instead of `pex.exe` for compiled scripts: put the Linux build of pex next to skqe-w or on PATH,
  give `--pex`, or use `--no-scripts`.
- The download has `skqe`, `skqe-w` with its data files and `SKQE_W_REFERENCE.md`, the README, BUILDING-LINUX.md and
  the licences.
- **`skqe db watch` and files still being written:** Linux can't tell skqe that a mod manager is still writing a
  file. A deploy in progress is picked up once its files stop changing. The same goes for cleaning up after an
  interrupted build.
- **Folder watching** uses inotify, with one watch per folder. A very large mod folder may need a higher limit:
  `sudo sysctl fs.inotify.max_user_watches=524288`.
- **Accented text** works as on Windows: output is UTF-8, and text that isn't is read as Windows-1252.

## Build it yourself

For a system with an older glibc, or to work on skqe or skqe-w:

```sh
sudo apt install build-essential cmake ninja-build git      # or your distribution's equivalents
git clone https://github.com/cecell/skyrim-query-engine.git
cd skyrim-query-engine
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
./build/skqe_tests data/patterns.json
```

skqe-w builds too; its NIF support needs Rust and a checkout of nif-rs
([[Building from Source|Building-from-Source#nif-support-optional-rust]]). GCC 13 or newer, or Clang. A binary built this way runs on systems with the same glibc or newer.
[[Building from Source|Building-from-Source#linux]] has the options, and the repository's
[BUILDING-LINUX.md](https://github.com/cecell/skyrim-query-engine/blob/main/BUILDING-LINUX.md) has the details.

## Feedback

The Linux build is new. If something doesn't work, say so on the Nexus page or open a
[GitHub issue](https://github.com/cecell/skyrim-query-engine/issues). Please include:
- your distribution and its version;
- the output of `ldd --version | head -1` and `skqe --version`;
- the command you ran.

## See also
- [[Installation]] — the Windows zip
- [[Paths and Shells|Paths-and-Shells]] — how the examples write paths
- [[Troubleshooting and FAQ|Troubleshooting]]
