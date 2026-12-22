# Asset extraction and conversion

Assets are as much a part of the decomp as code. Identifying them (what each ROM region and archive entry is, and which code reads it) belongs to the structure phase. Extracting and converting them makes the project useful. Rebuilding the ROM from converted assets is what makes it moddable.

## Principles

- **Original bytes plus a standard format.** Write each asset's original bytes (`.bin`, inflated if it was compressed). Next to it, write a converted file where a standard format exists: PNG, WAV/AIFC, MIDI, SoundFont, glTF, JSON, text.
- **Never commit the output.**
  - Write it to a gitignored folder such as `assets/extract/<ver>/`, separate from splat's `asset_path`, which `make split` empties.
  - Regenerate it with one command: `tools/assets/extract.py [-v ver|all] [kind ...|all]`.
- **No version offsets in the tools.**
  - ROM ranges come from the splat configs' top-level segments.
  - Table addresses come from the atlas.
  - A few code tables are read from the C in `src/`.
  - A new version then needs no tool changes.
- **Converters replay the game's own interpreters.** In the reference project, the model converter replays the model command stream the way the game's own function builds its display lists. The animation decoder follows the game's animation player. The dialog extractor follows the dialog update function. The song converter interprets libmus commands as the 3.14 `player.c` does. Cite the C function in the tool's docstring.
- **Names come from code tables:**
  - the level table, object tables, picture and face tables;
  - the `.data` tables that pair images with TLUTs;
  - the dimensions the draw calls use for headerless images.
- **Cross-version IDs:**
  - Align the archives by content (difflib over entry hashes), so the reference version's names carry over.
  - Record per-version differences such as inserted, removed or replaced entries.
- **Fail loudly.** Exit with status 1 if any asset could not be converted, and list each one.
- **Document every format** in `docs/resources.md`, with the evidence (which code reads it, with field meanings from that code). Document the outputs in `docs/assets.md`: per kind, the folder, naming, the index files and the gaps.

## Process

1. **Locate the regions.** Code builds cart addresses (`lui 0xB0xx`), DMA calls take ROM offsets, and `.data` tables list ranges. Give each region a top-level splat segment, `bin` at first.
2. **Index the archives.** Read the header format from the loader function. Write per-entry offset, size, hash and leading bytes (`tools/rsc.py index` → `research/assets/<ver>_rsc_index.tsv`).
3. **Type every entry** (`tools/rsc.py types`). Use magic numbers, header fields and the loader that each resource ID reaches (`RES()` constants in the C).
4. **Write per-family extractors** in one package (`tools/assets/`), with one module per family and a shared `romdata.py` for ROM, segment and atlas access.
5. **Use proven libraries.** These are fine to depend on:
   - [n64img](https://github.com/decompals/n64img) for N64 texture formats (CI4/CI8 with TLUT, I4/I8, IA, RGBA16/32);
   - [pypng](https://gitlab.com/drj11/pypng);
   - a VADPCM decoder, such as the one in [hm64-decomp](https://github.com/harvestwhisperer/hm64-decomp)'s `tools/libhm64/audio/wavetable`.
6. **Handle missing metadata explicitly.** Examples: an image with no header, or a VADPCM stream with no codebook. Derive the missing piece from code where possible (draw call sizes give image dimensions). If you have to estimate, say so in the docs and in the file name or notes. The reference project estimated a lost VADPCM codebook from the data with `vadpcm_estimate.py`: the encoder picks each frame's predictor by minimum error, so the right codebook maximises agreement with the frame headers.

## Running it with parallel workers

From a second project, which converted every asset family in one pass:


- Build the shared base first, alone: ROM and segment access, the file table, the decompressor
  (checked by its CRCs over every packed file) and a driver that **discovers kind modules by
  itself** (each defines `KIND`, `ORDER`, `DOC`, `extract(ver, out)`), so workers add files and
  never edit a shared one. Workers write notes to `research/assets/<family>.md`; the coordinator
  assembles `docs/resources.md` and `docs/assets.md` afterwards.
- Assign files, not just families: a file that belongs to two families (there, a
  character-model container that held level collision) was converted twice. List the
  borderline files in each brief.
- Merge the texture decoder as soon as it lands and tell the model and level workers: there,
  both textured their glTF in the same pass instead of a second one.
- Five workers (images, audio, text and fonts, models and animations, levels) converted every
  family of the game in one pass of about half an hour.

## Common N64 asset families

| Family | Typical form | Converted to |
|---|---|---|
| textures and images | raw CI4/CI8 + TLUT, I4/I8, IA8/16, RGBA16/32; often in banks | PNG (indexed with `tRNS` for CI) |
| models | display lists + vertices, or a custom command stream | glTF 2.0 (`.glb`) with textures, nodes, skin |
| animations | keyframes, bit-packed streams | JSON, plus glTF animations on their model |
| levels | object placement chunks | JSON grouped the way the loader builds objects |
| text and dialog | custom encodings, font glyph tables, bytecode | UTF-8 text / readable scripts |
| audio samples | libmus/libaudio banks (`N64 PtrTablesV2` + `N64 WaveTables`, `.ctl`/`.tbl`), VADPCM | AIFC (original ADPCM + codebook + loop), WAV with `smpl` loop |
| music | libmus songs, `.seq`/compact MIDI | MIDI (format 1) and a SoundFont of the bank |
| sound effects | libmus fx banks, game tables | raw, plus a documented format |

## Rebuilding from converted assets

[hm64-decomp](https://github.com/harvestwhisperer/hm64-decomp) builds some asset families from the converted form, so edits flow into the ROM:

| Family | Built from |
|---|---|
| sprites | `manifest.json` + `.ci`/`.png` + palettes → an assembler writes the binary tables (prefers the raw `.ci` when both exist) |
| fonts | raw indexed data (PNG for previews only) |
| wavetable | `.inst` + `.aifc` → `repacker.py` writes the pointer and data banks. A round-trip test checks byte identity. SDK trailer bytes are kept for matching and dropped with `--modding` |
| dialogue, cutscenes, sfx tables | text DSLs in `src/bytecode/` → transpilers emit `.s` or `.inc.c`, with symbol references instead of addresses |
| text | re-extracted from the ROM on master; built from `.txt` in the modding mode |
| maps, sequences | raw binaries per asset (still per-asset objects, so the linker places them) |

Recommendations:
- Make a round-trip test (extract → rebuild → byte-identical) the gate for each family you rebuild.
- Keep matching-only quirks, such as trailers, padding and fixed ordering, behind a switch that the shiftable build turns off (`shiftability.md`).
- Per-asset spec fragments (`assets/<family>/<family>.spec`) keep the linker layout next to the assets.
