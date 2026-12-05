---
name: gemini-neon-100x-prompting
description: Use when writing a prompt or brief for Gemini 4 Neon (agy, Antigravity, Cursor), planning a "100x faster" or "delete half the code" run, setting up a benchmark-driven agent loop, or reviewing what such a run produced.
---

# Gemini Neon 100× prompting

Make the goal huge, pin the acceptance hard. One exaggerated, single-axis goal
pulls Neon out of "smallest change" mode. Hard constraints, a benchmark loop,
and a second model turn its optimism into real, mergeable gains.

**Read `references/method.md` before writing the brief.** It holds the full
method, the guardrails, and the sources. Community advice is experience, not
official benchmarks; case numbers are self-reported.

## When to use

- Writing a task prompt or brief for Neon (`gemini-4-neon` in agy,
  Antigravity, or Cursor).
- An aggressive run: "100x faster", "delete half the code".
- A benchmark-driven agent loop (baseline first, measure every change).
- Reviewing a Neon run and splitting it into PRs.

Not for: small patches; changes with no tests to prove equivalence; tasks
with no runnable benchmark (add one first).

## Method

1. **One goal, one axis, used as a lead word.** "100×" is a direction, not a
   KPI. Do not shrink it first. Grant permission to rewrite internals while
   public interfaces and tests stay the same.
2. **Hard constraints next to the goal.** Equivalent output (hashes match),
   all tests pass and stay unchanged, no changing the problem (caching,
   approximation, narrowed scope, demo-only path, timers, tolerances),
   resource and directory limits.
3. **`be empirical`.** Baseline first, with its noise range. Rerun after every
   change. Keep only wins over the last kept version that beat the noise; one
   commit each, with numbers.
4. **Neon proposes, a careful model verifies.** GPT (Astra / Sol) or Opus
   reproduces the numbers, hunts cheats, ablates, splits into atomic PRs.
   Neon never verifies itself.
5. **Guardrails.** Report microbenchmark peak and end-to-end separately. A
   Draft PR is not shipped. Machine-checkable rules go in lints and tests.
6. **Official Gemini rules.** Be direct; one structure (XML or Markdown);
   material first, question last; static system instruction; depth via
   `thinking_level`, not `temperature`; native function calling.

## Brief checklist

- [ ] One single-axis, exaggerated goal
- [ ] How equivalence is judged (fixtures + hashes, or screenshots)
- [ ] Test command; tests may not change
- [ ] The "no changing the problem" list
- [ ] Resources and scope
- [ ] Exact benchmark command, baseline, keep-only-measured-wins rule
- [ ] Microbenchmark and end-to-end reported separately
- [ ] Another model verifies, ablates, and splits into PRs

## References

- `references/method.md`: full method, caveats, sources.
- `references/prompt-templates.md`: 10 copyable English templates.
- `references/gemini-4-neon-prompting-guide.md`: Chinese source notes,
  engagement numbers, Neon's self-report.
- `index.html`: single-file visualization with copy buttons
  ([preview](assets/preview.png)).
