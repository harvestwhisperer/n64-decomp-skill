# Tool catalogue

The tool set the reference project ended up with, all Python under `tools/`. The tools are not shipped with this guide: treat each row as the specification of a tool to write (or to copy from an earlier project of your own) when its phase comes. Give each one a docstring with its usage.

Tools marked generic read only splat output, the atlas and the configs, so they move between projects with small edits: version list, ROM names, compiler command. The others encode facts about one game or linker, and only their shape carries over.

## Core (write first)

| Tool | Does | Reuse |
|---|---|---|
| `atlas/atlas.py` | Atlas CLI: `gen`, `lint`, `show`, `rename` (journaled, rewrites the tree), `tu-rename`, `reconcile`, `tus` | generic; set `VERSIONS`, kinds, lint rules |
| `verify_rom.py` | Built ROM vs original; prints the first differing ranges | generic |
| `gen_c.py` | Writes every `c` TU as `INCLUDE_ASM`/`INCLUDE_RODATA` stubs in ROM order, with `#if` for version-only functions. `--check` reports drift; `--typed SYM` writes typed `.rodata` | generic |
| `typed_rodata.py` | Decodes a `.rodata` symbol from every ROM into a typed C definition; struct layouts come from the headers' offset comments | generic |
| `compare_func.py` | Compiles a C file with a toolchain and diffs the named functions against the ROM asm, relocations masked. `-t` switches toolchains for compiler probes; `-D NON_MATCHING` | change the toolchain table |
| `same_code.py` | Compiles files from a base commit and from the working tree, in every version, with and without `NON_MATCHING`, and requires identical assembly | generic |
| `progress.py` | Builds and verifies, then classifies each object's `.text` (matched, draft, asm, hand, library) from the map, compiled sources and atlas; reports per `tus.csv` category and version | generic; set the library and microcode rules (`build.md`, Progress reporting) |

## Versions and data

| Tool | Does | Reuse |
|---|---|---|
| `version_map.py` | Pairs functions across versions. It anchors on identical, unique, in-order masked bytes, then pairs by similarity between anchors. Classes: same/imm/changed/moved. `--apply` fills the atlas | generic |
| `data_map.py` | Same mapping for data, `.rodata` and `.bss` labels | generic |
| `string_xref.py` | Lists, per string-bearing data label, the functions that use it | generic |

## TU boundaries and sections

| Tool | Does | Reuse |
|---|---|---|
| `tu_scan.py` | Per-gap evidence for a coarse block across versions: padding, spacing deltas, `.rodata` feasibility | generic |
| `tu_evidence.py` | One review sheet per TU: cut verdicts, call graph, `.rodata` per version, strings | generic |
| `tu_split.py` | Applies a TU spec to every config, `tus.csv` and the atlas | generic |
| `tu_owner.py` | Assigns `.rodata`/`.data`/`.bss` owners by monotone in-order assignment weighted by references; `--apply` writes the atlas `tu`/`scope` | depends on the section order |
| `sect_split.py` | Writes per-TU `.rodata`/`.data`/`.bss` subsegments into every config from the atlas; adds object-start rows | depends on the section order |
| `bss_lib.py` | Places and names library `.bss` (statics and commons) from the library objects | depends on the linker's common rules |

## Libraries and toolchain

| Tool | Does | Reuse |
|---|---|---|
| `ultralib.py` | `check` lays out the libultra archive members against the ROM's relocations; `apply` names atlas rows; `objs` builds the linked objects and commons | per SDK version and linker |
| `splat_ext/ultralib.py` | splat segment type for an archive member | generic |
| `setup/ultra64_to_splat.py` | Converts an `ultra64 identify` JSON into splat lines | generic |
| `src_check.py` | Compiles a library's original source plus a patch with the game pipeline and compares every object | per library |
| `setup/setup.sh` | `make setup`: checks the system tools, then runs the scripts below for whatever is missing (`build.md`, First-time setup) | generic; set the packages and paths |
| `setup/setup_sn.sh`, `setup_ultralib.sh` | Install toolchains and archives into gitignored folders | per toolchain |
| `setup/setup_libmus.py` | Downloads proprietary library source (libmus, n_audio) at a pinned commit or takes a local copy, checks it against the original release, applies the game's edits (`libraries.md`) | generic download and check; the edits are per game |
| `modern-asn64/` | asn64 emulator in front of GNU as ([RocketRet/modern-asn64](https://github.com/RocketRet/modern-asn64), public domain), extended with each expansion difference you find | SN toolchain only |

## Decomp, humanization, matching

| Tool | Does | Reuse |
|---|---|---|
| `field_rename.py` | Renames struct fields; the compiler finds every access, in all versions, with and without `NON_MATCHING` | generic |
| `nm_inventory.py` | Measures every `NON_MATCHING` function per version: class, edit distance, one-sided symbol refs and constants; checks `tiers.csv` | generic |
| `permuter_setup.py` | Sets up a decomp-permuter directory from a `NON_MATCHING` function, using the build's compile path | generic |
| `nm_wrapscan.py` | Tries `do { } while (0)` around each statement or pair of statements | generic |
| `research/nonmatching/probes/` (`sem.py`, `m2c_ours.py`, `ndiff.py`) | Statement-level comparisons for big functions | generic |

## Resources and assets

| Tool | Does | Reuse |
|---|---|---|
| `rsc.py` | Resource archive `index`/`extract`/`diff`/`types`/`ids` (generates `include/ids/rsc.h`) | game-specific template |
| `assets/extract.py` + modules | Every asset family to original bytes plus a standard format | game-specific; `vadpcm.py`, `romdata.py` and the glTF/MIDI/SoundFont writers are reusable |
| `assets/vadpcm_estimate.py` | Estimates a lost VADPCM codebook from the data | generic (libmus/libaudio ADPCM) |

## External tools

None of these are included here; install each one when its phase comes.

### Splitting and building

| Tool | Does | See |
|---|---|---|
| [splat](https://github.com/ethteck/splat) | Splits the ROM; writes asm and the linker script. `pip install splat64[mips]`, pinned in `tools/requirements.txt` | `setup-split.md` |
| [spimdisasm](https://github.com/Decompollaborate/spimdisasm) | The disassembler splat uses; its tables give the hardware register names | `setup-split.md` |
| [mkldscript](https://github.com/zeldaret/oot/blob/main/tools/mkldscript.c) (in zeldaret/oot) | Turns a makerom-style spec into a GNU ld script | `build.md` |
| [ipl3checksum](https://github.com/Decompollaborate/ipl3checksum) | CIC detection and header CRC (Python) | `build.md` |
| [mapfile_parser](https://github.com/Decompollaborate/mapfile_parser) | Reads the linker map; use the library, not its `progress` CLI | `build.md` |

### Compilers

| Tool | Does | See |
|---|---|---|
| [decompme/compilers](https://github.com/decompme/compilers) | Download URLs for the compilers decomp.me offers | `compiler.md` |
| [mips-gcc-2.7.2](https://github.com/decompals/mips-gcc-2.7.2), [mips-binutils-2.6](https://github.com/decompals/mips-binutils-2.6) | Native builds that match KMC GCC | `compiler.md` |
| [modern-asn64](https://github.com/RocketRet/modern-asn64) | asn64 emulation in front of GNU as, for SN Systems games | `compiler.md` |
| [ido-static-recomp](https://github.com/decompals/ido-static-recomp) | Runs IDO natively | `compiler.md` |
| [wibo](https://github.com/decompals/wibo) | Runs Windows compilers on Linux | `compiler.md` |

### Library identification and source

| Tool | Does | See |
|---|---|---|
| [ultralib](https://github.com/decompals/ultralib) | libultra source; builds the archives to link or compare | `libraries.md` |
| [n64sdkmod](https://github.com/ModernN64SDKArchives/n64sdkmod) | libmus 3.14 and n_audio source, among other SDK packages. Proprietary: download in setup, never commit | `libraries.md` |
| [ultra64](https://github.com/marijnvdwerf/ultra64) | Identifies libultra objects and version. Building it needs your own copy of the libultra archives | `libraries.md` |
| [n64sym](https://github.com/shygoo/n64sym) | Matches library signatures | `libraries.md` |
| [coddog](https://github.com/ethteck/coddog) | Finds similar functions within and across projects | `libraries.md` |

### Decompiling and matching

| Tool | Does | See |
|---|---|---|
| [m2c](https://github.com/matt-kempster/m2c) | Asm to a first C draft | `decompilation.md` |
| [asm-differ](https://github.com/simonlindholm/asm-differ) | Asm diff in the terminal | `matching.md` |
| [objdiff](https://github.com/encounter/objdiff) | Object diff GUI and progress reports | `matching.md` |
| [decomp-permuter](https://github.com/simonlindholm/decomp-permuter) | Searches C variations for a match | `matching.md` |
| [gfxdis](https://github.com/glankk/n64/tree/master/src/gfxdis) (in glankk/n64) | Display lists to `gs*` macros | `humanization.md` |

### Assets and testing

| Tool | Does | See |
|---|---|---|
| [n64img](https://github.com/decompals/n64img) | N64 texture formats (Python) | `assets.md` |
| [pypng](https://gitlab.com/drj11/pypng) | PNG reading and writing (Python) | `assets.md` |
| [ares](https://github.com/ares-emulator/ares), [Project64](https://github.com/project64/project64) | Accurate emulators for shift tests | `shiftability.md` |
| [mupen64plus](https://github.com/mupen64plus/mupen64plus-core) | Fast scripted smoke tests | `shiftability.md` |

## When a new project starts

1. Write the core tools, or copy the generic ones from an earlier project.
2. Keep the version list and ROM names in one shared module that every tool imports. Repeating them per tool makes adding a version painful.
3. Write `atlas/README.md` from `templates/atlas-README.md`.
4. Write `tu_owner`/`sect_split`/`bss_lib` only after the section and common rules for this linker are measured (`bss.md`, `tu-splitting.md`).
