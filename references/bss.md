# .bss: statics, commons, owners

`.bss` has no bytes in the ROM, so it is the section most likely to be left as one anonymous
block. Placing it per object matters for: `static` scope in C, which TU declares a global, the
heap start (`main_BSS_END`), and shiftability.

## Statics vs commons

- `static int x;` → a local symbol in the object's `.bss` (`.lcomm`).
- `int x;` at file scope with no initializer → a **common** (`.comm`, a tentative definition). The
  linker merges every object's common of that name into one symbol and decides where it goes.
- `int x = 0;` → `.bss` (or `.data` with some compilers/flags) as a defined global in that object.
- `-fno-common` turns commons into defined `.bss` globals of the declaring object.

## Where commons land depends on the linker

| Linker | Commons |
|---|---|
| SN psylink (reference project) | in the `.bss` region of the **first object that declares them**, after that object's statics, in the linker's own order, aligned to at most 8 (once overlapping in libultra: `__osProfileListEnd` inside `__osBaseTimer`) |
| the original KMC/GNU-era linker ([hm64-decomp](https://github.com/harvestwhisperer/hm64-decomp)) | one common block after every object's static `.bss`, in an order found there to be "partly alphabetical"; a modern GNU ld will not reproduce it, so the matching build pins each common with an absolute assignment (`config/us/common_bss.ld`, 421 lines) and restores the total size with a padding array (`src/game/bssPadding.c`) |
| IDO `ld` | commons collected after the objects' `.bss`; measure the order on the ROM |

Measure on library objects first: their `.bss` content and order are known from the archive, so
they show the rule for this linker (reference project: every libmus object's `.bss` fit exactly).

## Example layout (SN)

`.bss` is in object order like the other sections: per object its statics, then the commons it
is the first to declare. Object starts are 16-aligned; members larger than 4 bytes are
8-aligned. The first game object carried the bulk of the shared globals. The boot code borrowed a
game `.bss` array as its initial stack (the entry stub's `$sp` points into it).

## Assigning owners

1. Library `.bss` from the library objects (`tools/bss_lib.py`: places and names statics and
   commons from the archive or the compiled source; status `lib`, with size, TU and scope).
   References that cannot tell identical-looking commons apart are resolved from the ROM's
   relocations of the linked objects.
2. Game `.bss`: the same in-order assignment as `.data` (`tools/tu_owner.py`): owners are a
   monotone sequence in object order that agrees with which TUs reference each label.
3. Scope: `global` where certain (used by two TUs, or by a TU other than its owner); otherwise
   leave blank (a static, or a common only its owner uses).
4. Unreferenced labels keep the gap they fill (no row is invented for them beyond a placeholder).
5. Cut `.bss` per TU (`tools/sect_split.py`): one piece per TU, generated (`bss`) until the TU's
   C defines it.

## Matching vs non-matching

- **Matching build with generated pieces**: each TU's `.bss` is a generated piece with labels at
  atlas addresses. Works for any TU, C or not.
- **Matching build with C-owned `.bss`**: once a TU is C, its statics and the commons it owns
  are defined in its `.c`, in the order that reproduces the layout; switch the config line to
  `.bss` (`[start, .bss, <tu>]`). The assembler/compiler must emit the same per-object order
  (reference project: `modern-asn64` turns `.lcomm` then `.comm` into the object's `.bss`, statics first,
  each aligned by its size: 8 above 4 bytes, else 4 or 2). Give every member the alignment its
  size implies even where the ROM does not need it to match: an emitter that leaves small
  commons unaligned still matches, then misaligns them as soon as the layout moves
  (`shiftability.md`, "Layout that matches but is not real"). A common used by several C files is defined (not
  `extern`) only in its owner; everywhere else it is `extern` in a header, or each object would
  define its own copy.
- **Library commons the archive cannot place**: define them at their atlas addresses (reference project:
  per libultra object, plus a linker fragment for atlas labels no object exports).
- **Shiftable build**: every `.bss` symbol must come from C or a linker section so it moves with
  the code; the heap start must be a linker symbol (`main_BSS_END`), never a constant; checks such
  as "CODE TOO BIG" compare linker symbols against fixed hardware buffers (`shiftability.md`).
