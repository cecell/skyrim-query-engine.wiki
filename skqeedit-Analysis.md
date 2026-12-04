# skqeedit: Analysis tools

Read-only research tools: what a mod does (`profile`), what a patch's author decided per field (`patch-decisions`),
a bashed patch predicted and compared (`bashed-patch compare`), a plugin's `.seq` file (`generate-seq`), and the
self-tests of the reader and writer (`rebuild`, `mastercheck`, `selfcheck`, `roundtrip`, `placement-proof`).

## At a glance

| Tool | Answers |
|---|---|
| [`profile`](#profile-what-a-mod-does) | what each plugin does: new and override records per type, placed references, which fields its overrides change, masters, ITM, a category, bash tags with evidence |
| [`patch-decisions`](#patch-decisions-what-a-patchs-author-decided) | for every override of a patch-like plugin, per field: kept the winner, took one master's value, went back to vanilla, merged, or new |
| [`bashed-patch compare`](#bashed-patch-compare) | a bashed patch predicted from the load order and tags, compared with the real one |
| [`generate-seq`](#generate-seq-a-plugins-seq-file) | the plugin's `.seq` file (its start-game-enabled quests) |
| [`rebuild`](#rebuild-mastercheck-selfcheck-roundtrip) | plugins written back from a database, compared with the originals |
| [`mastercheck`, `selfcheck`, `roundtrip`](#rebuild-mastercheck-selfcheck-roundtrip) | the reader and writer checked against real plugins |
| [`placement-proof`](#placement-proof) | where add-sub places new subrecords |

None of them changes a plugin; output goes to `--out`, `--csv`, `--db` or `--out-dir` (never into a game folder).

## profile: what a mod does

```text
skqeedit profile <plugin|folder>... [--list file] [--data <folder>]... [--load-order plugins.txt] [--json | --csv] [--out <folder>]
                 [--bash-tags-csv <file>] [--shard i/n] [--threads N] [--tag-lists ordered|unordered] [--tags-compat analyzer]
                 [--base-copy winning|defining] [--include-bethesda] [--pending-mb N] [--no-itm] [--no-tags] [--tags <csv>]
                 [--itm-masters <folder>] [--evidence N] [--ccc <Skyrim.ccc>]
```

New and override records per type; new placed references and the cells and worlds they are in; the record-type
histogram; for each overridden type the sets of fields the overrides change against the copy they override, with
their shares; the masters (Bethesda, Creation Club, mod); ITM and deleted records; which mods' records it overrides
("patch-like": two or more non-Bethesda masters); the bash tags with evidence; and a rule-based category. Without
plugins, `--load-order` plus `--data` profiles every plugin of the order. `--out` writes CSV tables (plugins, types,
signatures, masters, tags, evidence, cells). The Bethesda plugins, a Bashed Patch and a plugin with a `{{BASH:...}}`
description are skipped (listed with the reason), as in [[skqe bash-tags|skqe-bash-tags]].

```powershell
skqeedit profile "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data"
skqeedit profile "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --json
```

```text
C:\...\Skyrim Special Edition\Data\MyMod.esp
  category: places references in existing cells (R06)
  masters: 3 (bethesda 3, creation club 0, mod 0; missing 0, ambiguous 0)
    bethesda Skyrim.esm  overridden 11
    bethesda Update.esm  overridden 0
    bethesda Dawnguard.esm  overridden 1
  records: 417   new 405 (97.1%)   override 12 (2.9%)
  deleted 0   identical by field comparison 10   ITM 0   unresolved overrides 0   bad owner index 0
  references: 149 new in 11 cells (10 interior) and 1 worlds: REFR 149
  ...
  patch-like: no (overrides records of 0 non-Bethesda masters)
  bash tags: C.Water(1, 0.2% of records, 8.3% of overrides)
      C.Water: Skyrim.esm:023774 RaldbtharBlackreach01 [CELL] XCLW: -1596.446044921875 -> -1596.0
  ...
```

### Bash tags with their evidence

`--bash-tags-csv` writes the tags in BashTags.csv's layout: the same engine and bytes as
[[skqe bash-tags|skqe-bash-tags]].

```powershell
skqeedit profile "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --bash-tags-csv C:\skqe-work\tags_profile.csv --no-itm
```

```text
"Plugin","Bash Tags"
"MyMod.esp","C.Water"
```

### A whole load order

```powershell
skqeedit profile --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\profile --threads 8
```

## patch-decisions: what a patch's author decided

```text
skqeedit patch-decisions <plugin|folder>... [--list file] --data <Data> [--load-order plugins.txt] [--ccc <Skyrim.ccc>] --db <out.db>
                         [--csv-dir <folder>] [--slice name] [--all] [--threads N] [--shard i/n] [--max-value-bytes N] [--append]
```

For every override record of a patch-like plugin (two or more mod masters; `--all`: every plugin), per field: kept the
winner, took one master's value, went back to the vanilla value, merged lists, merged flags or array elements, or wrote
a new value. Written to a SQLite database (plugins, records, decisions, meta) and, with `--csv-dir`, summary CSVs
(`class_by_type.csv`, `field_rules.csv`, `rules_by_class.csv`, `plugin_summary.csv`). An existing `--db` is refused
unless `--append`.

```powershell
skqeedit patch-decisions "C:\...\Skyrim Special Edition\Data\MyMod_Patch.esp" --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --db C:\skqe-work\decisions.db
skqeedit patch-decisions "C:\...\Skyrim Special Edition\Data\MyMod_Patch.esp" --data "C:\...\Skyrim Special Edition\Data" --db C:\skqe-work\decisions.db --csv-dir C:\skqe-work\decisions --append
```

```text
patch-decisions: 1 plugin(s) scanned (182 override records, 586 field rows), 0 skipped, 0 not subjects, 0 not read, 0 s, database C:\skqe-work\decisions.db
patch-decisions: summaries in C:\skqe-work\decisions
```

## bashed-patch compare

```text
skqeedit bashed-patch compare --input <config.json> --patch <patch.esp> --data <Data> --out <folder>
                              [--winner-only] [--no-carry-compression] [--mergers 315|dev] [--threads N]
```

Predicts a bashed patch from the load order and the bash tags applied to each plugin, then compares the prediction
with the real patch record by record and field by field: `slots.csv` (one row per record and field where the
prediction or the patch differs from the winning copy, with the state `match`, `differs`, `not_in_patch`,
`patch_only`, `record_missing`) and `records.csv`. `config.json` holds the load order (`loadOrder`), the tags per
plugin, the importers with their sources, and the excluded plugins: you write it from your Wrye Bash setup.

```powershell
skqeedit bashed-patch compare --input C:\skqe-work\bp-config.json --patch "C:\...\Skyrim Special Edition\Data\Bashed Patch, 0.esp" --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\bp
```

Reference: [bashed patch](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#bashed-patch-bashed-patch-compare).

## generate-seq: a plugin's .seq file

`skqeedit generate-seq <plugin> (--out <file.seq> | --out-dir <folder>) [--overwrite]`: the FormIDs of the plugin's
own new quests with Start Game Enabled, not deleted, in file order (u32 little-endian, no header); overrides of a
master's quests are never listed; no such quest: a 0-byte file. `--out-dir` writes `<folder>\seq\<plugin>.seq`. An
existing file is kept unless `--overwrite`.

```powershell
skqeedit generate-seq "C:\...\Skyrim Special Edition\Data\Dawnguard.esm" --out-dir C:\skqe-work\seqout
skqeedit generate-seq "C:\...\Skyrim Special Edition\Data\MyMaster.esm" --out C:\skqe-work\MyMaster.seq --overwrite
```

## rebuild, mastercheck, selfcheck, roundtrip

- `rebuild --db x.db --out-dir <folder> [--name P] [--smallest N] [--offset N] [--csv out.csv] [--keep-all] [--no-compare]`:
  plugins written back from a `skqe build-db --with rebuild` database, smallest first, each compared with its original
  at three levels; a rebuild identical in bytes is deleted unless `--keep-all`.
- `mastercheck <plugin|folder>... [--csv out.csv]`: add-master on each plugin in memory, then every record compared
  with the original by decoded values and what its FormIDs point at.
- `selfcheck <plugin|folder>... [--threads n]`: the reader against the decoder on every subrecord, every value encoded
  back and compared, group placement against the writer's rules; a localized plugin's text fields are checked against
  its string tables.
- `roundtrip <plugin|folder>... [--csv out.csv] [--recompress] [--threads n]`: each plugin read and written back in
  memory at three levels, compared with the input.

`skqe build-db --with rebuild` also stores what the decoded tables can't say about a file: the `rb_` tables (group
layout, header words, field order, and each field's residuals such as string IDs, non-zero padding or text encoding).
`skqeedit rebuild` then writes a plugin back from the database alone and compares it with the original at three
levels: decoded data, field order, bytes. The whole chain, from the repository (the last line, a helper script, checks
the results against the plugins):

```powershell
skqe build-db --out x.db --data "<Skyrim>\Data" --with rebuild
skqeedit rebuild --db x.db --out-dir out --smallest 500 --csv results.csv
python -I tools\rebuild_check.py results.csv out "<Skyrim>\Data" out.csv
```

`roundtrip`, `selfcheck` and `mastercheck` below are read-only. The helper `python -I tools\check_edits.py build <work dir>`
makes real edits and checks each with `skqe diff --include-unknown`. The generated data files `data/field_order.csv` and
`data/catalog_open.csv` come from `tools/gen_edit_data.py`.

```powershell
skqeedit rebuild --db C:\skqe-work\rebuild.db --out-dir C:\skqe-work\rebuilt --smallest 5
```

```powershell
skqeedit mastercheck "C:\...\Skyrim Special Edition\Data\MyMod.esp" --csv C:\skqe-work\mastercheck.csv
skqeedit selfcheck "C:\...\Skyrim Special Edition\Data\MyMod.esp" --threads 4
skqeedit roundtrip "C:\...\Skyrim Special Edition\Data\MyMod.esp" --csv C:\skqe-work\roundtrip.csv --threads 4
```

```text
plugins 1, refused 0, records compared 417, records that read differently 0 in 0 plugins
possible FormIDs flagged 0 in 0 plugins
...
opaque records 0 in 0 plugins
plugins with trailing bytes 0, with duplicate FormIDs 0, HEDR count differs 0
```

## placement-proof

`skqeedit placement-proof <layouts.tsv> <out.tsv>`: each input line (records, type, signatures, indexes) has each
listed subrecord taken out and placed again; one line out per test (the place it got, or -1 and the refusal). A
developer's check of `add-sub`; the input format is in the source's tests.

```powershell
skqeedit placement-proof C:\skqe-work\layouts.tsv C:\skqe-work\placement.tsv
```

## See also
- [[skqe bash-tags|skqe-bash-tags]] — tags for a whole load order as BashTags.csv
- [Mod profile and patch decisions in the reference](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#mod-profile-and-bash-tags-profile)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
