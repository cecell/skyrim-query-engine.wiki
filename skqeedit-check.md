# skqeedit check and rules

Scan plugins and advise: every finding with a code, a severity, the form and field, what the game does, and the fix
if there is one. Plus the validation rules (`skqeedit rules`) and loops across a whole load order.

## What it does

`skqeedit check <plugin|folder>... [--data <masters folder>] [--json] [--csv out.csv] [--summary]` reads each plugin,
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
error-severity rule finding counts too). Fixes: [[Cleaning|skqeedit-Cleaning#fix-what-check-found-check---fix]].

## Quick examples

```powershell
skqeedit check "<Data folder>\MyMod.esp" --data "<Data folder>"
```

```powershell
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data"
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --json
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
| `--fix [CODE,..]` | fix findings ([[Cleaning|skqeedit-Cleaning#fix-what-check-found-check---fix]]) |

## More examples

### Several plugins, or a folder, with a summary

```powershell
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" "C:\...\Skyrim Special Edition\Data\MyPatch.esp" --data "C:\...\Skyrim Special Edition\Data" --summary
skqeedit check C:\skqe-work\plugins --data "C:\...\Skyrim Special Edition\Data" --csv C:\skqe-work\check.csv --summary
```

```text
...
plugins: 2   without findings: ...
  note     HEDR_170                              1 findings in 1 plugin(s)
  note     MASTER_UNUSED                         1 findings in 1 plugin(s)
```

### Validation level and chosen rules

```powershell
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --validation info
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --no-validation
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --rule P-*,X-LVLI-CYCLE
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --data "C:\...\Skyrim Special Edition\Data" --strict
```

With `--rule P-*`, stderr says which named rules are below the severity filter:
`--rule: P-091 is info: its findings show only with --validation info`.

In Git Bash quote a pattern with `*` so the shell leaves it alone (PowerShell passes `P-*` as written):

```bash
skqeedit check 'C:\...\Skyrim Special Edition\Data\MyMod.esp' --data 'C:\...\Skyrim Special Edition\Data' --rule 'P-*,X-LVLI-CYCLE'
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
skqeedit check --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data" --cycles-only
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --data "C:\...\Skyrim Special Edition\Data"
```

### Fix

```powershell
skqeedit check "C:\...\Skyrim Special Edition\Data\MyMod.esp" --fix --out C:\skqe-work\MyMod.esp
```

## The validation rules: `skqeedit rules`

`skqeedit rules [--all] [--json]`: how each rule is checked (an expression, in code, or not, and why), and the fields
it is placed on. Without `--all` only the rules that are not plain expressions are listed, then the counts.

```powershell
skqeedit rules
skqeedit rules --all --json
```

```text
...
C-NAVM-053     error    cross_record      code                   1/1  a path or road marker of the navmesh path list (NVPP) must name a navmesh record that exists in the load order (not the null reference, not another record type)
C-NAVM-054     warning  cross_record      code                   1/1  two consecutive steps of a path of the navmesh path list (NVPP) should be joined by an edge link of the first navmesh to the second (both navmeshes usable)
C-NAVM-055     info     cross_field       code                   1/1  a navmesh with several disconnected parts and every edge consistent is one the Creation Kit would split at its next save
rules: 1340   code 125   expr 1148   expr (by member id) 26   off 41
```

```json
[{"rule":"A-CAMS-001","severity":"warning","kind":"enum","status":"expr","keys":1,"placed":1,"expect":"it must be one of 0, 1, 2 or 3","why":""}, ...]
```

The rule families: `A-...` value rules per record type, `P-001` .. `P-091` persistence
([[Inspect a record|skqeedit-Inspect#why-a-reference-must-be-persistent]]), `X-...-CYCLE` cycles, `C-NAVM-018` ..
`C-NAVM-055` navmesh integrity ([[Navmesh|skqeedit-Navmesh]]).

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
skqeedit set "C:\...\Skyrim Special Edition\Data\MyMod.esp" --form MyMod.esp:000800 --field KSIZ --value 9 --force true --out C:\skqe-work\bad\MyMod.esp
```

```text
"save_error":"refused: 1 count(s) do not match their lists, nothing was written: MyMod.esp:000800 WEAP: KSIZ is 9, the record holds 5 KWDA"
```

## Exit codes

0 no structural error (or not `--strict`); 1 a plugin has a structural error (or with `--strict` an error-severity rule
finding); 2 usage or unreadable input.

## See also
- [[Cleaning|skqeedit-Cleaning]] — `--fix`, clean, clean-itm
- [[Load Order Health|Load-Order-Health]]
- [Persistence and cycles in the reference](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#cycles-check-and-the-ops)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
