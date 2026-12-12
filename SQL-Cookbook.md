# SQL Cookbook

Copy-paste SQL for the plugin database ([[skqe build-db|skqe-build-db]]) and the asset database
([[skqe build-assets|skqe-build-assets]]). Each recipe: the question, the SQL, a line on the result.

## What it does

Run any recipe with an SQLite client. The examples use the `sqlite3` command-line program (not part of skqe; get
it from sqlite.org) or Python's built-in `sqlite3` module:

```powershell
sqlite3 C:\skqe-work\lo.db "SELECT form, recorded_in FROM forms_v WHERE edid = 'IronSword';"
sqlite3 C:\skqe-work\lo.db ".tables"
```

```python
import sqlite3
con = sqlite3.connect(r"C:\skqe-work\lo.db")
for form, plugin in con.execute("SELECT form, recorded_in FROM forms_v WHERE edid = 'IronSword'"):
    print(form, plugin)
```

Results below were taken from the example setup's databases (2,769 plugins); yours will differ. Column names: see
[[Plugin Database Schema|Plugin-Database-Schema]], or ask the database (`st_columns`, recipe 5).

## Plugin database

### 1. Every copy of a form

```sql
SELECT form, recorded_in FROM forms_v WHERE edid = 'IronSword';
```

Three rows: Skyrim.esm and the two plugins that override it.

### 2. How many records each plugin overrides

```sql
SELECT recorded_in, count(*) FROM forms_v WHERE is_override GROUP BY 1 ORDER BY 2 DESC;
```

```text
CommunityPatch.esp|56191
LightingMod.esp|26355
ForestMod.esp|25941
...
```

### 3. The strongest weapons that win

```sql
SELECT edid, full, data_damage FROM winning_weap ORDER BY data_damage DESC;
```

### 4. Weapons with their keywords

```sql
SELECT w.edid, k.edid AS keyword FROM winning_weap w
  JOIN weap_kwda x USING (form_key, plugin_no)
  JOIN winning_forms k ON k.form_key = x.kwda
  WHERE w.edid = 'IronSword';
```

```text
IronSword|WeapMaterialIron
IronSword|WeapTypeSword
IronSword|VendorItemWeapon
IronSword|ArmorClothing
```

Drop the `WHERE` for every weapon.

### 5. What a column means

```sql
SELECT column_name, kind, path, description FROM st_columns WHERE table_name = 'npc_';
```

### 6. Search names and editor IDs

```sql
SELECT n.edid, n.name, n.plugin_no FROM fts_names
  JOIN form_names n ON n.id = fts_names.rowid WHERE fts_names MATCH 'iron sword';
```

`MATCH 'iro*'` matches prefixes; for substrings use `fts_names_tri` (`MATCH 'onswo'`).

### 7. What references a form

```sql
SELECT form, type, path FROM winning_refs
  WHERE ref_key = (SELECT form_key FROM winning_forms WHERE edid = 'IronSword');
```

```text
Skyrim.esm:0C2CE0|CONT|CNTO
Skyrim.esm:0BD75E|NPC_|CNTO
...
```

### 8. Plugins with missing masters

```sql
SELECT * FROM missing_masters;
```

```text
2429|DoorModPatch.esp|2769|DoorMod.esp|1
```

`file_exists` (the last column) says whether the master's file is in Data at all.

### 9. Invalid references per plugin

```sql
SELECT p.name AS plugin, i.reason, count(*) AS refs FROM invalid_refs i JOIN plugins p USING (plugin_no)
  GROUP BY 1, 2 ORDER BY 3 DESC;
```

`reason` is `missing_master` or `undefined` ([[skqe invalid-refs|skqe-invalid-refs]] reads the same table).

```sql
SELECT p.name, f.missing_masters, f.invalid_refs, f.invalid_refs_all FROM plugin_facts f JOIN plugins p USING (plugin_no)
  WHERE f.invalid_refs > 0 ORDER BY f.invalid_refs DESC;
```

### 10. Plugins that could be ESL-flagged

```sql
SELECT p.name, f.master_forms FROM plugin_facts f JOIN plugins p USING (plugin_no)
  WHERE f.eslable = 'True' ORDER BY p.load_order;
```

`eslable` is `Already`, `True`, `Save in CK`, `False` or `Corrupted`.

### 11. ITM records (needs `--with itm`)

```sql
SELECT p.name, count(*) FROM itm_forms i JOIN plugins p USING (plugin_no) GROUP BY 1 ORDER BY 2 DESC;
```

Empty unless the database was built with `--with itm` or `skqe db add itm` ran.

### 12. Deleted references and navmeshes

```sql
SELECT p.name, f.deleted_refs, f.deleted_navm FROM plugin_facts f JOIN plugins p USING (plugin_no)
  WHERE f.deleted_refs > 0 OR f.deleted_navm > 0 ORDER BY f.deleted_refs DESC;
```

### 13. Which forms use a file

```sql
SELECT v.form, v.recorded_in, a.path FROM asset_refs a JOIN forms_v v USING (form_key, plugin_no)
  WHERE a.path = 'meshes\weapons\iron\longsword.nif';
```

Paths are lower case with backslashes, relative to Data. By the file name alone (schema 20; `name` is indexed), with
the name as the plugin stores it and its kind:

```sql
SELECT v.form, v.recorded_in, a.raw, a.kind FROM asset_refs a JOIN forms_v v ON v.id = a.form_id
  WHERE a.name = 'longsword.nif';
```

`name` finds `longsword.nif` in every folder (a mod's `Weapons\<its folder>\longsword.nif` too); `path` is one file. More on
these columns: [[Plugin Database Schema|Plugin-Database-Schema#asset-file-names]].

### 14. A record's conditions with function names

```sql
SELECT f.edid, c.idx, c.function, c.comp_value FROM conditions_v c JOIN winning_forms f USING (form_key, plugin_no)
  WHERE f.edid = 'TemperWeaponSkyforgeSteelSword';
```

```text
TemperWeaponSkyforgeSteelSword|0|EPTemperingItemIsEnchanted|1.0
TemperWeaponSkyforgeSteelSword|1|HasPerk|1.0
```

### 15. The load order

```sql
SELECT load_order, name, is_light, is_master FROM plugins WHERE load_order >= 0 ORDER BY load_order;
```

`load_order` is NULL for a master that is not in the load order.

### 16. Old (LE) headers

```sql
SELECT name, hedr_version FROM plugins WHERE load_order IS NOT NULL ORDER BY hedr_version LIMIT 20;
```

HEDR 0.94 is a Skyrim LE plugin; 1.70 and 1.71 are SE.

### 17. The overrides one plugin makes, by type

```sql
SELECT type, count(*) FROM forms_v WHERE recorded_in = 'Dawnguard.esm' AND is_override GROUP BY 1 ORDER BY 2 DESC;
```

### 18. String tables per kind

```sql
SELECT kind, count(*) FROM strings GROUP BY 1;
```

### 19. Fields with a display transform

```sql
SELECT table_name, column_name, disp_transform FROM st_columns WHERE disp_transform IS NOT NULL AND disp_transform <> '';
```

### 20. What is built

```sql
SELECT name, built_at FROM skqe_modules;
```

## Asset database

### 21. Which copy of each file wins, in a folder

```sql
SELECT path, root, archive FROM winning_files WHERE path LIKE 'meshes\armor\iron\%';
```

```text
meshes\armor\iron\demohelmet.nif|Data|skyrim - meshes0.bsa
...
```

### 22. Texture conflicts

```sql
SELECT * FROM conflicts WHERE kind = 'texture' LIMIT 20;
```

Every path with more than one copy, the winner marked (`is_winner`).

### 23. Textures a mesh expects that exist nowhere

```sql
SELECT texture FROM nif_textures WHERE path_id IS NULL;
```

### 24. Loose files in mod folders that aren't deployed

```sql
SELECT r.name, count(*) FROM files f JOIN roots r USING (root_id)
  WHERE f.in_data = 0 AND f.archive_id IS NULL GROUP BY 1 ORDER BY 2 DESC;
```

### 25. The biggest sources of files

```sql
SELECT kind, name, file_count FROM roots ORDER BY file_count DESC LIMIT 10;
```

### 26. LE-only meshes the game loads

```sql
SELECT p.path, n.triangle_count, n.game FROM nif n JOIN files f USING (file_id) JOIN paths p USING (path_id)
  WHERE f.is_winner AND n.game = 'le';
```

`nif.game`: `se`, `le` (strips: SE cannot use them), `both`, `unknown`.

### 27. Textures without mipmaps

```sql
SELECT p.path, d.width, d.height, d.format FROM dds d JOIN files f USING (file_id) JOIN paths p USING (path_id)
  WHERE f.is_winner AND d.mips <= 1;
```

## Both databases together

Open the asset database and attach the plugin database; they join on `path` and plugin names. It works the other way
round too: from the plugin database, `ATTACH 'assets.db'` and join on `path`, to find a form's files or a file's users.
The plugin database's `asset_refs.path` is normalized exactly like the asset database's paths (lower case, backslashes,
relative to Data), so the join is a plain equality.

### 28. The winning file of every mesh IronSword names

```sql
ATTACH 'C:\skqe-work\lo.db' AS lo;
SELECT w.path, w.root, w.archive FROM winning_files w
  JOIN lo.asset_refs a ON a.path = w.path
  JOIN lo.winning_forms f USING (form_key, plugin_no)
  WHERE f.edid = 'IronSword';
```

### 29. Meshes the winning records name that no file provides

```sql
ATTACH 'C:\skqe-work\lo.db' AS lo;
SELECT a.path, v.form, v.recorded_in FROM lo.asset_refs a JOIN lo.forms_v v USING (form_key, plugin_no)
  LEFT JOIN winning_files w ON w.path = a.path
  WHERE w.path IS NULL AND v.is_winner AND a.path LIKE 'meshes\%';
```

## See also
- [[Plugin Database Schema|Plugin-Database-Schema]] — every table
- [[skqe dbq|skqe-dbq]] — the same kind of questions in plain English, without SQL
- [[Scripting with JSON|Scripting-with-JSON]] — Python
- [[Command Index|Command-Index]] · More tasks: [[I want to ...|I-Want-To]]
