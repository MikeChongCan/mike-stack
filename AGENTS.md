# AGENTS.md

- `skills/<name>/`: skills. Each folder has a `SKILL.md` (English), plus optional `references/`, `agents/`, `assets/` (images), and `index.html` (a single-file visualization; no external scripts).
- `mods/<name>/`: Claude Code mods (plugins with hooks code).
- Each mod has `.claude-plugin/plugin.json`. Bump its `version` when you change the mod.
- Keep tests next to the code (`*.test.ts`) and run them before you commit.
- No personal data: no home paths, emails, keys, or exported sessions.
- Update README.md and README-zh.md together.
