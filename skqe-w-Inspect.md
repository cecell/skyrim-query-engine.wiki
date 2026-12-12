# skqe-w: Inspect a record

Read-only looks at a plugin with skqe-w: a record's raw bytes and offsets (`show`), what each value is and takes
(`describe`), why a placed reference must be persistent (`why`), the file's groups in order (`tree`), a terminal
menu over one record (`edit`), and the facts of a mesh (`nif inspect`).

## At a glance

| Goal | Command |
|---|---|
| [bytes, offsets and sizes of a record](#bytes-and-offsets-show) | `skqe-w show <plugin> [--form F]` |
| [what a value is, its range, options, flag names](#what-a-value-takes-describe) | `skqe-w describe <plugin> --form F [--field P] [--json] [--full]` |
| [the same from the catalogue alone](#what-a-value-takes-describe) | `skqe-w describe --type T --field P [--json]` |
| [why a reference must be persistent](#why-a-reference-must-be-persistent) | `skqe-w why <plugin> --form F [--data ...] [--load-order ... \| --db ...]` |
| [groups and record headers in file order](#groups-and-records-in-file-order-tree) | `skqe-w tree <plugin>` |
| [edit a record from a menu](#edit-a-record-from-a-menu-edit) | `skqe-w edit <plugin> --form F [--data ...]` |
| [facts of a mesh](#a-meshs-facts-nif-inspect) | `skqe-w nif inspect <mesh> [--data ...]` |

## Bytes and offsets: `show`

A record (default: the TES4 header): every subrecord with its size and hex bytes, and every value with its path,
byte offset and size. One JSON object.

```powershell
skqe-w show "C:\...\Skyrim Special Edition\Data\MyMod.esp"
skqe-w show "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800
```

```json
{"type":"TES4","flags":"00000000","form_version":44,"subs":[{"sig":"HEDR","size":12,"hex":"9A99D93FDC010000B4EE0800","values":[{"path":"version","offset":0,"size":4,"value":1.7000000476837158},{"path":"num_records","offset":4,"size":4,"value":476},{"path":"next_object_id","offset":8,"size":4,"value":585396}]},{"sig":"CNAM","size":10,"hex":"4D6F64417574686F7200","values":[{"path":"","offset":0,"size":10,"value":"ModAuthor"}]}, ...]}
```

```json
{"type":"WEAP","flags":"00000000","form_version":44,"subs":[{"sig":"EDID","size":16,"hex":"4477617276656E41657453776F726400","values":[{"path":"","offset":0,"size":16,"value":"DwarvenAetSword"}]}, ... ,{"sig":"DATA","size":10,"hex":"BE0A0000000010411100","values":[{"path":"value","offset":0,"size":4,"value":2750},{"path":"weight","offset":4,"size":4,"value":9.0},{"path":"damage","offset":8,"size":2,"value":17}]}, ...]}
```

FormIDs here are shown as stored (`"[03002FA0]"`, with `"formid":true`): `show` is about the bytes.

## What a value takes: `describe`

For each value (all of a record's, a subrecord's with `--field SIG`, or one): `field` (the path `set` takes), `kind`,
`type`, `value`, the current label or flags, `range`, `options` / `flags` (listed with `--field` or `--full`, else
counted), FormID target types, read-only values and why, notes and rules. `--type` asks the catalogue and the
lookup tables alone, without a plugin.

```powershell
skqe-w describe "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800
skqe-w describe "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field DATA.damage --json
skqe-w describe "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --full
skqe-w describe --type NPC_ --field ACBS.flags
skqe-w describe --type WEAP --field DATA.damage --json
```

```text
WEAP DwarvenAetSword MyMod.esp:000800
  EDID  string zstring = "DwarvenAetSword"
  VMAD[0]  int uint16 = 5  (0 to 65535)
    note: later values depend on it (a selector or a size): set changes it only where the layout stays
  ...
  VMAD[3][0][1]  enum enum_uint8 = "Added locally"  4 options (catalogue)
  ...
```

```json
{"ok":true,"form":"MyMod.esp:000800","type":"WEAP","edid":"DwarvenAetSword","leaves":[{"field":"DATA.damage","kind":"int","type":"uint16","value":17,"range":["0","65535"]}]}
```

```text
NPC_ (catalogue)
  ACBS.flags  flags uint32
    flags (npc__acbs): Female (0), Essential (1), Is CharGen Face Preset (2), Respawn (3), Auto-calc stats (4), Unique (5), Doesn't affect stealth meter (6), PC Level Mult (7), ...
```

So `--value '{"remove":["Is CharGen Face Preset"]}'` (or bit number `2`) is what `set` takes for that field
([[Ops Reference|skqe-w-Ops#value-kinds]]).

## Why a reference must be persistent

`skqe-w why X.esp --form F` (full form: `skqe-w why <plugin> --form F [--data <folder>] [--load-order <plugins.txt> | --db <x.db>] [--json]`). A placed
reference (REFR, ACHR, PGRE and the other placed types) is persistent when record flag 0x400 is set. The Creation Kit
makes one persistent for a fixed set of reasons: its base object (map markers, X markers and the other built-in
markers...), its own data (a teleport door...), and every form that points at it (linked references, enable parents,
script properties, quest aliases, packages, conditions...). `why` lists each reason it finds with a short text,
numbered steps that explain it, and the fix; or "no reason found" and what was searched.

Searched: the plugin and its masters (`--data`, default the plugin's folder); `--load-order`: also every active plugin
of the load order; `--db`: a [[skqe build-db|skqe-build-db]] database (its references: every plugin it holds; it has
no navmesh door links, and the result says so). `--json` gives the shape the edit menu reads.

```powershell
skqe-w why "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --data "C:\...\Skyrim Special Edition\Data"
skqe-w why "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt"
skqe-w why "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --db C:\skqe-work\lo.db --json
```

```text
REFR MyMod.esp:000801 in MyMod.esp, base OreAetherium (MyMod.esp:009295) (MISC): temporary
Searched (the plugin and its masters): Skyrim.esm, Update.esm, Dawnguard.esm, MyMod.esp

No reason found: nothing searched needs this reference to be persistent.
```

```json
{"ok":true,"ref":"MyMod.esp:000801","type":"REFR","edid":"","plugin":"MyMod.esp","base":{"form":"MyMod.esp:009295","type":"MISC","edid":"OreAetherium"},"persistent":false,"should_be_persistent":false,"master_group":false,"scope":{"kind":"db","searched":["MyMod.esp","database C:\\skqe-work\\lo.db (2771 plugins)"],"not_searched":["navmesh door links of the database's plugins (P-060): the database does not hold them; ..."]},"reasons":[],"summary":"no reason found"}
```

Exit 0 (reasons or none), 1 (not a placed reference, not found), 2 (usage). The same reasons are check rules
`P-001` .. `P-062` ([[check and rules|skqe-w-check]]).

- The reasons' texts are `persistence_reasons.csv`, next to the exe.
- `check` reports a temporary reference that has a reason (one rule per reason id, `P-001` to `P-062`), a persistent
  exterior reference where no cell has land in a world that has land (`P-090`), and, at `--validation info`, a
  persistent reference with no reason (`P-091`).
- Ops ask two questions through `confirm` ([[skqe-w Overview|skqe-w-Overview#refusals-force-and-questions]]):
  `persistence_needed` (clearing Persistent on a reference that has a reason; `force` does not pass it) and
  `make_persistent` (a field now points at a temporary reference: confirmed, it is made persistent). Both carry the
  reasons in the result.

## Groups and records in file order: `tree`

One line per group and record: group type and label; record type, stored FormID, flags, form version and the
version-control bytes.

```powershell
skqe-w tree "C:\...\Skyrim Special Edition\Data\MyMod.esp"
```

```text
TES4 00000000 flags=00000000 v44 vc=00000000/0000
GRUP 0 KYWD
  KYWD 030334B5 flags=00000000 v44 vc=00000000/0000
GRUP 0 MGEF
  MGEF 030625C9 flags=00000000 v44 vc=00000000/0000
  ...
```

## Edit a record from a menu: `edit`

`skqe-w edit X.esp --form F` (full form: `skqe-w edit <plugin> --form F [--data <folder>] [--load-order <plugins.txt>] [--db <x.db>].. [--overwrite]
[--keep-going] [--ascii] [--no-color]`): a terminal menu over one record, for people. Its values are numbered and grouped
by subrecord 1..N; a number edits one (an enum: lists its options with the current one marked; flags: a `[x]` / `[ ]`
list to toggle; others: a prompt that states the valid range). A bad value is refused with the reason and asked again.
Every change is one `set` op, as `apply` runs it. A question (`cell_crossing`, `unknown_area`) is asked: 1 Yes, 2 Yes and don't show this
again, 3 No, 4 No and don't show this again.

| Command | Does |
|---|---|
| `/save <file>` | writes the plugin (never into the game's folder or its Data; onto the input only with `--overwrite`) |
| `/undo`, `/diff` | take back the last change; the changes so far |
| `/check` | `check` on the plugin in memory |
| `/ops [file]` | the op list that reproduces the session (for `skqe-w apply`) |
| `/find <question>` | a `skqe dbq` question (skqe.exe beside skqe-w.exe; `--db` passed on), its rows numbered; a number opens that record |
| `/prompts [reset [kind]]` | the questions and their kept answers |
| `/clear`, `/help`, `/exit` | `/exit` asks once when changes are not saved |

It also reads a script of inputs on standard input (each input echoed, a transcript); a script stops at the first
refusal (exit 1) unless `--keep-going`, and answers a question with a line naming it (`cell_crossing 1`). Its files
(`edit_history.jsonl`, `edit_settings.json`) are in `%LOCALAPPDATA%\skqe\dbq`.

```powershell
skqe-w edit "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --data "C:\...\Skyrim Special Edition\Data"
skqe-w edit "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --data "C:\...\Skyrim Special Edition\Data" --db C:\skqe-work\lo.db --ascii --no-color
```

## A mesh's facts: `nif inspect`

`skqe-w nif inspect <mesh> [--what header,bounds,textures,strings,skin,extra,collision|all] [--data <folder>]
[--load-order <plugins.txt>] [--game-winner]`: the NIF library's facts about one mesh as JSON on stdout (default
sections: header, bounds, textures); the file it came from on stderr (`source: ...`). `<mesh>` is a file, a path under
the Data folder (the loose file, else the archive of the Data folder that holds it), or 
`<archive>.bsa:<path in the archive>`. A name that could mean two files is refused with the choices; `--game-winner` takes the one the game loads.
Exit 1 when the mesh is refused (not found, ambiguous, over 64 MiB, damaged, not Skyrim LE/SE), 2 usage.

```powershell
skqe-w nif inspect meshes\armor\iron\f\cuirasslightgnd.nif --data "C:\...\Skyrim Special Edition\Data"
skqe-w nif inspect meshes\armor\iron\f\cuirasslightgnd.nif --data "C:\...\Skyrim Special Edition\Data" --what all --game-winner --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt"
skqe-w nif inspect "C:\...\Skyrim Special Edition\Data\Skyrim - Meshes0.bsa:meshes\armor\iron\f\cuirasslightgnd.nif"
skqe-w nif version
```

```text
source: C:\...\Skyrim Special Edition\Data\Skyrim - Meshes0.bsa:meshes\armor\iron\f\cuirasslightgnd.nif
```

```json
{"bounds":{"aabb":{"max":[14.421288,14.320838,12.724558],"min":[-14.354366,-14.320839,-0.9109478]}, ... ,"shapes":[{"aabb":{...},"active_branch":true,"block":6,"hidden":false,"name":"CuirassLightGND:0","placement":"node_chain","skinned":false,"type":"BSTriShape","vertex_count":370}], ...}, ...}
```

```text
nif-ffi 1.5.0 (3581248c7fb9)
```

`nif version` says which NIF library this build has (`skqe-w --version` says it too). The command is read-only. A
mesh the library cannot read (damaged, another game's format) exits 1 with the reason. The sections:

| Section | Holds |
|---|---|
| `header` | versions, engine, block types, string table |
| `bounds` | the box of the renderable geometry in raw floats, with the variants that include the root node's own transform or leave hidden shapes out, and the shapes it skipped with the reason |
| `textures` | per shape, in file order, every slot of its texture set, its material file, an effect shader's texture |
| `strings` | every string with where it lives |
| `skin` | bones and body-part slots |
| `extra` | addon nodes, furniture markers, `BSXFlags`, `BSBound`, ... |
| `collision` | Havok collision objects, their shapes and box |

The NIF library is a Rust static library (`nif-ffi`, from [nif-rs](https://github.com/cecell/nif-rs)), built into the
released skqe-w on Windows and Linux. A source build without it still works and says "NIF support not built"
([[Building from Source|Building-from-Source]]). Its byte-exact whole-string replacement renumbers the FaceGen meshes
of an ESLified plugin ([[Renumber and ESL|skqe-w-Renumber-and-ESL]]). To find meshes the game cannot use, see
[[check-assets|skqe-w-check-assets]].

## See also
- [[Ops Reference|skqe-w-Ops]] — what `set` takes, by kind
- [[skqe export|skqe-export]] — the same record decoded, by skqe
- [[dbq Question List|dbq-Questions]] — "details of {mesh}" from the asset database
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
