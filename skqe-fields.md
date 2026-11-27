# skqe fields

Which fields (subrecords) and sub-fields a record type has in one plugin: exactly the paths you can pass to
`skqe export --fields`.

## What it does

`skqe fields <plugin> <TYPE> [--names]` lists every field that records of `TYPE` have **in this plugin**, how many
records have it, and the named sub-fields inside it. `TYPE` is a record signature such as `WEAP`, `ARMO`, `NPC_`,
`LVLI`, `CELL`, `REFR`; case does not matter (`npc_` works).

Fields only appear if at least one record of that type in this plugin has them; another plugin may use more. Plain
text; it only reads.

## Quick examples

```powershell
skqe fields "<Data folder>\Skyrim.esm" WEAP
```

```powershell
skqe fields "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" WEAP
skqe fields "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" BOOK --names
```

```text
WEAP: 2484 records
  BAMT  (in 2459)
  BIDS  (in 2428)
  CNAM  (in 2210)
  CRDT  (in 2484)
    CRDT.damage
    CRDT.effect
    ...
  DATA  (in 2484)
    DATA.damage
    DATA.value
    DATA.weight
  ...
```

```text
BOOK: 821 records
  CNAM - Description (in 821)
  DATA - Data (in 821)
    DATA.flags
    DATA.teaches
    DATA.type
    DATA.unused
    DATA.value
    DATA.weight
  DESC - Book Text (in 821)
  EDID - Editor ID (in 821)
  FULL - Name (in 819)
  ...
```

## Options

| Option | Meaning |
|---|---|
| `<plugin>` | the plugin file |
| `<TYPE>` | the record type (4 letters, any case) |
| `--names` | add xEdit's name for each field, when the catalog has one |
| `--patterns <file>` | use another pattern catalog |

## Output

One line per field: the signature, xEdit's name with `--names`, and `(in N)`, the number of records that have it.
Below it, indented, each sub-field path (`DATA.damage`). Every path printed can go to `--fields`.

## More examples

### Actors, leveled lists, cells

```powershell
skqe fields "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" npc_
skqe fields "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" LVLI
skqe fields "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm" CELL --names
```

```text
LVLI: 3075 records
  EDID  (in 3075)
  LLCT  (in 3056)
  LVLD  (in 3075)
  LVLF  (in 3075)
  LVLG  (in 65)
  LVLO  (in 3056)
    LVLO.count
    LVLO.level
    LVLO.reference
    LVLO.unused1
    LVLO.unused2
  OBND  (in 3075)
```

So `--fields EDID,LVLO.reference,LVLO.level` gives each leveled list's entries ([[skqe export|skqe-export]]).

### Placed references of a mod

```powershell
skqe fields "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\MyMod.esp" REFR
```

```text
REFR: 149 records
  DATA  (in 149)
    DATA.pos_x
    DATA.pos_y
    DATA.pos_z
    DATA.rot_x
    DATA.rot_y
    DATA.rot_z
  NAME  (in 149)
  XSCL  (in 5)
```

## Exit codes

0 ok; 1 the plugin could not be opened; 2 bad arguments.

## See also
- [[skqe export|skqe-export]] — export the fields you found
- [[Concepts#field-paths|Concepts]] — how field paths work
- `skqeedit describe --type WEAP --field DATA.damage` — what a value is and takes ([[Inspect a record|skqeedit-Inspect]])
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
