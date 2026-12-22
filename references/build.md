# Build and toolchain

The build has one job: turn the tree into every version's ROM, byte-identical, and say so. Keep
it a plain Makefile driven by `VERSION`, with Python tools for anything clever.

## Makefile shape

```make
VERSION ?= us
VERSIONS := us proto1 proto2 pal
BASEROM_us := baserom.z64 ...                  # per-version ROM file
VERSION_DEFINE_us := VERSION_US ...            # the one -D per version
BUILD_DIR := build/$(VERSION)   ASM_DIR := asm/$(VERSION)   CONFIG := config/$(VERSION)

split:                                          # names come from the atlas, every time
	python3 tools/atlas/atlas.py gen
	rm -rf $(ASM_DIR) assets/$(VERSION) $(LD_SCRIPT)
	splat split $(CONFIG)/splat.$(VERSION).yaml

# C: cpp -> compiler -> assembler (one pipeline, also used by compare/permuter/src_check)
$(BUILD_DIR)/%.o: %.c $$(wildcard $(ASM_DIR)/nonmatchings/$$*/*.s)
	$(CPP) $(CPPFLAGS) -MMD -MP -MT $@ -MF $(@:.o=.d) -o $(@:.o=.i) $<
	$(CC1) $(CFLAGS) $(@:.o=.i) -o $(@:.o=.cc.s)
	$(ASN64) $(AS) $(@:.o=.cc.s) $(C_ASFLAGS) -o $@
$(BUILD_DIR)/src/%.o: CFLAGS += -fno-builtin            # per-directory flags, each with its evidence
$(BUILD_DIR)/lib/gcc/src/%.o: CFLAGS += -fno-inline

$(ELF): $(O_FILES) $(LD_SCRIPT)                 # O_FILES = every .o the linker script names
	$(LD) -T $(LD_SCRIPT) -T config/n64_fixed_syms.ld -T undefined_*_auto.txt -Map $(MAP) -o $@
$(ROM): $(ELF) ; $(OBJCOPY) -O binary $< $@
verify: $(ROM) ; python3 tools/verify_rom.py $(ROM) $(BASEROM)   # first differing ranges

all-versions:                                   # the pre-commit gate
	for v in $(VERSIONS); do $(MAKE) split VERSION=$$v; $(MAKE) VERSION=$$v; done
lint:  atlas.py lint; gen_c.py --check; sect_split.py --check; <generated-header checks>
progress: python3 tools/progress.py $(VERSION)
```

Points that mattered:

- `MAKEFLAGS += --no-builtin-rules` (splat's `.d` files otherwise trigger `%: %.o`).
- Objects depend on the `INCLUDE_ASM`'d `.s` files, so a re-split rebuilds the right C.
- `-DVERSION_<X>` from the Makefile is the only version switch in C and headers.
- Binary pieces: `objcopy -I binary -O elf32-tradbigmips -B mips`.
- `print-cpp` target: tools ask the Makefile for the preprocessor command instead of copying it.
- Setup scripts (`tools/setup/`) install toolchains, library source and archives into gitignored
  folders; `make setup` runs them (next section).

## First-time setup

A fresh clone needs two commands, plus the ROMs in the repo root:

```
make setup [VERSION=...]     # installs what is missing, then splits that version
make -j    [VERSION=...]     # builds and verifies it
```

`make setup` runs `tools/setup/setup.sh $(BASEROM)`, then `make split`. The script goes in this
order, cheapest failure first, and skips every step whose result is there, so it can be run again
at any time:

| Step | Skipped when | Notes |
|---|---|---|
| System tools: MIPS binutils and cpp, wibo, curl, git, a host C compiler | never | names every missing one at once and stops; it does not install them |
| Python packages: `pip install -r tools/requirements.txt` | they import | pinned versions. Where pip refuses (externally managed Python), stop and suggest a virtual environment; do not force it |
| Toolchain: `setup_<tc>.sh` | the last file it installs exists | sha256 of every file |
| Proprietary library source: `setup_<lib>.py` | its main `.c` exists | `libraries.md` |
| Library archives: `setup_ultralib.sh` | the `.a` exists | inits the submodule, whose own setup downloads a compiler |
| ROM of `VERSION` | never | last, so everything else is ready when it is missing; the message says to add it and run setup again |

- **Clear make's environment** in the script (`unset MAKEFLAGS MFLAGS MAKEOVERRIDES MAKELEVEL
  VERSION`): a submodule's makefile would inherit `--no-builtin-rules` and your `VERSION=`.
- **Guard missing source at parse time**, except for the targets that must work without it:

  ```make
  ifeq ($(filter setup clean distclean,$(MAKECMDGOALS))$(wildcard lib/libmus/src/player.c),)
  $(error Missing lib/libmus/src; run 'make setup')
  endif
  ```
- Only `make setup` downloads anything; `make` and `make split` never do.
- Keep each script runnable by itself, with a way to use local copies (an argument or environment
  variables).
- Slow exports the build does not need (assets in standard formats) are their own target.
- **Test it for real**: a fresh clone with nothing linked in, an empty virtual environment, once
  without the ROM and once with it, then compare the built ROM.

## INCLUDE_ASM

One C file serves every version, so the macro picks the version's asm directory:

```c
#define INCLUDE_ASM(FOLDER, NAME) __asm__( \
    ".pushsection .text\n .set noat\n .set noreorder\n .set gp=64\n" \
    " .include \"asm/" VERSION_DIR "/nonmatchings/" FOLDER "/" #NAME ".s\"\n" \
    " .set gp=default\n .set reorder\n .set at\n.popsection\n")
#define INCLUDE_RODATA(FOLDER, NAME)  /* same with .rodata */
```

- `push/popsection`: the compiler does not know the macro changed the section.
- `gp=64`: hand-written asm uses 64-bit `ld/sd`, which gas would otherwise split under o32.
- Empty under `M2CTX` / `PERMUTER`.
- A version-only function is `#if defined(VERSION_X) INCLUDE_ASM(...) #endif` (the stub generator
  writes these). Splat emits the `.s` for every version anyway; progress tools must not count it.

## Generated C skeleton

`tools/gen_c.py` writes every `c` TU as `INCLUDE_ASM`/`INCLUDE_RODATA` stubs in ROM order from the
atlas and the split asm, with `#if` for version-only functions; `--check` (in lint) reports files
that disagree with the atlas. `--typed SYM` turns a `.rodata` stub into a typed C definition
checked against every ROM. Never let splat create C files: they would be per-version.

## Linking: splat's linker script vs spec emulation

| | splat `ld` script | makerom-style spec + generator ([hm64-decomp](https://github.com/harvestwhisperer/hm64-decomp)) |
|---|---|---|
| What defines layout | splat config: every subsegment at a fixed ROM offset | `spec`: segments with `include "x.o"`, `address`/`after`/`align`, run through `cpp` |
| Tool | splat writes `build/<ver>/<name>.ld` on `make split` | [mkldscript](https://github.com/zeldaret/oot/blob/main/tools/mkldscript.c) (C, from the zeldaret OoT/MM tool) turns the preprocessed spec into a GNU ld script |
| Object list | grepped from the linker script | grepped from the spec (`include "...o"`); hm64-decomp links the code segment into one relocatable (`ld -r`) first, in Makefile list order |
| Section order | splat's `section_order` per segment | per object `.text`, `.data`, `.rodata`, `.sdata`, then a NOLOAD `.bss` with `COMMON`, `ALIGN(0x10)` after each object |
| Segment symbols | splat's (`<seg>_ROM_START`, `_VRAM`, ...) | `_<name>SegmentRomStart/RomEnd/Start/End/TextStart/BssStart/...` (`segment_symbols_style: makerom` makes splat use the same names, and `ld_symbol_header_path` writes the `extern`s) |
| Moves when code grows | no: the layout is the original ROM's | yes: addresses follow the content |
| Use | matching from day 1 with no extra tool | the target for shiftable and modded builds |

Recommendation: start with splat's script (it matches immediately and tracks every re-split).
Switch to a spec once most code is C and you want shiftable builds (`shiftability.md`); keep the
splat config for splitting (`--modes` without `ld`). hm64-decomp made the switch in one commit
("Support shiftable builds"): spec + `mkldscript`, segment symbols replacing ROM-offset
`#define`s, per-category asset `.spec` files, and a pinned-common `.bss` script for the matching
build only.

Even with splat's script, use splat's segment symbols in C: cart addresses are
`CART(<seg>_ROM_START)` and sizes `<seg>_ROM_END - <seg>_ROM_START`, one source for every version.

## ROM header, IPL3, entry, checksum

- Header: a hand-written `header.s` (magic `0x80371240`, entry point, libultra revision byte, name,
  game code) or splat's `header` segment. Checksums are filled after linking.
- IPL3: the original bytes as a `bin` (never committed), `objcopy`'d into an object.
- Entry: a committed hand-written stub (clear `.bss` from linker symbols, set `$sp`, jump to boot).
  `mkldscript` can generate it from `BOOT`/`STACK` spec directives.
- Finish: `objcopy -O binary` (hm64-decomp: `--gap-fill=0xFF`), pad to the cart size, recompute CRC1/CRC2
  (hm64-decomp: `tools/build/makemask.py` with the [ipl3checksum](https://github.com/Decompollaborate/ipl3checksum) package, which also detects the CIC).
  A matching build gets the checksums right by construction; a shifted build needs this step.

## Library archives

A library linked from an archive (for example libultra from ultralib's `libgultra.a`) becomes a
custom splat segment type (`tools/splat_ext/ultralib.py`): the config line names the member, the
Makefile extracts `<member>.o` into `build/<ver>/<tu>.o`, and a stamp rule runs one tool for all
objects (it also writes commons and labels no object exports into a small linker fragment).

## Progress reporting

Set it up with the C skeleton (phase 6), before the first decomp pass, so every pass can report
numbers that the build has checked: `tools/progress.py [VERSION...]`, run by
`make progress VERSION=<v>`.

**Measure only a verified build.** The tool runs `make verify` for each version first and stops if
the ROM differs, so a number is never reported for a build that doesn't match.

**Classify every byte of CPU `.text`, per object, from the linker map:**

| class | how it is found |
|---|---|
| matched | a compiled `.c`: the object's `.text` size minus the asm it includes |
| draft | asm included by a `.c` whose C exists under `NON_MATCHING` |
| asm | asm included by a `.c` with no C for that function |
| hand | an object built from a committed hand-written `.s` (boot stub, libsn) |
| library | an object linked from an archive (libultra from ultralib) |
| — | RSP microcode: excluded |

- **Included asm:** read the compiled assembly of each C file (`build/<v>/<tu>.cc.s`, the
  output of cpp + cc1 before assembling) for `.include "asm/<v>/nonmatchings/..."`, and size each
  included file's `.text` words. `INCLUDE_RODATA` files carry no `.text`; skip them.
- **Draft vs asm:** preprocess the file with `-DNON_MATCHING` and the `include_asm.h` guard
  defined, so `INCLUDE_ASM(...)` stays unexpanded and can be grepped. A function included in the
  build that is no longer an `INCLUDE_ASM` under `NON_MATCHING` is a draft.
- **Functions:** count per TU from the atlas (function rows with an address in that version),
  minus the included ones. That handles version-only functions without parsing `#if`s.
- **Areas:** report per TU category from the TU registry (`tus.csv`: game, boot, lib/<library>),
  not from the file path. A library object kept under `src/` would otherwise count as game code.

**Report** per version and per area:
- bytes and functions in each class, both as counts and as shares of the area and of the total.
  Byte shares favour big functions and function shares favour small ones; report both;
- "matched" (C only) and "done" (matched, hand-written asm and libraries built from their
  source). A committed hand-written `.s` (boot stub, exception vectors) is the final source of
  code written in asm, so it counts as done; "done" then leaves out only drafts and asm, and can
  reach 100%;
- per game TU, its state: fully matched, all C with drafts, partly asm, asm only;
- the TUs with the most asm left;
- a closing table across versions.

**Fail loudly** rather than report a wrong number:
- a TU in the map that has no `.c`, `.s` or archive source, or no registry row;
- included asm larger than the object;
- more included functions than the atlas holds.

Cross-check the draft count against the `NON_MATCHING` inventory (`tiers.csv` rows), and keep the
two in step.

**Pitfalls:**
- **The stock `mapfile_parser progress` CLI overstated progress.** It ignored its own `.text`
  filter and counted assets. It also has no notion of drafts, hand-written asm, microcode or
  version-only `INCLUDE_ASM`. Use the library's map parsing (`MapFile.newFromMapFile`,
  `filterBySectionType(".text")`) and classify yourself.
- **Splat writes a `.s` for every function in every version.** Count only what the build
  includes.
- **`.data` and `.rodata` aren't measured.** They are checked by the full build. Say so in the
  report, rather than implying the percentage covers them.
- **Snapshot the numbers when a pass ends** (`docs/roadmap.md`, and the tier counts in
  `docs/nonmatching.md`), so later passes can be compared. Keep the README's status
  qualitative and point it to `make progress`; counts written into prose go stale.
- **Publishing (not tried yet).** Sites such as decomp.dev read objdiff's report format
  (`objdiff-cli report generate`), which needs an `objdiff.json` with target and base objects
  per TU. Add it when the project goes public; keep the local tool as the reference.
