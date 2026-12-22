# Shiftable builds

A shiftable build still runs when code and data move: functions grow, objects are added, assets
change size. It is what makes a decomp useful for mods, ports and bug fixes. This page draws
on [hm64-decomp](https://github.com/harvestwhisperer/hm64-decomp) and on the
reference project, whose shiftable branch, with dead code removed, found the pitfalls in "Layout
that matches but is not real" below.

## Requirements

1. **Every address is a symbol.**
   - Pointers in `.data`/`.rodata` must be relocations to named symbols, not raw `0x80xxxxxx`
     words. Splat symbolizes what it recognises; scan the generated data for remaining words in
     the code/data vram range and for `jtbl`s, and fix the atlas (sizes, missing labels) until none
     are left.
   - ROM offsets come from segment symbols: `CART(<seg>_ROM_START)` /
     `_<name>SegmentRomStart`. hm64-decomp deleted every `SEQUENCE_n_ROM_START`-style `#define` and
     replaced it with linker symbols; DMA calls take `&_xSegmentRomStart`.
   - `.bss` bounds, the heap start and the boot stack are linker symbols (`main_BSS_END`,
     `_codeSegmentBssStart`), never constants.
   - Atlas `const` rows (`addr_<vram>`: addresses code builds with `%hi/%lo` but uses as numbers)
     are suspects: each one is either a real fixed address (hardware, a fixed buffer) or a
     symbol in disguise.
   - Data in custom formats that embeds ROM or RAM addresses (scripts, bytecode, tables) must be
     generated with symbol references too (hm64-decomp's cutscene transpiler emits `.word
     _springSegmentRomStart` and PC-relative branches).
2. **Non-matching C is functionally equivalent.** Every function built from C must behave like
   the ROM. In matching-build terms: tiers D and E are empty (`matching.md`), and the
   `NON_MATCHING` C is what gets built. Functions that are still asm are fine if their asm is
   relocatable (splat's output is, once requirement 1 holds).
3. **No layout-only filler.** Matching builds carry things that exist only to reproduce
   addresses: pinned commons (hm64-decomp's `common_bss.ld`), size-padding arrays (`bssPadding.c`
   `u8 z[0xFAC20]`, `paddingData.c`), nop-filled pad functions, garbage linker padding
   (`tu-splitting.md`). The shiftable build drops them, so keep them in separate files or objects
   that a build switch can leave out.
4. **Layout follows content.** The linker script must place sections after one another, not at
   the original offsets: a spec + generator, or a linker script without fixed subsegment
   addresses (`build.md`). Unsized `extern` arrays need sized definitions so the linker can
   allocate them (hm64-decomp: `CoreMapObject coreMapObjects[0x100]` in `map.c`).
5. **Fixed buffers are explicit.** Framebuffers, Z buffer, audio heaps and work buffers at fixed
   high-RAM addresses are fine, but make them segments or named constants in one header, and
   check that code + `.bss` can't grow into them. Reference project: the heap reserves
   `0x801B5000..0x80296000` (six 320×240 buffers), and `mainproc` checks `main_BSS_END` against
   the Z buffer ("CODE TOO BIG"). hm64-decomp has no such check (`--no-check-sections`, no `ASSERT`):
   add a linker `ASSERT` or a build check.
6. **Assets rebuild from their converted form**, or at least from per-asset binaries placed by the
   linker, so an asset can change size (`assets.md`).
7. **The header and checksum are recomputed** after linking (`build.md`).

## Layout that matches but is not real

A matching build only proves that every symbol lands where the ROM has it. Declarations can be
wrong in ways the original layout hides, and the first change that moves things inside an object
exposes them. None of these show up as a relocation problem, so `shift-check`-style tests pass.

1. **Alignment the emitter does not ask for.** The reference project's `modern-asn64` turned `.comm`/`.lcomm`
   into `.bss` with `.align 3` above 4 bytes and nothing below. In the ROM every 4-byte common
   happened to sit on a 4-byte boundary; once dead-code removal deleted a 2-byte placeholder, the
   next `s32` landed on a 2-byte boundary and its `lw` raised an address error at boot (black
   screen). Fix in the emitter: align each common by its size (8 above 4 bytes, else 4 or 2),
   after checking that every common in every version already sits at that alignment (then the
   matching build cannot change). The same applies to anything a script lays out: generated
   data pieces, hand-written `.s` data, linker fragments.
2. **Placeholders that absorb an overrun.** An unreferenced label right after an array or struct
   may be where the code writes past a declaration that is too small (an index past the end, a
   copy of the real size, a message queue created with more slots than its buffer). The original
   layout makes it harmless; removing or moving the placeholder makes the overrun hit live data.
   Size declarations from the code's largest index or copy, and treat a placeholder directly
   after an array, buffer or struct as part of it until proven otherwise. "Unreferenced" from
   relocations is not "unused": dead-code tools must not delete `.bss`/`.data` placeholders
   without that check.
3. **Types narrower than their accesses.** A variable declared `s32`, `u8[]` or `u16[]` but read
   with `ld`/`sd`, `ldc1`/`sdc1`, or handed to the RSP/RDP as a `Mtx`, `Gfx`, `Vtx` or texture
   needs 8-byte alignment that its declared type does not give it. It matches because the ROM
   address is aligned. Declare the real type (`u64`, `Mtx`, `Gfx`, a struct with a `u64` member)
   or an explicit alignment.
4. **DMA and cache-line buffers.** PI and RSP DMA need 8-byte-aligned RAM addresses (the RSP
   ignores the low bits and reads the wrong bytes). A buffer invalidated with `osInvalDCache`
   needs 16-byte (cache-line) alignment and size, or the invalidate drops a neighbour's dirty
   writes; the symptom is intermittent and only on hardware or a cache-accurate emulator.
5. **Memory reached only by position.** A thread stack passed as the address of the variable
   after it (reference project: `osCreateThread(..., sAudioCmdRing, ...)`, the stack being the
   unreferenced 0x800 bytes below), a boot stack pointed into another array (`entry.s` `$sp` =
   `gModelSlotBoundsMax + 0xFC0`), a buffer whose end is the next label. Name these and keep
   them as real declarations (`sAudioStack[512]`, `FIELD_SYMBOL`), so nothing removes them and
   they move together.

## Example: hm64-decomp's branches

- `master` matches; `dev` is master plus the minimum changes for a shiftable, non-matching build;
  `dev-qol` adds gameplay changes. `dev` drops the pinned-commons script and the padding objects
  from the link, removes empty asset segments, has the asset repackers omit SDK trailer bytes
  (`--modding`), and has no `check` target.
- Branches drift. Prefer **one tree with a build switch** (`SHIFTABLE=1` or `NON_MATCHING=1`) that
  selects the linker script, leaves out filler objects, builds `NON_MATCHING` C, and skips the ROM
  compare. Then every change keeps both builds working, and CI can build both.

## Tests

A minimal set:

1. **Build both**: the matching build verifies byte-identical; the shiftable build links with no
   undefined symbols and no overlaps.
2. **Shift test**: insert padding at the start of the main segment (e.g. a 0x10-byte object
   first in link order, or `. += 0x10` in the script), build, and boot in an emulator to a
   known state (title screen, first level, a save/load). Repeat with padding at a few
   section starts (`.rodata`, `.data`, `.bss`) to catch data pointers and `.bss` assumptions
   separately.
3. **Diff the moved ROM against the matching ROM** after undoing the shift: every differing word
   should be a relocation. A word that differs by the shift amount but has no relocation is a
   hard-coded address.
4. **Scripted play**: emulators with input playback (or a build with a debug hook) run a
   fixed input sequence and compare screenshots or RAM checksums between the matching and
   shifted builds.
5. **Shift inside objects too.** Padding at section starts moves every object by the same amount;
   with objects 16-aligned (`SUBALIGN(16)`) it keeps every alignment and every neighbour, so it
   cannot find the pitfalls above. Also build with a size change inside a TU (insert a 2-byte
   variable early in a busy `.bss`, drop a placeholder) and boot that.
6. **Static alignment check.** After linking, compare each `.comm`/`.lcomm` (from the compiler's
   `.s`) and each symbol a 64-bit load/store or DMA uses with the alignment its size or use
   needs; run it on the matching build first (it must be clean) and keep it in the shift test.
7. **Test in an accurate emulator.** [ares](https://github.com/ares-emulator/ares) (and [Project64](https://github.com/project64/project64)) raise address errors and run the real
   RSP microcode; [mupen64plus](https://github.com/mupen64plus/mupen64plus-core)'s dynamic recompiler and HLE RSP run misaligned accesses and odd
   RSP input fine, so a shifted ROM that works there proves little. Use mupen64plus for fast
   smoke tests (`--testshots`), ares for the verdict.

When a change breaks only the shifted build, bisect by layout: one ROM per commit, then per file of
the bad commit applied alone on the good parent, then per declaration. Several culprits can hide
behind one symptom; a group that breaks on its own proves a culprit, a group whose revert still
breaks does not clear the others.

## Checklist before announcing "shiftable"

- No raw vram words in data outside known fixed buffers; no ROM-offset constants in C.
- Every `NON_MATCHING` function tier A–C (equivalent), none D/E; the shiftable build compiles them.
- Filler objects (padding arrays, pinned commons, garbage pads) left out under the switch.
- Linker script derived from content; segment symbols used everywhere.
- Header CRC recomputed; ROM padded to a valid size.
- Shift test boots and plays the scripted sequence identically, in ares, with a section-start pad
  and with a size change inside an object.
- Commons and DMA/64-bit buffers aligned by the emitter or the declaration, not by the ROM layout
  (static alignment check clean).
- No placeholder removed without proving nothing overruns into it.
