# The atlas, semantic research and naming

## Why an atlas

With several versions, many workers and thousands of placeholders, names end up in five
places: splat symbol files, C, headers, docs and notes. Then they drift. The atlas makes one
place authoritative and generates the rest:

| File | Holds | Edited by |
|---|---|---|
| `atlas/symbols.csv` | every function/global: name, kind, address per version, size, TU, scope, status, note | rows by hand or seeding tools; names only via `rename` |
| `atlas/tus.csv` | every TU and its `.text` range per version | by hand or `tu_split.py` |
| `atlas/renames.csv` | append-only journal `date,old,new,reason` | `rename` / `tu-rename` only |

`config/<ver>/symbol_addrs.txt` is generated (`atlas.py gen`, also run by `make split`); it carries
a "GENERATED — DO NOT EDIT" header. Template for the project's `atlas/README.md`:
`templates/atlas-README.md`.

## Schema (symbols.csv)

`name,kind,<ver1>,<ver2>,...,size,tu,scope,status,notes`

- **name** is unique across the project: one row per symbol **across versions**.
- **kind** is one of:
  - `func`;
  - `text`, a non-function `.text` label such as a microcode start;
  - `data`, `rodata` or `bss`;
  - `const`, an address that code builds with `%hi/%lo` but uses as a number. It is emitted with `ignore:true` so splat makes no label there; name it `addr_<vram>`.
- **version columns** hold the vram in hex, or are blank where the symbol is absent.
- **size** is in hex and becomes splat's `size:`. **One row per array or struct**, never one per element: splat then writes `gWallNormal + 0x4`.
- **tu** is the owning TU. For functions it is the TU whose range holds them. For data it is the owner (`tu-splitting.md`). This column drives the per-TU section cuts.
- **scope** is `static`, `global` or blank (unknown).
- **status** is one of:
  - `lib`: a library name, taken from the SDK or the source;
  - `named`: direct evidence, such as the function's own message, a `__FILE__` string or the library source;
  - `tentative`: inferred from behaviour, an SDK pattern or a related project;
  - `auto`: a placeholder.
- **notes** is one short phrase of evidence or purpose. Longer research goes in `research/`.

### Placeholders

- `func_<ref vram>` / `D_<ref vram>` / `jtbl_<ref vram>` are used for every version. The other versions' columns hold their own addresses.
- A symbol present only in another version gets a version tag: `func_pal_<vram>`, `D_proto1_<vram>`. The tag prevents collisions with a different reference symbol at the same address.
- Non-reference configs use `symbol_name_format: <ver>_$VRAM`, so splat's own auto labels carry the same tags.

## The CLI (`tools/atlas/atlas.py`)

```
show <name|0xADDR>                 look up before naming or declaring anything
gen                                regenerate every version's symbol_addrs.txt
lint                               must pass before committing
rename OLD NEW "why" [--tentative] rename + journal + rewrite src/ lib/ include/ docs/ research/
rename --map FILE                  batch: TSV `old new status why`
tu-rename OLD NEW "why"            rename a TU id (moves files, rewrites configs and INCLUDE_ASM paths)
reconcile                          re-apply every journaled rename (after merges)
tus [--fix]                        tus.csv vs the configs
```

Lint checks:
- names are valid C identifiers and unique, and no two rows share an address in the same version;
- `kind`, `scope` and `status` take known values, and every row has at least one address;
- `tu` values exist in `tus.csv`;
- no struct/union/enum bodies and no `extern` prototypes appear in `.c` files;
- the generated symbol files are fresh;
- `tus.csv` agrees with every config, including object order and the `moved in` notes.

Add a check whenever a rule gets broken twice.

## Seeding

1. `tools/version_map.py <ver> --apply` adds one row per function, with an address in every version (`setup-split.md`). `--paired-only` makes a cautious first pass on a new version.
2. `tools/data_map.py --apply` does the same for data labels, once functions are mapped and every version is built.
3. Library rows come from the objects: `ultralib.py apply` and `bss_lib.py` (`libraries.md`).
4. `tools/sect_split.py` adds rows for object starts that lie before an object's first referenced label.

Seeding tools only add rows and fill blank addresses. They never overwrite names.

## Naming evidence, strongest first

1. **Library source or SDK** (`lib`).
2. **The function's own strings.** Error messages that name it (`"OUT OF MEMORY !!!"` in the allocator), `__FILE__` strings for TUs, debug menus. These give `named`.
3. **Debug and dialog string families** that name a subsystem or character (a message prefix per character, name tables). Usually `tentative` for the functions that use them.
4. **Related projects** from the same developer or toolchain: `tentative`, with the project in the note.
5. **Behaviour**: what it reads, writes and calls, and who calls it. `tentative`.
6. Otherwise keep the placeholder and put partial evidence in the note. A plausible but unproven name is worse than a placeholder: it stops people looking.

### Tools that feed naming

- `tools/string_xref.py` gives string → data label → referencing functions, in address order (`research/strings/`).
- Per-TU research notes (`research/decomp/<tu>.md`) hold a "proposed name" column per function. The coordinator applies the names in bulk with `rename --map`.
- Resource and ID tables: name game constants from the tables that index them, such as level names, object kinds and songs (`humanization.md`).

## Rules for changes

- Look first: `atlas.py show`, and grep the headers. Extend existing definitions rather than adding parallel ones.
- Renames go only through the journal, so a wrong name can be renamed again cleanly. `reconcile` follows rename chains after merges.
- Struct layout changes happen in the one header that defines the struct, with every user fixed in the same change. Field renames use the compiler-driven `tools/field_rename.py`: it renames the member and fixes the accesses the compiler reports, in all versions, with and without `NON_MATCHING`.
- A row proven not to be a symbol (a local label, a padding "function", an element of an array) is deleted, not renamed. Say why in the commit.
- Workers may add rows and append notes. Renames and layout changes are reported to the coordinator (`orchestration.md`).
- When evidence conflicts, keep the placeholder and record the question in the note.
