# <tu path> — <one-line purpose>

## Summary

<What the TU does, in a few bullets.>

- Strings: <quoted strings the TU owns or uses, and what they show>.
- Data owned: <.rodata/.data/.bss labels, sizes, what they hold>.
- Types: <types defined or extended, in include/types/<topic>.h>.
- Boundaries: <evidence for the TU's start and end: padding, .rodata, version spacing; or
  "no section evidence for a cut" if it was kept whole>.
- Versions: <differences per version, mirrored in docs/version_diffs.md>.

## Functions (ROM order)

| Function | What | Callers | Status | Proposed name |
|---|---|---|---|---|
| `func_80012345` | <behaviour> | <callers> | matching / NON_MATCHING: <what differs> | `Thing_DoStuff` (tentative: <evidence>) |

## Open questions

- <Anything unresolved: unknown fields, suspected bugs (also docs/game_bugs.md), names that
  need more evidence.>

## Reported to the coordinator

- Renames: `old -> new` (status, evidence).
- Layout changes to existing types: `Type.field` (evidence).
