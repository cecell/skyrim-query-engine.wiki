# Limits and Trust

How skqe was checked, what that shows and doesn't, and what it can't do.

## What it does

**How it was verified.** The decoder was checked value for value against an xEdit dump of the 80 Bethesda plugins:
1,251,209 records and 5,763,688 values, with 0 mismatches. `skqe help` states the same (5.7 million values).

**What that proves.** That skqe agrees with xEdit on those plugins, not that both are right. Research since has found
errors in both, and the corrections are applied to the catalog in batches: some fields called `unknown` or `unused`
have a known meaning, and a few layouts are incomplete. When a field's bytes don't fit its pattern, skqe gives the raw
bytes as hex (`"#0A1B..."`) rather than guess.

skqeedit has its own test program (`skqeedit_tests.exe`), and `skqeedit selfcheck` /
`roundtrip` / `mastercheck` run its reader and writer against any plugin you give them
([[Analysis tools|skqeedit-Analysis#rebuild-mastercheck-selfcheck-roundtrip]]).

## Known limits

- **One plugin at a time** for `skqe export` without `--load-order`: you see that plugin's copy of a form, not the
  winner. Use `--load-order` ([[Conflicts and Winners|Conflicts-and-Winners]]) or a database.
- **Paired subrecords come out as separate lists** in file order, not paired: `LVLO` + `COED`, `CTDA` + `CIS1`/`CIS2`,
  NPC tint layers.
- **Strings in English** by default (`skqe build-db --language` for others). Text that isn't valid UTF-8 is read as
  Windows-1252; text in another code page (a Russian mod's) shows the wrong letters.
- **Not xEdit's conflict status:** `--conflicts` compares every field as it reads; xEdit ignores more fields.
- **Skyrim Special Edition only.** LE plugins (HEDR 0.94) are read; `skqeedit upgrade-le` converts them.

## Damaged and hostile files

Every size and count skqe reads from a file is checked before it is used, so a damaged or crafted file cannot make
skqe read out of bounds or allocate gigabytes:
- group and record sizes, against their parent group and the file;
- a compressed record's claimed size, against what deflate can produce (and 256 MB);
- list counts, against the bytes left;
- strings files and plugin headers, against sane limits.

BSAs are read with [bsa-reader](https://github.com/cecell/bsa-reader), which validates every table.

- **A plugin that can't be read** is refused with a reason, for example "damaged plugin: a group at offset 1234 has
  an impossible size" (exit code 1). `build-db` reports it, records the reason in `plugins.load_error`, leaves its
  rows out entirely, and builds the rest.
- **A subrecord whose bytes don't fit its pattern** is kept raw: `"#0A1B..."` in exports, a BLOB in
  `subrecord_raw.bytes` in a database. The rest of the record still decodes. The project's CI fuzzes the reader for 5 minutes on every push. skqe only reads; skqeedit never writes
into a Data folder or the game folder and never replaces its input.

## See also
- [[Concepts]] · [[Troubleshooting and FAQ|Troubleshooting]]
- [[Pattern Catalog|Pattern-Catalog]] — how fields are decoded
