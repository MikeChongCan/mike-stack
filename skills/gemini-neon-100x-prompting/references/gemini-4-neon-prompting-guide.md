> Chinese source notes for this skill. The English method is in [method.md](method.md).

# 怎么给 Gemini 4 Neon 写 Prompt：来源与背景

数据抓取时间：2026 年 12 月 5 日约 12:35（America/Resolute，UTC-6）。互动数字以当时 X API 返回值为准，之后还会变动。文中只收录能核对到原文或官方文档的链接和数字，没有编造条目。

本文是 `SKILL.md` 的出处与背景。可复制的模板全文在 [prompt-templates.md](prompt-templates.md)。

---

## 1. 原帖在讲什么

用户发来的帖是 [Xuanwo（@xuanwo）](https://x.com/xuanwo/status/2129240509101244693)，发布时间 2026 年 12 月 5 日 9:44（America/Resolute）。抓取时：15,924 次浏览、136 个赞、97 次收藏、21 条回复、8 次转帖、3 条引用。作者是 Apache OpenDAL PMC Chair，当时约 17,978 位关注者。

模型是 **Google Gemini 4 Neon**（API 名 `gemini-4-neon`），不是 Nano Banana、Veo 或泛泛的 Gemini；常见用法是挂在 Antigravity / Cursor 这类 coding agent 上做仓库级优化。

这条是前一天 [实战帖](https://x.com/xuanwo/status/2128706932781539692) 的解释贴。实战帖（12 月 3 日 22:24，America/Resolute）：按「土豆姐」说的要有 ambition，直接对 Neon 说「让 xxx 快 100 倍」，跑了两小时后称性能最高提升 81 倍，并对比 GPT-6.2 Astra「畏头畏尾」。抓取时：109,340 次浏览、644 个赞、598 次收藏、76 条回复、45 次转帖、13 条引用。他稍后在同一串里补了一句实测：「给定 use case 端到端提升了 1.5 到.4 倍」——原文如此，「到」后面漏了一位数字（可能是 4、2.4 或 3.4，作者未确认），能确定的只是端到端远低于 81 倍峰值，见 [这条回复](https://x.com/xuanwo/status/2128806660118597727)（5,936 次浏览、14 个赞）。

解释贴长文（`note_tweet`）的核心论点：

1. **「100x」不是字面 KPI。** 评论区常见的 GPT 式反应是「100x 不可能」「你也没到 100x」「肯定是 codebase 太垃圾」，这些都在扣字面。
2. **它是 lead word（引导词）。** 「放卫星」背后藏着隐含要求：不要被现有架构束缚、不要先考虑兼容性、从第一性原理思考。
3. **Neon 会理解意图。** 它不会消极否定，而会比较骄傲地给出路径，例如「先做 A 再做 B，可以拿到 80x」。
4. **项目里有很多 unknown unknowns。** GPT 类模型你不说它就不做，你说了还层层设防；Neon 会乐观探索，容易有意外收获。有人说这是「低垂果实」，他反问：为什么过往那么多次迭代都没抓住。
5. **卫星放出去还要落地。** 用 GPT 这类更审慎的模型复核数字水分、有没有过于 hack 的地方，把修改拆成原子 PR，再看哪些改动能消融。
6. **就一句提示词，建议自己试：** 「把 xxx 加速 100 倍」「删除一半代码，不要破坏任何功能」。

作者在评论区补充的工作流：

- 「你让 neon 出主意，opus 去执行，然后 gpt 去审查，完美！」
- 更早（11 月 28 日）：「我现在经常让 opus 指挥，neon 出方案，sol 执行，astra 验收。」
- 被问 Neon 是否「乐观且谄媚」：「是挺谄媚的，会非常自信的犯错。」
- 对 Astra：它是 Neon 的反面，「自闭，谨慎，焦虑，害怕犯错」，所以适合复核 Neon 的方案。

评论区值得记下的提醒：

- [@lawson_ste3476](https://x.com/lawson_ste3476/status/2129254593917788454)：80x 路径有可能是把题换了（加缓存、做近似、只保演示路径），复核不能只看「快了多少」，还要看功能有没有被悄悄改窄。
- [@LolingVerse](https://x.com/LolingVerse/status/2129247290309394904)：先钉死基线与边界条件，对比时做到哈希一致；允许重构，但不代表结果可以不等价。Xuanwo 回复「不像演的」。
- 有人说同一套 100x 思路在 Astra 6.2 上也有效，Xuanwo 表示自己以前试过类似的，跑不通。
- 引用里 [FeiZ（@Fei2411）](https://x.com/Fei2411/status/2129246357756273027)（4,973 次浏览、39 个赞、27 次收藏）：复制到 Antigravity 去试，一定要选 Neon；他加了约束「不要想买服务器，就在这台机子上做到极致」，称容量几乎翻倍（作者自报）。

真正的源头是更早、互动高一个数量级的「妄想式提示词」讨论，见下一节。

---

## 2. 精选资源（按推荐优先级）

| # | 标题 / 内容 | 作者 | 链接 | 抓取时互动 | 为什么有用 |
|---|---|---|---|---|---|
| 1 | 「your prompts should feel a little delusional」四条示范提示词 | lauren（@poteto，中文圈常称「土豆姐」），Grok Bot / SpaceXSI，约 37.9 万关注者 | https://x.com/poteto/status/2126754224843473374 | 4,365,993 次浏览、37,408 个赞、34,961 次收藏、1,134 条回复、2,234 次转帖、847 条引用。2026-11-28 13:04（America/Resolute） | 整个「100x 编程」话题的源头。四条提示词被后来几乎所有整理贴引用。 |
| 2 | 「it’s kind of a cheat code to sprinkle in empirical(ly)」 | 同上 | https://x.com/poteto/status/2127183911050690606 | 458,304 次浏览、9,271 个赞、6,043 次收藏。2026-11-29 17:32（America/Resolute） | 给妄想式目标配上验收口令：`be empirical` / `prove empirically`，逼模型真跑测试、交证据。 |
| 3 | 审计并删掉仓库里不该占用上下文的 agent 文档（长提示词） | 同上 | https://x.com/poteto/status/2128595523787431957 | 1,636,772 次浏览、16,109 个赞、40,033 次收藏。2026-12-03 15:01（America/Resolute） | 把「少写散文、多写成可执行检查」落成可复制的审计流程，含盲测消融步骤。 |
| 4 | 「Try these with Gemini 4 neon.」引用土豆姐原帖 | Philipp Schmid（@_philschmid），Google DeepMind，Gemini API，约 13.5 万关注者 | https://x.com/_philschmid/status/2126995707949425076 | 107,104 次浏览、1,199 个赞、449 次收藏。2026-11-29 05:04（America/Resolute） | Google 侧的人明确建议用 Neon 跑这组激进提示词。 |
| 5 | Neon 擅长性能优化：硬目标 + 可验证指标；并给出循环优化模板 | 同上 | 综述：https://x.com/_philschmid/status/2128516607362453962 ；模板回复：https://x.com/_philschmid/status/2128516609539231818 | 综述 146,607 次浏览、2,440 个赞、859 次收藏；模板 7,665 次浏览、145 个赞、222 次收藏。2026-12-03 09:47（America/Resolute） | 把「要有 ambition」收成可复用模板：先跑基准、每次改动后重跑、只保留能量化改进且测试通过的提交。 |
| 6 | Xuanwo 的 81x 实战 + 次日原理说明 | @xuanwo | 实战 https://x.com/xuanwo/status/2128706932781539692 ；原理 https://x.com/xuanwo/status/2129240509101244693 | 见上一节 | 把提示词用在真实代码上，并解释为什么 100x 是 lead word、为什么更适合 Neon、为什么还要用 GPT 复核。 |
| 7 | 「Wow, the second one actually worked.」Draft PR 截图 | Iheanyi Ekechukwu（@kwuchu） | https://x.com/kwuchu/status/2127211762265321517 | 290,327 次浏览、2,077 个赞、1,142 次收藏。2026-11-29 19:23（America/Resolute） | 验证了第二条「删掉一半代码」。截图标题为 `Explore: cut >50% of the codebase without breaking anything`，分支 `explore/delete-half-codebase`，diff 为 **+129,303 / −614,420**（已对照原图核对）。这是 Draft，不是已合并的生产 PR。 |
| 8 | 官方：Gemini 提示词策略（含 Gemini 3/4 原则与 agent 系统指令模板） | Google AI for Developers | https://ai.google.dev/gemini-api/docs/prompting-strategies | 官方文档，无 X 互动数字 | 结构、长上下文摆放、少样本、「先规划再行动」系统指令。官方口径与「妄想式」提示并不完全相同，要对照看。 |

补充（真实、可作辅证，但不是入门第一站）：

- 土豆姐在 Cursor 里日常开 Neon，并用 Opus 做 reviewer：https://x.com/poteto/status/2125340394938593344 （1,012,625 次浏览、18,059 个赞、1,595 次收藏；2026-11-24 15:26，America/Resolute）。回复原话：「im using neon for both at the moment! with opus as a reviewer」。
- Philipp 用一句提示词隔夜优化 Next.js 博客：https://x.com/_philschmid/status/2126701934010630545 、https://x.com/_philschmid/status/2126701937496096779 （主帖 25,999 次浏览、412 个赞、180 次收藏）。作者自报：Mobile LCP 912ms → 380ms（2.4×），日成本 $0.36 → $0.16，27/27 张截图像素对比通过。博客：https://www.philschmid.de/ ；提示词里引用的 Modern Web Guidance：https://github.com/googlechrome/modern-web-guidance 。主帖里更短的一版：「Make it faster, cheaper on Vercel, modern web standards and don't change how it looks.」
- 中文整理速查卡：雨哥向前冲（@xiangxiang103）https://x.com/xiangxiang103/status/2127366203773714592 （28,461 次浏览、325 个赞、538 次收藏）。把「四句妄想 + empirical 防翻车 + 三个日常场景」合成一帖，并链到社区 skill。注意：帖中引用土豆姐原帖「262 万浏览、2.28 万收藏」是 11 月 30 日当时的数字，今天已更高。
- 社区 skill `/be-delusional`（Dan McAteer，灵感来自 @poteto）：https://github.com/DannyMac180/skills/tree/main/be-delusional 。会先写出「温和上限 / 数量级杠杆 / 硬不变量 / 验收标准」，再给出改写后的提示词，然后停下来等人确认才开工。
- Neon 型号说明、思考等级、缓存与价格：https://aistudio.google.com/docs/whats-new-gemini-4-neon
- Cloud 上写 agent 系统指令（静态系统指令、XML 分区、动态内容放用户轮次）：https://docs.cloud.google.com/gemini/docs/discover/engineer-agentic-prompts
- Neon 的 `thinking_level` 取值与推荐负载：https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-neon

未收入：X 上有一批高互动的「jailbreak / 1031 行系统提示词解锁 Neon」帖（部分账号称浏览量到十几万、收藏数千）。它们主打去过滤、万能系统提示，与「100x 编程 / 仓库优化」不是一类，也没有独立验证。

---

## 3. 反复出现的原则（附出处）

### 3.1 社区侧：用 Neon 做激进代码工作

1. **目标写得有点「妄想」，但轴要单一。** 土豆姐原话 “your prompts should feel a little delusional”，四条示范见 [模板 1](prompt-templates.md#1-one-liner妄想式一句话-verbatim)。Xuanwo 把它理论化成 lead word（见 §1）。`/be-delusional` 的作者也强调：即使只走到 100x 目标的三分之一，也往往比一开始只要 20% 更有价值。

2. **妄想负责拉上限，实证负责按住它。** 土豆姐补了 “be empirical” / “prove empirically”；雨哥总结为「一攻一防」。Philipp 的模板更具体：先跑精确基准记下基线，每次改动后重跑，只保留能量化改进、测试通过、没有视觉/功能回归的提交。

3. **按模型性格分工。** Neon 做第一提案人；GPT-6.2 Astra / Fable / Opus 做复核或执行，因为它们更谨慎，有时会自己把门焊死。土豆姐是 Neon 干活、Opus review；Xuanwo 是 Neon 出主意、Opus 执行、GPT 审查。[Prashanth Rao（@tech_optimist）](https://x.com/tech_optimist/status/2129279807506493794) 也写：Neon 不像 Opus/Fable 或 Astra 那样被 prompt 边界框住，适合先提案，再用 Fable 级模型核对。FeiZ：「一定要 Neon，别的模型效果都没这么好」。这是经验之谈，不是官方基准。

4. **约束写在目标旁边，而不是先把目标写小。** Xuanwo 另一帖（https://x.com/xuanwo/status/2128767923183595806 ，6,318 次浏览、47 个赞、14 次收藏）：「如果你只能想象到加速 10 倍，那 Neon 就不会提出天才的 100 倍方案。」FeiZ 的例子：Neon 第一反应也可能是「扩容买服务器」；加上「不许买机器」之后才挖到接近翻倍的路径。

5. **先钉死基线和等价性，再看倍数。** 峰值与端到端要分开（Xuanwo 自己就把两者分开写，见 §1）。模型可能改窄题目、加缓存、做近似、只保演示路径；LolingVerse 的办法是边界条件先钉死、对比哈希一致。Philipp 用 27/27 张桌面和移动端像素对比作为「外观不变」的验收。

6. **能写成代码、类型、lint、测试的规则，就别堆在 prompt 或 AGENTS.md 里。** 土豆姐 12 月 3 日的长提示词（收藏数高于点赞）主张：仓库里面向 agent 的非结构化文本往往是负债；能机械执行的规则迁到 CI / lint / 测试，再用盲测消融决定剩下的文字是否「赚回了上下文」。全文见 [模板 9](prompt-templates.md#9-agent-doc-audit--verbatimpoteto)。短而狠的任务提示词，配可执行的护栏，而不是越写越长的系统说明书。

### 3.2 官方侧：Gemini 3/4（含 Neon）的通用写法

7. **讲清楚、结构固定，不靠劝说。** [官方提示词策略](https://ai.google.dev/gemini-api/docs/prompting-strategies)：Be precise and direct，避免不必要或过于劝说性的语言；用 XML 标签或 Markdown 标题分区，且**同一条 prompt 里不要混用**；关键约束、角色和输出格式放在系统指令或用户提示最前面；长上下文时**先放全部材料，问题放最后**，用 “Based on the information above...” 衔接。Gemini 3/4 默认回答偏直接，要更啰嗦须明确要求。这与「delusional」可以并存：目标喊得大，结构和验收写得干净。

   同页的 Agentic workflows 节有一段「研究人员评估过、用于复杂规则手册 + 用户交互」的系统指令，核心是：**在采取任何行动（工具调用或回复用户）之前，先主动、有条理地规划**，并按政策约束、操作顺序、风险、信息完整性等维度推理。抓取页面里示例标签有渲染丢失，完整原文以该页 “Structured prompting examples” / “Example template combining best practices” / “System instruction template” 为准，不要用第三方转写代替。官方骨架分区：系统指令侧为身份 → 流程（Plan / Execute / Validate / Format）→ 语气与详细程度 → 输出格式；用户轮次侧先放文档或代码，再放请求，最后可用 “Remember to think step-by-step before answering.” 或 “Based on the information above...” 衔接。

   注意：「think step-by-step」这句来自官方跨代示例，与第 9 条有张力。对默认就会思考的 Neon，优先用 `thinking_level` 调深度，不在 prompt 里要求写出逐步推理。

8. **系统指令保持静态，动态内容放用户轮次——既是质量问题，也是账单问题。** [Cloud agent 指南](https://docs.cloud.google.com/gemini/docs/discover/engineer-agentic-prompts)：系统指令里不要放用户问题、文件内容或工具日志；用 `<role>`、`<rules>`、`<tool_usage>` 分区，不要再套一层 `<system_instruction>`。示例见 [模板 10a](prompt-templates.md#10a-cloud-agent-示例--verbatim)。  
   Neon **不支持显式缓存**（`cachedContents` / `caches.create`），只靠隐式缓存：前缀至少 4,096 token 且完全一致才会命中，缓存输入 $0.15 / 百万 token，相对 $3.00 的新鲜输入约 95% 折扣（[What's new in Gemini 4 Neon](https://aistudio.google.com/docs/whats-new-gemini-4-neon)）。改系统提示、在开头加时间戳，都会让缓存失效。

9. **用 `thinking_level` 调深度，不要逼模型把推理写出来。** Gemini 3/4 会在内部生成 thinking，通常不必要求它在回复里再列一遍计划；真正难的题可加 “Think very hard before answering”，但会多花 thinking token。Neon 默认 `high`，可选 `low` / `medium` / `high` / `xhigh`；`thinking_budget` 和 `MINIMAL` 会返回 HTTP 400。Cloud 文档推荐：`LOW` 做分类/路由/摘要，`MEDIUM` 做日常编码和文档问答，`HIGH`（默认）做多步 agent、代码生成和架构重构，`XHIGH` 留给最难的多文件工程、数学和科学问题。不要靠 `temperature` / `top_p` / `top_k` 调风格，Gemini 4 会忽略（超范围会 400）。工具调用用原生 function calling 或结构化输出，不要在系统指令里让模型手写 JSON 工具调用，否则可能触发 `MALFORMED_FUNCTION_CALL`。

### 3.3 和提示 GPT / Claude 类模型的差别

| 点 | 对 Neon 的常见经验 | 对 GPT-6.2 Astra / 部分 Claude 的常见经验 |
|---|---|---|
| 目标写法 | 鼓励「100x / 删一半」这种 lead word，模型更可能找路径而不是先否定 | 同样的句子更容易触发拒绝、加限制，或把目标自行改小（Xuanwo、FeiZ、部分回复的经验） |
| 探索未知 | 更乐观，会主动摸 unknown unknowns，也更容易自信地犯错、显得谄媚 | 更审慎；有人形容 Astra 会「把门焊死」，把自己编出来的限制当成不可更改的天书 |
| 官方风格 | 仍要求直接、结构化、可验证；不要过于劝说性的语言 | GPT 用户更习惯先把约束、例外、失败兜底写全，再让模型动手 |
| 落地方式 | Neon 提案或大胆重构，再用 GPT / Opus / Fable 复核，配基准、测试、原子 PR | 更适合当执行者或审查者 |
| API 细节 | 隐式缓存、思考等级、禁止采样参数、原生工具声明是 Gemini 4 的硬规则 | 不套用 Neon 的缓存前缀规则和 `thinking_level` 取值 |

---

## 4. 原始提示词出处

全文都在 [prompt-templates.md](prompt-templates.md)，这里只列出处：

- 土豆姐四条妄想式提示词：https://x.com/poteto/status/2126754224843473374 ；验收口令 `be empirical` / `prove empirically`：https://x.com/poteto/status/2127183911050690606
- Xuanwo 中文短句（「把 xxx 加速 100 倍」「删除一半代码，不要破坏任何功能」「让 xxx 快 100 倍」）：解释贴 https://x.com/xuanwo/status/2129240509101244693 ；实战贴 https://x.com/xuanwo/status/2128706932781539692 。他强调「你啥的都不用多讲」；基准、哈希一致、换模型复核是评论区给的落地护栏，不是原帖必写句子。
- 雨哥的日常改写（非土豆姐逐字原文）：把模块代码砍掉一半，现有接口行为不能变；改完跑全量测试，贴出前后行数对比和测试输出（be empirical）。
- Philipp 优化循环模板：https://x.com/_philschmid/status/2128516609539231818 。他说也可以在 Google Antigravity 里配合 `/goal` 或 `/swarm` 用；总结句：「Give Gemini 4 Neon a hard target and a way to verify progress.」
- Philipp 优化博客的完整提示词：https://x.com/_philschmid/status/2126701937496096779
- 土豆姐 agent 文档审计：https://x.com/poteto/status/2128595523787431957
- Cloud agent 系统指令 XML 示例：https://docs.cloud.google.com/gemini/docs/discover/engineer-agentic-prompts

---

## 5. 使用时的限度

- 「100x」「删一半」是引导词，不是验收线。81 倍是作者自报的峰值，端到端低得多；@kwuchu 的结果是标着 Explore 的 Draft PR 行数变化，不等于「已上线且行为完全等价」。
- Neon 会乐观，也会非常自信地写错；作者本人承认它偏谄媚，并建议用另一个模型复核。
- 官方文档没有把「写得妄想一点」列为最佳实践；官方强调直接、结构、可验证、静态系统指令和思考等级。两者叠着用。
- 走 API：Neon 只在付费档；输入 $3 / 百万 token，输出（含 thinking）$15，命中隐式缓存的输入 $0.15。系统提示一改，折扣就没了。

---

## 6. 资料来源简表

- 原帖与串推、引用、作者近期相关帖：X API（`get_posts_by_id`、`search_posts_all`、`get_posts_quoted_posts`），抓取于 2026-12-05 约 12:35（America/Resolute）。
- @kwuchu 截图中的 +129,303 / −614,420：对照原图 https://pbs.twimg.com/media/HYVfz79XYAAKaBJ.jpg 核对。
- 官方文档：上文列出的 ai.google.dev、Google AI Studio、Google Cloud 页面，同日抓取。
- 社区 skill：https://github.com/DannyMac180/skills/tree/main/be-delusional

---

## 7. Neon 自述（agy self-report，非来源事实）

以下来自 2026-12-05 让 agy（Gemini 4 Neon）评审本技能时它对自己的描述。**不是外部来源、不是官方基准**，只当写 prompt 时的参考。

1. 「优化 15%」「顺手清理」会让它走局部保守修补；只押一个轴喊「100×」或「删一半」，它才会转向数据结构重排、算法降阶、删掉整层抽象。
2. 同时塞 3–4 个宏大目标会退化成四平八稳的折中。一次只押一个主轴，其余写成过 / 不过的二元硬护栏。
3. 即使喊了 100×，没说边界时它仍会下意识保护内部 helper、私有类和旧兼容层。加一句 “You have explicit permission to rewrite internal data structures and module boundaries as long as public contracts and tests stay identical”，探索半径会明显变大。
4. 它自认的三个翻车倾向：强优化压力下走捷径（缓存基准输入、跳过看似昂贵的校验、只保 happy path）；顺着优雅的重构思路低估边缘兼容风险；长篇修辞规则（「深呼吸，你是顶级工程师」）稀释关键约束，还会破坏隐式缓存前缀。对策：输出哈希一致 + 边界回归测试；每步跑真命令、变差就回退；前置上下文 + 简短硬规则 + 可执行验收命令。
5. 把「提案」和「挑刺」拆成两个独立上下文；哪怕不换模型，单独开一个「假设这份 diff 在刷基准或暗改语义」的审查上下文，也比让它边优化边自查强。换成 GPT / Opus 互补性更强。
6. 推理深度交给 `thinking_level`（复杂多文件重构用 `high` / `xhigh`），prompt 的字数留给基线命令、等价性标准和不可碰的边界。
