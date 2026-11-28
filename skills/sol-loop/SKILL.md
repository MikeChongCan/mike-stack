---
name: sol-loop
description: Use when the user says "sol loop". Review loop with GPT Sol (oai-sol-review) plus one required agy-review (Gemini) round.
---

# sol-loop

This is a workflow for making your code changes more correct before (or
sometimes after) filing a pull request. tl;dr - use OpenAI's GPT Sol to review
your code in a loop.

Make the most minimal possible changes to appease the Sol reviewers. Be careful
of scope creep and don't be scared to push back.

## Budget

- Default: 1 round when tests or real-app QA cover the change; 3 rounds
  when they do not. Round 1 is full. Later rounds check only changed code
  and open findings.
- Add rounds (to 2 when covered, to 5 when not) only for security,
  permissions, auth, data loss, or state/concurrency, while a blocker or
  should stays open with evidence. Or when the user asks.
- Many rounds of review that does not run the code "overcook" a change:
  the reviewer lacks the intent and drifts into nits. Spend tokens on tests
  and running the app instead.
- Stop early if a round returns only nits. Declined nits and comment,
  doc, or format-only fixes need no new round.
- One Sol reviewer at a time. Sol must not start subagents or reviewers.
- `agy-review` is required: exactly one Gemini round, in parallel with Sol
  round 1 (more only if the user asks). See "Gemini round". It does not
  count toward the Sol budget. The loop cannot end as agreed without it.
- Keep a ledger: id, severity, outcome, usage if returned. Never guess it.
- Write progress and the final report to the user in Chinese (zh). Keep
  reviewer briefs, PR/MR titles, descriptions, and comments in English.

## 1. Scope

Run `git status --short`. Do not stash, discard, or include unrelated
changes. Limit review to the change paths if they separate cleanly.
Otherwise stop and ask.

Find the base after `git fetch origin`:

- PR: `gh pr view <n> --json baseRefName,headRefOid` (GitLab:
  `glab mr view <n> -F json`, fields `target_branch`, `sha`). Check out the branch
  only if clean. Confirm `HEAD` is the PR head, or ahead only by this
  change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<default-branch>`. No remote: a base
  the user names, or `HEAD` for uncommitted changes only.

The change is base to working tree in those paths, with untracked files.
Use one diff command all rounds. State intent (from the user's own words) and out-of-scope in 1-2
sentences. Run covering checks. Do not send code this change breaks. Note
missing or pre-failing checks in the brief.

## 2. Start Sol

Run each round with the `oai-sol-review` skill (OpenAI Codex, latest Sol
unless the user named a version). Record the printed `Resume session id`
and use it for later rounds. Record provider, model, and effort only if
exposed. In Codex itself, a native Sol subagent is also fine; keep its ID.
If no route runs Sol, report the blocker. Do not substitute a model.

Do not edit scoped files while review runs. Wait for the notice. Do not
poll or start a second Sol reviewer (the one Gemini round is the only
other reviewer). Timeout, error, or no reply is not
approval. On failure, cancel, verify stop, restart once with the ledger. A
second failure is a blocker: report it.

Round 1 brief (the reviewer gets no chat history):

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path> Base: <sha> Intent: <intent> Out of scope: <scope> Checks: <results>
See: git diff <base> [-- <paths>]; git status --short (read untracked).
Read surrounding code. Find bugs, broken callers, mismatch with intent.
Skip style unless it hides a bug. Hold to the smallest change. Flag code,
tests, or guards the intent does not need. Point out what can be deleted or
simplified. Name changes that no test or run result proves. Other paths, rare cases, small
perf, extra compat: nits.
blocker = intended case wrong. should = real bug callers will hit, in intent. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

## 3. Answer findings

Check each finding and severity yourself. Another path, rare case, or
small cost is a nit, whatever label it came with.

- Prove first: before you fix, show it fails — a test that fails on the
  current code, or a repro in the real app. If you cannot, treat it as a nit,
  except security, auth, or data-loss claims: those stay open until you
  disprove them. After the fix, revert only the fix lines once and confirm
  the test fails again.
- Agree: smallest fix. Prefer delete or narrow over new lock, cache,
  helper, or option. Fix the case that happened. Add one focused test
  that fails without the fix, if intent needs it.
- Disagree: say why, with evidence (file:line, test, output).
- Out of scope or nit: decline in one line. List as follow-up.

Update the ledger. Re-run checks and `git diff --shortstat <base>`. If
review grew the diff, cut first. Do not agree just to end the loop.

## 4. Next round

A fix for a blocker or should always earns one confirming round on the
changed code, even when the budget is used. Otherwise start one only if
budget remains and a blocker or should is open, behavior code
changed, or approval does not cover the current behavior diff. Resume the saved
session (`oai-sol-review --resume <id> --follow-up`). Send the round 1 brief,
the ledger (`fixed:` / `disagree:` / `declined:` + evidence), the same base
diff, and the change since last round. Tell Sol: open ids and changed code only.
Mark each old id `resolved` or `still open: <reason>`.

## Gemini round

Run one round with the `agy-review` skill on its default model (or the
model the user names). Keep its scratch files out of the review scope. Start it at the same time as Sol round 1, on the
same diff (both are read-only). Wait for both, then answer all findings
together. Follow `agy-review` for the read-only
flags, the named files, and the tree check. Give it the same intent,
out-of-scope, and severity scale as the Sol brief.

Put its findings in the same ledger with ids `G1`, `G2`… and answer them
as in step 3. If you change behavior code for a `G` finding, the Sol
approval no longer covers the diff: run one more Sol round (step 4). If
`agy` fails, retry once with the `agy-review` fallback model. If that also
fails, the loop is stuck, not agreed: report the blocker. Do not use a
model outside `agy-review` and do not call it approval.

## 5. Stop and ship

Agreed: Sol APPROVE on the current behavior diff, the `agy-review` round
done and its findings answered, no blocker or should open, no concern of
your own. Stuck: an item stays disputed after two replies,
or budget ends. Show both sides in 2-3 lines each. The user decides.
Budget end is not approval.

Do not push during the loop. Push after agreement only if the user asked
to push, ship, or update the PR. If you push to a PR, add above the model
blurb:

`Reviewed with sol-loop: <N> rounds with <model>. Sol verdict: approved`.

Add `on <effort>` only if verified.

Report (in Chinese): Sol rounds and model, `agy-review` model and findings, what Sol changed, diff size before/after, fixed and
declined findings with reasons, usage if exposed (else say not), pushed or not.
