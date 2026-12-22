# Matching

A function matches when the full ROM build, with its C instead of its asm, is byte-identical in
every version. Matching comes after readable C: a decomp pass leaves hard functions under
`NON_MATCHING`, and matching passes work through them later with an inventory, tiers and recipes.

## Tools

| Tool | What it checks | Blind spots |
|---|---|---|
| `tools/compare_func.py [-v ver] [-D NON_MATCHING] file.c func...` | `.text` of the named functions against the ROM's asm, compiled with the build's pipeline (`-t` other toolchains for compiler probes) | **relocated fields are masked**: a wrong global, a wrong field offset on a global, a wrong call target, or the wrong order of stores to two globals all compare equal; also `j` targets inside the function |
| `make VERSION=<v>` / `make all-versions` | everything, including `.rodata`, `.data`, strings, relocations | none; the final check |
| `tools/nm_inventory.py [--json]` | every `NON_MATCHING` function per version: mechanical class, edit distance, one-sided symbol refs and constants | — |
| [decomp-permuter](https://github.com/simonlindholm/decomp-permuter) via `tools/permuter_setup.py file.c func ver` | random source mutations scored with relocations included | `j` targets inside the function; candidates can be unreadable |
| `tools/nm_wrapscan.py file.c func` | tries `do { } while (0)` around each statement or pair (the permuter's most common fix for `$s` swaps) | — |
| `cc1n64 -dl -dg` (GCC RTL dumps) | `.lreg`/`.greg`: each pseudo's references, live length, allocation order | tells why registers differ, not how to fix |
| [asm-differ](https://github.com/simonlindholm/asm-differ), [objdiff](https://github.com/encounter/objdiff) | interactive diffs | — |

## Code: GCC 2.7-era patterns (SN or KMC)

The project's own list lives in `docs/compiler.md` and grows each pass. These held in the reference
project and are worth trying first on any GCC 2.7.2 game:

**Loops and branches**
- Unrotated loops (test at top, `j` back) are `while (TRUE) { ...; if (c) break; }` or `goto`;
  only `bgtzl`-style bottom-tested loops come from plain `for`/`while`.
- `blez` before a loop and `bnez` at its end: `if (n > 0) do { ... } while (--n != 0);`.
- `x >= a && x < b` gets folded into one unsigned test the ROM never has: write
  `(x >= a ? x < b : FALSE)` or nested `if`s. `x == -1 || x == -2` *does* compile to an unsigned
  range test.
- Float ranges: `!(t < lo) && t < hi` (`t >= lo` gives `c.le`).
- Compare trees: a `switch` with case lists/ranges (`case 1 ... 4:`) or an `if` chain; try both.
  Empty `case` labels that go to the epilogue keep a jump table's size and start.
  gcc does not rebalance a two-node case list; explicit gotos may be needed.
- Code repeated in every branch is merged by the compiler only when the ROM merged it: write it
  per branch when the ROM repeats it. An argument that differs per branch around one call is two
  calls in the source.
- `ABS(x)` (`x >= 0 ? x : -x`) is the `bgez; move; subu` abs; `if (x < 0) x = -x` is a branch.
- A clamp is `x < 0 ? 0 : (x > 255 ? 255 : x)`.

**Registers and scheduling**
- Declaration order of locals and order of independent statements decide `$s` allocation and
  delay-slot filling. Struct-init stores follow source order (the reference project's "Create store-order
  recipe": int stores in source order, position stores after the first constant).
- Operand order matters: `limit > f()` vs `f() < limit`.
- `do { ... } while (0)` around a statement often fixes an `$s` swap.
- A parameter copied into a local can fix prologue order; a local declared in an inner block gets
  another stack slot.
- An unused `s32 unused[2]` (or a `Vec3f`, `char[32]`) reproduces stack frame gaps.
- A non-void function that falls off its end keeps `$v0` live at exit.

**Globals and types**
- A global kept in `$sN` across a call, or a float argument loaded with `lw`, means the global is
  an array element or struct member; a global accessed as `X[0]` schedules differently from a
  scalar.
- Struct pointer parameters let gcc assume no aliasing with scalar globals (moves stores).
- `const char *` parameters let the compiler reuse loads; the original may have used `char *`.
- Callers that never zero-extend a returned `u16` mean the function returned `int` (or had no
  prototype visible).
- `slt` with the limit in a register means the limit was a variable.

**Expressions and constants**
- One constant expression (`x * 3.1415927f / 32768.0f / 2.0f`) differs from the same steps in
  separate statements; `t = a - b; t = a / t;` differs from `a / (a - b)`.
- float → double → float conversions in the ROM mean a `double` literal (`32768.0`) in the source.
- `a = b = c;` stores `b` first; `return x++;` keeps the new value.
- A constant divisor gives a reciprocal multiply; a variable one gives `div`.
- `__builtin_memcpy(dst, "literal", n)` with builtins off: the original named the builtin.

## Data

- `.data` in C: once a TU's data is decoded, write it as typed C definitions in object order and
  switch the config line from `data` to `.data`. Pointers become symbol references (needed for
  shiftability). Tools decode values from every version's ROM and render pointers as atlas
  names (`tools/typed_rodata.py`, used by `gen_c.py --typed`).
- Initialised data's order inside an object follows definition order in the file.
- Padding between objects is not part of any TU (zero-filled by the linker); padding inside an
  object (alignment) comes from the types.

## `.rodata`: strings and float literals

- **Strings**: a string literal used by a function lands in that TU's `.rodata` in order of first
  use (with `migrate_rodata_to_functions`, it travels with the function's asm until the function
  is C). Identical literals within a file are pooled once. Unreferenced strings exist (debug prints
  compiled away): they need an `INCLUDE_RODATA` stub or a dead-code construct that keeps them
  (a local `debug = 0` guard kept one game's in-loop prints).
- **Floats**: the assembler or compiler pools float constants into the TU's `.rodata` (asn64:
  every `li.s` whose low half is non-zero, and some that are zero; GNU as: `lui/mtc1` for
  "round" values). Their order is the order of first use; a constant that appears in the ROM's
  pool but not in yours points at an expression written differently.
- **Literals still referenced by asm**: when one function using a literal matches but another
  is still `INCLUDE_ASM`, the asm needs the literal's label. Define the label in the linker script
  at its ROM address (generated from the atlas, like address constants) and let the C emit the
  literal anonymously; the full build proves they coincide.
- **Junk after the last literal**: the assembler may fill a TU's tail alignment with garbage
  (SN's does). A pad piece can't hold it when it starts mid-word (pieces are 4-aligned by
  `subalign`), so the TU emits those bytes itself after the literal (a `RODATA_JUNK` macro:
  `.pushsection .rodata; .byte ...`, per version), and only the word-aligned linker junk after
  the object is a pad piece. Splat won't help here: it folds a label that starts mid-word into
  the previous label's file.
- **One-byte constants** read with `lbu` sit unaligned right after a string: `const u8 x = 0x80;`
  at file scope, defined after the functions that read it (an initializer in view lets gcc fold
  the read). A file-scope `static` is emitted at the end of the file, out of order.
- **Doubles** are 8-aligned, so they create pads that are not object boundaries.
- **Jump tables** are `.rodata` too, 8-aligned in some compilers.
- **Identical local array initializers** are pooled once per file: if a function is C but its
  partner is still `INCLUDE_ASM`, `.rodata` grows by the duplicate. Such functions match only
  together.
- A function whose `.text` matches but whose `.rodata` is shared with an asm neighbour stays
  `NON_MATCHING` until both are C (tier `T0`).

## NON_MATCHING policy

```c
#ifdef NON_MATCHING
/* <one line: what still differs, e.g. "$s0/$s1 swapped for fwd and timer"> */
void Enemy_Fight(Object *obj) { ... }
#else
INCLUDE_ASM("src/game/actors/enemy", Enemy_Fight);
#endif
```

- The ROM build uses the asm, so the build stays green. The C must still compile in every
  version.
- Every such function has a row in `research/nonmatching/tiers.csv`:
  `file,func,tier,equivalence,fix,tags,summary`. Add the row when a function goes under
  `NON_MATCHING`; drop it when it matches. `nm_inventory.py` reports rows that are missing or
  stale.

| tier | meaning |
|---|---|
| `T0` | `.text` matches; shared `.rodata` keeps it under `NON_MATCHING` |
| `A` | equivalent; only register assignment and/or instruction order differ |
| `B` | equivalent; a few local spots (extra move, reload, inverted branch, delay slot) |
| `C` | equivalent or likely; widespread or structural (block layout, loops, cross-jumping, switch lowering) |
| `D` | suspect: a possible behaviour difference not yet settled |
| `E` | behaviour differs (confirmed): a bug in our C |

Tags (most common first): `cascade`, `frame`, `cross-jump`, `reg-s-perm`, `block-order`,
`reg-extra-sreg`, `reg-temp`, `const-materialize`, `sched-other`, `addr-calc`.

## Running a matching pass

1. **Inventory** (`nm_inventory.py --json`): class every function, then have review workers tier
   it, check equivalence and write per-function evidence (`research/nonmatching/reviews/*.json`).
   The reference project's first review covered 167 functions and found 8 real behaviour differences (wrong render
   mode constant, implicit `fabsf`, `f32` vs `s32` arrays, a dropped argument, a signedness
   test, a missing return path). **Fix D/E first**: they matter for shiftable builds and for
   anyone reading the C.
2. **Recipes**: group by tag, find a C change that fixes one, try it on the rest (reference project: one
   store-order recipe matched 17 Create functions at once). Write each recipe into
   `docs/nonmatching.md`.
3. **Permuter** for `A`/`B`: `permuter_setup.py`, run with `--best-only --stop-on-zero` under a
   timeout. A score-0 candidate must do what the original C did. Look for the readable form that
   gives the same code first; if none turns up, keep the candidate as it is (`volatile`, dummy
   statements, `*&x`, odd temporaries): a match outweighs readability here, and the humanized
   names, IDs and macros stay. A match through asm (register variables, empty `__asm__`) or a
   `do { } while (0)` that is not a macro or a loop with `break` is a **fake match**: keep it, but
   tag it with a `/* FAKE_MATCH: <trick> */` line above the function, count the tags in the
   progress report, and treat each as open. Odd but plain C (`*&x`, a `volatile` cast, a
   temporary) is not fake. Rebuild fully: both the permuter and `compare_func.py` mask
   intra-function `j` targets.
   **Near misses** (a few instructions or register numbers) that the permuter does not solve:
   read the compiler's pass dumps (gcc 2.x: `-dr -dj -ds -dL -dS -dl -dg` for RTL, jump, cse,
   loop, sched, local and global allocation) and find the pass where the two sides part: an
   operand order fixed at expansion, a scheduler tie broken by source order, a pseudo's
   allocation priority (`refs * log2(refs) / live length`, refs weighted by loop depth). Then
   change the source shape that feeds that decision. In a second project's near-miss round, four
   workers matched 7 of 9 functions this way after 10–15 minute permuter runs had failed, and
   found plain C for a `do { } while (0)` fake match.
4. **Tooling fixes**: some differences are the assembler emulation's (`compiler.md`). Fix the
   emulator, not the C, and re-run the inventory: other functions may match too.
5. Refresh stale `NON_MATCHING` comments when touching a function.
6. Snapshot the tier counts in `docs/nonmatching.md` after each pass.
7. Parallel workers: one worker per set of TUs, each starting with its tier-D rows (in the
   first pass of a second project, 8 workers settled 33 suspect drafts and fixed 9 real bugs before
   matching 48 of 229 functions). The tiers file is shared: tools that drop a row must delete the
   line, not rewrite the file (re-quoting makes every merge conflict), and the coordinator
   rebuilds it from each worker's own rows after the merge. A worker that unparks with its own script
   still rewrites it: after every merge, check the inventory's stale and no-tier report (in the
   second pass there, two merges brought back 16 stale or duplicate rows without a conflict). Workers report shared declarations
   (a field's type, a global as an array element, atlas absorbs); the coordinator applies them
   and re-measures.

Reference project: 167 → 75 `NON_MATCHING` over five matching commits; the remainder is mostly tier C
(cross-jumping and block layout), which stays readable C under `NON_MATCHING`.
