# Pattern Catalog

How skqe knows the layout of every subrecord: `data/patterns.json`, the pattern catalog. Read this to understand a
field's decoded shape, or to change or extend the catalog.

## What it does

The catalog maps each `TYPE.SIG` (for example `WEAP.DATA`) to a pattern, which says how to read that subrecord's
bytes. It has 2,010 patterns across 134 record types. skqe, skqeedit and `build-db`'s table layout are all driven by
it.

A local build reads `patterns.json` from disk, so an edit needs no rebuild. Set `SKQE_DATA` to the repository's
`data` folder and the edit takes effect on the next run. Releases have it built in; a copy on disk next to the exe
still wins. `skqe --version` says which copy is used ([[Building from Source|Building-from-Source#data-files]]).

## Patterns

A pattern is one of three things:
- a **primitive** name: `uint32`, `float32`, `formid`, `zstring`, `lstring`, `bool`, `bytes`, ...;
- a **list of nodes**, read in order;
- an **object with `"t"`**, a structural node.

Objects with an `"id"` give named members. `"as"` keeps a value under a name, so that later nodes can read it as
`$name`.

## Structural nodes

| Node | What it does |
|---|---|
| `seq` | nodes read in order |
| `repeat` | a list: `n` (a count, fixed or `$name`), `n_pfx` (a count prefix in the bytes), or neither (to the end of the subrecord) |
| `union` | picks a layout: `on` a value, `cases`, `default` |
| `opt` | `do` is read only if bytes are left |
| `skip` | `n` bytes passed over |
| `window` | `do` is read inside the next `n` bytes (or a length prefix, `n_pfx`), and never past them |
| `bitfield` | named bits of one integer (`size`, `bits`) |
| `packed` | named bit ranges of one integer (below) |

## `packed`: named bit ranges

```json
{"t":"packed","size":"uint8","do":[{"id":"phase_length","bits":"0-5"},{"id":"secunda","bits":6,"t":"bool"},{"id":"masser","bits":7,"t":"bool"}]}
```

- **Member types:** `uint` (the default), `int` (two's complement in its bits) or `bool` (one bit).
- **Member names:** without an `id` of its own, the packed node's members join the enclosing structure, so
  `CLMT.TNAM.masser` is a field like any other.
- **Bits no member names:**
  - They show as `_unnamed_bits` (the integer with only those bits) whenever one is set. Two values that differ in
    any bit never compare equal.
  - `skqeedit set` on a member changes only that member's bits. `set X._unnamed_bits` sets those bits (0 clears
    them).
  - `_unnamed_bits` is reserved: no catalog member may use it.

## Types worth knowing

- **`bool` (1 byte) and `bool32` (4 bytes):**
  - 0 is false and 1 is true. Any other value shows as the number it is.
  - `skqeedit set` writes true or false (or 1 or 0). Another number is written only with force.
- **`uint64`: an 8-byte unsigned integer**, always shown as decimal text (`"0"`), one type for all 64 bits.
  - `build-db` stores it as 20-digit text with leading zeros (column kind `uint64`). ORDER BY, MIN, MAX and
    comparisons with a 20-digit text (`data = printf('%020d', 0)`, `data > printf('%020d', n)`) then work as numbers.
  - A bare number (`data = 0`) matches nothing.
  - Inside a JSON column it is plain decimal text.
  - dbq builds no query on a uint64 column.
  - Input: decimal digits, or `0x` and hex digits. A JSON number is taken only up to 2^53.
- **`enum_*` aliases:** an enum can list `"aliases"` (`{"Local":0}`). These are earlier names it still takes as
  input but never shows.

## Union selectors

A `union` can choose on a value read earlier (`$name`) or on where the subrecord sits:

| Selector | Value |
|---|---|
| `$@PREV` | the signature just before this subrecord |
| `$@LAST:ANAM,ENAM` | whichever of those signatures came last before it (`""` when none did) |
| `$@FormVersion` | the record's form version |
| `$@RT` | the record type |
| `$_remaining` | bytes left in the subrecord |
| `$_peek_u8`, `$_peek_u16`, `$_peek_u32` | the next bytes, read without moving on |

Example: `SCEN.SNAM` is a start phase after an action's `ANAM`, and a timer's seconds after its `ENAM`.

**Case ranges:** a `cases` key `"lo..hi"` matches every integer from lo to hi. Exact keys are tried first. Ranges
may not overlap, and `$@LAST:` lists are checked when the catalog loads.

## `"disp"`: how the Creation Kit shows a number

`"disp"` lists steps applied left to right: `x255`, `/24`, `+46`, `-1`, `1/x`.
- **Condition:** it may end with `if:<field>=v,v`. The steps then apply only when that member of the same structure
  holds one of those values (its stored value). Conditions work on direct members of a structure only.
- **The stored value is unchanged.** `skqe export --display` shows the value transformed, rounded to 9 significant
  digits. Copies are still compared by their stored values.
- `build-db` records the steps in `st_columns.disp_transform` ([[Plugin Database Schema|Plugin-Database-Schema]]).

## When bytes don't fit

A subrecord whose bytes don't fit its pattern is kept raw, and the rest of the record still decodes:
- in exports, as hex: `"#0A1B..."`;
- in a database, as a BLOB in `subrecord_raw.bytes`.

See [[Limits and Trust|Limits-and-Trust]].

## See also
- [[Concepts]] — field paths and how decoded values look
- [[skqe fields|skqe-fields]] — the fields one record type has
- [[Building from Source|Building-from-Source]]
