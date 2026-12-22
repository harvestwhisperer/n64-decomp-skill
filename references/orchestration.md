# Orchestration: coordinator and workers

The coordinator (the main session) keeps the project consistent. Workers (subagents or parallel
sessions) do bounded work in parallel. Most of what keeps a project clean comes from three rules:

1. **Single writer** for shared facts: names, struct layouts, configs and merges belong to the
   coordinator.
2. **Add-only** for workers: they may add atlas rows, new types, new files and notes. They
   report renames and changes to existing layouts.
3. **Mechanical gates** after every merge: `atlas.py reconcile && atlas.py gen && atlas.py lint
   && make all-versions`, plus `same_code.py` for passes that must not change code.

## Coordinator duties

- Plan each pass: what is in scope, which worker owns which TUs or questions, what the deliverables are.
- Hold the rule set for the pass in the brief (for example "decimal quantities", "no new casts").
- Do the work that crosses ownership boundaries: atlas renames (in bulk, `rename --map`), struct layout changes, config and TU cuts, shared headers, toolchain fixes (assembler emulation, build rules).
- Merge the workers' branches one at a time, resolve conflicts, run the gates, commit once per pass (or per merged worker when the pass is large).
- Update `docs/roadmap.md`: the pass's results with counts, and an "open from that pass" list. Later passes close those items explicitly ("Closed: ..."). Unproven items stay listed with their evidence.
- Verify worker claims that matter before they land. A worker's "matches" is checked by the build. A worker's name proposal is checked against its evidence in the notes. Don't take a summary's confidence as proof.

## Pass shapes that worked

| Pass type | Workers | Each worker gets | Deliverables |
|---|---|---|---|
| TU review | 6, read-only | a batch of coarse TUs plus `tu_evidence.py` sheets | proposed cuts with reasons (`research/tu/review/batch_N.md`) |
| Decomp | 6 | 1–3 TUs (15–60 functions) | C for every function, header declarations, atlas rows, `research/decomp/<tu>.md`, rename proposals |
| Identification | 6, by subsystem | a subsystem's TUs | type, field, global and TU names with evidence; field-rename maps; applied by the coordinator |
| Naming of leftovers | 6, read-only | placeholders grouped by TU | proposed names or "keep, with partial evidence" |
| Struct views | 5 research + 5 rewrite + 1 cross-group | a group of object types | a per-word map per type, then views and rewritten accesses |
| Non-matching review | by group | a list of `NON_MATCHING` functions | a tier, equivalence and tags per function; behaviour differences flagged |
| Matching | 4–6 | tier A/B functions or a recipe family | promoted functions, new recipes for `docs/nonmatching.md` |
| Assets | 2–3 | a family each (images, audio, models, text) | extractors, format docs |

Research workers that only read can run at full parallelism. Workers that write should own
disjoint files.

## Isolation and merging

- Each writing worker works in its own git worktree or branch (`isolation: "worktree"` for
  subagents), on top of the same base commit.
- Files a worker may edit: its TUs' `.c`/`.h`, its `research/decomp/<tu>.md`, new headers or
  types it creates, new atlas rows (append-only). Shared headers and existing types are read-only
  unless the brief grants ownership.
- Merge order: the workers whose changes others depend on go first. Atlas CSV conflicts are
  usually both-sides-added rows: keep both, then run `lint` to catch duplicate names or addresses.
- After merging, `reconcile` rewrites references to journaled old names that came in from
  branches made before a rename.

## Writing a brief

A worker knows only its brief. Use `templates/worker-briefs.md` and include:

1. **Goal and scope.** The TUs or functions it owns, by path, and what "done" means.
2. **Read first.** `CLAUDE.md`, `atlas/README.md`, `docs/compiler.md` (patterns), and for
   matching work `docs/nonmatching.md`.
3. **Ownership.** What it may edit, what it may only add, and what it must report instead of
   changing.
4. **Commands.** How to build, compare and check (`compare_func.py`, `make VERSION=...`,
   `same_code.py`, lint).
5. **Evidence rules.** No unfounded names; `tentative` for behaviour; notes in
   `research/decomp/<tu>.md`.
6. **Report format.**
   - Results with counts: matched, `NON_MATCHING`, and which functions.
   - Renames (`old new status why`) and layout changes, each with evidence.
   - Problems found outside its scope.
   - What it did not finish.
7. **Stop conditions.** A time or attempt budget per function ("move on after ~20 minutes on
   one function; leave it NON_MATCHING with a tier row").

Don't put your hypothesis in a review brief. Give the reviewer the code and the evidence, not
your conclusion.

## Merge checklist

```
git merge <worker branch>            # one at a time
tools/atlas/atlas.py rename --map <reported renames>.tsv    # coordinator applies reports
tools/field_rename.py <reported fields>.tsv
tools/atlas/atlas.py reconcile
tools/atlas/atlas.py gen
make lint
make all-versions
tools/same_code.py --base <pass base> <files>    # passes that must not change code
tools/nm_inventory.py                            # tier rows complete and current
```

Then update the roadmap, commit with a message listing per-TU results, and close or carry the
open items.

## Signs the process is drifting

- The same global is declared in several files: owners are not enforced. Add a lint rule.
- Names appear in C or docs that the atlas doesn't have: someone bypassed the journal.
  `reconcile` and lint catch most of it.
- Workers report "matches" that the full build rejects: they used `compare_func.py` only. The
  brief must require the full build.
- Notes grow history and narratives in code comments: point workers to the comment rule.
- Open items vanish from the roadmap without a "Closed:" line: keep the audit trail.
