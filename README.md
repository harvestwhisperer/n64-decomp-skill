# n64-decomp guidebook

A [Claude Code](https://claude.com/claude-code) skill for running an N64 decompilation: phases,
project layout, the symbol/TU atlas, compiler and library identification, TU splitting,
decompilation, humanization and matching passes, assets, shiftable builds, and how to brief and
merge subagents. It is distilled from work on several real games; sections say where something
has not been tried yet.

Start at `SKILL.md`; topic files are in `references/`, starting files in `templates/`. It is plain
Markdown, so it also reads fine without Claude Code.

The tools it describes are specifications, not code: `references/tools.md` says what each one does,
and links to the public tools they build on (splat, m2c, gfxdis, ultralib and others).

## Install

```
git clone <this repository's URL> ~/.claude/skills/n64-decomp
```

Claude Code then lists it as `n64-decomp` (`/n64-decomp`).

## Local paths

To tell Claude where tools and other decomps are checked out on your machine, put a `LOCAL.md`
next to `SKILL.md`. It is gitignored.

## License

[MIT](LICENSE).
