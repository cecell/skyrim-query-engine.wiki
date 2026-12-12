# Building from Source

How to build `skqe.exe` and `skqe-w.exe` yourself, test them, and find your way around the source. The release zips
already hold both programs; build them yourself to work on them, or for a system the release does not run on.

## What it does

The build makes, in `build\`:

| File | What |
|---|---|
| `skqe.exe` | the reader ([[Command Index|Command-Index]]) |
| `skqe-w.exe` | the writer ([[skqe-w Overview|skqe-w-Overview]]) |
| `skqe_tests.exe`, `skqeedit_tests.exe` | the test programs |
| `patterns.json`, `ut_reference.sql`, `search_filters.txt`, `dbq_families.json`, ... | the data files, next to the exes |

## Requirements

- Visual Studio 2026 with the **MSVC 14.44** toolset, CMake (the one that comes with Visual Studio) and Ninja.
- Git. The first configure downloads bsa-reader, beth-asset-metadata, skqe-papyrus-tools (the compiled-script reader
  behind build-assets' `pex_form_refs`) and mimalloc from GitHub, pinned to commits in `CMakeLists.txt`.
- Optional: Rust 1.92.0 (rustup installs it) and a checkout of [nif-rs](https://github.com/cecell/nif-rs) for skqe-w's
  NIF features; without them those features say "NIF support not built" and everything else works.

## Build

From the repository folder:

```powershell
git clone https://github.com/cecell/skyrim-query-engine.git
cd skyrim-query-engine
.\build.cmd
```

```powershell
.\build\skqe.exe --version
.\build\skqe-w.exe --version
```

Build options (CMake cache variables):

| Option | What it does |
|---|---|
| `SKQE_MIMALLOC=AUTO\|ON\|OFF` | The allocator (default AUTO). AUTO builds without a missing mimalloc and says so (`mimalloc: OFF (...)`); ON stops the configure; OFF uses the system allocator. |
| `SKQE_NIF=AUTO\|ON\|OFF` | NIF support for skqe-w (below). |
| `SKQE_EMBED_DATA=ON` | Compiles the data files into the exe, as releases do. |
| `SKQE_EMBED_DATA_FILES=<names>` | With `SKQE_EMBED_DATA=ON`: which files under `data/` to build in (`;`-separated; default all of them). A project that links the skqe library can build in only what it reads, e.g. `patterns.json`; a file not built in is read from `SKQE_DATA` or next to the exe. An unknown name stops the configure. |
| `SKQE_PG=AUTO\|ON\|OFF` | PostgreSQL support for the `skqe corpus add` commands, which serve the project's own corpus database ([[skqe corpus|skqe-corpus#postgresql-commands-source-builds-only]]). AUTO builds it when libpq is found; releases build with OFF. |

## NIF support (optional, Rust)

skqe-w's NIF features (`skqe-w nif`, the FaceGen meshes eslify renumbers, the door markers' collision, and
[[check-assets|skqe-w-check-assets]]' reading of a mesh the facts cannot settle) use `nif-ffi`, a Rust static library
with a C ABI from the public repository [cecell/nif-rs](https://github.com/cecell/nif-rs) (crate `crates/nif-ffi`).
The release builds it in on Windows and on Linux.

**The source checkout:**
- It is pinned by one commit, `SKQE_NIF_FFI_COMMIT` in `CMakeLists.txt` (nif-rs v1.5.0).
- Clone it at that commit: `git clone https://github.com/cecell/nif-rs <dir>`, then `git -C <dir> checkout <commit>`.
- The cache variable `SKQE_NIF_FFI_DIR` names it (default `C:/projects/nif-rs-<first 7 of the commit>`; on Linux
  `$HOME/build/nif-rs-<first 7>`).

**`SKQE_NIF` decides what a problem means:**
- AUTO (the default) builds NIF support when everything works. Otherwise it warns at configure time and builds
  without it.
- ON stops the configure with the reason.
- OFF skips it, and so does an empty `SKQE_NIF_FFI_DIR`.

**What the configure checks and builds:**
- It checks that the checkout is at the pinned commit with no changed tracked file.
- It builds the crate once as a probe, into the build folder's `nif-ffi-target`:
  `cargo build --release --locked --offline -p nif-ffi`, for `x86_64-pc-windows-msvc` with
  `RUSTFLAGS="-C target-feature=+crt-static"` (the static runtime, like the rest of the project) or for
  `x86_64-unknown-linux-gnu`.
- The checkout's `rust-toolchain.toml` selects Rust 1.92.0.
- The library is linked with kernel32, ntdll, userenv, ws2_32 and dbghelp (Linux: gcc_s, util, rt, pthread, m, dl).

**A build without it still works:**
- The NIF features report "NIF support not built", and the tests that need it say they are skipped.
- That is a failure only if NIF was required: `-DSKQE_NIF=ON`, or `SKQE_REQUIRE_NIF=1` when running the tests.
- `skqe-w --version` names the library (`nif-ffi 1.5.0 (<commit>)`) or says it is missing.
- The release workflow requires it (`-DSKQE_NIF=ON`) and checks that `--version` names it.

## Linux

skqe and skqe-w build on Linux with GCC 13 or newer, CMake and Ninja (skqe-w with NIF support when Rust and the
nif-rs checkout are there, as above):

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
./build/skqe_tests data/patterns.json
```

Release builds add `-DSKQE_EMBED_DATA=ON -DSKQE_STATIC_LIBSTDCXX=ON` (data files built in, libstdc++ linked in, so
the binary needs only glibc). Details:
[BUILDING-LINUX.md](https://github.com/cecell/skyrim-query-engine/blob/main/BUILDING-LINUX.md).

## Data files

A local build reads `patterns.json`, `ut_reference.sql` and `search_filters.txt` from disk, so editing one needs no
build. Set `SKQE_DATA` to the repository's `data` folder and an edit takes effect on the next run; otherwise the copies
next to the exe are used (the build refreshes them). Releases are built with `-DSKQE_EMBED_DATA=ON`, which compiles
the three files into the exe; a copy on disk still wins over the built-in one. `skqe --version` lists where each file
came from. The catalog's format is on [[Pattern Catalog|Pattern-Catalog]].

## Tests

```powershell
ctest --test-dir build
```

**`skqe_tests.exe`:**
- The snapshot tests run on temp folders and the built `skqe.exe`: names, stamps, settings precedence, stats files,
  and pruning through a fake recycle function.
- Unit tests use hand-built valid and damaged plugins, strings files and zlib streams.
- The asset readers are tested on synthetic bytes.
- build-assets' winners are tested on a fixture tree (hardlinks, BSAs, an MO2 instance), written to
  `%TEMP%\skqe_tests_assets`.

**Running the test programs yourself:** pass the data, as in `build\skqe_tests.exe data\patterns.json` and
`build\skqeedit_tests.exe data`. Tests that need something the system lacks print `skipped: <test>: <reason>`.
CI runs them on every push: both on Windows, `skqe_tests` on Linux.

**Checking a database:** `tools/verify_tables.py <db> build/skqe.exe <data dir> <plugin> <TYPE>...` checks a
database cell for cell against `skqe export`.

### Fuzzing

The fuzzer uses MSVC's libFuzzer and AddressSanitizer:

```powershell
cmake -S . -B build-fuzz -G Ninja -DCMAKE_BUILD_TYPE=Release -DSKQE_FUZZ=ON
cmake --build build-fuzz --target skqe_fuzz
build-fuzz\skqe_fuzz.exe <corpus dir> -max_total_time=600 -max_len=262144
```

- **Inputs:** every input is tried as a plugin (every field of every record decoded), a strings file and a zlib
  stream.
- **Seeds:** seed the corpus with small plugins, or with `skqe_tests --seeds <dir>` from a normal build.
- **Running it:** run it from a vcvars prompt, so that the ASan runtime DLL is found.
- **Scope:** a fuzz build only builds `skqe_fuzz`. CI fuzzes for 5 minutes on every push.

## Source layout

| Path | What |
|---|---|
| `src/plugin.*` | the Plugin / Record / Field objects and path selection |
| `src/pattern_engine.*`, `src/pattern_value.*` | the pattern decoder and its value type |
| `src/inflate.*` | zlib for compressed records, altered from Mark Adler's puff |
| `src/strings.*` | localized strings, from loose files or BSAs |
| `src/platform/` | everything that differs between Windows and Linux (paths, case-insensitive lookup, processes) |
| `src/db_build.*`, `src/db_schema.*`, `src/db_util.h` | `skqe build-db`: the builder, the per-record-type tables (generated from the catalog), SQLite and queue helpers |
| `src/db_watch.h` | `DbWatcher`, the folder watching behind `skqe db watch` |
| `src/dump_strings.*` | `skqe dump-strings`; `tools/lstring_audit.cpp` checks the localized-field list against the string tables |
| `src/corpus.*`, `tools/corpus_cli.cpp` | `skqe corpus` |
| `src/snapshot.*`, `src/settings.*` | standard names, stamps, the stats file and the output-folder limit; the settings file |
| `src/asset_build.*`, `src/asset_readers.*` | `skqe build-assets`; the PEX, HKX, TRI and NIF-texture readers and asset path rules |
| `src/edit/`, `tools/skqeedit.cpp`, `tests/test_edit.cpp` | the plugin writer, skqe-w |
| `src/asset_check.*`, `src/asset_loaded.*`, `src/check_tiers.*`, `tools/skqeedit_checkassets.inc` | `skqe-w check-assets`: the file checks, database mode (used forms, the file graph, `via`), the tier filter |
| `src/nif/`, `tools/skqeedit_nif.inc`, `tests/test_nif.inc` | the NIF library's C++ wrapper (`nif_lib`), mesh bytes from files and BSAs (`nif_source`), `skqe-w nif` and its tests |
| `tools/skqe.cpp` | the `skqe` command line |
| `tools/export_catalog_meta.py` | adds `_multi` (repeating subrecords) and `_display` (display names) to the catalog |
| `tools/verify_tables.py` | checks a built database against `skqe export` |
| `tools/nif_obnd_study.py` | fits the OBND rule from the table the tests write |
| `tests/test_skqe.cpp`, `tests/fuzz_plugin.cpp` | unit tests; the libFuzzer target |
| `third_party/sqlite` | the SQLite amalgamation (public domain) |
| `data/patterns.json` | the [[pattern catalog|Pattern-Catalog]], with the strings file each localized field uses |

## Making a release

A version tag runs `.github/workflows/release.yml`. It builds the Windows and Linux packages on GitHub's runners,
tests, hashes and scans them, publishes the GitHub release, and uploads both to Nexus Mods. To release:

1. Set the version in `CMakeLists.txt`.
2. Add `release_notes/<version>.md`. Its first line and its `## ` sections become the Nexus changelog.
3. Update this wiki: the Nexus file notes point readers here.
4. Push the commit, then the tag: `git tag v<version>` and `git push origin v<version>`.

Running the workflow by hand from the Actions page does everything except publish.

## See also
- [[Installation]] — the released zip; [[Linux]] — the Linux tarball
- [[Changelog]] — what is in each release
- [[Command Index|Command-Index]]
