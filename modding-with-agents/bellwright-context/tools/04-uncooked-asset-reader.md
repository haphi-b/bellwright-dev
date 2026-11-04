# 04 Uncooked asset reader

## Goal

Read game data straight from the Modkit's `.uasset` files, offline and fast, without the
editor: class defaults of Blueprints (merged down the class chain), DataTable rows, asset
registry tags. Use it for data a mod bakes in because Blueprints cannot list it at runtime:
for example all item categories with their names and icons, all foliage classes of a kind and
their native parents, a region grid.

## Needs

Standard library only (`struct`). The Modkit's content folder.

## Method

`/Game/X/Y` is the file `<Modkit>\Game\Content\X\Y.uasset`. A Blueprint class object path is
`/Game/X/Y.Y_C`, its class default object `Default__Y_C`.

1. **Package summary** (little-endian). Magic `0x9E2A83C1`, then legacy version -8 or -9,
   UE4 and UE5 file versions, licensee version. The UE5 version decides the layout; the
   relevant gates:

   | UE5 version | Change |
   |---|---|
   | 1008 | soft object path list in the summary |
   | 1011 | property tag extensions; one control byte before an export's properties |
   | 1012 | property tags carry a complete type-name tree |
   | 1014 | metadata offset in the summary |
   | 1015 | cell import/export counts in the summary |
   | 1016 | saved hash (20 bytes) + total header size before the custom versions |

   Walk the summary to the name map, import map, export map and soft package references.
   Unreal's own `FPackageFileSummary` serializer (engine source) is the reference; check each
   field against a real file.
2. **Names:** an FString (int32 length, negative = UTF-16, NUL-terminated) plus a 4-byte hash
   per entry. An FName in data = (int32 index, int32 number); number > 0 means
   `name_<number-1>`.
3. **Imports and exports:** package indices < 0 are imports, > 0 exports. Exports give class,
   super, outer, name, serial offset and size. Build object paths from the outer chain.
4. **Tagged properties** (an export's own data, after the control byte from 1011 on: one byte,
   two if its bit 0x02 is set). Each tag: FName name (`None` ends the list), then from 1012 a
   type-name tree (FName + int32 inner count, depth first), int32 size, a flags byte
   (0x01 array index follows, 0x02 property GUID follows, 0x04 extensions follow, 0x10 =
   the bool value). Older packages: type FName, int32 size, int32 array index and per-type
   extras. Decode simple types, structs (native structs are binary: `Vector` = 3 doubles,
   `Rotator` 3 doubles, `Quat` 4 doubles, `IntPoint` 2 int32, `LinearColor` 4 floats, `Color`
   4 bytes, `Guid` 4 uint32; other structs are nested tagged lists), arrays, maps, sets,
   object and soft object references, texts. **Keep anything you don't decode as raw bytes
   and skip it by its size**, so one unknown type never breaks the rest.
5. **DataTables:** the table's own tagged properties, an int32 0, int32 row count, then per row
   an FName and the row struct's tagged properties.
6. **Class defaults down the chain:** read the CDO's properties, follow the class export's
   super index to the parent Blueprint, repeat until a native `/Script/...` parent; merge with
   the child winning. Remember which package each value came from, so references resolve in
   the right import map.
7. **Soft object arrays:** int32 count, then int32 indices into the package's soft path list
   (icons and other soft references often come this way).
8. **Asset registry tags** (key/value FStrings in the header, e.g. a texture's `Dimensions`):
   find the length-prefixed key and read the FString after it.
9. **Write the result as data the mod can use**: a JSON file the setup script (`03`) or the
   graph generator (`08`) reads to fill arrays and maps in the mod.

## Pitfalls

- A byte scan over all content takes several minutes. Limit it to the folders that matter
  (`/Game/Mist/Data/...`), filter cheaply first (only files containing a needle string), and
  cache to JSON.
- Path helpers: test `/Game`, `/Game/` and deeper paths on a known asset; one bad prefix
  strip silently returns an empty folder.
- Bool values sit in the tag's flags byte (1012+), not in the value bytes (size 0).
- Same-named things collide (a property `MinValue` on two different classes): always keep the
  owning export.
- Being in the files is no proof that something is reachable in game (`LEARNINGS.md`
  section 7).
- Opening the Modkit is not needed and avoids touching any mod's modinfo.

## Done when

- A known item Blueprint's merged defaults show the same values as the editor's Details panel
  (including values inherited from its parent Blueprint).
- A known DataTable's row count and one row match the editor's DataTable view.
- An unknown property type in a package is skipped and the properties after it are still
  read correctly.
