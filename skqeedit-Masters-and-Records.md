# skqeedit: Masters and Records

Add, remove, redirect, clean and sort masters; copy records between plugins, duplicate, renumber one, delete or
remove; move a placed reference; set the header; make a new empty plugin.

## At a glance

| Goal | Command |
|---|---|
| [add a master](#add-a-master) | `skqeedit add-master <plugin> --name X.esm --data "<Data folder>" --out <file>` |
| [remove a master, or redirect it](#remove-a-master) | `skqeedit remove-master <plugin> --name X.esm [--redirect Y.esm] --data ... --out ...` |
| [remove unneeded masters](#remove-masters-it-doesnt-need) | `skqeedit clean-masters <plugin> --data ... --out ...` |
| [sort masters](#sort-masters-into-load-order) | `skqeedit sort-masters <plugin> --data ... --load-order ... --out ...` |
| [copy a record as an override](#copy-a-record-into-your-plugin) | `skqeedit copy-as-override <plugin> --from <source> --form F --data ... --out ...` |
| [copy a record as a new one](#copy-a-record-into-your-plugin) | `skqeedit copy-as-new <plugin> --from <source> --form F --edid New ...` |
| [duplicate / renumber one record](#duplicate-a-record-or-give-it-another-formid) | `skqeedit duplicate ...` / `change-formid ...` |
| [delete a record / remove an override](#delete-a-record-or-remove-an-override) | `skqeedit delete-record ...` / `remove-override ...` |
| [move a placed reference](#move-a-placed-reference) | `skqeedit move-ref <plugin> --form F --cell C` or `--position '[x,y,z]'` |
| [set the header](#set-the-header) | `skqeedit set-header <plugin> --author "..." ...` |
| [a new empty plugin](#a-new-empty-plugin) | `skqeedit new-plugin <file> --master Skyrim.esm [--esl]` |
| [plugins that depend on a plugin](#which-plugins-depend-on-a-plugin) | `skqeedit list-dependents <plugin> --load-order ... --data ...` |

Every op writes a new file (`--out`) or reports (`--dry-run`); see [[skqeedit Overview|skqeedit-Overview]]. Each op's
full rules: `skqeedit ops` and [[Ops Reference|skqeedit-Ops]].

## Add a master

Placed by the load order rules, from the masters' own files (`--data`): every `.esm`, `.esl` or ESM-flagged plugin
before every `.esp` without the ESM flag, and every master before the plugins that depend on it (with
`--load-order`, masters that don't depend on one another follow that order). The indexes from its position up move,
so every FormID pointing at them is rewritten. Adding a master it already has is "unchanged".

```powershell
skqeedit add-master "<Data folder>\MyMod.esp" --name Dawnguard.esm --data "<Data folder>" --out "<out folder>\MyMod.esp"
```

```powershell
skqeedit add-master "C:\...\Skyrim Special Edition\Data\MyMod.esp" --name Dragonborn.esm --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\MyMod.esp
skqeedit add-master "C:\...\Skyrim Special Edition\Data\MyMod.esp" --name Dragonborn.esm --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp","what":"add-master","field":"Dragonborn.esm","after":"3"}]}],"ok":true,"ms":446}
```

`after` is the new master's index. Without `--data` it is refused (`needs_data`); `--at end` appends without reading
anything (for tests: it can break the rules above).

More rules of the master list:

- The ESL flag alone does not make a plugin a master for the order rule; the ESM flag, `.esm` or `.esl` does.
- `add-master`, `copy-as-override` and `sort-masters` read the masters' own files from `--data` to place them, and
  refuse when no position keeps the rules. `--load-order <plugins.txt>` orders the masters that don't depend on one
  another.
- A plugin of the masters group cannot take an `.esp` without the ESM flag as a master (`not_a_master`). A plugin with
  `HEDR` 0.94 takes no masters (`le_format`).
- Masters in a circle (a master that has this plugin, or another master of the chain, among its own masters, followed
  through the files in `--data`) fit no load order: `add-master`, `sort-masters` and a redirect refuse them
  (`master_order`).
- `add-master` rewrites every FormID the plugin holds of its own. Values that look like FormIDs but that the catalog
  does not mark are listed in `possibleMisses` (in file order, at most 200: the same list on every run) and refuse the
  op unless forced. A value the lookup tables (`ut_reference.sql`) bind to a flag set or an enumeration, such as
  `ARMA` `BOD2`'s slot flags, is no candidate. Raw and unknown bytes still are.

## Remove a master

One master leaves the list and the indexes above it move down. Refused while anything points at it
(`master_in_use`, with the first 50 uses listed). `--redirect` first points every FormID of it at the same object ID
in another master (overrides of its forms become overrides of the other's); with `--data` each such form must exist
there as the same record type. Redirecting a base master (Skyrim.esm, Update.esm, the DLCs) is refused unless
`--force true` (`base_master`).

```powershell
skqeedit remove-master "C:\...\Skyrim Special Edition\Data\MyMod.esp" --name Update.esm --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\MyMod.esp
```

```powershell
skqeedit remove-master "C:\...\Skyrim Special Edition\Data\MyMod.esp" --name Dawnguard.esm --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":false,"code":"master_in_use","message":"139 record(s) or group(s) of MyMod.esp point at Dawnguard.esm (see uses, the first 50); remove those uses, or give redirect to point them at another master","uses":["ARMO MyMod.esp:00BA87: FormIDs in KWDA", ...]}],"ok":false, ...}
```

In an op file the redirect is `"redirect":"Other.esm"`. The target master must already be listed or is added by the
master rules above. A base master's forms are their own, which is why redirecting one needs `force`.

Redirect a mod master's records to another master (for example after two mods were merged into one):

```powershell
skqeedit remove-master "C:\...\Skyrim Special Edition\Data\MyPatch.esp" --name QuestModAddon.esp --redirect MyMaster.esm --data "C:\...\Skyrim Special Edition\Data" --force true --dry-run
```

## Remove masters it doesn't need

A master is needed when a FormID points at it, when the plugin overrides a record that master also holds and the
plugin's copy differs from it, or for navmesh links. Masters named with `--keep` stay. It needs the masters' files
(`--data`, refused `needs_data` without); `--winners false` judges by FormIDs only.

With `HEDR` below 1.71 every object ID below 0x800 reads as Skyrim.esm's, whatever index it is stored under, so such a
FormID keeps Skyrim.esm too.

```powershell
skqeedit clean-masters "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\MyMod.esp
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"MyMod.esp","what":"clean-masters","field":"Update.esm","before":"1"}]}],"ok":true,"ms":180}
```

## Sort masters into load order

```powershell
skqeedit sort-masters "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --out C:\skqe-work\MyMod.esp
```

The masters group first, every master before the plugins that depend on it, then `--load-order` (or the current
order). FormIDs pointing at moved masters are rewritten. Masters in a circle are refused (`master_order`). Already in
order: `"what":"unchanged"`.

## Copy a record into your plugin

`copy-as-override` copies a record from another plugin with its group chain and parent records (a REFR brings its
CELL, a CELL its WRLD); FormIDs are remapped where the master lists differ and masters are added as needed.
`copy-as-new` copies it as a **new** form of your plugin, at the next free object ID (or `--objectId`), with
`--edid` for its editor ID. Text from a localized source into a plain plugin is written inline.

```powershell
skqeedit copy-as-override "C:\...\Skyrim Special Edition\Data\MyPatch.esp" --from "C:\...\Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:012EB7 --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\MyPatch_new.esp
skqeedit copy-as-new "C:\...\Skyrim Special Edition\Data\MyPatch.esp" --from "C:\...\Skyrim Special Edition\Data\Skyrim.esm" --form Skyrim.esm:012EB7 --edid MyIronSword --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\MyPatch_new2.esp
```

```json
{"plugin":"C:\\...\\Data\\MyPatch.esp","results":[{"ok":true,"newForm":"MyPatch.esp:000800","changes":[{"form":"MyPatch.esp:000800","what":"copy-as-new","field":"WEAP","before":"Skyrim.esm:012EB7"}]}],"ok":true, ...}
```

Details:

- **`copy-as-override`** keeps the stored bytes where the two plugins' master lists agree, remaps FormIDs where they
  don't, adds masters as needed, and turns a localized source's text into inline text for a plugin that is not
  localized (from the source's strings, loose or in a BSA). Into a localized plugin, each text field gets a new string
  ID in that plugin's own tables, holding the source's text.
- **`copy-as-new`** copies a record from another plugin as a new form of the target, at its next free object ID (the
  light and `HEDR` rules of `add-record`), remapped and with masters added as `copy-as-override` does. A placed
  reference or an INFO goes into an override of its cell or topic, an interior cell into the block of its new ID.
  The bytes, flags, form version and record header are the source's.
- `copy-as-new` keeps the editor ID unless `edid` gives one, and refuses one that a record of the plugin already has.
  A source that is the plugin's own file is a duplicate (named as below). Another file with the plugin's name is
  refused (`same_name_source`).
- Into a localized plugin, `copy-as-new` and `duplicate` give each text field a new string ID holding the source's
  text, as `copy-as-override` does.

## Duplicate a record, or give it another FormID

`duplicate` copies a record of this plugin as a new form in the same group. Without `--edid` it is named as the
Creation Kit names a duplicate (`IronDagger` → `IronDaggerDUPLICATE001`). `change-formid` gives an own record a new
object ID and updates every FormID in the plugin that points at it; it writes a FormID map document beside the output
for the plugins that depend on it ([[Renumber and ESL|skqeedit-Renumber-and-ESL#apply-a-map-to-a-dependent]]).

```powershell
skqeedit duplicate "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --edid MyCopy --out C:\skqe-work\MyMod.esp
skqeedit change-formid "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --objectId 000900 --out C:\skqe-work\MyMod.esp
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"newForm":"MyMod.esp:000900","changes":[{"form":"MyMod.esp:000900","what":"change-formid","field":"WEAP","before":"MyMod.esp:000800","after":"MyMod.esp:000900"}],"warnings":["plugins that have MyMod.esp as a ..."]}], ...}
```

**What `duplicate` and `copy-as-new` do:**

- `duplicate` does the same as `copy-as-new` inside one plugin, into the record's own group. Not for LAND, NAVM, NAVI,
  exterior cells or deleted records.
- **The automatic name** (without `edid`) follows the Creation Kit: trailing digits come off and their number counts
  on, the stem gets `DUPLICATE` (unless the name already holds that word, in any case) and the first free number of at
  least 3 digits. `IronDagger` becomes `IronDaggerDUPLICATE001`, `IronDaggerDUPLICATE001` becomes
  `IronDaggerDUPLICATE002`, `Sword01` becomes `SwordDUPLICATE002`.
- **Free** means no record of the plugin (copies made earlier in the run included) or of its masters and theirs (read
  from `--data`; a warning says when they can't be read) has it, ASCII case ignored.
- The name is built from the EDID's bytes as stored, then every byte outside `A-Z a-z 0-9 _ & %` is removed, as the
  Creation Kit does: `My-Sword` becomes `MySwordDUPLICATE001`. When that name is taken, the name holding it is counted
  on instead. Names over 259 bytes are refused.
- A record without an editor ID gives a copy without one. A game setting still needs `edid`. The result's
  `newEditorId` says the name.

**What `change-formid` does:** every FormID and group label pointing at the record follows, an interior cell moves to
the block of its new ID, and `HEDR`'s next object ID stays past it. Like `apply-map` it writes a FormID map document,
so plugins that depend on it can follow with `apply-map`. Several renumberings in one run make one map. An earlier map
of the plugin in that folder is kept: the new one is named `<plugin>.change-formid-2`, `-3`, and so on.

## Delete a record, or remove an override

`delete-record` removes a form this plugin owns; an override stays, marked deleted, as the Creation Kit writes it.
`remove-override` takes the record out of the plugin entirely (no deleted stub: the master's record shows through).
A CELL / WRLD / DIAL with a child group needs `--withChildren true`.

```powershell
skqeedit delete-record "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --out C:\skqe-work\MyMod.esp
skqeedit remove-override "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form Skyrim.esm:0AF227 --withChildren true --out C:\skqe-work\MyMod.esp
```

```json
{"plugin":"C:\\...\\Data\\MyMod.esp","results":[{"ok":true,"changes":[{"form":"Skyrim.esm:0AF227","what":"remove-override","field":"CELL"},{"form":"Skyrim.esm:0AF227","what":"remove-children","field":"CELL","after":"17 record(s)"}],"warnings":["17 own record(s) of its child group removed with it ..."]}], ...}
```

(`Skyrim.esm:0AF227` is a vanilla cell the example mod overrides; without `--withChildren true` it is refused,
`has_children`.)

`remove-override` leaves no deleted stub, and takes the groups it leaves empty with it; `ONAM` and `INCC` follow. An
own record goes the same way only when nothing in the plugin points at it. Otherwise it is refused with the list of
the records that do. With `withChildren` the same holds for every own record in the child group: references from
inside the removed group don't count, any other refuses it, listed as `referencer -> target`.

## Move a placed reference

To another cell (an interior cell, or a world's cell), or to a position (the grid cell that holds it, copied from a
master when the plugin lacks it: needs `--data`). An exterior move of 2 or more cells is a question
(`--confirm cell_crossing`, [[skqeedit Overview|skqeedit-Overview#refusals-force-and-questions]]).

```powershell
skqeedit move-ref "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --cell Skyrim.esm:0AF227 --dry-run
skqeedit move-ref "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000801 --position '[1024,2048,0]' --confirm cell_crossing --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

`move-ref` takes a cell named in `"cell"`, or the cell that holds a new position (`"position":[x,y,z]`, in the
reference's world or in `"world"`). The FormID and fields stay. Block and sub-block groups are made, and emptied ones
go. A master's cell is copied first. A persistent reference in a world stays in the persistent cell.

Any other op that moves a temporary exterior reference into another cell puts it into the cell its new position lies
in, as the Creation Kit does, with a note. That covers a `set` of `DATA.pos_x` / `pos_y`, several values, raw bytes,
`add-sub` `DATA` and `add-record`. The cell is `floor(v / 4096)` for each axis, the rule `move-ref` places by.

- 2 or more cells away, it first asks `cell_crossing`, naming the destination cell, its grid and its world, or saying
  that no cell exists there.
- A position in no cell with land asks `unknown_area` (a city world's parent's land counts), for persistent references
  too.
- The op passes with `"confirm":["cell_crossing","unknown_area"]` (`--confirm cell_crossing,unknown_area`), or `force`.
- Interior references are exempt.

## Cells, worlds and references stay where the game looks for them

- A world has one cell per grid and one persistent cell (no grid, no `XCLC`), written before its blocks. Blocks and
  sub-blocks are made in the order Bethesda's worlds have them (ascending unsigned label: x in the high word, y in the
  low word).
- `add-record` refuses a second cell at a grid, or a second persistent cell (`cell_exists`,
  `persistent_cell_exists`), looking in the masters' files too with `--data`.
- A persistent reference in a world lives in the world's persistent cell, a temporary one in the grid cell its position
  lies in. `set-flags` Persistent moves it there: the persistent cell is this plugin's, the masters' copied, or a new
  one; a grid cell is this plugin's or the masters' copied, else `no_cell`. `add-record` places it there, and a
  reference added to the persistent cell is persistent. `LAND` and `NAVM` are never persistent.
- A cell's interior bit and a grid cell's `XCLC` grid say where it sits, so `set`, `add-sub` and `remove-sub` do not
  change them (`cell_placement`), and `set-flags` does not flip a `CELL`'s Persistent bit.
- A reference's base (`NAME`), a world's parent (`WNAM`, never a loop) and `XEZN` take only their kinds.

## Set the header

```powershell
skqeedit set-header "C:\...\Skyrim Special Edition\Data\MyMod.esp" --author "Me" --description "My mod" --out C:\skqe-work\MyMod.esp
```

Keys: `author`, `description`, `version` (1.71, 1.70 or 0.94), `esm`, `esl` (true sets the flag, false clears it),
`nextObjectId`. `esl true` is refused while an object ID is past 0xFFF (compact first). Any other key is refused:
INTV, INCC, the record count and ONAM follow the records.

- `description` takes no NUL inside.
- `version` 1.70 is refused while an own object ID, or a reference into a master other than Skyrim.esm, is below
  0x800. There is no conversion to or from 0.94.
- `nextObjectId` is not accepted at or below an object ID in use unless forced. It is not accepted below 0x800 with
  `HEDR` 1.70 (`low_id_needs_171`), or with no masters (`low_id_needs_master`).

**The header stays as it was** except what the op is about.

- `HEDR` version is never raised unasked. The count and next object ID change only on structural ops.
- `ONAM` and `INCC` follow only where the plugin keeps them (`ONAM` also in any `.esm` or `.esl`).
- `ONAM` lists the overrides of temporary placed references (`REFR` and `ACHR` alike), `LAND` and `NAVM` that aren't
  deleted. Deleted ones and dialogue overrides (`DIAL`, `INFO`, `SCEN`, `DLBR`) may stay listed but are never added.
  It is one rule for every op, `rebuild-onam`, `refresh-header` and `check`.
- An entry is found wherever it is, and the list keeps its order (a new one is sorted in when the list is sorted, else
  appended). `rebuild-onam` makes it again from the records, sorted.
- A new record's object ID comes from the low 24 bits of `HEDR`'s next object ID, whose high byte is kept (the
  Bethesda masters store FF there). Every op that moves it (`add-record`, the record ops, `apply-map`, `compact-light`,
  `renumber`, `upgrade-le`, `refresh-header`) keeps that byte and stops at FFFFFF.

## A new empty plugin

The header the Creation Kit writes: HEDR 1.71 (or `--version 1.70`), next object ID 0x800 (0x001 for a light plugin
with HEDR 1.71 and a master), INTV 1, the masters placed by the load order rules from their files with `--data` (which
also gives each master's file size). An existing file is kept unless `--overwrite`. Without `--author` the author is
`DEFAULT`, as the Creation Kit writes it.

```powershell
skqeedit new-plugin C:\skqe-work\MyNew.esp --master Skyrim.esm --data "C:\...\Skyrim Special Edition\Data"
skqeedit new-plugin C:\skqe-work\MyNew2.esp --master Skyrim.esm --master Update.esm --esl --author "Me" --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt"
skqe info C:\skqe-work\MyNew2.esp
```

```text
plugin: MyNew2.esp
version: 1.71
form version: 44
flags: 0x00000200 (ESL)
next object id: 0x00000001
header record count: 0
overrides listed (ONAM): 0
INTV: 1
author: Me
masters: 2
  [00] Skyrim.esm (size 249752131)
  [01] Update.esm (size 19121864)
records: 0
```

Options: `--version 1.70`, `--master X.esm` (repeat), `--esm`, `--esl`, `--localized`, `--author T`,
`--description T`, `--data`, `--load-order`, `--overwrite` (or `--force`).

The header it writes: `TES4` at form version 44; `HEDR` 1.71 (or 1.70) with record count 0 and next object ID 0x800
(0x001 for a light plugin with `HEDR` 1.71 and a master); `CNAM` (the author, else `DEFAULT`) and `SNAM` when given
(UTF-8); the masters; `INTV` 1. Masters go through `add-master`: with `--data` they are placed by the load order
rules and each `DATA` holds the master's file size, else they stay in the order given with `DATA` 0.

## COED and other FormID look-alikes

`COED` +4 is a Global's FormID when the owner (+0) is an `NPC_`, and a faction rank otherwise. 0 and -1 mean "none" and
are never touched.

- Every op that rewrites FormIDs (the copy ops and `clean` included) looks the owner up (this plugin's record, a
  copy's source, or the last master in `--data` that holds it) and moves +4 with the Global for an `NPC_` owner. A copy
  adds the Global's plugin as a master.
- `apply-map` on a dependent finds an owner the map renumbers through the map: the row's type, else an identified copy
  of the target (the map's compacted or original CRC32, or `--target-file`). A map without types or CRC32s, and the
  data folder's copy, leave the type unknown.
- When the owner's type can't be found, +4 stays a number and a warning names each such value the op would have
  changed (for `remove-master`, also each one pointing into the removed master), with the reason. Removing a record
  counts such a value equal to its ID as a reference.

## Which plugins depend on a plugin

Read-only. The plugins of the load order that have it as a master, with how many of their records carry its index:
overrides of its records, and injected ones. The load order is the game's: the five base masters, the Creation Club
plugins of `Skyrim.ccc` (beside the Data folder), then `plugins.txt`. `--data` is optional. A renumbering run with
`--load-order` and `--data` but without `--dependents` lists the dependents too, as not updated.

```powershell
skqeedit list-dependents "C:\...\Skyrim Special Edition\Data\MyMaster.esm" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data"
```

```json
{"plugin":"MyMaster.esm","dependents":[{"plugin":"MapMod.esp","records_with_its_index":6,"overrides":6,"injected":0},{"plugin":"QuestModTweak.esp","records_with_its_index":1,"overrides":1,"injected":0},{"plugin":"MyPatch.esp","records_with_its_index":2,"overrides":2,"injected":0}],"missing_plugins":[],"unreadable_plugins":[],"ok":true}
```

## See also
- [[Ops Reference|skqeedit-Ops]] · [[skqeedit Overview|skqeedit-Overview]]
- [[Renumber and ESL|skqeedit-Renumber-and-ESL]] — renumber many records, and update the plugins that depend on them
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
