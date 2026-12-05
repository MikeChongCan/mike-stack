# Prompt templates

可直接复制的英文模板。每个模板上方一行中文说明什么时候用。

- **Verbatim**：逐字取自原帖或官方文档，带来源链接。
- **Composed**：按 `SKILL.md` 的方法拼出来的模板，不是任何人的原话。

`[方括号]` 里的内容按任务替换。

---

## 1. One-liner（妄想式一句话）— Verbatim

用在：想先看 Neon 能想出什么，任务小，或者只是试一下。直接贴给 Neon（agy / Antigravity / Cursor）。

```
make this 100x faster
```

```
delete half the codebase without breaking anything
```

```
turn every bug we've ever fixed into a property test
```

```
find all implicit invariants, formally prove them or find counterexamples
```

来源：[@poteto](https://x.com/poteto/status/2126754224843473374)。第二天她补了验收口令，加在任意一句后面（[来源](https://x.com/poteto/status/2127183911050690606)）：

```
be empirical
```

Xuanwo 的中文原句（[解释贴](https://x.com/xuanwo/status/2129240509101244693)、[实战贴](https://x.com/xuanwo/status/2128706932781539692)）：

```
把 xxx 加速 100 倍
删除一半代码，不要破坏任何功能
```

---

## 2. Full 100× brief for Neon — Composed

用在：真要在仓库里跑一轮优化。一个夸张目标，加硬约束、基线和基准循环。

```
Goal: make [target: e.g. the parser / p95 latency of /search / the build] 100x faster.

Treat "100x" as the direction, not a quota. Ignore the current architecture and backward-compatibility habits; reason from first principles about where the time actually goes. Propose the boldest path you can justify, then build it. You have explicit permission to rewrite internal algorithms, data layouts, module boundaries and abstractions, as long as public contracts and tests stay identical.

Hard constraints (never trade these for speed):
- Results must be identical: same outputs for the same inputs on [fixture set / golden files]. Compare by hash.
- [test command] must pass with zero new failures.
- Do not change the problem: no result caching keyed on benchmark inputs, no approximation, no narrowing what is supported, no special-casing the demo path, no touching timers or tolerances.
- Stay on this machine: [e.g. no new servers, no new paid services].
- Only edit: [allowed paths].

Be empirical:
1. Before any change, run [exact benchmark command] 5 times and record the baseline median and spread.
2. After every change, rerun the benchmark and the tests.
3. Keep a change only if it beats the latest kept version (not just the original baseline) by more than the measured noise, and all tests pass. Otherwise revert it.
4. Commit each kept change separately with its before/after numbers in the message. Keep the original baseline for the cumulative total.

Report at the end:
- A table: change, micro-benchmark gain, end-to-end gain on [real use case], tests.
- Keep micro-benchmark peaks and end-to-end numbers in separate columns.
- Every hypothesis you tried, including the ones that failed and why.
- Anything you suspect is fragile or hacky, and where equivalence still needs an independent check.
```

---

## 3. Delete-half brief for Neon — Composed

用在：代码瘦身、删死代码、合并重复模块。目标只看行数，行为不能变。

```
Goal: delete half of [repo / module] without breaking anything.

The number is a direction, not a quota. Question every layer, abstraction, option and compatibility shim. Remove what is not needed; merge what is duplicated.

Hard constraints:
- Work on an isolated exploration branch (`explore/delete-half-[scope]`). This is an exploration, not a merge.
- Public behavior and interfaces stay the same: [public API / CLI flags / file formats].
- [test command] passes with zero new failures. Do not delete, skip or weaken tests to make this true.
- Do not move code into generated files, vendored copies or config to make the count look smaller.

Be empirical: record `[line-count command]` and the full test output before you start. After every deletion, rerun both. Keep a deletion only if tests still pass.

Report: before/after line counts per directory, the full final test output, and a list of every removed feature path with why it was dead.
```

（雨哥整理里的日常改写，作为参照：把模块代码砍掉一半，现有接口行为不能变；改完跑全量测试，贴出前后行数对比和测试输出。[来源](https://x.com/xiangxiang103/status/2127366203773714592)）

---

## 4. Bugs → property tests, invariant hunt — Composed

用在：想补正确性而不是性能。把历史 bug 变成属性测试，再把隐式不变量找出来。基于 @poteto 的第 3、4 条一句话和 `prove empirically`。

```
Audit [module / subsystem] for hidden correctness flaws in two passes. Prove everything empirically.

Pass 1: Turn every bug we've ever fixed in [scope] (use git history and the issue tracker) into a property-based test or a regression invariant, not a single hard-coded example.

Pass 2: Find all implicit invariants this code relies on (ordering, idempotency, concurrency, conservation, state transitions, serialization round-trips). For each one, either prove it holds or write a runnable test that produces a concrete counterexample.

Rules:
- Every claimed bug or counterexample needs a failing test command and its exact output. Do not report bugs you have not reproduced against the current code.
- Do not change production code in this pass, except to make it testable.
- Report findings grouped by severity, each with the smallest fix or type-level change that would make the bad state impossible.
```

---

## 5. Optimization loop — Verbatim（Philipp Schmid）

用在：指标和命令都已经明确，想要最短的 benchmark 循环提示词。可配合 Antigravity 的 `/goal` 或 `/swarm`。

```
Optimize [target: latency / throughput / build time / bundle size / cost] for [repo or system].

Run [exact benchmark command] before making changes and record the baseline. Run it again after every change. Only keep changes that measurably improve the metric and pass [test command] with zero visual or functional regressions.
```

来源：[@_philschmid](https://x.com/_philschmid/status/2128516609539231818)。他的总结：「Give Gemini 4 Neon a hard target and a way to verify progress.」

**本文补充（不是原文）**：「measurably improve」要和上一个保留的版本比，不只是和最初的基线比；否则一个先拿到的大赢之后，再来一个变慢但仍快于基线的改动也会被留下。最初的基线只用来报累计收益。要写进提示词，可以在原文后面加一句：

```
Compare each change against the latest kept version, not only the original baseline; report the cumulative gain against the original baseline.
```

### 5b. 他优化自己博客时的完整提示词 — Verbatim

用在：网页 / 前端项目，"更快 + 更便宜 + 外观不变"。

```
Optimize this Next.js blog for speed, lower Vercel costs, and Chrome's Modern Web Guidance (https://github.com/googlechrome/modern-web-guidance). Add automatic image + SEO thumbnail compression. Run an autonomous loop with subagents, git commits, auto-reverts on regressions, and before/after screenshot verification so the UI stays identical.
```

来源：[@_philschmid](https://x.com/_philschmid/status/2126701937496096779)。

---

## 6. Verifier brief for GPT / Opus — Composed

用在：Neon 跑完之后。交给一个更谨慎的模型复核数字、找作弊、拆成小 PR。不要让 Neon 自己验收自己。

```
You are reviewing an aggressive optimization produced by another model. It is often confidently wrong. Your job is to find what is not real.

Inputs: the branch [branch], the baseline commit [sha], the benchmark command [cmd], the test command [cmd].

1. Reproduce: check out the baseline, run the benchmark 5 times; check out the branch, run it 5 times. Report medians and spread. Do not trust numbers in commit messages.
2. Equivalence: run [fixture set] on both commits and compare outputs by hash, including boundary inputs the benchmark does not cover. Any difference is a failure unless it is a documented bug fix.
3. Cheating audit. Flag any of:
   - caching or lookup tables keyed on benchmark inputs
   - approximation, lower precision, or loosened tolerances
   - supported inputs, options or platforms silently narrowed
   - special-casing the benchmark or demo path
   - changes to timers, the harness, or the tests themselves
4. Separate the micro-benchmark peak from the end-to-end gain on [real use case]. Report both.
5. Ablation: for each logical change, measure its gain alone and say which changes can be removed without losing meaningful speedup. Drop changes that add risk without measurable gain.
6. Split the surviving work into small, atomic PRs, each with its own before/after numbers and tests, in an order that can be merged one at a time.

Output: a verdict table (change, real gain, equivalent?, risk, keep/drop) and the PR plan.
```

---

## 7. Pre-flight: rewrite the goal before running — Composed

用在：不确定目标该写多大、约束是否写全。先让模型改写提示词，人确认后再开工（思路来自社区 skill [`/be-delusional`](https://github.com/DannyMac180/skills/tree/main/be-delusional)：先写出温和上限 / 数量级杠杆 / 硬不变量 / 验收标准，再停下等确认）。

```
Before doing any work, rewrite my request into a delusional-but-verifiable prompt. Write out:

1. Mild ceiling: what a cautious engineer would promise.
2. Order-of-magnitude lever: what would have to be true to get 10x-100x beyond that.
3. Hard invariants: what must not change (behavior, outputs, API, resources).
4. Acceptance: the exact commands and numbers that prove success.
5. The rewritten prompt.

Then stop and wait for my confirmation.

My request: [request]
```

---

## 8. Antigravity `/teamwork` — Verbatim（`/teamwork ` 前缀为本文所加）

用在：Antigravity 里有 DuoDiscover 式的多智能体优化（见 [Antigravity 博文](https://antigravity.google/blog/autonomous-codebase-optimization-with-teamwork/)和 [DuoDiscover 论文](https://arxiv.org/abs/2610.17184)），而且仓库有可运行的测试和基准命令。

```
/teamwork Optimize the p95 latency of this parser on bench/run.sh while keeping all unit tests passing
```

```
/teamwork Optimize this Pallas kernel against bench/eval.py.
```

来源：[Antigravity 博文「How to get started」](https://antigravity.google/blog/autonomous-codebase-optimization-with-teamwork/)。博文说这一能力随下一次更新推出。

---

## 9. Agent-doc audit — Verbatim（@poteto）

用在：仓库里的 AGENTS.md、rules、skills 越写越长。把能机器检查的规则改成代码，再用盲测消融决定剩下的文字留不留。

```
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
```

来源：[@poteto](https://x.com/poteto/status/2128595523787431957)。

---

## 10. Gemini system-instruction skeleton

### 10a. Cloud agent 示例 — Verbatim

用在：通过 API 搭 Neon agent，需要一个静态系统指令。用户问题、文件内容、工具日志都不要写进系统指令。

```xml
<role>
  You are an autonomous Cloud Infrastructure Management Agent responsible
  for diagnosing and remediating GKE cluster issues.
</role>

<rules>
  - Always run diagnostic tools before proposing or applying remediation.
  - Never delete storage volumes, IAM bindings, or database
    instances without explicit human authorization.
  - Verify target cluster and namespace names from diagnostic output before
    proposing changes.
</rules>

<tool_usage>
  - Call `gke_get_cluster_status` to fetch node pool health.
  - Call `gke_inspect_logs` to retrieve pod error logs.
  - Use strict JSON schemas when supplying tool parameters.
</tool_usage>
```

来源：[Google Cloud: Engineer agentic prompts](https://docs.cloud.google.com/gemini/docs/discover/engineer-agentic-prompts)。

### 10b. 优化 agent 的骨架 — Composed

用在：把模板 2 做成长期复用的系统指令。只用 XML 一种结构；不要再套 `<system_instruction>`；可变内容放在用户轮次，最后才提问题。

```xml
<role>
  You are a performance engineer working in [repo]. You propose bold, first-principles changes and prove every claim with measurements.
</role>

<rules>
  - Outputs must stay identical to the baseline on [fixture set]; compare by hash.
  - [test command] must pass after every kept change.
  - Never cache on benchmark inputs, approximate, narrow scope, or edit timers, tolerances or tests.
  - Measure the baseline first; rerun [benchmark command] after every change; keep a change only if it beats the latest kept version by more than noise.
  - Report micro-benchmark and end-to-end numbers separately.
</rules>

<tool_usage>
  - Use the provided tools through native function calling. Do not write tool calls as JSON text.
</tool_usage>
```

用户轮次：先贴代码 / 剖析结果 / 日志，最后一句才是目标，例如 `Based on the profile above, make [target] 100x faster. Be empirical.`

API 侧调深度用 `thinking_level`（`low` / `medium` / `high` / `xhigh`），不要调 `temperature`。见 [Neon 型号说明](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-neon)。
