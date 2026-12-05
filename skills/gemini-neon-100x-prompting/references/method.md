# The 100× method for Gemini 4 Neon

In one line: **make the goal huge, pin the acceptance hard.** Use one
exaggerated, single-axis goal to pull Neon out of "smallest change" mode.
Then use hard constraints, a benchmark loop, and a check by another model to
turn its optimism into real gains that can be merged.

The main sources are [@poteto](https://x.com/poteto/status/2126754224843473374),
[@xuanwo](https://x.com/xuanwo/status/2129240509101244693),
[@_philschmid](https://x.com/_philschmid/status/2128516607362453962), and the
Google docs. The community parts are experience, not official benchmarks.

## 1. One exaggerated, single-axis goal, used as a lead word

- Push on **one** axis only: `make this 100x faster`,
  `delete half the codebase without breaking anything`,
  `turn every bug we've ever fixed into a property test`.
- "100×" is **not a KPI**. It is a lead word. It implies: do not be bound by
  the current architecture, do not worry about compatibility yet, think from
  first principles. Neon reads the intent and returns a path such as "do A,
  then B, and we can get 80×", instead of saying no first.
- Do not shrink the goal first. Xuanwo: "If you can only imagine a 10×
  speedup, Neon will not propose the brilliant 100× plan."
- Do not push several axes at once (faster and smaller and cheaper). That
  dilutes the direction. Write the other needs as pass/fail hard constraints.
- Grant permission in plain words: "You may rewrite internal data structures
  and module boundaries as long as the public interfaces and tests stay the
  same."

## 2. Hard constraints next to the goal

Ambition and constraints come in pairs. Constraints limit **how it may not
win**, not how big the goal is:

- **Equivalent results:** same input, same output; hashes match when you
  compare. Refactoring is allowed; non-equivalent results are not.
- **All tests pass.** No deleting, skipping, or loosening tests.
- **No changing the problem:** no caching keyed to the benchmark inputs, no
  approximation, no quietly narrowing what is supported, no keeping only the
  demo path, no changing timers or tolerances.
- **Resource limits:** for example "don't think about buying servers; get the
  most out of this machine" (FeiZ found a path to nearly 2× only after adding
  this line).
- **Scope:** which directories it may touch.

## 3. `be empirical`: baseline first, measure every change, keep only measured wins

- Before any change, run the exact benchmark command and record the baseline
  (run it several times and record the noise range).
- After every change, rerun the benchmark and the tests.
- Keep a change only if it beats **the last kept version** by more than the
  noise, the tests pass, and there is no functional or visual regression.
  Revert the rest. Use the first baseline only to report the total gain.
- Commit each kept change on its own, with before and after numbers.

@poteto says that sprinkling `be empirical` / `prove empirically` into a
prompt is like a cheat code: it makes the model actually run things and show
evidence.

## 4. Neon proposes; a careful model verifies

- This split is front-line community experience, not an official benchmark.
- Neon is good as the **first proposer**: optimistic, willing to probe the
  unknown unknowns. But Xuanwo also says it is "quite sycophantic, and makes
  mistakes very confidently."
- **Neon does not verify its own work.** Hand that to a more careful model,
  GPT (Astra / Sol) or Opus: reproduce the numbers, look for inflated numbers
  and hacks, run ablations, split the work into atomic PRs.
- Splits seen in the community (pick one):
  - Neon does the work, Opus reviews (@poteto)
  - Neon has the ideas, Opus implements, GPT reviews (@xuanwo)
  - Opus directs, Neon proposes, Sol implements, Astra accepts (@xuanwo)

## 5. Guardrails: don't be fooled by pretty numbers

- **Pin the baseline and equivalence first**, then talk about multiples.
- **Report the microbenchmark peak and end-to-end separately.** Xuanwo
  self-reported "up to 81×". In the same thread, his end-to-end number for the
  given use case was "1.5 to .4×" (verbatim: the original text drops a digit,
  so the upper bound is unknown; what is certain is that it is far below the
  peak).
- **A Draft is not shipped.** The famous "delete half the code" screenshot
  (+129,303 / −614,420) is a Draft PR marked Explore. The numbers in community
  cases are all self-reported by their authors, not controlled evaluations.
- When verifying, watch for these cheats: caching, approximation, narrowed
  scope, keeping only the demo path, changing timers / tolerances / tests.
- Rules a machine can check belong in lints, types, and tests, not piled into
  the prompt (template 9).
- If the full benchmark is slow (tens of minutes to days), look at how
  DuoDiscover does it: a fast proxy evaluator (yardstick), plus a clean-room
  real evaluation, plus ongoing fidelity checks. See the
  [Antigravity blog post](https://antigravity.google/blog/autonomous-codebase-optimization-with-teamwork/)
  and the [DuoDiscover paper](https://arxiv.org/abs/2610.17184). **The numbers
  there are for Gemini Carbon / Hydrogen / 3.8 Flash and Opus 5, not Neon.**
  Borrow the method only.

## 6. The official Gemini rules still apply

The community "delusion" sets the goal; the official rules set the structure.
Use both together; neither replaces the other. API details are as of the
official docs on 2026-12-05.

- **Be direct.** No persuasion, no hype phrases.
- **One structure only:** XML tags or Markdown headings. Do not mix them in
  one prompt.
- **Long material first, question last.** Bridge with "Based on the
  information above...".
- **Keep the system instruction static.** User questions, file contents, and
  tool logs go in the user turn. Neon has only implicit caching; any change to
  the prefix (for example a timestamp at the start) breaks the cache.
- **Set thinking depth with `thinking_level`** (`low` / `medium` / `high`
  default / `xhigh`). Do not tune `temperature` / `top_p` / `top_k` (Gemini 4
  ignores them; out-of-range values return 400). `thinking_budget` and
  `MINIMAL` return 400.
- For tool calls, use native function calling. Do not have the model write
  JSON tool calls in text.

## Brief checklist

- [ ] One exaggerated, single-axis goal (one sentence)
- [ ] How equivalence is judged (fixtures + hashes / screenshot comparison)
- [ ] The test command, and a line that says tests may not be changed
- [ ] The "no changing the problem" list (caching, approximation, narrowed
      scope, timers / tolerances)
- [ ] Resources and scope
- [ ] The exact benchmark command; baseline first; measure every change; keep
      only wins over the last kept version that beat the noise
- [ ] Ask for microbenchmark and end-to-end numbers separately
- [ ] After the run, hand it to another model to verify, ablate, and split
      into PRs

## Templates

Copyable English templates are in [prompt-templates.md](prompt-templates.md):

1. One-liner (the "delusional" sentence, verbatim)
2. Full 100× brief for Neon
3. Delete-half brief
4. Bugs → property tests, invariant hunt
5. Optimization loop (Philipp Schmid, verbatim)
6. Verifier brief for GPT / Opus
7. Pre-flight: rewrite the goal before starting
8. Antigravity `/teamwork`
9. Agent-doc audit (@poteto, verbatim)
10. Gemini system-instruction skeleton

Neon's description of itself (agy self-report, **not a source fact**) is in
section 7 of the guide. The key points: bet on one axis at a time; grant
permission to change internal structure; keep proposing and critiquing in two
separate contexts.

Detailed sources, engagement numbers, and where each principle comes from are
in [gemini-4-neon-prompting-guide.md](gemini-4-neon-prompting-guide.md)
(Chinese source notes).

## Sources

- @poteto: [four "delusional" prompts](https://x.com/poteto/status/2126754224843473374),
  [be empirical](https://x.com/poteto/status/2127183911050690606),
  [agent-doc audit](https://x.com/poteto/status/2128595523787431957)
- @xuanwo: [81× in practice](https://x.com/xuanwo/status/2128706932781539692),
  [100× is a lead word](https://x.com/xuanwo/status/2129240509101244693),
  [end-to-end number](https://x.com/xuanwo/status/2128806660118597727)
- @_philschmid: [Try these with Gemini 4 neon](https://x.com/_philschmid/status/2126995707949425076),
  [Neon is good at performance work](https://x.com/_philschmid/status/2128516607362453962),
  [optimization loop template](https://x.com/_philschmid/status/2128516609539231818)
- @kwuchu: [the delete-half Draft PR](https://x.com/kwuchu/status/2127211762265321517)
- Community skill: [`/be-delusional`](https://github.com/DannyMac180/skills/tree/main/be-delusional)
- Google: [Prompting strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies),
  [What's new in Gemini 4 Neon](https://aistudio.google.com/docs/whats-new-gemini-4-neon),
  [Engineer agentic prompts](https://docs.cloud.google.com/gemini/docs/discover/engineer-agentic-prompts),
  [Gemini 4 Neon model guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-neon)
- Google Research: [Autonomous Codebase Optimization with Antigravity & Gemini](https://antigravity.google/blog/autonomous-codebase-optimization-with-teamwork/),
  [DuoDiscover paper](https://arxiv.org/abs/2610.17184)
