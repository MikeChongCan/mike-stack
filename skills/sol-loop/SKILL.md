---
name: sol-loop
description: Use when the user says "sol loop". Review loop with GPT Sol (oai-sol-review) plus one required agy-review (Gemini) round.
---

# sol-loop

Make a change more correct with a short review loop: GPT Sol through
`oai-sol-review`, plus one required Gemini round through `agy-review`.
Make the smallest changes. Push back on scope creep.

**Read `references/details.md` before round 1.** It holds the scope and
base rules, the reviewer brief, how to answer findings, and the stop rules.

## Rules

- **Budget:** 1 Sol round when tests or real-app QA cover the change, 3
  when not. Up to 2 / 5 only for security, permissions, auth, data loss, or
  state/concurrency with an open blocker or should backed by evidence, or
  when the user asks. A blocker or
  should fix always earns one confirming round. Only nits: stop. Declined
  nits and comment, doc, or format-only fixes need no new round.
- **agy-review is required:** one round, in parallel with Sol round 1, same
  diff, intent, out-of-scope, and severity scale (use its own flags). Fails: retry once with its fallback model, then the loop
  is stuck, not agreed. Not in the Sol budget.
- **One Sol reviewer at a time.** Reviewers are read-only and start no
  subagents. Timeout or error is not approval. Restart once; a second
  failure is a blocker.
- **Prove before you fix:** a failing test or a real repro. Cannot prove:
  nit, except security, auth, or data loss (open until disproven).
- **Ledger:** ids `S1…` and `G1…`, severity, outcome, usage if returned.
- **Agreed** = Sol APPROVE on the current behavior diff + agy round done
  and answered + no blocker or should open. Budget end is not approval.
- **No push during the loop.** Push only if the user asked.
- Report to the user in Chinese. Briefs, PR text, and comments in English.

## Steps

1. Scope: paths, base, intent, out of scope, checks.
2. Sol round 1 and `agy-review` in parallel.
3. Answer every finding: fix, disagree with evidence, or decline.
4. Next Sol round (resume the session) only as the budget allows.
5. Stop: agreed or stuck. Report rounds, models, findings, diff size.
