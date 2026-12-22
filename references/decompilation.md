# Decompilation passes

Goal of the phase: every function in C. It should be readable, typed and compiling in every version. It matches where that is cheap; otherwise it sits under `NON_MATCHING` with the asm built. The reference project got there in seven passes of about six workers each. Readability first, matching second: a worker does not sink an hour into one register swap during a decomp pass.

## Per-TU workflow

1. **Stubs.** `tools/gen_c.py` has already written `<tu>.c` as `INCLUDE_ASM` stubs in ROM order.
2. **Context.** Build a context file from the TU's includes, using the preprocessor command from `make print-cpp` with `-DM2CTX`. That gives m2c the real types and prototypes.
3. **[m2c](https://github.com/matt-kempster/m2c) baseline.** Run `python3 <m2c>/m2c.py -t mips-gcc-c --context ctx.c -f <func> asm/<ver>/nonmatchings/<tu>/<func>.s`. Use `-t mips-ido-c` for IDO. m2c output is a starting point, not C: it misses returns, argument counts and types.
4. **Compile it.** Replace one stub at a time and build. Fix types in the headers, not with casts in the C.
5. **Compare.**
   - `tools/compare_func.py <file.c> <func>` compares against the ROM, with relocations masked.
   - Then run `make VERSION=<each>`. The full build is the final check, because it sees wrong globals and store order.
6. **Match or park it.**
   - Matched: the C replaces the stub.
   - Not matched: put the C under `#ifdef NON_MATCHING` with the `INCLUDE_ASM` in `#else`. Add a row to `research/nonmatching/tiers.csv`, and write a one-line comment saying what differs.
7. **Data.**
   - `.rodata` stubs become typed C (`gen_c.py --typed SYM`).
   - Once the TU defines its `.data`/`.bss` in C, switch the config line (`tu-splitting.md`, `bss.md`).
8. **Declarations.**
   - New types go in `include/types/<topic>.h`, with `SIZE_ASSERT`.
   - Prototypes and exported globals go in `<tu>.h`.
   - New symbols become atlas rows (add-only).
9. **Versions.** Code that differs per version goes in `#if defined(VERSION_X)` blocks. Add a line to `docs/version_diffs.md` for each.
10. **Notes.** Write `research/decomp/<tu>.md` (`templates/tu-notes.md`).

## Planning passes

- **Order: leaves and core first.** Do memory, math, string helpers, the scheduler, the heap, the object pool and audio first. Then subsystems such as resources, save, dialog, controllers, camera and collision. Then actors and players, which use everything else. Types discovered in early passes make later m2c output much better.
- **Give each worker whole TUs**, about 15–60 functions per worker per pass. Group related TUs so one worker sees a subsystem's types.
- **Probe the compiler first.** In the reference project, `memory`, `matrix`, `string` and `vecmath` were done by the coordinator before any parallel pass. They proved the pipeline, showed that game code uses `-fno-builtin`, and seeded the pattern log.
- **Hold an identification pass once all code is C.** It names structs, fields, globals and TUs across the whole game, with workers split by subsystem. Many names only become clear when every caller is readable.
- **Close each pass with a roadmap entry** listing matched and total counts per TU, plus the "open from that pass" list (`orchestration.md`).

## Recognising what a function is

Name what you can prove. A recognised algorithm or library is strong evidence.

| Pattern | Likely |
|---|---|
| `lui 0x41C6; ori 0x4E6D` (1103515245), `+ 12345` | ANSI `rand` LCG; other constants → `guRandom` (libultra) or a game RNG |
| table of 1024/4096 shorts + quadrant logic | `sins`/`coss`, atan tables (`atan2s`); compare with libultra `gu` |
| `sqrt.s`, Newton steps, `0x5F3759DF` | `sqrtf`, inverse square root |
| 4×4 float loops, `guMtxF2L`-style fixed-point packing | matrix utils (`guMtx*`); quaternion slerp/`eulertoquat` |
| first-fit list walk with headers, "OUT OF MEMORY" | allocator (`malloc`/`free` with tags) |
| `osRecvMesg` loops on retrace/PRE-NMI messages, task queues | scheduler (NuSystem `nusched`, SGI `sched.c`) |
| `osContStartQuery`, `osPfs*`, `osMotor*` | controllers, Controller Pak, Rumble Pak |
| bit-reader loops, Huffman tables | decompression (zlib inflate, LZ variants, Yay0/Yaz0, MIO0) |
| display-list words `0xDE`, `0x01`, `0x06`, ... built in loops | model/display-list converters (`humanization.md`, gfx macros) |
| `va_list`, `%`-dispatch, `_Litob` | `sprintf`/`_Printf` |
| byte-swap helpers on archive headers | resource loaders for PC-built (little-endian) data |
| state machines keyed by object type, per-type update/draw callbacks | actor code; the callback tables name the types |

Also:
- Debug strings, format strings and error texts name functions and fields.
- Callers and callees place a function in a subsystem.
- The resource IDs it loads tie it to assets, such as models and dialog files.
- Behaviour that matches a related project gives `tentative` names.

## Research notes per TU

Every worker writes `research/decomp/<tu>.md`. Its sections are a summary (purpose, strings, data owned) and a table of functions in ROM order with:
- what the function does;
- its callers;
- its status (matching, or `NON_MATCHING` and why);
- a proposed name with its evidence.

The coordinator applies proposed names in bulk (`atlas.py rename --map`). The notes stay as the evidence behind each name, so later passes can revisit `tentative` names.

## Pitfalls seen

- Implicit declarations compile silently and change behaviour. A missing `#include "vecmath.h"` made `fabsf` take and return the wrong registers. Compile with `-Wimplicit -Wreturn-type` now and then.
- Function-pointer casts that drop arguments hide real bugs. A 3-argument cast of a 4-argument function left `$a3` holding garbage. Keep such casts only where the ROM calls the function that way, and note them.
- A comparison like `> 0` on an unsigned field becomes `!= 0` without a warning. Check the field types when a branch looks inverted.
- Ints declared as floats (or the reverse) show up as `cvt`/`trunc` around loads. Fix the declaration.
- Duplicate local `extern` declarations of the same global across files drift apart. The reference project removed about 140 of them in the identification pass. Declare each global once, in its owner's header, from the start.
