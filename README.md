# mike-stack

[中文](README-zh.md)

Skills and mods for Claude Code.

## Skills

Say the trigger words in a prompt to start a skill.

- `full-send`: works alone from the change to a merged PR. It proves the change, runs `sol-loop`, files the PR, watches CI and bots, and merges when the merge gate passes.
- `full-stop`: same as `full-send`, but stops with the PR ready. It never merges.
- `sol-loop`: a small review loop. GPT Sol (through `oai-sol-review`) and one required Gemini round (through `agy-review`) review the diff. The loop cannot pass without the `agy-review` round. Each finding must be proven before it is fixed. The round budget is small.
- `gemini-neon-100x-prompting`: how to write a prompt or brief for Gemini 4 Neon (agy, Antigravity, Cursor). One huge single-axis goal ("100x faster", "delete half the code"), hard constraints, a `be empirical` benchmark loop, and a second model that verifies. Use it when you write a Neon brief, plan a 100x run, or review one.

`full-send`, `full-stop`, and `sol-loop` call other skills: `sol-loop`, `oai-sol-review`, `agy-review`, `file-pr`, `babysit-pr`.

Visualization of `gemini-neon-100x-prompting` (GitHub does not render HTML, so open it through [htmlpreview](https://htmlpreview.github.io/?https://github.com/MikeChongCan/mike-stack/blob/main/skills/gemini-neon-100x-prompting/index.html)):

[![gemini-neon-100x-prompting preview](skills/gemini-neon-100x-prompting/assets/preview.png)](https://htmlpreview.github.io/?https://github.com/MikeChongCan/mike-stack/blob/main/skills/gemini-neon-100x-prompting/index.html)

Each main `SKILL.md` is brief; details are in `references/`. Install: copy `skills/<name>` to `~/.claude/skills/<name>`.

## Mods

### carry

`/carry [lines] [note]` moves your work into a new session:

1. Exports the conversation to `~/.claude/carry/<session-id>-<timestamp>.txt` (a new file each time, because `/export` does not overwrite a file).
2. Runs `/clear`. If you named the session with `/rename`, the new session gets the same name.
3. Tells the new session to read the end of the export (default 400 lines) and continue.

Over 100 lines, a subagent reads the export and returns a summary plus line ranges.

Install: copy `mods/carry` to `~/.claude/local-mods/carry`.

## License

[MIT](LICENSE)
