# Compiler identification

Goal: name the compiler (and its exact build), the flags and the assembler, proven by compiling
probe functions to byte-identical code. Write it up in `docs/compiler.md`: the result in one
line, the evidence table, how to reproduce the probes, then a growing log of matching patterns.

## 1. Read the ROM before probing

Collect counts over game `.text` (scripts over splat's asm), not impressions:

| Sign | Points to |
|---|---|
| `addu rd, rs, $zero` moves (reference project: 9,739, zero `or` moves) | GCC family with an old assembler (KMC, SN) |
| `or rd, rs, $zero` moves | IDO (5.3 / 7.1) or a modern GNU as; settle it with probes |
| branch-likely (`beql`, `bnel`) common | GCC at `-O2`; with IDO it depends on `-mips2` |
| `break 6`/`break 7` division traps after `div` | GCC's `div` macro expansion (both checks) |
| float constants with zero low halves loaded `lui $at; lwc1 %lo` from `.rodata` | SN asn64 pooling `li.s` (GNU as / KMC as emit `lui/mtc1`) |
| `jr $ra` delay slots: `nop` vs the stack restore | older GCC (2.7.2) leaves `nop`; egcs / GCC 2.8.1 fill it with the `addiu $sp` |
| `$gp`-relative accesses | `-G` value (none or a few → `-G0`) |
| `abs.s`/`sqrt.s` inline vs calls to `fabsf`/`sqrtf` | builtins on or `-fno-builtin` |
| libsn (`host_*`), SN debug stubs, `psyq` strings | SN Systems toolchain (cc1n64 + asn64 + psylink) |
| libkmc functions, `.comment` remnants | KMC GCC (Kyoto Microcomputer) |
| `__FILE__` drive paths (`D:/Dev/...`) | Windows-hosted build (SN or KMC); Unix paths → IRIX/IDO |
| per-object `.rodata` order and 16-byte object alignment | linker (SN psylink, GNU ld via spec/makerom) |

## 2. Probe

1. Pick 3 leaf functions with floats and 3 non-leaf functions with calls and locals. Write C for
   them from m2c (`decompilation.md`), cleaned until it compiles.
2. Compile with every candidate and diff with `tools/compare_func.py -t <toolchain>`:

| Candidate | Notes |
|---|---|
| IDO 5.3 / 7.1 (`-O1`/`-O2`/`-g`, `-mips2`, `-32`) | via `ido-static-recomp`; the usual Nintendo / first-party toolchain |
| KMC GCC 2.7.2 + KMC as | common for Japanese and some Western third parties (hm64-decomp) |
| SN cc1n64 2.7.2 builds (`Build 0001`, ...) + asn64 | SN Systems; several builds exist and differ |
| SN cc1n64 2.8.1 + SN ASN64 2.78 | later SN; fills `jr $ra` slots |
| egcs 1.1.1 / GCC 2.8.1 + GNU as | late-era third parties |

3. Record a table: toolchain × probes matched (reference project: SN 2.7.2 Build 0001 + asn64 3/3 and 3/3;
   SN 2.8.1 2/3 and 0/3; KMC 1/3 and 0/3; egcs 0/3 and 0/3). Keep the probe files in
   `research/compiler/` so anyone can re-run them.
4. Flags: try `-O1`/`-O2`/`-O3`/`-g` combinations (reference project: `-O1` fails, `-O2`, `-O3`, `-O2 -g` all
   match the probes; `-O3` differs only by inlining, so watch for small static functions that
   are missing from the ROM). `-G0` from the `$gp` count. Builtins from `fabsf`/`sqrtf` usage
   (reference project: game code `-fno-builtin`, but `sqrtf` mapped to `__builtin_sqrtf` in a header).
5. Libraries can use other flags than the game (libgcc `-fno-inline`; zlib/libmus with builtins).
   Set per-directory overrides in the Makefile, each with a one-line comment giving the evidence.

## 3. The assembler

The compiler's assembler may not read splat's GNU-syntax asm, and mixed C + `INCLUDE_ASM` TUs need
one assembler for both. Options:

- GNU as directly (IDO projects use GNU as for the asm and IDO's own `as1` for C via recomp).
- An emulator in front of GNU as ([modern-asn64](https://github.com/RocketRet/modern-asn64), public
  domain; keep your own extended copy in `tools/modern-asn64/`): it rewrites the compiler output the way asn64 would expand it. Every
  expansion difference you find (reference project: indexed symbol loads built in `$at`, `multu` hazards,
  a hazard `nop` across a label between `c.cond.s` and `bc1*`, one shared `nop` for `mfhi` +
  `mul.s`) gets a fix in the emulator and a paragraph in `docs/compiler.md`. Library code built
  from source (`libraries.md`) is the best test bed: whole objects must match.
- The real assembler for C-only objects, where it is exact (reference project: real asn64 splits `s.d` into
  two `swc1` where the ROM has `sdc1`, so it was not exact).

Section names: check what the compiler emits (cc1n64's `.rdata` must become `.rodata`) and what
your INCLUDE_ASM macro does to the current section (cc1n64 only emits a section directive when its
own idea of the section changes: wrap included asm in `.pushsection`/`.popsection`).

## 4. Running the toolchain

- DOS/Windows compilers run under [wibo](https://github.com/decompals/wibo) (or wine); IRIX IDO under
  [ido-static-recomp](https://github.com/decompals/ido-static-recomp).
- A setup script (`tools/setup/setup_<tc>.sh`) fetches binaries into a gitignored folder
  (`tools/sn/`) and checks each file's sha256. Never commit them. `values.yaml` in
  [decompme/compilers](https://github.com/decompme/compilers) lists a download URL for each
  compiler decomp.me offers, including the SN, KMC and IDO builds above.
- The C pipeline used by the Makefile, `compare_func.py`, the permuter and `src_check.py` must be
  one definition (same flags, same assembler path); drift between them wastes days.

## 5. The pattern log

From the first decomp pass on, every "this C shape gives that asm" finding goes into
`docs/compiler.md` as a one-line pattern with the function that showed it. The reference project's list grew
to ~50 entries (loop rotation via `while (TRUE)` / `goto`, `s32 unused[2]` for an empty frame,
`IN_RANGE` instead of `&&` range tests, store order of struct inits, `ABS` vs `if (x < 0)`, case
labels that keep jump tables, ...). Workers read it before matching; it is the single biggest
speed-up for later passes. Generic GCC-2.7 patterns are in `matching.md`.
