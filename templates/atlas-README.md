<!-- Template from the n64-decomp guidebook, filled in for a game with a us reference version, a pal
     version and two prototypes (proto1, proto2). Adapt the version columns, the TU examples, the header topics and the tool names to the new
     project; keep the rules (single source of truth, journaled renames, add-only workers). -->

# Atlas

The atlas is the **single source of truth** for symbol names and addresses and TU boundaries,
across all versions. Code in `src/`, the splat symbol files, and every session or subagent read
from it; nothing else defines these things. Types and prototypes live in headers with the same
one-definition rule (below): shared types in `include/types/`, a TU's prototypes and exported
globals in `<tu>.h` next to its source.

| File | Holds | Edited by |
|---|---|---|
| `symbols.csv` | every named or mapped function/global, with its address in each version | hand (rows) / `atlas.py rename` (names) |
| `tus.csv` | every translation unit and its ROM `.text` range in each version | hand |
| `renames.csv` | append-only journal of every symbol and TU rename (`date,old,new,reason`) | `atlas.py rename` / `tu-rename` only |

Rows are seeded by `tools/version_map.py --apply` (functions) and `tools/data_map.py --apply`
(data labels); both only add rows and fill blank addresses.

Generated from the atlas (never edit): `config/<ver>/symbol_addrs.txt` (`atlas.py gen`, also run
by `make split`).

## Tool

```
tools/atlas/atlas.py show <name|0xADDR>     look up before naming or declaring anything
tools/atlas/atlas.py gen                    regenerate config/<ver>/symbol_addrs.txt
tools/atlas/atlas.py lint                   must pass before committing
tools/atlas/atlas.py rename OLD NEW "why" [--tentative]
                                            rename + journal + rewrite src/ lib/ boot/ include/ docs/ research/
tools/atlas/atlas.py rename --map FILE      many at once: TSV `old new status why` (status named|tentative|lib)
tools/atlas/atlas.py tu-rename OLD NEW "why"  rename a TU id (journaled too); or tu-rename --map FILE (TSV `old new why`)
tools/atlas/atlas.py reconcile              re-apply all journaled renames (fixes stale references after merges)
```

## `symbols.csv`

Columns: `name,kind,us,proto1,proto2,pal,size,tu,scope,status,notes`

- **name** — unique across the whole project. One row per function/global *across versions*.
- **kind** — `func`, `text` (a non-function label in `.text`: the start of an RSP microcode
  `textbin`), `data`, `rodata`, `bss`, or `const`: an address that code builds with
  `%hi/%lo` but uses as a plain number (e.g. a cache-loop bound). `gen` emits it with
  `ignore:true`, so splat never makes a label there. Name: `addr_<vram>`.
- **us / proto1 / proto2 / pal** — vram in hex without `0x`; blank = absent in that version (dropped or added).
- **size** — optional hex (`0x40`); emitted as splat `size:`.
- **tu** — id from `tus.csv`. Functions: the TU whose range holds them. `.rodata`: the TU that
  references it (certain). `.data`: inferred owner (object order + references,
  `tools/tu_owner.py`); blank where unknown (the label then belongs to the TU of the label
  before it). `.bss`: from the library objects (`tools/bss_lib.py`) or the same
  inferred assignment (`tools/tu_owner.py`). This column decides the per-TU `.rodata`/`.data`/`.bss` pieces in the configs
  (`tools/sect_split.py`), which also adds `D_<vram>` rows for object starts that lie before an
  object's first referenced label.
- **scope** — `static` (file-local) or `global`; blank until known. A global in `.bss` is a common
  (tentative definition): it lies in the `.bss` of the first object that declares it. `gen` groups
  `.bss` in `symbol_addrs.txt` by it.
- **status** — `lib` (library, name from SDK/source), `named` (descriptive name backed by direct
  evidence: the function's own message, a file-name string, library source), `tentative` (name from
  behaviour, an SDK pattern or a related project; revisit when better evidence
  appears),
  `auto` (placeholder, mapped but not understood).
- **notes** — one short phrase of evidence or purpose. No prose; longer research goes in `docs/`.

### Placeholder names

- A function/global present in us: `func_<us vram>` / `D_<us vram>`, used for **all** versions
  (the proto1/proto2 columns carry their own addresses).
- Jump tables: `jtbl_<us vram>`.
- Present only in another version: `func_pal_<vram>`, `func_proto2_<vram>`, `D_proto1_<vram>`, `jtbl_pal_<vram>`. The version tag prevents
  collisions with a different us symbol at the same address.
- Never derive a descriptive name from a guess. Prefer the placeholder to a plausible-but-unproven
  name; record partial evidence in `notes`.

## `tus.csv`

Columns: `tu,category,us,proto1,proto2,pal,status,notes`

- **tu** — the TU's source path from the repo root, without extension; it is also the splat
  subsegment name in every config. `src/...` = game code, `lib/<lib>/src/...` = libraries
  (libultra in ultralib's directories: `lib/libultra/src/io/pimgr`). The file is `<tu>.c` for `c`
  subsegments and `<tu>.s` for `hasm` (hand-written asm, committed); generated `asm` TUs have no
  source yet; an `ultralib` TU is the archive member of that name (source in `ultralib/src/`). Use the original file name when known (`__FILE__` strings `MEMORY.c`, `MATRIX.c`,
  `RESOURCE.c` → `src/game/core/memory`, …; zlib → `lib/zlib/src/inflate`); otherwise
  `<dir>/tu_<us .text rom offset, 5 hex digits>` (`src/game/world/game`, `lib/libmus/src/player_fx`); or a descriptive name backed by evidence (strings,
  behaviour, a related project), recorded in the journal and in `notes` ("tentative: ..." when
  weaker than a file-name string). Rename only with `atlas.py tu-rename OLD NEW "why"` (journaled
  in `renames.csv`; moves the source, rewrites configs, docs and `INCLUDE_ASM` folders).
- **us / proto1 / proto2 / pal** — `.text` ROM range `START-END` (hex). Blank = TU absent in that version
  (an asset segment that exists in one version only is not a TU).
  A data-only object (libultra `vitbl`, three `vimodes`, `libm_vals`) has an empty range at its
  place in link order (`9EB30-9EB30`).
  Must agree with the splat configs: `atlas.py tus [--fix]`, also enforced by `atlas.py lint`.
  A TU linked out of us order in another version says so in **notes**, `moved in <ver>: ...`
  (checked by `tus`/`lint`).
- **status** — `coarse` (block not yet split into TUs), `candidate` (boundaries/identity
  unconfirmed), `split` (boundaries confirmed), `lib` (identified library object).

## Headers

- `include/types/<topic>.h` — the only struct/union/enum/typedef definitions, grouped by subsystem
  (`object`, `model`, `anim`, `gfx`, `math`, `camera`, `dialog`, `actor`, `effects`, `audio`, `save`,
  `resource`, `sched`, ...). A new type, named or `Unk_<vram>`,
  goes in the topic header of the subsystem that uses it; each header includes the ones it needs.
- `include/types/vars_<group>.h` — if objects reuse a block of words per type: the views of that
  block (`ObjectVars vars`, in `object.h`): one `<Type>Vars` struct per object layout, each
  spanning the whole block with Object offsets in comments and pad names, plus shared views
  (`actor`, `prop`, `sprite`, `player`) for code that handles any
  object. Access with the full path (`obj->vars.guard.target`); `vars.raw` keeps the old
  `unk_XX` names for a word nobody understands yet.
- `<tu>.h` next to the TU's source (`src/game/gfx/camera.h`, `lib/zlib/src/uncompr.h`) — the only
  prototypes of a TU's non-static functions, and its exported globals. Included by path from
  the repo root: `#include "src/game/gfx/camera.h"`, `#include "types/object.h"`.
- `include/macros.h` — `SIZE_ASSERT`, `OFFSET_ASSERT`, `ARRAY_COUNT`.
- Vendored library source (`lib/zlib/src`, `lib/libmus/src`) keeps its own headers as released;
  game code includes them for that library's types and prototypes (`lib/libmus/src/libmus.h`).

Conventions:

- Unknown fields: `unk_<hex offset>`; unknown gaps: `u8 pad_<hex offset>[n]`.
- Every struct whose size is known gets `SIZE_ASSERT(Type, 0xNN);` right after it.
- Unnamed struct types: `Unk_<us vram of a representative global or function>`.
- Differences between versions: `#if defined(VERSION_PROTO2)` around the differing members, the
  same as in `src/` (see CLAUDE.md). A layout change across versions is still one definition.
- `.c` files may hold `static` functions and file-local data, but no struct/union/enum bodies
  and no `extern` prototypes (`atlas.py lint` enforces this for `src/`).

## Changing the atlas

1. Look first: `atlas.py show`, and grep `include/types` for the type. Extend an existing
   definition instead of creating a parallel one.
2. Renames go through `atlas.py rename` / `tu-rename`, never by hand, so the journal stays
   complete and a wrong name can be renamed again cleanly (`reconcile` follows chains).
3. Struct layout changes are made in the one header that defines the struct; then fix users in
   the same change.
4. Run `atlas.py lint` and `make all-versions` (all versions must still match).
5. A row proven not to be a symbol (e.g. a local branch label in hand-written asm, a padding
   "function") is deleted outright, not renamed; say why in the commit message.

## Parallel sessions and subagents

- Anyone may read the atlas at any time and must use it rather than inventing local definitions.
- Workers (subagents, parallel sessions) may **add** rows and headers for symbols/types nobody
  has defined yet, and append evidence to `notes`.
- **Renames and changes to an existing struct layout** are made by one session at a time (the
  coordinating session, or a worker explicitly given ownership of that type/TU). Workers that
  need such a change report it (old → new, evidence) instead of making it.
- After merging work from several workers: `atlas.py reconcile`, `atlas.py gen`,
  `atlas.py lint`, `make all-versions`. Reconcile rewrites any reference to a journaled old name.
- Conflicting evidence about a name or type is resolved before either version lands; record
  the unresolved question in `notes` and keep the placeholder name meanwhile.
