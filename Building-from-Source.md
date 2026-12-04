# Building from Source

How to build `skqe.exe` and `skqeedit.exe` yourself. Needed for skqeedit, which is not in the release zip yet. The
repository's [README](https://github.com/cecell/skyrim-query-engine/blob/main/README.md#building) has the details.

## What it does

The build makes, in `build\`:

| File | What |
|---|---|
| `skqe.exe` | the reader ([[Command Index|Command-Index]]) |
| `skqeedit.exe` | the writer ([[skqeedit Overview|skqeedit-Overview]]) |
| `skqe_tests.exe`, `skqeedit_tests.exe` | the test programs |
| `patterns.json`, `ut_reference.sql`, `search_filters.txt`, `dbq_families.json`, ... | the data files, next to the exes |

## Requirements

- Visual Studio 2026 with the **MSVC 14.44** toolset, CMake (the one that comes with Visual Studio) and Ninja.
- Git. The first configure downloads bsa-reader, beth-asset-metadata and mimalloc from GitHub, pinned to commits in
  `CMakeLists.txt`.
- Optional: Rust 1.92.0 for skqeedit's NIF features (`skqeedit nif`); without it those features say "NIF support not
  built" and everything else works.

## Build

From the repository folder:

```powershell
git clone https://github.com/cecell/skyrim-query-engine.git
cd skyrim-query-engine
.\build.cmd
```

```powershell
.\build\skqe.exe --version
.\build\skqeedit.exe --version
```

Build options (CMake cache variables): `SKQE_MIMALLOC=AUTO|ON|OFF` (the allocator; AUTO builds without it when it is
missing and says so), `SKQE_NIF=AUTO|ON|OFF` (NIF support), `SKQE_EMBED_DATA=ON` (compile the data files into the exe,
as releases do).

## Linux

skqe (not skqeedit yet) builds on Linux with GCC 13 or newer, CMake and Ninja:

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
next to the exe are used (the build refreshes them). `skqe --version` lists where each file came from.

## Tests

```powershell
ctest --test-dir build
```

`skqe_tests.exe` and `skqeedit_tests.exe` run unit tests on hand-built valid and damaged plugins, strings files and
compressed streams, and the asset readers on synthetic bytes. The README describes the fuzzing build too.

## See also
- [[Installation]] — the released zip and the Linux tarball
- [[Changelog]] — what is in each release
- [[Command Index|Command-Index]]
