# Humanization

Humanization turns compiling C into C that reads like the original source. It should not change
code: every edit in this phase is checked by compiling before and after, in every version, with
and without `NON_MATCHING`, and requiring identical assembly (`tools/same_code.py [--base REV]
files...`). Edits that do change code (a fixed type, a removed cast) go through the normal
compare/build path instead.

## Headers and owners

- One definition of everything:
  - Type bodies (struct/union/enum/typedef) live only in `include/types/<topic>.h`, grouped by subsystem. Each header includes what it needs.
  - A TU's non-static prototypes and exported globals live only in `<tu>.h`, next to its source, and are included by path from the repo root.
  - Game constants live in `include/ids/*.h`, reached through `common.h`.
  - Vendored libraries keep their own headers; game code includes those.
- `.c` files hold only `static` functions and file-local data: no type bodies and no `extern`
  prototypes. Lint enforces this.
- A global is declared `extern` in its owner's header and nowhere else. Local re-declarations
  drift (the reference project removed about 140 duplicates).
- Every struct with a known size gets `SIZE_ASSERT(Type, 0xNN)` (and `OFFSET_ASSERT` where an
  offset is load-bearing). Unknown fields are `unk_<off>` and gaps are `u8 pad_<off>[n]`, with
  offset comments `/* 0x02C */` on every member, which tools can check.
- An unnamed struct type is `Unk_<vram of a representative user>` until it has a name.

## Constants: names, decimal or hex

- **IDs become named constants** in `include/ids/`: resource IDs, areas or levels, object kinds,
  model and animation slots, songs, sound effects, controller ports.
  - Generate them where a table names them. The reference project generates its resource
    IDs with a tool: about 2,200 `RES(us, pal)` macros named after the object, level or dialog
    table that uses them, `<TYPE>_UNK_<id>` otherwise.
  - Keep hand-given names when the file is regenerated, and check the values in lint.
  - When an ID differs per version, the macro takes every version's value: `RES(us, pal)`
    resolves per version, with a prototype's shifted IDs computed from the us value.
- **Every value of a family gets a macro**, known or not: an unnamed one is
  `<FAMILY>_UNK_<value>` and is renamed when its meaning turns up. Number unknown IDs in
  decimal (`SFX_UNK_28`), unknown flag bits in hex (`ACTOR_UNK_40`). Don't leave
  a family half numbers. Sound effects are a family that is easy to miss: the IDs passed to the
  play functions, and any second space (bank effect numbers vs. effect-table indices).
- **Flags are named single bits.** Give each flags field its family header and split every
  multi-bit constant: `flags |= ACTOR_A | ACTOR_B`, not `flags |= 0x44`; `&= ~(A | B)` to clear.
  Unknown bits are `<FAMILY>_UNK_<bit>`. A combined name is fine only where the code means the
  group. Grep for `flags\w* (\|=|&=|&) 0x` with two or more bits set to find misses.
- **Decimal**: quantities, counts, sizes in elements, volumes, speeds, timers, damage, distances,
  world positions passed as arguments (`3600, 1760`, not `0xE10, 0x6E0`), and binary angles
  (`1024` = 90° on a 4096 circle). The wrapping mask (`& 0xFFF`) stays hex. Agree the angle
  convention with the user up front; decimal reads better to most people.
- **Hex**: flags and masks, colours, display-list words, addresses, offsets and sizes in bytes
  where they line up with struct offsets.
- **`sizeof` and typed arithmetic** where a number is a struct's size:
  `(Camera *)p - 1`, not `(u8 *)p - 0x88`. Grep for the `SIZE_ASSERT` sizes as literals.
- **Indices into per-level tables** (level objects, movers, paths) are named too: a local
  `#define` per level file, `OBJ_UNK_<n>` until known. A second project's first pass left 700 calls
  like `Obj_SetScale(0xD, 0x1000, 0x1000, 0x1000)`. Fixed-point defaults with an obvious meaning
  (1.0 = `0x1000`) get one shared name; other fixed-point values are decimal.
- **Compiler literals are not variables.** A string or float constant in `.rodata` that only
  the compiler put there (`"text\\level00"`, `1.0f`) is a literal in C. Naming it (`sLevelTextName`)
  hides that. Keep its label as a placeholder the linker defines at its address (an atlas flag
  that `gen` turns into a linker-script assignment), so asm still built can reach it while the
  C emits the literal; see `matching.md` for the junk after it. Data the code reads as a value
  (`lbu` of a one-byte constant) is a real `const` variable.
- **Shared magic values get one macro**: a literal that means the same thing in several TUs
  (a second project's `pos.y - 0x2000`, 256 world units above a position, in 20 places; the
  `/ 0x20000` after every 4.12 matrix times position) goes in a shared header with a comment.
  Grep the literal across the tree before naming it. Fixed-point scales are such values too.
- **Fixed addresses** (thread stacks, the overlay load address, scratch buffers at the top of
  RDRAM) become macros in one shared header (`include/ids/memmap.h`): no `(void *)0x803FA000`
  in C. Hand-written `.s` files `.set` the same name with a pointer to the header. Grep for
  `0x80[0-9A-F]{6}` in C and committed asm.
- Library macros from the SDK headers: button masks (`A_BUTTON`), `OS_*`, `G_*`.
- Float constants written as the source likely had them: `3.1415927f`, `1.0f / 60.0f`. Watch
  the matching cost: one expression and the same steps in separate statements compile
  differently (`matching.md`).

## Names before matching

Humanization is also when every placeholder the C touches gets a name: globals, functions,
struct fields (`unk_XX`), types (`Unk_<vram>`). A name from behaviour goes in as `tentative`.
Only dead or never-read code, or a value the code gives no hint about, keeps its placeholder,
with a note. Matching is much easier on named code, and a pass that only rewrites constants
leaves hundreds of `D_` names behind (a second project had 760 after its first humanization pass).

## Shifts vs multiplication

m2c writes every multiplication by a power of two as a shift, and often leaves a multiplication
by a small constant as its shift-and-add sequence (`(x << 2) + x`). GCC compiles `x * 64` and
`x << 6` the same (verified with SN GCC 2.7.2), so the choice is usually free; write what
the value means. GCC also synthesizes `x * 5` from shifts and adds, usually in the same sequence
m2c shows. "Free" held for well over a hundred rewrites in one project, with two exceptions, so check
every one with `same_code.py`:

- inside a pointer sum, `p + i * 0x400` swapped two registers against `p + (i << 10)`;
- a rewrite that regroups constants, `t * (h * 128) / 4096` for `t * (h << 7) / 4096`, let GCC
  reassociate the multiplication.

The rule:

- **Shift** for fixed-point conversions (world units to positions, `>> 12` after a multiply by
  a 12-bit fraction, 16.16 values) and bit packing (`(r << 8) | g`, `1 << n`).
- **Multiply** for a quantity scaled by a count: a rate per frame (`ticks * 64`), elements times
  their size (better an array index), shift-and-add sums.
- **Signed `>>` stays a shift.** `x / 8` on a signed value adds a rounding fix-up for negative
  values and compiles differently; m2c already shows a `/` where the ROM has one. On an unsigned
  value `/ 8` and `>> 3` are the same code, so pick by meaning.

Write the rule into the project's style document before the pass, so workers apply it the same
way.

## Typecasts

- A cast in decompiled C usually means a declaration is wrong. Fix the field, global or
  prototype type, and the cast disappears. Typical fixes:
  - a pointer field typed `s32`;
  - an `s32[3]` declared `f32[3]`;
  - a callback table of the wrong function type.
- Casts that change values (int to float, signedness) need a reason. Look at the ROM's
  `cvt`/`trunc` and its signed or unsigned branches.
- Keep casts the original evidently had, such as calls with fewer arguments than the callee
  takes (seen when `$a3` is never set) or callbacks that return `s32` where most return `void`.
  Note each one as "as in the original".

## Pointer arithmetic vs arrays and structs

- `*(s32 *)((u8 *)obj + 0x40)` becomes a struct field. `*(f32 *)(D_800B0000 + i * 12)` becomes
  `gTable[i].y`.
- The atlas holds one row per array or struct, with its size (`atlas-naming.md`), so splat writes
  `gWallNormal + 0x4` and the C writes `gWallNormal[1]` or `.y`.
- Pointer walks in loops (`p++` over a table) are often the original form. Rewriting them as
  indices can change the code; try both and keep whichever matches.
- A global accessed as `X[0]` and one declared as a scalar compile differently (`matching.md`).
  The declaration follows the data's real shape.

## Struct views (one memory block, many layouts)

Games reuse generic object slots for every type. The reference project's `Object` (0x198 bytes) has 0x74 bytes
of per-type words.

1. Map every word per object type first. Read-only research workers each take a group of types
   and record which creator, update and draw callbacks use which word as what type.
2. Turn the block into a union of views: `ObjectVars vars` with one `<Type>Vars` struct per
   layout. Each view spans the whole block, with Object offsets in comments and pad names.
   - Add shared views for code that handles any object: `actor`, `prop`, `sprite`, `player`.
   - Keep `raw` with the old `unk_XX` names for words nobody understands yet.
3. Key each view by creator, update or draw callback, not by the `type` value, which may not
   select a layout.
4. Rewrite the accesses with the full path, `obj->vars.enemy.weapon`. The reference project ended with 98
   views and no `vars.raw` access left. cc1n64 output stayed byte-identical in every file.
5. Rename fields with the compiler-driven `tools/field_rename.py MAP.tsv` (`Struct old new why`).
   Field names like `unk_74` repeat across structs, so a text replace is unsafe.

## Control flow

- Prefer structured loops: `while (TRUE) { ...; if (c) break; ... }` over `goto`.
  - Keep a `goto` loop only where it is needed to match. GCC 2.7 did not rotate these loops, so
    the ROM shows a test at the top and a `j` back.
  - Note any kept `goto` in a comment that says what the loop does, not why it is a `goto`.
- Use `switch` where the ROM has a jump table or a compare tree of case labels; use `if`/`else if`
  for real chains.
- Use the macros that read like intent and match: `ABS(x)`, and `IN_RANGE(x, lo, hi)`, which is
  `(x >= lo ? x < hi : FALSE)`.
- Code repeated in every branch stays repeated when the ROM has it once per branch. Don't factor
  it out "for readability" if that changes the cross-jumping.
- Dead code the original kept (debug prints behind a local `debug = 0`) stays, with a comment.

## Graphics macros

- Display lists built in code use the GBI macros from the SDK headers: `gSPDisplayList`,
  `gDPSetRenderMode(G_RM_ZB_CLD_SURF, G_RM_ZB_CLD_SURF2)`, `gSPVertex`, `gDPLoadTextureBlock`.
  - Compile with the right microcode define (`-DF3DEX_GBI_2`).
  - Wrong constant names show up as wrong immediates. The reference project found its translucent render mode
    `G_RM_ZB_XLU_SURF` was really `G_RM_ZB_CLD_SURF`.
- Static display lists in `.data` become `Gfx` arrays written with `gs*` macros. Decode them with
  `gfxdis` (`src/gfxdis` in [glankk/n64](https://github.com/glankk/n64), one binary per microcode: `gfxdis.f3dex2`,
  `gfxdis.f3dex`, `gfxdis.f3d`, ...): `gfxdis.f3dex2 -f dl.bin` or `-w <32-bit words>`;
  `-g gDisplayListHead` emits dynamic `gSP*` macros, `-x` turns off fixed-point helper macros,
  `-dc` prints colours in decimal. Paste the macro form, then check that the bytes are identical
  in the build.
- Model data that lives in a resource archive is converted by the asset tools instead
  (`assets.md`).
- Name packed render-state words and combiner modes with the SDK macros where the values match
  exactly. Otherwise use a local macro that takes the fields.

## Comments and layout

- Comments say what a function or field does, concisely: "hit flash fade per frame; -1 =
  spell-stunned". No history ("was tu_3E260"), no version narratives (they go in
  `docs/version_diffs.md`), and no research trail (it goes in `research/`).
- Function order follows ROM order. New static helpers go just before their first caller.
- A `NON_MATCHING` comment says what still differs, in one line, and is kept current.
  Expect stale ones: check them in each inventory.

## Running a humanization pass

1. The coordinator fixes the rule set for the pass (for example, "decimal quantities, IDs from
   `include/ids/`, no file-local ID copies") and creates the families every worker will need
   (sound effects, the shared actor flags, the memory map) with `_UNK_` names before the
   workers start, so they don't each invent them. Workers add `_UNK_` lines and report names.
2. Workers take TU groups and edit. Each runs `same_code.py` on its files before reporting.
3. The coordinator merges, runs `same_code.py` over every touched file against the pre-pass base,
   then `make all-versions`.
4. Audit for misses before closing the pass: multi-bit flag constants, hex arguments that are
   positions or angles, literal struct sizes, `0x80xxxxxx` addresses, literal sound IDs, and
   placeholders still referenced from C. One project's first pass missed all six; they were
   only found by reading the result.
