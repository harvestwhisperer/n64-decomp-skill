# Worker brief templates

Fill in the <...>. Keep each brief self-contained: the worker sees nothing else.

## Decomp worker

```
You are decompiling <TU paths> in the <Game> decomp at <repo path>, one of <N> workers in
decomp pass <k>. Read CLAUDE.md, atlas/README.md and docs/compiler.md (matching patterns) first.

Goal: every function in your TUs as readable, typed C that compiles in all versions
(<versions>). Functions that match the ROM replace their INCLUDE_ASM; the others go under
`#ifdef NON_MATCHING` with the INCLUDE_ASM in `#else`, a one-line comment saying what differs,
and a row in research/nonmatching/tiers.csv. Don't spend more than ~<20> minutes matching one
function.

You may edit: <TU .c/.h files>, research/decomp/<tu>.md (create it from the existing ones'
layout), new types in include/types/<topic>.h, new rows in atlas/symbols.csv (add-only).
Do NOT rename existing symbols or change existing struct layouts or shared headers: report them.

Workflow per function: m2c (`python3 <m2c>/m2c.py -t <target> --context <ctx> -f <func>
<asm>`), make it compile, `tools/compare_func.py <file.c> <func>`, then `make VERSION=<v>` for
every version (compare_func masks relocations; only the full build is final).

Names: only with evidence (strings, library source, clear behaviour → status tentative). Record
evidence per function in research/decomp/<tu>.md.

Before reporting: `make lint` and `make all-versions` pass in your worktree.

Report: per TU, matched/total and the NON_MATCHING list; proposed renames as TSV lines
`old new status why`; proposed layout/field changes with evidence; anything outside your scope
that looks wrong; what you did not finish.
```

## Read-only research worker (naming, views, TU review)

```
You are researching <question> for <scope> in <repo path>. Read CLAUDE.md and atlas/README.md
first. Do not edit any file; your output is your report.

Evidence: <sheets/tools to use, e.g. research/tu/review/<tu>.txt, tools/string_xref.py output>.
For each <item>, give: the proposal, the evidence (file:line, strings, callers), and a confidence
(named / tentative / keep placeholder). Say "no evidence" rather than guessing.

Report format: <table or TSV the coordinator can apply mechanically>.
```

## Non-matching reviewer

```
Review these NON_MATCHING functions: <list with files>. For each, compile with
`tools/compare_func.py -D NON_MATCHING <file> <func>` (and `tools/nm_inventory.py --json` for
symbol/constant one-sided refs), then decide:
- tier (T0/A/B/C/D/E, docs/nonmatching.md), equivalence (equivalent / likely-equivalent / suspect /
  different), cause tags;
- whether the C could differ in behaviour (wrong global, constant, type, signedness, argument
  count, missing return). These matter most: describe the ROM's behaviour vs ours.
- whether the NON_MATCHING comment is accurate.
Don't edit source. Write research/nonmatching/reviews/<group>.json and report a summary.
```

## Matching worker

```
Match these functions: <list, tiers and tags from tiers.csv>. Read docs/compiler.md and
docs/nonmatching.md (recipes, permuter workflow) first. Try known recipes, then
`tools/nm_wrapscan.py`, then the permuter (`tools/permuter_setup.py`, timeout 600 s).
Prefer the readable form that gives the same code; if none is found, keep the permuter's
(volatile, dummy statements, *&x): a match outweighs readability. It must do what the ROM does.
Asm register tricks and do { } while (0) wraps are fake matches: tag them /* FAKE_MATCH: ... */. A function counts as matched only when `make all-versions` passes with it
outside NON_MATCHING. Update tiers.csv (drop matched rows) and add any new recipe to
docs/nonmatching.md. Report: promoted functions, recipes found, functions that got closer.
```
