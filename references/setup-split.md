# Intake, initial split and the first build

Goal of this phase: every version's ROM rebuilds byte-identically from splat's output, and nothing
has been interpreted yet. Every later step is checked against this build.

## 0. Intake

- Collect every dump: retail regions, revisions, prototypes, demos. Convert to big-endian `.z64`.
  Record file name, sha1, size, header name/ID and a one-line description in `docs/versions.md`.
  More versions cost little once the pipeline exists and pay off hugely: cross-version spacing
  finds TU boundaries, prototypes keep debug code and strings, and differences document the
  game's history.
- Pick a **reference version** (usually the most complete retail one): placeholders are named
  after its addresses (`func_<ref vram>`), and other versions' rows carry their own addresses.
- List **related projects** in the docs: decomps of games with the same developer, engine,
  publisher, middleware or toolchain. They give library names, compiler evidence and format
  tools. Search [decomp.dev](https://decomp.dev) / GitHub for the developer and the
  libraries' strings.
- Grep the ROM for strings first: `__FILE__` paths (`D:/Dev/Game/MEMORY.c`), library
  copyrights (`inflate 1.0.8 Copyright`), bank magics (`N64 PtrTablesV2`, `N64 WaveTables`),
  microcode version strings (`F3DEX fifo 2.06`), build dates, assert messages.

## 1. Boot and segment layout

| Range | Contents |
|---|---|
| `0x0000–0x0040` | header: CIC/clock rate, entry point (vram), name, game code |
| `0x0040–0x1000` | IPL3 (identify the CIC from its hash; splat `bin`) |
| `0x1000–…` | entry stub: sets `$sp`, zeroes `.bss`, jumps to the boot function |

- IPL3 copies the first 1 MB after `0x1000` to the entry vram. If all code fits there and nothing
  else DMAs code, `vram = rom + const` for the whole main segment and there are **no overlays**
  (reference project: `vram = rom + 0x7FFFF400`). Otherwise find every code DMA: calls to `osPiStartDma` /
  `osEPiStartDma` / the game's DMA wrapper with ROM addresses built by `lui/addiu` and a vram
  destination; each is a segment with its own vram (overlays may share vram ranges).
- Find the section layout of each segment. Linkers merge sections per class across the objects
  of a segment, in link order, but the class order differs: the reference project's SN linker put all
  `.rodata`, then `.text`, `.data`, `.bss`; spec/makerom and GNU ld builds are typically `.text`,
  `.data`, `.rodata`, `.bss` per segment. Set splat's `section_order` to what the ROM shows.
- `.bss` size: the entry stub's clear loop bounds, or the heap start the game uses
  (`main_BSS_END`).
- Non-code regions: resource archives, audio banks, sequence tables. Find them from code (cart
  addresses `0xB0xxxxxx` / `lui 0xB0xx`, DMA calls) and from `.data` tables. Make each a
  top-level segment (`bin` at first) so later tools read ranges from the config, not constants.

## 2. splat config

One `config/<ver>/splat.<ver>.yaml` per version, kept structurally identical (same subsegment
names for the same TU in every version). Options that mattered:

| Option | Why |
|---|---|
| `compiler: GCC` (or `IDO`) | Pick the preset whose syntax GNU as reads. The `SN64` preset emits asn64-only syntax (numeric registers, two-operand `div`) that GNU as silently expands differently. |
| `section_order` | as found above |
| `symbol_addrs_path` → generated file | names come from the atlas only (`atlas-naming.md`) |
| `symbol_name_format: <ver>_$VRAM` in non-reference versions | auto labels become `D_pal_…`/`func_proto2_…` and can never collide with an atlas name |
| `find_file_boundaries: True`, `disassemble_all: True` | boundary hints; every byte of `.text` disassembled |
| `migrate_rodata_to_functions: True` | each function's `.rodata` travels with its `INCLUDE_ASM` file, so a C TU's object carries its own `.rodata` |
| `create_c_files: False`, `hasm_in_src_path: True` | C files come from your own stub generator, not splat; hand-written asm is committed next to the C |
| `libultra_symbols`, `hardware_regs`, `gfx_ucode` | free names for libultra and registers |
| `extensions_path: tools/splat_ext` | custom segment types (e.g. `ultralib` for archive members) |
| `o_as_suffix`, `ld_dependencies` | `.o` naming and `.d` files for make |
| `cache_path` per version | fast re-splits |

Start with coarse subsegments: one `asm` block for game code, one per obvious library run,
`bin` for data you have not cut. Refine them in the TU phase; never hand-maintain offsets that a
tool can generate (`tools/tu_split.py`, `tools/sect_split.py` write the config lines).

Keep splat's logs (`research/splat/<ver>.log`) so later warnings can be diffed.

## 3. First build

- `make split VERSION=<ver> && make VERSION=<ver>` for each version, then `make all-versions`.
  `tools/verify_rom.py` prints the first differing ranges when the ROM is not identical.
- Hardware registers and libultra fixed addresses come from a shared linker fragment
  (`config/n64_fixed_syms.ld`), generated once from [spimdisasm](https://github.com/Decompollaborate/spimdisasm)'s tables.
- Typical first failures: a segment boundary off by a few bytes (data that splat read as code),
  jump tables splat could not see, `.bss` size, the header/IPL3/entry pieces, 64-bit `ld/sd` in
  hand-written asm (assemble with `.set gp=64`).
- Commit the asm-only build. From here every commit keeps `make all-versions` green.

## 4. Cross-version setup

Do this right after the first build, before naming anything (`atlas-naming.md`):

- `tools/version_map.py <ver>` pairs functions between the reference and each version
  (relocations masked; identical-and-unique anchors in increasing order, then ordered similarity
  between anchors; classes `same`/`imm`/`changed`/`moved`/only-in). `--apply` writes one atlas
  row per function with every version's address. `tools/data_map.py` does the same for data labels
  after functions are mapped.
- Write `docs/versions.md` (how the builds relate: which code, data, assets differ) and start
  `docs/version_diffs.md` (one line per function that differs).
