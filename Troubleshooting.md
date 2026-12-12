# Troubleshooting and FAQ

Common problems and their one-line fixes.

## What it does

Each entry: what you see, why, and what to do.

## Double-clicking skqe.exe only flashes a window

It's a command-line program. Open PowerShell (or Command Prompt) in its folder and run `.\skqe.exe help`, or put the
folder on PATH ([[Installation]]).

## A name comes out as `[LSTRING:0x00012345]`

The plugin is localized and its string tables weren't found: skqe looks in the plugin's folder's `Strings\`, the
plugin's own BSA and `Skyrim - Interface.bsa`. Read the plugin from its place in Data (not a copy elsewhere), so the
strings are where the game would find them. Another language: `skqe build-db --language <name>`.

## A value comes out as `"#0A1B2C..."`

Raw bytes in hex: the subrecord has no pattern in the catalog, or its bytes don't fit the pattern (a damaged or
unusual record). The bytes are exact; skqe doesn't guess ([[Limits and Trust|Limits-and-Trust]]).

## A field path gives `null` although the record has the field

- Check the name against `skqe fields <plugin> <TYPE>`: a path that matches no field or sub-field gives `null`
  (another case of a sub-field name is fine: `SNAM.faction` finds `SNAM.Faction`).
- `[n]` past the last occurrence gives `null`: `CTDA[5]` on a record with two conditions.
- For a subrecord whose value is a list (`KWDA`, `CNTO`), `[n]` indexes inside the value, not the occurrences. See
  [[skqe export|skqe-export#field-paths]].

## Accented letters are wrong

Output is always UTF-8. In a PowerShell script that reads it (`| ConvertFrom-Json`), set the console to UTF-8 first:

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
```

A plugin whose text is in another code page than Windows-1252 (a Russian mod's, say) reads as the wrong letters in
any case; `skqe-w convert-text-utf8` can rewrite such a plugin's text as UTF-8.

## "The command line is too long"

A Windows command line stops at 32,767 characters, and at 8,191 through a `.cmd` file. Put long lists of forms in a
file: `skqe export --request <file>`, or `--form-file <file>` with `--load-order`
([[Paths and Shells|Paths-and-Shells#long-lists-the-command-line-limit]]).

## A plugin is refused (exit code 1)

skqe couldn't open it or it isn't a plugin; the message says why. With several plugins the others still come out. A
damaged plugin is refused with the reason, never half-read.

## JSON values don't work (skqe-w)

Use PowerShell 7 (7.3 or later) or Git Bash with the JSON in single quotes: `'{"remove":["Unique"]}'`. Windows
PowerShell 5.1 strips the double quotes inside an argument, so the same value arrives broken (`bad_value`); there use
`--% --value "{\"remove\":[...]}"` at the end of the line. In Command Prompt write
`"{\"remove\":[\"Unique\"]}"`. Or put the op in a file: `skqe-w apply --ops`
([[Paths and Shells|Paths-and-Shells#json-in-a-flag-value-skqe-w]]).


## skqe-w "refuses to write into Data" / "the output exists"

skqe-w never writes into a game Data folder or the game folder, and never replaces its input. Write to another
folder (`--out D:\Work\MyMod.esp`), check the result, then install it like a mod. An existing `--out` file is kept
unless you add `--overwrite`. The same rule applies to `skqe bash-tags --out`.

## `skqe invalid-refs`: "no database"

It reads a plugin database: give one with `--db`, remember one with `skqe db use <file.db>`, or build one
(`skqe build-db`, or `skqe db build` for both databases in one step). See [[skqe invalid-refs|skqe-invalid-refs]].

## "The load order changed after that build" (stale database)

Bring it up to date in place, in seconds: `skqe db sync --db <file.db>` ([[skqe db|skqe-db]]). For an asset
database: `skqe assets sync --db <assets.db>`. `skqe db watch` keeps both current while you mod.

## `db sync` rebuilt instead of syncing

It builds fresh, and says why, when that is faster or it can't compare: more than 35% of the load order's bytes
changed (`--max-share`), another schema, catalog or Data folder, a dropped index it uses. `--dry-run` shows what it
would do; `--no-rebuild` refuses instead.

## A build left `<file>.db.building` or `.early`

The build was interrupted. The old `<file>.db` is untouched (a build replaces it only on success). Delete the
leftover, or let the next snapshot build with `output.max_gb` move it to the Recycle Bin with its set
([[Snapshots and Settings|Snapshots-and-Settings#size-limit-old-snapshots-to-the-recycle-bin]]).

## eslify run fails with "the game is running"

The outside-files step (scripts) refuses while `SkyrimSE.exe` runs. Close the game, or add `--no-scripts`
([[Renumber and ESL|skqe-w-Renumber-and-ESL#2-run]]).

## "rebuild it with skqe build-db" / "rebuild it with skqe build-assets"

The database is from an older skqe: a plugin database of schema 19 or older, or an asset database of schema 6 or
older. `db sync`, `db add`, `db drop`, dbq and `skqe-w check-assets` refuse it; build it again
([[skqe build-db|skqe-build-db]], [[skqe build-assets|skqe-build-assets]]). `assets sync` builds an older asset
database fresh by itself.

## check-assets: "the two databases were built with different ..."

[[skqe-w check-assets|skqe-w-check-assets]] in database mode needs a plugin database and an asset database of one
snapshot: the same stamp, Data folder and load order, and the same plugin files (a mod updated between the two builds
is named). Build both from the same Data folder and load order with one `--stamp`
([[Snapshots and Settings|Snapshots-and-Settings#one-stamp-for-both-databases]]), or let `check-assets --build` make the pair.

## `db add`: "already built" or "refused: a plugin changed"

A module or extra can be added once (`skqe_modules` lists what is built). A module reads the plugins again, so it
refuses when a plugin changed since the build: `skqe db sync` first, or rebuild.

## See also
- [[Paths and Shells|Paths-and-Shells]] · [[Limits and Trust|Limits-and-Trust]] · [[Command Index|Command-Index]]
- More tasks: [[I want to ...|I-Want-To]]
