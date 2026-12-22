# Library identification and vendoring

Libraries are a third or more of most N64 ROMs. Identify them early: they give exact TU
boundaries, free names (status `lib`), the SDK version (which decides headers and types), and
toolchain evidence. Then make them build from something better than disassembly.

Order of preference for building a library:

1. **Link the original archive members**, built from a faithful source reconstruction
   (libultra from `decompals/ultralib`).
2. **Compile the original source plus a minimal patch with the game's own compiler**, when the
   developer compiled the library themselves (reference project: libmus, zlib, libgcc, libsn).
3. Decompile it like game code, naming from the SDK.
4. Keep it as asm with library names (last resort; still named and split per object).

Every library gets status `lib` in the atlas, a `lib/<lib>/README.md` (version, source, patch,
build flags), and an entry in `docs/compiler.md`.

## Tools

| Tool | Use |
|---|---|
| [ultra64](https://github.com/marijnvdwerf/ultra64): `ultra64 identify <rom> --align 4 --min-size 8 -f json` | libultra objects with the SDK versions they agree with; a small script turns its JSON into splat lines (`tools/setup/ultra64_to_splat.py`) |
| [coddog](https://github.com/ethteck/coddog) | compare functions/objects against another decomp or an archive; finds shared code across projects |
| [n64sym](https://github.com/shygoo/n64sym) | signature matching of library functions against `.a` archives |
| a project-specific `src_check.py` | compiles a library's source plus patch with the game pipeline and compares each object |

Treat matches as votes: identical-code objects (empty stubs, tiny getters) match several
candidates; resolve them from call sites, the globals they touch and their neighbours.

## libultra

- **Version**: run `ultra64 identify` and take the majority (reference project: 148/149 objects agree on
  2.0I `libgultra.a`; the outlier was the tail of 2.0I `mtxcatf.o` that the database labelled with a
  later SDK's split). `libgultra` = GCC-built (KMC/SN games), `libultra`/`libultra_rom` = IDO-built.
  `rmon`/`kdebugserver` linked in means a debug-capable archive. Version-specific code
  (`osViModeTable` shape, `__osRunningThread`, PI manager, `init_lpfilter` vs `_init_lpfilter`)
  confirms it.
- **ultralib**: add [decompals/ultralib](https://github.com/decompals/ultralib) as a submodule, build the matching archive
  (`setup_ultralib.sh`, `MODERN_LD=1`), and link the members: a custom splat segment type
  (`tools/splat_ext/ultralib.py`) per object, the Makefile extracts `<name>.o`. Use ultralib's
  headers for SDK types (`ultra64.h`, `BUILD_VERSION`).
- **Layout check** (`tools/ultralib.py check`): lay the objects out in link order and compare
  every referenced symbol with the ROM's relocations. Reference project: 163 objects (158 with code, 5
  data-only) all match. The check also fixed boundaries: a "function" that was the last two
  instructions of the previous object, a zero-filled object (`os/parameters`), data-only objects
  (`libm_vals`, `vitbl`, `vimode*`) as zero-length TUs at their place.
- **Commons**: the game's linker may place library commons its own way (SN: in the first object
  that declares them, own order, 8-aligned at most, once overlapping). Define them at their atlas
  addresses next to each object (`bss.md`).
- **Alternative ([hm64-decomp](https://github.com/harvestwhisperer/hm64-decomp))**: compile ultralib-style source in the tree (`lib/libultra/src/...`,
  `-DBUILD_VERSION=7` with a per-file override to 6 for `aisetnextbuf`, `-O3`; hand-written `.s`
  kept as asm). More files to own, but no archive step and per-object flags are visible. Mixed
  versions inside one ROM happen: confirm per object, not only by majority.
- **Names**: `ultralib.py apply` names every atlas row from the objects (statics, globals,
  commons; status `lib`).
- **Microcode**: RSP text/data pieces are libultra objects too (`rspboot`, `gspF3DEX2_fifo`,
  `aspMain`, ...). Identify them by version strings in their data (`F3DEX fifo 2.06`), the
  `.NoN`/`.Rej` tags, overlay tables, and code references (`gspF3DEX2_fifoTextStart`). Split each
  as `textbin` + `databin`.

## libmus (Music Library, Software Creations / Nintendo)

- Signs: `N64 PtrTablesV2` / `N64 WaveTables` bank magics, a 45-slot command jump table
  (`Fstop`, `Fwave`, ...), `MusInitialize`, `MusStartSong`, `__MusInt*` functions.
- Versions differ a lot: hm64-decomp has libmus 2.00 (older API, no FIFO, KMC `-O0`); the reference
  project had 3.14 minus three dated changes (98.12.15, 99.01.12, 99.01.29 in the source comments).
- The command table and `player_fx` parameter tables pin the version; the source's own dated
  change comments let you reverse changes until all objects match.
- The reference project's developer compiled libmus from source with the game's compiler and flags (`-O2 -G0`,
  `-D_OLD_AUDIO_LIBRARY` for libultra 2.0I's `init_lpfilter`); the shipped 3.14 archive was `-O3`
  and inlines differently. Seven objects: `player`, `player_fx`, `aud_dma`, `aud_sched`,
  `aud_thread`, `aud_samples`, `lib_memory`.
- **Two synthesizers**: built with `SUPPORT_NAUDIO`, libmus drives n_audio (`n_al*` functions,
  the `n_aspMain` microcode) instead of libultra's `al*` one. libmus ships its own build of it
  (`n_gaudio_sc`, 29 objects, `-DN_MICRO`). Its makefile says `-O3`, but a game that compiled it
  itself can match at `-O2`.
- **Source: [n64sdkmod](https://github.com/ModernN64SDKArchives/n64sdkmod)** has libmus and n_audio
  with their original notices. Both are proprietary (Software Creations, Silicon Graphics) and the
  repository states no licence, so download them in setup and never commit them, nor a patch that
  quotes them (**Proprietary source**, below).

| Library | Folder under `packages/` | Files not directly in its `src/` |
|---|---|---|
| libmus | `libmus/usr/src/PR/libsrc/libmus/` | `include/libmus.h`, `include/libmus_data.h`; `player_{api,commands,fifo}.c` are `src/playerinc/*.inc.c` |
| n_audio | `libnaudio/usr/src/PR/libsrc/n_audio_sc/` | `include/n_libaudio_sc.h`, `include/n_libaudio_sn_sc.h`; `n_*_add0N.c` are `src/inc/*.inc.c` |

n64sdkmod's libmus is "3.141": 3.14 with small edits. Undo them before comparing with a 3.14 game
(checked at commit `d27d200`; every other file is 3.14's, line endings aside):

| File | n64sdkmod's change |
|---|---|
| `player.c` | version string; an `_FX_FULL_RELEASE_MODE` block; a closed comment at `env_count`; the envelope phase subtracts `env_attack_speed` after the scaling instead of before; the `playerinc/` includes |
| `aud_samples.c` | `frame_samples_max` only under `SUPPORT_NAUDIO`, which moves the later `.bss` in a build without it |
| `aud_thread.c` | `EXTRA_SAMPLES_N` 20 instead of 15 |
| `n_env.c`, `n_drvrNew.c`, `n_resample.c`, `n_reverb.c` | `<stdio.h>` (and `<math.h>` in `n_env.c`) dropped |
| `n_env.c`, `n_load.c`, `n_resample.c`, `n_reverb.c`, `n_save.c` | the `inc/` includes |

## NuSystem (nusys)

- Signs: `nu*` functions (`nuGfxInit`, `nuContInit`, `nuScCreateScheduler`), `NU_*` constants,
  the scheduler's 3 threads and retrace/PRE-NMI messages.
- NuSystem shipped as source and as prebuilt libraries (`nusys.a`, `nualsgi*.a` for the audio
  manager); games often copied and modified its files. hm64-decomp vendors NuSystem 1.0 source
  (`lib/nusys-1`: `nusys`, the libmus audio manager `nualstl`, even a sample's Controller Pak menu
  `nupakmenu*.c`) built with `-O3`, except `nuboot.o` at `-O0`: per-file flags are normal. Compare structure, not bytes: the
  reference project's scheduler is nusys `nusched.c`'s structure with SGI `sched.c`'s client
  API, compiled by the game, so it is game code with tentative names from both.

## libkmc (KMC's C library)

- KMC GCC projects can link parts of `libkmc.a` (KMC's C library: string, stdlib, math, `rand`)
  and its 64-bit arithmetic helpers. Match objects with n64sym/coddog against the archive from the
  KMC toolchain package; names are status `lib`.
- hm64-decomp links only two: `rand.c` (`-O1`) and the hand-written `mmuldi3.s`, which provides
  `__muldi3`, `__divdi3`, `__moddi3`, `__udivdi3`, `__umoddi3`: in a KMC game, look for those helpers
  in libkmc before assuming libgcc. Its libc routines come from libultra's `libc/`.

## libgcc

- 64-bit arithmetic helpers at the end of `.text`: `__divdi3`, `__udivdi3`, `__moddi3`,
  `__umoddi3`, `__muldi3`, `__ashldi3`, ..., plus `__clz_tab` in `.rodata`.
- Reference project: `__udivdi3`, `__udivmoddi4`, `__clz_tab` from GCC 2.7.2's `libgcc2.c` `L_udivdi3`,
  compiled like the game with `-fno-inline` (the `static inline __udivmoddi4` stays a separate
  function), using the `umul_ppmm` form whose asm string holds `mflo`/`mfhi`.
- The libgcc version must match the compiler's GCC version.

## libc / printf

- `sprintf` may come from libultra (`_Printf`, `_Litob`, `_Ldtob` from `xprintf.o`,
  `xlitob.o`, `xldtob.o`), libkmc, or the game itself (reference project: the game's own `sprintf`
  with `va_arg` from its own `stdarg.h`). Check the objects before naming.
- `memcpy`/`bcopy`/`bzero` usually come from libultra (`bcopy.o`, `bzero.o`, hand-written).

## zlib and other open-source code

- Version from the copyright string (`inflate 1.0.8 Copyright 1995-1998 Mark Adler`).
- Reference project: zlib 1.0.8's inflate side (9 objects) plus ten calls to the game's yield hook
  (`research/zlib/game-vs-1.0.8.patch`) reproduces every object's `.text` word for word and
  the `.rodata`/`.data` sizes. `lib/zlib/src` is the patched source, built as real C with a few
  libc headers in `lib/zlib/include`.
- The patch is the research result: it shows what the developer changed (here, cooperative
  yielding during decompression).

## Developer middleware (libsn and the like)

- SN Systems projects link `libsn` (host I/O for the dev kit: `host_open`, `host_read`, PC file
  server, exception hooks). Two games can carry different builds of it, so expect most functions to
  be identical between games and a few to differ. Keep the hand-written exception layer as a
  committed `.s`.
- Other games from the same developer or toolchain are the source of names here.

## Vendoring workflow

1. Get the exact original source version; record where it came from.
2. Compile each object with the game pipeline (`tools/src_check.py <lib>`) and compare to the
   ROM. Differences are either flags (`-O3` vs `-O2`, inlining, builtins), version changes (reverse
   dated changes), the developer's own edits (keep as a patch), or assembler emulation gaps (fix
   the emulator; library code finds these first).
3. Iterate until every object's `.text` matches word for word and the section sizes agree.
4. Open-source library: commit the patched source in `lib/<lib>/src` and the patch in
   `research/<lib>/`. Proprietary library: commit a setup script instead (next section). Either way
   write `lib/<lib>/README.md`.
5. Take the library's `.rodata`/`.data`/`.bss` from its objects: their layout fixes section
   owners and `.bss` names (`tools/bss_lib.py`).

## Proprietary source: a setup script instead of a copy

Proprietary SDK and middleware source (libmus, n_audio) stays out of the repository from the first
commit: taking it out later means rewriting the history. Check the headers too. SDK headers with
their notice stripped are still SDK headers.

`tools/setup/setup_<lib>.py` installs it into `lib/<lib>/src` (gitignored):

1. **Get the files** from a public archive at a pinned commit, or from a folder given as an
   argument, so the build survives the archive disappearing. One `curl --parallel -K -` fetches
   them all in about a second.
2. **Undo the archive's own changes**, then check every file against the sha256 of the original
   release (line endings normalised). One hash table then covers the download and a local copy.
3. **Apply the game's changes** as small edits in the script: move a function, add `__inline__`,
   revert a dated change. Find the place by a short anchor and do not quote the source. The edits
   replace the patch as the research result, so comment each one.
4. Write nothing until every file has passed.

What the rest of the project needs:

- `.gitignore` the folder without a trailing slash (`/lib/libmus/src`), so a symlink to it in a
  worktree is ignored too. The worktree script links it from the main checkout.
- The Makefile stops with the command to run when the source is missing (`build.md`, First-time
  setup). Otherwise the stub generator or splat may write stubs in its place.
- Tools that compile a base commit (`same_code.py`) need the working tree as a fallback include
  path, because the commit does not have the headers.
- Test it on a fresh clone: no source gives the clear error; after setup every version matches.
