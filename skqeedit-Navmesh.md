# skqeedit: Navmesh

The navmesh tools: move vertices and edges, finalize a cell as the Creation Kit does, drop, undelete or delete a
navmesh (in a patch for your load order if needed), mend road paths, and report navmesh problems across many plugins.
This is an advanced area; the full rules are in the repository's reference, linked from each section.

## At a glance

| Goal | Command / op |
|---|---|
| [report navmesh problems over many plugins](#reports-over-many-plugins) | `skqeedit navmesh-report <plugin\|folder\|--list file>... --out <folder>` |
| [judge a whole load order's navmeshes](#reports-over-many-plugins) | `skqeedit navmesh-world --plugins <list> --csv <out.csv>` |
| [check one plugin's navmeshes](#reports-over-many-plugins) | `skqeedit check <plugin> --data ... --rule C-NAVM-*` |
| [finalize a cell](#finalize-a-cell) | `skqeedit finalize-navmesh <plugin> --cell C --data ... --load-order ...` |
| [drop, undelete or delete a navmesh](#drop-undelete-or-delete-a-navmesh) | `drop-navmesh`, `undelete-navmesh`, `delete-navmesh` |
| [move a vertex or an edge](#move-vertices-and-edges) | `move-vertex`, `move-edge`, `snap-edge-to-cell-border` |
| [mend the road paths (NVPP)](#road-paths) | `repair-nvpp` |
| [primitive geometry ops](#primitive-ops) | `add-triangles`, `remove-triangles`, `flip-triangle`, `set-navmesh-geometry`, `add-navmesh`, `trim-navi`, `remove-navi`, `move-record` |

Every op works like any skqeedit op ([[skqeedit Overview|skqeedit-Overview]]): `--dry-run` or `--out`, never into
Data. The examples use HearthFires.esm's house navmeshes read-only (cell `HearthFires.esm:011CB3`, navmesh
`HearthFires.esm:011CC8`).

## Reports over many plugins

`navmesh-report`: tables for many plugins: navmesh connections across cells that do not touch, empty navmeshes,
navmeshes in several pieces, navmeshes lying on one another, and the counts of every navmesh rule. Options:
`--data <folder>`.., `--shard i/n`, `--no-overlap`, `--no-rules`, `--cap N`.

`navmesh-world`: the navmesh rules (C-NAVM-018 to 055) over a load order given as a list of plugin paths: the findings
of the last plugin (`--member N`: plugin N, `--all`: every plugin), judged against the winners of the whole list.
Options: `--mirrors`, `--flip`, `--rule ID,..`.

```powershell
skqeedit navmesh-report "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\HearthFires.esm" --out D:\skqe-work\navreport --cap 50
skqeedit navmesh-report --list D:\skqe-work\navlist.txt --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --out D:\skqe-work\navreport2
skqeedit navmesh-world --plugins D:\skqe-work\navlist.txt --csv D:\skqe-work\navworld.csv
```

`navlist.txt`: one plugin path per line, in load order:

```text
D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Skyrim.esm
D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\Update.esm
D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\HearthFires.esm
```

```text
navmesh-report: 1 plugin(s) read, 0 not, tables in D:\skqe-work\navreport
navmesh-world: 3 plugin(s), 64 finding(s) written to D:\skqe-work\navworld.csv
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
skqeedit check "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\HearthFires.esm" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --rule C-NAVM-*
skqeedit check "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\HearthFires.esm" --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --rule C-NAVM-* --validation info
```

Many navmesh rules are `info` (shown only with `--validation info`); stderr names them. Reference:
[navmesh integrity](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#navmesh-integrity-check-rules-c-navm-018-to-055-navmesh-report-navmesh-world).

## Finalize a cell

`finalize-navmesh --cell C`: what the Creation Kit's Finalize Cell does to the navmeshes of cell C, from plugin data
alone: stale portals and door links stripped, the portals along the four borders of an exterior cell made again, every
triangle grid rebuilt, door links and XNDP for the doors whose marker lies in the cell, the save-time rules, and the
navmesh info entries in NAVI. Needs `--data` and `--load-order`. `--plan true` reports without writing. Questions:
`split_tjunction` (`--split-tjunctions ask|yes|no`), `empty_navmesh` (`--empty-navmeshes ask|delete|keep`). Other
options: `--clockwise report|rewind`, `--grid ck|safe`.

```powershell
skqeedit finalize-navmesh "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\HearthFires.esm" --cell HearthFires.esm:011CB3 --plan true --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\HearthFires.esm","results":[{"ok":true,"counts":{"doors_changed":0,"navi_entries":0,"navmeshes_changed":0,"splits":0},"finalize":{"cell":"HearthFires.esm:011CB3","exterior":false,"grid":"ck","plan":true,"navmeshes_changed":[],"navmeshes_unchanged":["HearthFires.esm:011CC8", ...],"doors_changed":[],"doors_linked":[{"door":"HearthFires.esm:012027", ...}], ...}}], ...}
```

Reference: [finalize a cell](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#finalize-a-cell-finalize-navmesh).

## Drop, undelete or delete a navmesh

- `drop-navmesh --navmesh N`: every vertex moves down so the lowest sits at z -29999 (the shape stays), then the cell
  is finalized. The question `navmesh_patch` (`--patch ask|yes|no|explain`): make a patch for the load order if one is
  needed? `explain` lists every step and writes nothing; `yes` makes a new patch plugin with the winning navmeshes of
  the cell and its neighbours; `no` changes the plugin that holds the navmesh (saved with `--out`).
- `undelete-navmesh`: fills a deleted navmesh again from its last version among the plugin's masters, then the same.
- `delete-navmesh`: a navmesh the plugin made is removed with every reference to it in the plugin.

Road paths through the navmesh are re-routed. Options: `--from`, `--scope ask|pair|load-order`, `--name`,
`--out-dir`, `--esl auto|yes|no`, `--door-markers fix|report`, `--door-marker-ignore-box-over N`,
`--door-marker-collision auto|mesh|obnd`, and the finalize options.

```powershell
skqeedit drop-navmesh "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\HearthFires.esm" --navmesh HearthFires.esm:011CC8 --patch explain --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --load-order "$env:LOCALAPPDATA\play-Skyrim Special Edition\plugins.txt" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\HearthFires.esm","results":[{"ok":true,"navmesh_op":{"op":"drop-navmesh","steps":["Ask: create a patch for the load order if one is needed? (patch yes | no | explain)","No: the plugin that holds the navmesh (read from the data folder, never written there) gets the drop and a finalize of the navmesh's cell ...", ...]}}], ...}
```

Reference: [drop, undelete and delete](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#drop-undelete-and-delete-a-navmesh-drop-navmesh-undelete-navmesh-delete-navmesh).

## Move vertices and edges

`move-vertex --form N --index i --x X --y Y --z Z`; `move-edge --form N --triangle t --edge e --a {..} --b {..}`;
`snap-edge-to-cell-border --form N --triangle t --edge e`. Only the moved vertices' floats change; a vertex moves for
every triangle that uses it. Questions (pass with `--confirm`, or `--force <kind>`): `degenerate_triangle`,
`folded_triangle`, `cell_crossing`, `portal_break`, `too_far`. The result's `stale` lists what is now out of date
(the triangle grid, links, NAVI): finalize the cell afterwards.

```powershell
skqeedit move-vertex "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data\HearthFires.esm" --form HearthFires.esm:011CC8 --index 0 --x 10 --y 20 --z 0 --data "D:\SteamLibrary\steamapps\common\play-Skyrim Special Edition\Data" --dry-run
```

```json
{"plugin":"D:\\...\\Data\\HearthFires.esm","results":[{"ok":false,"code":"folded_triangle","message":"HearthFires.esm:011CC8: 1 triangle(s) would turn over (their points run the other way round): 1012 (confirm folded_triangle, or force folded_triangle, to write it)","confirm":"folded_triangle"}],"ok":false,"ms":158}
```

Reference: [navmesh geometry](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#navmesh-geometry-move-vertex-move-edge-snap-edge-to-cell-border).

## Road paths

`repair-nvpp [--navmesh N|[N..]]`: the road path list (NAVI.NVPP) that wins is mended for every navmesh it names that
is deleted, dropped, has no edge links, is not a navmesh or is not there (C-NAVM-050 to 053), and every hop no edge
link joins (C-NAVM-054). Needs `--data` and `--load-order`.
Reference: [road paths](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#road-paths-nvpp-layout-re-route-checks).

## Primitive ops

`add-triangles`, `remove-triangles`, `flip-triangle` (`mode ck|full`), `set-navmesh-geometry`, `add-navmesh`,
`trim-navi`, `remove-navi`, `move-record`: geometry replaced or edited directly; the result's `stale` says what to
rebuild. Reference:
[primitive navmesh ops](https://github.com/cecell/skyrim-query-engine/blob/main/SKQEEDIT_REFERENCE.md#primitive-navmesh-ops-add-triangles-remove-triangles-flip-triangle-set-navmesh-geometry-add-navmesh-trim-navi-remove-navi-move-record).

## See also
- [[check and rules|skqeedit-check]] — the C-NAVM rules
- [[Cleaning|skqeedit-Cleaning]] — deleted references (deleted navmeshes are counted there, not touched)
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
