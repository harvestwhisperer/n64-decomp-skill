# TU splitting

A TU (translation unit) is one original object file: one `.c` (or `.s`). Clean TU boundaries come
first because everything else hangs off them: file-local `.rodata`, `static` scope, `.bss`
ownership, header ownership, and where a function's C goes.

## Registry

`atlas/tus.csv`: `tu,category,<ver columns>,status,notes`.

- **tu**: the source path without extension, also the splat subsegment name in every config
  (`src/game/core/memory`, `lib/zlib/src/inflate`, `lib/libultra/src/io/pimgr`). Use the original
  file name when known (`__FILE__` strings, library source); otherwise
  `<dir>/tu_<ref .text rom offset>`; a descriptive name only with evidence, renamed through the
  journal (`atlas.py tu-rename`, which moves the source and rewrites configs, docs and
  `INCLUDE_ASM` folders).
- **version columns**: the `.text` ROM range `START-END` per version; blank = absent in that
  version. A data-only object has an empty range at its place in link order (`9EB30-9EB30`).
- **status**: `coarse` (block not split yet), `candidate`, `split` (boundaries confirmed), `lib`.
- A TU linked out of reference order in some version says so in notes (`moved in pal: ...`).
- `atlas.py tus [--fix]` checks the registry against every config; lint runs it.

Folders (`src/game/core`, `gfx`, `world`, `actors`, ...) are for navigation only; say so in the
docs when the original tree was flat.

## Evidence, strongest first

1. **Library objects.** Identified library code gives exact object boundaries
   (`libraries.md`). Do this first; it also fixes neighbours (reference project: `audio/heapcheck` turned
   out to be the tail of `epirawread`; `__udivdi3` belonged to libgcc, not `io/dp`).
2. **Inter-object padding.** Each object's section piece starts aligned (reference project: 16 bytes for
   `.text`, `.rodata` and `.data`). Zero words after a function's final `jr $ra` delay slot up to
   the next 16-byte boundary are a sure boundary. **No pad proves nothing**: a TU can end exactly
   on a boundary (254 functions in the reference project did), so padding finds only a subset of cuts.
   Within one object, alignment can still create small pads (jump tables 8-aligned: a 4-byte
   `.rodata` pad is no boundary, an 8-byte one is). Measure the object alignment on known library
   objects before trusting a pad size.
3. **Cross-version spacing.** If the distance between two functions differs between versions,
   an object boundary lies between them (padding appears or disappears when a TU's size changes
   by a non-multiple of 16). Prototypes and regional versions are worth having for this alone.
4. **`.rodata` order and ownership.** Merged `.rodata` is in object order, and most `.rodata` is
   file-local (reference project: all 1,976 code-referenced game/lib labels used by one TU, except two
   libultra pairs). So the first `.rodata` label each function references orders the TUs: a cut is
   feasible only where the `.rodata` of the functions before it ends before that of the functions
   after it. Steps in the per-version `.rodata` deltas mark object padding too.
5. **`.data` / `.bss` padding.** A lone word followed by zeros to a 16-aligned start in `.data`;
   a gap before a 16-aligned static in `.bss`.
6. **`__FILE__` strings and debug-string families** (a message prefix per character or subsystem, assert texts).
7. **Call locality.** `static`-looking helpers called only from neighbours; clusters of functions
   that call each other and nothing else.
8. **Semantic review.** A final read of each TU to find the cuts that have no padding.

Compiled and hand-written code cannot share an object: a hand-written run inside a C block is
its own TU (`.s`, committed as `hasm`).

## Garbage padding

The reference project's pads were zero-filled in every version. Some linkers (SN's psylink in some games, and
any build whose pads come from uninitialised buffers) fill alignment gaps with leftover bytes.
Then:

- the pad still marks a boundary: it sits after a function's last `jr $ra` slot, ends on the
  alignment boundary, and is not reached by any branch (often it decodes as junk instructions, or
  repeats bytes from elsewhere in the ROM);
- for a matching build the bytes must be reproduced: keep them as an explicit piece between the
  two TUs (a tiny `bin`/`asm` subsegment, or `.word`s at the end of the previous TU's included
  asm), named and noted as linker padding, not code;
- a shiftable build drops them (`shiftability.md`), so keep them in a form the build can omit
  (separate pieces, not mixed into a TU's C).

Check every version: garbage differs per build, and so does where it appears.

## Process and tools

1. `tools/tu_scan.py` collects per-gap evidence for a coarse block in every version (pad, spacing
   delta, `.rodata` feasibility) → `research/tu/<block>_text.tsv`.
2. First cut: apply every sure boundary (padding, `.rodata`-forced) with `tools/tu_split.py
   <block> <spec>` (a spec file listing TUs in order, applied to every config, `tus.csv` and the
   atlas). Reference project: one block → 47 TUs.
3. Semantic review: `tools/tu_evidence.py` writes one sheet per TU (one line per function: cut
   verdict, call graph, `.rodata` feasibility per version, strings). Review workers each take a
   batch of TUs and propose cuts with reasons (`research/tu/review/batch_*.md`); the coordinator
   applies them as a spec (reference project: 12 more cuts, 48 → 60 TUs) and records unproven candidates.
4. Every cut must agree with `.rodata` in every version; `make all-versions` must pass.
5. Leave a TU whole when no section evidence supports a cut, and say so in its research notes
   (the reference project kept three large files whole).

## Cutting `.rodata`, `.data` and `.bss` per TU

Once `.text` is cut, give each section label an owner (`tu` column in the atlas) and generate
per-TU section pieces:

- `.rodata`: owner = the TU that references it (certain when file-local).
- `.data`: object order is the same as `.text` but labels are shared, so owners are inferred:
  a monotone assignment agreeing with references (`tools/tu_owner.py`, basis per label in
  `research/tu/owners.tsv`). Weigh each label by the distinct addresses a TU references in it, so
  owners do not depend on how the atlas splits a struct.
- `.bss`: see `bss.md`.
- Section class order can differ from `.text` order for some objects (libgcc's `.rodata` before
  libultra's, its `.text` after). Do not assume.
- `tools/sect_split.py` writes the per-TU subsegments into every config from the atlas `tu` column
  (a label without one takes the TU of the label before it) and adds `D_<vram>` rows for object
  starts that lie before an object's first referenced label. After changing owners or cuts run
  `tu_owner.py --apply && sect_split.py`, then regenerate the C stubs.
- C TUs: `.rodata` migrates into each function's `INCLUDE_ASM` file; `.rodata` that is shared or
  unreferenced gets an `INCLUDE_RODATA` stub at its place. A TU's `.data`/`.bss` stay generated
  pieces until written in C, then the config line switches to `.data`/`.bss`.
