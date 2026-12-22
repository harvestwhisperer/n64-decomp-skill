---
name: n64-decomp
description: Guidebook for running an N64 decompilation from fresh ROMs to clean, readable, multi-version C that rebuilds byte-identical. Covers the phase order, project skeleton, the symbol/TU atlas, splat setup, compiler identification, build and linking, TU splitting, library identification and vendoring, .bss, semantic research and naming, decompilation passes, humanization, matching, asset extraction, shiftable builds, and how to brief and merge subagents. Use when starting an N64 decomp, planning its next phase, or setting up conventions and subagent work on one.
---

# N64 decomp guidebook

This guidebook describes a way to run a decompilation that took one game from raw ROMs to all game code in C, with over 90% of game functions matching, clean TU boundaries and every library identified. Each phase has a reference file under `references/`. Read the one for the phase you are in before you start it.

Examples marked "reference project" come from that game: four versions (US, PAL and two prototypes) built from one tree, SN Systems GCC 2.7.2, no overlays. "A second project" is a later game run the same way. Numbers and findings from them are evidence, not rules: measure your own ROM.

Public repositories worth reading before reinventing:

| Repo | What to take from it |
|---|---|
| [hm64-decomp](https://github.com/harvestwhisperer/hm64-decomp) | Makerom/spec-style ROM assembly, a shiftable build (`dev` branch), the KMC toolchain, NuSystem, libmus 2.00, and asset rebuilds (`references/build.md`, `references/shiftability.md`). |
| [modern-asn64](https://github.com/RocketRet/modern-asn64) | asn64 emulation in front of GNU as, for SN Systems games. |
| [decompme/compilers](https://github.com/decompme/compilers) | Where to download candidate compilers (`references/compiler.md`). |

If a `LOCAL.md` exists next to this file, read it too: it lists where tools and other decomps are checked out on this machine. It is optional and never committed.

## Priorities, in order

1. **Structure.** Clean TU boundaries, the purpose of every piece of code, and identified assets.
2. **Readable C.** Typed, named, humanized, and compiling in every version.
3. **Byte-matching C.**

Every commit keeps every version building byte-identical to its ROM. Readable C comes before matching in the order of work: humanized C makes the intent and the code style clear, which is the foundation matching starts from. Non-matching C stays under `NON_MATCHING`, and the ROM's asm is built until the C matches. In the matching phase a byte match outweighs readability: try the readable form first, but keep permuter output or a compiler-coaxing form (`*&x`, `volatile`, a dummy statement, an odd temporary) rather than leave the function parked.

## Phases

| # | Phase | Exit criteria | Reference |
|---|---|---|---|
| 0 | Intake | ROMs hashed, versions table written, related projects listed | `setup-split.md` |
| 1 | Split and an asm-only build | `make all-versions` rebuilds every ROM byte-identically from splat output | `setup-split.md`, `build.md` |
| 2 | Compiler identification | Compiler, version, flags and assembler proven by probe functions | `compiler.md` |
| 3 | Library identification | Every library object identified (version, archive member, or source plus patch) | `libraries.md` |
| 4 | Cross-version mapping | Every function and data label is one atlas row, with an address per version | `atlas-naming.md` |
| 5 | TU boundaries | The `.text` cuts are confirmed; `.rodata`, `.data` and `.bss` are cut per TU from label owners | `tu-splitting.md`, `bss.md` |
| 6 | C skeleton | Every compiled TU is a `.c` of `INCLUDE_ASM` stubs; libraries build from source or an archive; `make progress` reports per version | `build.md`, `libraries.md` |
| 7 | Decompilation passes | Every function is C (matching, or `NON_MATCHING` with the asm built), with research notes per TU | `decompilation.md` |
| 8 | Identification | Types, fields, globals and TUs are named from evidence; one owner per declaration | `atlas-naming.md`, `humanization.md` |
| 9 | Humanization | Every placeholder the C touches is named (tentative is fine); IDs, flag bits, sound effects and fixed addresses are macros; constants, casts, views, control flow and graphics macros read like source; assembly unchanged | `humanization.md` |
| 10 | Matching | `NON_MATCHING` is inventoried, tiered and driven down; no behaviour differences remain | `matching.md` |
| 11 | Assets | Every asset family is extracted to its original bytes plus a standard format, with documented formats | `assets.md` |
| 12 | Shiftable builds | The ROM still works when code moves: no hard-coded addresses, and non-matching C is equivalent | `shiftability.md`, `build.md` |

Phases 3–5 feed each other: library objects give hard boundaries, and boundaries give label owners. Phases 7–10 run as repeated passes. Assets (11) can run in parallel from phase 4 on, because format research needs the code that reads each format. Record progress in `docs/roadmap.md` as `[x]`/`[ ]` items. Each pass ends with an "open from that pass" list, and later passes close those items explicitly.

## Project skeleton

```
atlas/            symbols.csv, tus.csv, renames.csv: source of truth for names, addresses, TUs (+ README.md)
config/<ver>/     splat.<ver>.yaml, symbol_addrs.txt (generated from the atlas)
src/              game TUs: <tu>.c (+ <tu>.h with its prototypes and exported globals), or <tu>.s for hand-written asm
lib/<lib>/src/    library TUs; vendored library source keeps its own headers (proprietary source: gitignored, installed by setup)
include/          types/<topic>.h (every struct/union/enum/typedef), ids/*.h (game constants), macros.h,
                  include_asm.h, common.h
boot/             entry stub (hand-written asm)
tools/            atlas CLI, compare/verify, TU/data tools, setup scripts, assets/ extractors
docs/             roadmap, compiler, rom_layout, versions, version_diffs, nonmatching, resources, assets, game_bugs
research/         raw tool output and per-TU notes backing the docs (decomp/<tu>.md, tu/, nonmatching/, splat logs)
asm/ assets/ build/   generated, gitignored
```

Templates: `templates/CLAUDE.md` (project rules, adapt it on day 0), `templates/atlas-README.md`, `templates/tu-notes.md`, `templates/worker-briefs.md`.

## Rules that keep it clean

Put these in the project's `CLAUDE.md` from day 0 (`templates/CLAUDE.md`):

1. **Every version matches after every change** to configs, asm handling, linking or C. `make all-versions` runs before every commit.
2. **One source of truth per kind of fact.**
   - Names and addresses live only in the atlas.
   - Type bodies live only in `include/types/`.
   - Non-static prototypes and exported globals live only in `<tu>.h`.
   - Generated files (`symbol_addrs.txt`, asm, split assets) are never edited by hand.
   - A lint command enforces all of this.
3. **Renames only through the journaling tool** (`atlas.py rename` / `tu-rename`). It rewrites every reference and can replay itself after merges (`reconcile`).
4. **No unfounded names.**
   - Placeholders (`func_<vram>`, `D_<vram>`) stay until there is evidence.
   - A name inferred from behaviour or from a related project gets status `tentative`.
   - Evidence goes in a one-phrase atlas note, and longer research goes in `research/`.
5. **One codebase serves all versions.** Version differences use `#if defined(VERSION_X)` with exactly one version macro per branch. Version-only symbols carry a version tag in their placeholder.
6. **Function order in a C file follows ROM order.** A new static helper goes just before its first caller.
7. **Comments say what the code does.** History and research go in `docs/` and `research/`.
8. **Never commit ROMs, extracted assets, proprietary toolchain binaries or proprietary library source** (libmus, n_audio, SDK headers). `make setup` fetches the toolchains and the source into gitignored folders.

## Orchestration in one paragraph

One coordinating session owns the atlas, struct layouts, configs and merges. Workers (subagents or parallel sessions) each own a set of TUs, or a research question, for one pass. They may add atlas rows, new types and new files. They report renames and changes to existing layouts; they do not make them. After a pass the coordinator does the following, then commits:
1. merges the workers' branches;
2. applies the reported renames through the journal;
3. runs `reconcile && gen && lint && make all-versions`;
4. updates the roadmap with what closed and what is open.

Passes of about six workers worked well. Briefs, ownership rules, review workers and the merge checklist are in `references/orchestration.md`.

## Reference files

| File | Topics |
|---|---|
| `references/setup-split.md` | Intake, ROM header/IPL3/entry, finding segments and overlays, splat options, the first asm-only build |
| `references/compiler.md` | Evidence in the ROM, probe method, candidate toolchains, flags, assembler emulation, pattern log |
| `references/build.md` | Makefile, `make setup` for a fresh clone, `INCLUDE_ASM`, multi-version builds, splat linker script vs makerom/spec emulation, archives, verify, progress reporting |
| `references/tu-splitting.md` | Boundary evidence (padding, including garbage padding), `.rodata`/`.data` ownership, cross-version spacing, review, tooling |
| `references/libraries.md` | libultra (version ID, ultralib), libmus, NuSystem, libkmc, libgcc, libc, zlib, libsn; vendoring source plus patch; proprietary source through a setup script (n64sdkmod) |
| `references/bss.md` | Statics vs commons, per-object layout, owners, linker differences, matching vs non-matching |
| `references/atlas-naming.md` | Atlas schema and CLI, version mapping, naming evidence, library symbols, strings |
| `references/decompilation.md` | Per-TU workflow, m2c, pass planning, recognising algorithms and libraries, research notes |
| `references/humanization.md` | Headers and owners, ID and flag families, decimal vs hex (angles, positions), `sizeof`, fixed addresses, names before matching, shifts vs multiplication, casts, arrays vs pointer arithmetic, struct views, control flow, gfx macros (gfxdis) |
| `references/matching.md` | compare tools, code/data/rodata matching, string and float literals, NON_MATCHING tiers, permuter |
| `references/assets.md` | Extraction and conversion scripts, format docs, rebuilding from converted assets |
| `references/shiftability.md` | Requirements and tests for a build that still works when code and data move |
| `references/orchestration.md` | Coordinator/worker roles, briefs, passes, merges, review workers |
| `references/tools.md` | The project's own tool set (what each tool does, which parts are game-specific), and links to every external tool |

## Lessons that cost the most when learned late

- **Build the asm-only matching ROM for every version first**, and keep it matching. Every later step is checked against it.
- **Generate the splat symbol files from the atlas from day one.** Don't let names live in `symbol_addrs.txt`, C files and docs at the same time.
- **Give auto labels a version prefix in non-reference versions** (`symbol_name_format`). Otherwise a version's auto label collides with an atlas name.
- **Make each array or struct one atlas row with a size.** Splitting arrays into element labels has to be undone later (the reference project deleted 477 such rows).
- **Absence of padding proves nothing about a TU boundary.** A pad proves one; no pad proves nothing.
- **A function compare that masks relocations will pass a wrong global, a wrong field offset or a wrong store order.** The full ROM build is the final check.
- **Vendored libraries are worth reproducing from source with the game's compiler**, plus a minimal patch. They become real C, and the patch documents what the developer changed. If the source is proprietary, commit a setup script instead from the start: removing it later means rewriting the history.
- **Workers that edit the same struct or rename the same symbol cause merge pain.** Workers report those changes; the coordinator applies them.
- **Check humanization edits mechanically:** compile before and after, in every version, with and without `NON_MATCHING`, and require identical assembly (`same_code.py`).
