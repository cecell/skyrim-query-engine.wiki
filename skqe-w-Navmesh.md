# skqe-w: Navmesh

The navmesh tools: move vertices and edges, finalize a cell as the Creation Kit does, drop, undelete or delete a
navmesh (in a patch for your load order if needed), mend road paths, and report navmesh problems across many plugins.
This is an advanced area; the full rules are in the repository's reference, linked from each section.

## At a glance

| Goal | Command / op |
|---|---|
| [report navmesh problems over many plugins](#reports-over-many-plugins) | `skqe-w navmesh-report <plugin\|folder\|--list file>... --out <folder>` |
| [judge a whole load order's navmeshes](#reports-over-many-plugins) | `skqe-w navmesh-world --plugins <list> --csv <out.csv>` |
| [check one plugin's navmeshes](#reports-over-many-plugins) | `skqe-w check <plugin> --data ... --rule C-NAVM-*` |
| [finalize a cell](#finalize-a-cell) | `skqe-w finalize-navmesh <plugin> --cell C --data ... --load-order ...` |
| [drop, undelete or delete a navmesh](#drop-undelete-or-delete-a-navmesh) | `drop-navmesh`, `undelete-navmesh`, `delete-navmesh` |
| [move a vertex or an edge](#move-vertices-and-edges) | `move-vertex`, `move-edge`, `snap-edge-to-cell-border` |
| [mend the road paths (NVPP)](#road-paths) | `repair-nvpp` |
| [primitive geometry ops](#primitive-ops) | `add-triangles`, `remove-triangles`, `flip-triangle`, `set-navmesh-geometry`, `add-navmesh`, `trim-navi`, `remove-navi`, `move-record` |

Every op works like any skqe-w op ([[skqe-w Overview|skqe-w-Overview]]): `--dry-run` or `--out`, never into
Data. The examples use HearthFires.esm's house navmeshes read-only (cell `HearthFires.esm:011CB3`, navmesh
`HearthFires.esm:011CC8`).

## Reports over many plugins

`navmesh-report`: tables for many plugins: navmesh connections across cells that do not touch, empty navmeshes,
navmeshes in several pieces, navmeshes lying on one another, and the counts of every navmesh rule. Options:
`--data <folder>`.., `--shard i/n`, `--no-overlap`, `--no-rules`, `--cap N`.

`navmesh-world`: the navmesh rules (C-NAVM-018 to 055) over a load order given as a list of plugin paths: the findings
of the last plugin (`--member N`: plugin N, `--all`: every plugin), judged against the winners of the whole list.
Options: `--mirrors`, `--flip`, `--rule ID,..`. The road path rules (`C-NAVM-050` to `054`) judge each plugin's own NAVI
against it and its masters, through their own; a plugin with no path list of its own is judged for the navmeshes it
holds a record of, against the list that wins among it and its masters; one whose master is not in the list before it
is not judged for these rules, and `navmesh-world` says so.

```powershell
skqe-w navmesh-report "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --out C:\skqe-work\navreport --cap 50
skqe-w navmesh-report --list C:\skqe-work\navlist.txt --data "C:\...\Skyrim Special Edition\Data" --out C:\skqe-work\navreport2
skqe-w navmesh-world --plugins C:\skqe-work\navlist.txt --csv C:\skqe-work\navworld.csv
```

`navlist.txt`: one plugin path per line, in load order:

```text
C:\...\Skyrim Special Edition\Data\Skyrim.esm
C:\...\Skyrim Special Edition\Data\Update.esm
C:\...\Skyrim Special Edition\Data\HearthFires.esm
```

```text
navmesh-report: 1 plugin(s) read, 0 not, tables in C:\skqe-work\navreport
navmesh-world: 3 plugin(s), 64 finding(s) written to C:\skqe-work\navworld.csv
```

`navreport` holds `counts.csv`, `findings.csv`, `item1_navi_connections.csv`, `item2_portals.csv`,
`item3_empty_navmeshes.csv`, `item4_disconnected_parts.csv`, `item5_overlaps.csv`, `plugins.csv`, `totals.csv`.
`navworld.csv`:

```text
plugin,rule,navmesh,cell,triangle,edge,triangle2,edge2,other,mirror,what
HearthFires.esm,C-NAVM-045,Skyrim.esm:0CB4F4,Skyrim.esm:0165A8 (interior),-1,112,-1,1,,0,"vertex 112 (-796, 292, 322.295) is at the position of vertex 1"
...
```

```powershell
skqe-w check "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --data "C:\...\Skyrim Special Edition\Data" --rule C-NAVM-*
skqe-w check "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --data "C:\...\Skyrim Special Edition\Data" --rule C-NAVM-* --validation info
```

Many navmesh rules are `info` (shown only with `--validation info`); stderr names them. Reference:
[navmesh integrity](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#navmesh-integrity-check-rules-c-navm-018-to-055-navmesh-report-navmesh-world).

## Finalize a cell

`finalize-navmesh --cell C`: what the Creation Kit's Finalize Cell does to the navmeshes of cell C, from plugin data
alone: stale portals and door links stripped, the portals along the four borders of an exterior cell made again, every
triangle grid rebuilt, door links and XNDP for the doors whose marker lies in the cell, the save-time rules, and the
navmesh info entries in NAVI. Needs `--data` and `--load-order`. `--plan true` reports without writing. Questions:
`split_tjunction` (`--split-tjunctions ask|yes|no`), `empty_navmesh` (`--empty-navmeshes ask|delete|keep`). Other
options: `--clockwise report|rewind`, `--grid ck|safe`.

```powershell
skqe-w finalize-navmesh "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --cell HearthFires.esm:011CB3 --plan true --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\HearthFires.esm","results":[{"ok":true,"counts":{"doors_changed":0,"navi_entries":0,"navmeshes_changed":0,"splits":0},"finalize":{"cell":"HearthFires.esm:011CB3","exterior":false,"grid":"ck","plan":true,"navmeshes_changed":[],"navmeshes_unchanged":["HearthFires.esm:011CC8", ...],"doors_changed":[],"doors_linked":[{"door":"HearthFires.esm:012027", ...}], ...}}], ...}
```

The full form: `finalize-navmesh --cell Owner.esm:XXXXXX --data <Data> --load-order <plugins.txt> [--plugin out.esp]`.
What it does, in detail:

- The stale portals and door links are stripped.
- The portals along an exterior cell's four borders are made again. A neighbour's vertex that lies along a border edge
  splits that edge first, after the `split_tjunction` question.
- The triangle grids are rebuilt (`--grid ck|safe`).
- The doors whose teleport marker lies in the cell are linked (door link, triangle flag, `XNDP`).
- A changed navmesh gets the cover list and the door `XNDP` that saving gives it.
- The cell's `NAVI` entries and island bounds are rebuilt. `NVPP` is copied and no `NVSI` is written. The simplified
  bounds of overlapping navmeshes are not computed, and a warning names them.
- The load order is the game's (`--load-order` plugins.txt: starred lines, Skyrim.ccc, masters first).
- It writes only the records whose bytes change, as overrides of what the load order has.
- It reports instead of acting on: disconnected parts (with what the Creation Kit would split off) and one-way portals.
- A navmesh with no triangles is the `empty_navmesh` question (`--empty-navmeshes ask|delete|keep`). Only an override
  the plugin holds is deleted. A new empty navmesh is dropped, as the Creation Kit does not save it.
- Clockwise triangles are listed. `--clockwise rewind` turns over the observed cases.
- `--plan true` reports without writing.
- `add-sub` and `remove-sub` of a whole navmesh `NVNM` are refused (`navmesh_geometry`) unless `force`.
- **The parent cell or world** a copied door or navmesh brings along is taken from its **winning copy** among the
  plugins finalize reads (the active load order with `--load-order`), as the Creation Kit does, not from the door's own
  plugin. A finding on that winning copy counts as the input's own: the save accepts it with a "carries findings"
  warning. A winner can add a master to the output.
- Refused (the parent and the plugin named): a winner that cannot be read, such as a localized one whose strings are
  not found (`parent_unreadable`; `force` writes the next readable copy and warns the same text); a winner that deletes
  the cell or world, or an output whose own copy of it is deleted (`parent_deleted`, `force` or not); a winner whose
  master is missing from the Data folder (`master_not_found`).
- A door the op writes from a mod that is not a master of the output, or a door of an added master with the object ID
  of one of the plugin's own records, is not refused for the mod's own finding: the op says it carries it.

Reference: [finalize a cell](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#finalize-a-cell-finalize-navmesh).

## Drop, undelete or delete a navmesh

- `drop-navmesh --navmesh N`: every vertex moves down so the lowest sits at z -29999 (the shape stays), then the cell
  is finalized. The question `navmesh_patch` (`--patch ask|yes|no|explain`): make a patch for the load order if one is
  needed? `explain` lists every step and writes nothing; `yes` makes a new patch plugin with the winning navmeshes of
  the cell and its neighbours; `no` changes the plugin that holds the navmesh (saved with `--out`).
- `undelete-navmesh`: fills a deleted navmesh again from its last version among the plugin's masters, then the same.
- `delete-navmesh`: a navmesh the plugin made is removed with every reference to it in the plugin.

`drop-navmesh`, `undelete-navmesh` and `delete-navmesh` (their patch and the finalize inside them) take cells and worlds
from their winners by the same rule as `finalize-navmesh`.

Road paths through the navmesh are re-routed. Options: `--from`, `--scope ask|pair|load-order`, `--name`,
`--out-dir`, `--esl auto|yes|no`, `--door-markers fix|report`, `--door-marker-ignore-box-over N`,
`--door-marker-collision auto|mesh|obnd`, and the finalize options.

```powershell
skqe-w drop-navmesh "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --navmesh HearthFires.esm:011CC8 --patch explain --data "C:\...\Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\Skyrim Special Edition\plugins.txt" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\HearthFires.esm","results":[{"ok":true,"navmesh_op":{"op":"drop-navmesh","steps":["Ask: create a patch for the load order if one is needed? (patch yes | no | explain)","No: the plugin that holds the navmesh (read from the data folder, never written there) gets the drop and a finalize of the navmesh's cell ...", ...]}}], ...}
```

Reference: [drop, undelete and delete](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#drop-undelete-and-delete-a-navmesh-drop-navmesh-undelete-navmesh-delete-navmesh).

## Move vertices and edges

`move-vertex --form N --index i --x X --y Y --z Z`; `move-edge --form N --triangle t --edge e --a {..} --b {..}`;
`snap-edge-to-cell-border --form N --triangle t --edge e`. Only the moved vertices' floats change; a vertex moves for
every triangle that uses it. Questions (pass with `--confirm`, or `--force <kind>`): `degenerate_triangle`,
`folded_triangle`, `cell_crossing`, `portal_break`, `too_far`. The result's `stale` lists what is now out of date
(the triangle grid, links, NAVI): finalize the cell afterwards.

```powershell
skqe-w move-vertex "C:\...\Skyrim Special Edition\Data\HearthFires.esm" --form HearthFires.esm:011CC8 --index 0 --x 10 --y 20 --z 0 --data "C:\...\Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"C:\\...\\Data\\HearthFires.esm","results":[{"ok":false,"code":"folded_triangle","message":"HearthFires.esm:011CC8: 1 triangle(s) would turn over (their points run the other way round): 1012 (confirm folded_triangle, or force folded_triangle, to write it)","confirm":"folded_triangle"}],"ok":false,"ms":158}
```

More on the geometry ops:

- A NAVM's `NVNM` decodes with `{x, y, z}` vertices. `move-edge` takes `triangle`, `edge`, `a`, `b`: both end points of
  a triangle's edge. `snap-edge-to-cell-border` puts an open edge of an exterior navmesh onto the nearest cell line,
  and only takes an open edge that faces the border.
- `set` of `NVNM.vertices[i]` (or `.x` / `.y` / `.z`), of `NVNM.triangles[i].v0..v2`, and of the whole `NVNM` by `--raw`
  is the same op, with the same checks.
- They refuse indices out of range and non-finite values.
- They ask a question where a move would leave a triangle degenerate (also seen from above) or turn it over, take a
  vertex out of an exterior navmesh's cell, or carry the end of a portal edge past its 16-unit tolerance. `confirm`
  names the question, or `force` names it: `"force":"too_far"`. A bare `force` passes none.
- The result's `stale` lists the derived data now out of date: the triangle grid, edge links and door links on the moved
  vertices, portals other navmeshes hold into those triangles, the neighbour cells of a border, the NAVI entry. Nothing
  is rebuilt.
- `check` has rules for broken geometry (`C-NAVM-002` to `006`, `012` to `017`; `C-NAVM-017` is what judges an
  undecodable `NVNM`) and for the links, portals, info map, doors and overlap of navmeshes (`C-NAVM-018` and up,
  to 055 with the road paths; `navmesh-world`, `navmesh-report`).

Reference: [navmesh geometry](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#navmesh-geometry-move-vertex-move-edge-snap-edge-to-cell-border).

## Road paths

`repair-nvpp [--navmesh N|[N..]]`: the road path list (NAVI.NVPP) that wins is mended for every navmesh it names that
is deleted, dropped, has no edge links, is not a navmesh or is not there (C-NAVM-050 to 053), and every hop no edge
link joins (C-NAVM-054). Needs `--data` and `--load-order`.
Reference: [road paths](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#road-paths-nvpp-layout-re-route-checks).

## Primitive ops

`add-triangles`, `remove-triangles`, `flip-triangle` (`mode ck|full`), `set-navmesh-geometry`, `add-navmesh`,
`trim-navi`, `remove-navi`, `move-record`: geometry replaced or edited directly; the result's `stale` says what to
rebuild. Reference:
[primitive navmesh ops](https://github.com/cecell/skyrim-query-engine/blob/main/SKQE_W_REFERENCE.md#primitive-navmesh-ops-add-triangles-remove-triangles-flip-triangle-set-navmesh-geometry-add-navmesh-trim-navi-remove-navi-move-record).

## See also
- [[check and rules|skqe-w-check]] — the C-NAVM rules
- [[Cleaning|skqe-w-Cleaning]] — deleted references (deleted navmeshes are counted there, not touched)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
