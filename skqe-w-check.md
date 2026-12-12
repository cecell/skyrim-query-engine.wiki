# skqe-w check and rules

Scan plugins and advise: every finding with a code, a severity, the form and field, what the game does, and the fix
if there is one. Plus the validation rules (`skqe-w rules`) and loops across a whole load order.

## What it does

`skqe-w check <plugin|folder>... [--data <masters folder>] [--json] [--csv out.csv] [--summary]` reads each plugin,
changes nothing, and lists every finding:

| Severity | Means |
|---|---|
| `error` | the game or the Creation Kit crashes, or data is lost (structural errors) |
| `warning` | it reads something other than what was written |
| `note` | harmless |

A **validation layer** also judges each value against the rules in `validation_rules.csv` (next to the exe): a finding
per value a rule rejects, its code the rule id, its severity the rule's (error, warning, info), with the value, what a
valid one is and why it matters. A rule on a FormID's target reads the masters' files (`--data`).

Exit code 1 when any plugin has a structural error. Validation findings do not change it unless `--strict` (then an
error-severity rule finding counts too). Fixes: [[Cleaning|skqe-w-Cleaning#fix-what-check-found-check---fix]].

## Quick examples

```powershell
skqe-w check "<Data folder>\MyMod.esp" --data "<Data folder>"
```

```powershell
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data"
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --json
```

```text
MyMod.esp: 417 records, 0 error(s), 0 warning(s), 2 note(s)
  note     HEDR_170  - TES4 HEDR.version: HEDR version 1.70. Game/CK: a Creation Kit save writes 1.71 and changes nothing else; 1.71 lets object IDs start at 0x001. Fix: set-header-171
  note     MASTER_UNUSED  - TES4 Update.esm: no FormID in the plugin points at Update.esm. Game/CK: the game still requires the file to be present. Fix: clean-masters
```

```json
{"plugin":"MyMod.esp","records":417,"findings":[{"severity":"note","code":"HEDR_170","form":"","type":"TES4","field":"HEDR.version","what":"HEDR version 1.70","game":"a Creation Kit save writes 1.71 and changes nothing else; 1.71 lets object IDs start at 0x001","fix":"set-header-171"},{"severity":"note","code":"MASTER_UNUSED","form":"","type":"TES4","field":"Update.esm","what":"no FormID in the plugin points at Update.esm","game":"the game still requires the file to be present","fix":"clean-masters"}],"skipped":[]}
```

## Options

| Option | Meaning |
|---|---|
| `<plugin\|folder>...` | plugins, or folders of plugins |
| `--data <folder>` | the masters' folder (default: the plugin's own) |
| `--json` | one JSON object per plugin |
| `--csv <out.csv>` | the findings as CSV |
| `--summary` | counts per code over all plugins |
| `--validation error\|warning\|info\|off` | the lowest rule severity reported (default `warning`: errors and warnings) |
| `--no-validation` | rules off |
| `--rule ID,PREFIX*,..` | only those rules (a rule below the severity filter, or not checked, is said on stderr) |
| `--strict` | an error-severity rule finding sets exit code 1 too |
| `--load-order <plugins.txt>` | (with `--data`) cycles judged across the whole load order; with no plugin named, every plugin of the load order is checked |
| `--cycles-only` | (with `--load-order`) only the cycles, none of the per-plugin checks: seconds for the whole order |
| `--fix [CODE,..]` | fix findings ([[Cleaning|skqe-w-Cleaning#fix-what-check-found-check---fix]]) |

## More examples

### Several plugins, or a folder, with a summary

```powershell
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" "C:\...\Skyrim Special Edition\Data\MyPatch.esp" --data "C:\...\Skyrim Special Edition\Data" --summary
skqe-w check C:\skqe-work\plugins --data "C:\...\Skyrim Special Edition\Data" --csv C:\skqe-work\check.csv --summary
```

```text
...
plugins: 2   without findings: ...
  note     HEDR_170                              1 findings in 1 plugin(s)
  note     MASTER_UNUSED                         1 findings in 1 plugin(s)
```

### Validation level and chosen rules

```powershell
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --validation info
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --no-validation
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --rule P-*,X-LVLI-CYCLE
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --strict
```

With `--rule P-*`, stderr says which named rules are below the severity filter:
`--rule: P-091 is info: its findings show only with --validation info`.

In Git Bash quote a pattern with `*` so the shell leaves it alone (PowerShell passes `P-*` as written):

```bash
skqe-w check 'C:\...\Skyrim Special Edition\Data\MyMod.esp' --data 'C:\...\Skyrim Special Edition\Data' --rule 'P-*,X-LVLI-CYCLE'
```

### Cycles

A leveled list (LVLI, LVLN, LVSP) that reaches itself through its entries, an NPC_ template chain (TPLT), a world's
parent chain (WNAM, where PNAM says it takes the parent's land, LOD or climate), a location's (PNAM) or a perk's
(NNAM) chain that leads back to its start is a structural error: `LEVELED_CYCLE`, `TEMPLATE_CYCLE`,
`WORLD_PARENT_CYCLE`, `LOCATION_PARENT_CYCLE`, `PERK_CHAIN_CYCLE` (rules `X-LVLI-CYCLE` .. `X-PERK-NNAM-CYCLE`, which
`--rule` selects). One finding per cycle with its forms and what the game does, judged with each form's winning copy.

With `--load-order` the cycles are judged across the whole load order (the five base masters, `Skyrim.ccc`, the
starred lines of plugins.txt, every master before the other plugins), the last copy of every form winning, so a loop
that closes through plugins that are not masters of one another is found; each finding names the plugins whose copies
make it. Without it a plugin is judged with its own masters only. The edit ops refuse to create a cycle (`cycle`).

```powershell
skqe-w check --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data" --cycles-only
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data"
```

### Fix

```powershell
skqe-w check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --fix --out C:\skqe-work\MyMod.esp
```

## The validation rules: `skqe-w rules`

`skqe-w rules [--all] [--json]`: how each rule is checked (an expression, in code, or not, and why), and the fields
it is placed on. Without `--all` only the rules that are not plain expressions are listed, then the counts.

```powershell
skqe-w rules
skqe-w rules --all --json
```

```text
...
R-WEAP-001     warning  game_range        code                   2/2  DNAM animation type must be 0 to 9 and VNAM 0 to 4
R-PROJ-001     warning  game_range        code                   1/1  VNAM must be 0 to 4
R-SHARED-002   error    truncation        code                   38/38  a list must hold at most as many entries as the count that holds its length can say (a 1-byte count 255, XRMR 16383, the signed 16-bit counter_effect_count 32767), and a list has one LLCT / IDLC
rules: 1361   code 145   expr 1148   expr (by member id) 26   off 42
```

```json
[{"rule":"A-CAMS-001","severity":"warning","kind":"enum","status":"expr","keys":1,"placed":1,"expect":"it must be one of 0, 1, 2 or 3","why":""}, ...]
```

The rule families: `A-...` and `B-...` value rules per record type, `P-001` .. `P-091` persistence
([[Inspect a record|skqe-w-Inspect#why-a-reference-must-be-persistent]]), `X-...-CYCLE` cycles, `C-NAVM-018` ..
`C-NAVM-055` navmesh integrity ([[Navmesh|skqe-w-Navmesh]]), `R-...` record shapes the game reads by position (a
follower subrecord without its leader, an `XRGD` that is not whole bones, a list longer than its count can say; the
edit ops refuse to make them), `C-...` other checks across fields and records. Asset files are checked by
[[check-assets|skqe-w-check-assets]], not here.

## The structural finding codes

Checking never changes the file. Every finding has a stable code, a severity, the form and field, one line on what was
found, what the game or the Creation Kit does with it, and its fix if there is one. `--json` gives one object per
plugin with the same fields. Severity: **error**, the game or the Creation Kit crashes, or data is lost; **warning**, it
reads something other than what was written; **note**, harmless (or nothing known to read it).

| Code | Severity | What | Fix |
|---|---|---|---|
| `NOT_A_PLUGIN` | error | no TES4 header: zero-filled, a web page, an archive, ... | |
| `DAMAGED_STRUCTURE` | error | a group or record size that runs past its group or the file | |
| `DAMAGED_RECORD` | error (warning for trailing bytes) | a record whose fields don't add up to its size | |
| `COMPRESSED_WONT_INFLATE` | error | a compressed record that will not inflate | |
| `MASTER_MISSING` | error | a master not in the `--data` folder (default: the plugin's own) | |
| `MASTER_ORDER` | warning | a master listed after masters that depend on it (one finding per misplaced master; not the Creation Kit's order, but no crash from it is established: such plugins are found active in real load orders) | `sort-masters` |
| `MASTER_GROUP_ORDER` | warning | a plugin of the masters group (`.esm`, `.esl`, the ESM flag) listed after ones that aren't (masters whose files are missing are not judged) | `sort-masters` |
| `MASTER_UNUSED` | note | no FormID points at it | `clean-masters` (never removes Skyrim.esm) |
| `MASTER_DUPLICATE` | note | the same master listed twice | |
| `HEADER_DAMAGED` | error | a damaged header: `HEDR` missing, twice, not first or not 12 bytes; a `MAST` empty, without NUL, twice or naming the plugin; a master without its 8-byte `DATA`; two `CNAM` / `SNAM` or one without NUL. One finding with the list; every op refuses the plugin (`bad_header`) | |
| `LOCALIZED_DAMAGE` | error | a localized plugin with text fields that hold no 4-byte string ID (another size, or four bytes of text that are no ID of its table): a Creation Kit save of a localized plugin leaves it so. One finding with the count and the first fields | |
| `LOW_ID_WITHOUT_171` | error | an own record with an object ID below 0x800 while `HEDR` is below 1.71: read as Skyrim.esm's | `set-header` 1.71 (none for `HEDR` 0.94) |
| `LOW_ID_REF_WITHOUT_171` | error | a reference to such an ID of a master other than Skyrim.esm (index 00 below 0x800 is the engine's own) | `set-header` 1.71 (none for `HEDR` 0.94) |
| `LOW_ID_NO_MASTER` | error (a record), warning (a reference) | a plugin with no masters (other than Skyrim.esm) holds a record, or a reference to an object ID, below 0x800: the game reads it as the engine's own form, whatever the version | |
| `HEDR_170` | note | `HEDR` 1.70: a Creation Kit save writes 1.71 and changes nothing else | `set-header` 1.71 |
| `HEDR_094` | note | a 2011-game header | |
| `HEDR_VERSION_UNKNOWN` | error | a version other than 0.94, 1.70 and 1.71 (the Creation Kit refuses one newer than 1.71) | |
| `HEDR_COUNT` | note | the record count is not the number of records and groups | `refresh-header` |
| `NEXT_OBJECT_ID` | note | the next object ID is not past the highest own object ID | `refresh-header` |
| `NEXT_OBJECT_ID_LIGHT` | note | a light plugin (ESL flag or `.esl`) whose next object ID (low 24 bits) is past 0xFFF: the next new form would not fit (every Creation Club light plugin has one) | |
| `TOP_GROUP_LABEL` | error | a top group whose label is not the type of the records directly in it | |
| `ONAM_MISSING`, `ONAM_EXTRA` | warning, note | master-group plugins: `ONAM` lists every override of a non-persistent placed reference (actors included), `LAND` and `NAVM` that isn't deleted, as Bethesda's masters do; deleted ones and `DIAL` / `INFO` / `SCEN` / `DLBR` overrides may be listed too | `refresh-header` |
| `PARTIAL_FORM` | warning | record flag 0x4000 on a `CELL`, `WRLD` or `DIAL` (the types it is Partial Form on): the Creation Kit reads none of the override's fields | |
| `UNNAMED_RECORD_FLAG` | note | record flag 0x4000 on any other type, where it has no name | |
| `INVALID_REF` | warning | a FormID that names no record: in this plugin, or (with the masters' files) in its owner or a later master. Skyrim.esm's object IDs below 0x800 (the engine's own forms) are not looked for | |
| `WRONG_TYPE` | warning | a FormID naming a record of a type its field doesn't hold, where that is known (the table `set` and `add-item` check against; a condition's parameters by its function, its run-on reference a placed reference, a global comparison value a `GLOB`, as `set` and `add-condition` check them) | |
| `LEVELED_CYCLE` | error | see [Cycles](#cycles-in-detail) | |
| `TEMPLATE_CYCLE` | error | see [Cycles](#cycles-in-detail) | |
| `WORLD_PARENT_CYCLE` | error | see [Cycles](#cycles-in-detail) | |
| `LOCATION_PARENT_CYCLE` | error | see [Cycles](#cycles-in-detail) | |
| `PERK_CHAIN_CYCLE` | error | see [Cycles](#cycles-in-detail) | |
| `CK_CRASH_FIELD` | error | a field signature the Creation Kit crashes on when it loads it there: `XPPA` on cells and placed projectiles, `XAPR` on cells, `PACK` `PKDD`, `PKPT`, `PKE2` with `PKFD` | |
| `COUNT_MISMATCH` | error or warning | see [Count mismatches](#count-mismatches-in-detail) | `set` of the count |
| `SUBRECORD_UNDECODABLE` | warning | a subrecord that does not decode with the catalog, or has bytes left past its layout: names the subrecord and how many bytes are left over (or the reason it does not read). Navmeshes (`NVNM`) are judged by `C-NAVM-017`, and text stored where a localized plugin keeps a string ID by `LOCALIZED_DAMAGE`. It can mean damage, or a layout the catalog does not know | |
| `SUBRECORD_UNKNOWN_LAYOUT` | warning | a subrecord that only decodes through a catalog raw fallback: a size or value union with explicit cases (SNDR `FNAM`: 1 and 4 bytes) whose default is raw bytes under the reserved id `unexpected_size`. Names the subrecord, its size and the cases the catalog knows. A field named `unknown` (an undocumented field) is never reported | |
| `ITEM_NOT_CLOSED` | warning | an item that runs to an end marker (a quest alias `ALST` / `ALLS` .. `ALED`, a perk entry `PRKE` .. `PRKF`) whose end marker never comes: another such item opens first, or the record ends | |
| `MEMBER_OUTSIDE_ITEM` | warning | a field written only inside an item that runs to an end marker (a quest alias's `ALRT`, `ALFL`, ...; a perk entry point's `EPFT`, `PRKC`, ...) standing outside every such item | |
| `PERSISTENT_GROUP_NOT_FLAGGED` | warning | a reference in a cell's persistent group without the Persistent flag | |
| `FLAGGED_IN_TEMPORARY_GROUP` | note | the Persistent flag on a reference in a temporary group | |

### Cycles in detail

- **`LEVELED_CYCLE`**: leveled lists that reach themselves through their entries (`LVLO` entries of count 1 or more
  naming a leveled list of any type: `LVLI`, `LVLN`, `LVSP`; the game's evaluator recurses into an entry of any of
  them, so LVLI -> LVLN -> LVLI is a cycle too), a list that holds itself included. It is judged within the plugin or,
  with the masters' files, through the masters' lists (each form's winning copy). One finding per strongly connected
  group, with a shortest cycle and the members (shortened past 100). A group the game can't leave (chance none 0, from
  `LVLD` or a readable `LVLG` global; and every list uses all its entries, `LVLF` exactly 0x04, or has only entries that
  lead back into the group) is described as a crash, any other as not a certain crash. A spell list (`LVSP`) says no
  crash was found in the game code and the list can never resolve. Rules `X-LVLI-CYCLE`, `X-LVLN-CYCLE`,
  `X-LVSP-CYCLE`.
- **`TEMPLATE_CYCLE`**: an `NPC_` whose template chain (`TPLT`, through `NPC_` records only; a leveled actor list ends
  it) returns to a member (one finding per group), itself included. The game copies every template at startup and
  crashes. Rule `X-NPC_-TPLT-CYCLE`.
- **`WORLD_PARENT_CYCLE`**: a world whose parent chain (`WNAM`) returns to a member while every world in the loop takes
  its parent's land, LOD or climate (`PNAM` bits 0x01, 0x02, 0x10). The game freezes or crashes when it asks a world of
  the loop for it. Rule `X-WRLD-WNAM-CYCLE`.
- **`LOCATION_PARENT_CYCLE`**: a location whose parent chain (`PNAM`) returns to a member. The game freezes on a
  location test or a cell's music lookup. Rule `X-LCTN-PNAM-CYCLE`.
- **`PERK_CHAIN_CYCLE`**: a perk whose next-perk chain (`NNAM`) returns to a member. The game freezes when the skills
  menu shows it. Rule `X-PERK-NNAM-CYCLE`.

### Count mismatches in detail

`COUNT_MISMATCH` is a structural count that disagrees with its list, in every record, changed or not: one finding per
record and count field, naming both numbers (`KSIZ is 2, the record holds 3 KWDA`).

- The severity is the matching validation rule's (so editing its row changes it). For a count no rule covers, it is an
  **error** where the game reads the list through the count or crashes on a wrong one, and a **warning** where the game
  repairs or ignores it or no game read was found (the reference lists each family and its evidence).
- Errors: `KSIZ`, `COCT` above its entries (the game uses every counted slot: a crash), `PRKZ`, `CITC`, `XRMR`,
  `XWCN` / `XWCS`, `QNAM` and IMAD's key array counts.
- Warnings: `LLCT` (the game keeps its own counter and repairs it), `COCT` below its entries, `SPCT`, `DEST.count`,
  `PKCU`, `PRCB`, `IDLC` and MGEF's counter effects.
- A quest alias that holds `CNTO` with no `COCT` is by design, not a finding.
- The validation rules that say the same of the same count are left out, so a count is reported once.
- Fix: `set` of the count to the list's length (`--fix`: the errors with no code named, the warnings when
  `COUNT_MISMATCH` is named; no `force` needed), each as its own fix. One that is refused is listed as not fixed and
  the others are saved. Listed as not fixed, with the reason: a list longer than its count's field holds (a one-byte
  `LLCT` with more than 255 entries), a missing count (add it), a count the catalog has no field for, the procedure
  tree.

## Cycles across a load order, in detail

`check X.esp --data <Data> --load-order <plugins.txt>` judges the cycles with every active plugin of the order, the
last copy of each form winning.

- The order is the game's and `skqe build-db`'s, from one shared function (`skqe::LoadOrder`): the five base masters,
  `Skyrim.ccc` beside the Data folder, then the starred (`*`) lines of `plugins.txt` (an unstarred line is inactive, so
  a list with no star has no active plugin), with every master (ESM flag, `.esm`, `.esl`) before the other plugins
  whatever the file says. `why --load-order`, `list-dependents` and the dependents options use the same function.
- A finding is reported for a plugin when its copy is the winner of one of the group's members. It shows an example
  cycle through one of them, and names every plugin whose copies make the group.
- Without `--load-order` a plugin is judged with its own masters only (a plugin missing from the order says so in
  `skipped`).
- `--cycles-only` (with `--load-order`) builds the graph once for the whole order and reports only the cycles, skipping
  the per-plugin checks. It takes seconds for the whole order. With no plugin named, every plugin of the order is
  reported.
- A check run that names several plugins reads each base master once.

## The validation layer in detail

`check` judges each value: is it one the Creation Kit and the game can use? The rules are data: `validation_rules.csv`
next to `skqe-w.exe` (`data/` in the repository), one row per rule.

- A row has the rule's id, its severity (`error`, `warning`, `info`), the fields it applies to, where the value sits in
  the field (a path through the catalog's pattern), the condition, and what a valid value is in plain English.
- The condition is a small expression in `v`: `0 <= v <= 100`, `v in {0, 1, 2}`, `v & ~0x3F == 0`,
  `v is None or target_type(v) in {'KYWD'}`, `v == count('LVLO')`, and so on.
- A severity is changed by editing its row.
- Rules an expression can't say are checked in code, each tied to its rule id (`status` `code`). Rows with `status`
  `off` are not checked and say why.
- Each value a rule rejects is a finding whose code is the rule id, with the form, the field, the value, what a valid
  one is and why it matters in the Creation Kit or the game.
- A rule on a FormID's target reads the masters' files (`--data`). A value that can't be judged (a FormID naming no
  record, a target in a master that can't be read) is counted per cause in the report.
- A bad row of the rule file (a severity other than the three, an expression that does not parse or is nested too deep)
  is skipped and named. Every other rule still runs.
- `--fix` fixes structural findings only. Rule findings have no automatic fix, and naming a rule id says so. It exits 1
  on what it could not fix structurally.

## Findings added in 0.98

| Code | Severity | Reports |
|---|---|---|
| `COUNT_MISMATCH` | the matching validation rule's: an error where the game reads the list through the count or crashes on a wrong one (`KSIZ`, `COCT` above its entries, `PRKZ`, `CITC`, `XRMR`) | every record, changed or not, whose structural count (`KSIZ`, `COCT`, `SPCT`, `LLCT`, `CITC`, `PRKZ`, `IDLC`, `DEST.count`, `XRMR`...) disagrees with its list, naming both numbers, once (the validation rules that said the same are left out) |
| `SUBRECORD_UNDECODABLE` | warning | a subrecord that does not decode with the catalog, or has bytes left past its layout: names the subrecord and the bytes left over |
| `SUBRECORD_UNKNOWN_LAYOUT` | warning | a subrecord that only decodes through a raw fallback of the catalog (a size or value union whose default is raw bytes): names the subrecord, its size and the cases the catalog knows |
| `MEMBER_OUTSIDE_ITEM` | | alias and perk entry fields outside their item |
| `ITEM_NOT_CLOSED` | | an item that never closes |

A COED Global that no record holds is reported as a broken reference, and the next object ID must pass it, as
`refresh-header` does.

**`check --fix`** sets a wrong count to its list's length, each fix on its own op: one that is refused is listed as
not fixed and the other fixes are still saved. A list longer than its count can hold (a one-byte `LLCT` over 255
entries) and a missing count are listed as not fixed. The edit ops themselves never save a count that disagrees with
its list:

```powershell
skqe-w set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field KSIZ --value 9 --force true --out C:\skqe-work\bad\MyMod.esp
```

```text
"save_error":"refused: 1 count(s) do not match their lists, nothing was written: MyMod.esp:000800 WEAP: KSIZ is 9, the record holds 5 KWDA"
```

## Findings added in the next release

| Rule | Severity | Reports |
|---|---|---|
| `R-SHARED-002` | error | a list longer than the count that holds its length can say: a leveled list's `LVLO` under its one-byte `LLCT` (counted as the slots the game's loader makes, below), `IDLA` under `IDLC`, `DSTD` under `DEST.count` (255), `XLRM` under `XRMR` (16,383), an MGEF's `ESCE` under its signed 16-bit counter (32,767). A list with a second `LLCT` / `IDLC` is reported too |
| `C-LVLI-006` | info (a note) | a leveled list whose entries are not in level order (lowest first), and how many are out of order |
| `B-ECZN-004` | warning | an encounter zone below form version 39 that holds a max level: the game reads it as 0 |

**Leveled lists that grow past 255 slots.** The loader (the game's and the Creation Kit's) puts each entry in the first
slot, from the front, whose level is not above its own; an entry that comes after a slot of a higher level, or finds
no free slot ahead, makes the array grow by one. Equal levels do not grow it. So an unsorted list can need more slots
than it has entries. The count is one byte: past 255 slots it wraps and entries are lost (a Creation Kit save of
`LLCT` 200, one level-100 entry and then 199 of level 1, comes back as `LLCT` 143 with the last 143 entries; an unsorted
list of 171 entries that needs 311 slots comes back as `LLCT` 83). `R-SHARED-002` counts the slots entry by entry and
says how many the list needs and which entries the Creation Kit would keep. An unsorted list within 255 slots loses
nothing and is saved sorted; `C-LVLI-006` only notes it.

**The edit ops never make such a list.** An op that would leave a list longer than its count can say is refused,
forced or not (`count_overflow`, naming the record, the list, the count, its width and the length). A list that is
already over the limit may only shrink; an edit that does not lengthen it carries it, and every op that leaves one
warns once for that record. `apply` also lists, under `plugin_warnings` in its result, the over-long lists of records
it did not change ([[Ops Reference|skqe-w-Ops#counted-lists-and-their-counts]]). `--fix` offers the `LLCT` count fix only
where it would be written.

**ECZN max level.** An op that writes a max level on an encounter zone below form version 39 raises that record to form
version 44 (43 in an HEDR 0.94 plugin), with a warning; `B-ECZN-004` reports the zones a plugin already has.

## Exit codes

0 no structural error (or not `--strict`); 1 a plugin has a structural error (or with `--strict` an error-severity rule
finding); 2 usage or unreadable input.

## See also
- [[Cleaning|skqe-w-Cleaning]] — `--fix`, clean, clean-itm
- [[Load Order Health|Load-Order-Health]]
- [Persistence and cycles in the reference](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#cycles-check-and-the-ops)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
