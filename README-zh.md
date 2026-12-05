# mike-stack

[English](README.md)

Claude Code 的 skill 和 mod。

## Skill

在提示里说出触发词即可启动。

- `full-send`：从改动一路自动做到 PR 合并。先证明改动有效，跑 `sol-loop`，开 PR，盯 CI 和 bot，过了 merge 门槛就合并。
- `full-stop`：和 `full-send` 一样，但停在 PR 可合并的状态，从不合并。
- `sol-loop`：小型评审循环。GPT Sol（通过 `oai-sol-review`）和一轮必跑的 Gemini（通过 `agy-review`）评审 diff。没有 `agy-review` 这一轮，循环不能通过。每条问题先证明再修，轮数预算很小。
- `gemini-neon-100x-prompting`：怎么给 Gemini 4 Neon（agy、Antigravity、Cursor）写提示词或 brief。一个夸张的单一目标（「快 100 倍」「删掉一半代码」），加硬约束、`be empirical` 基准循环，再由另一个模型复核。写 Neon brief、规划 100× 优化或复核这类结果时使用。

`full-send`、`full-stop`、`sol-loop` 会调用其他 skill：`sol-loop`、`oai-sol-review`、`agy-review`、`file-pr`、`babysit-pr`。

`gemini-neon-100x-prompting` 的可视化页面（GitHub 不渲染 HTML，请通过 [htmlpreview](https://htmlpreview.github.io/?https://github.com/MikeChongCan/mike-stack/blob/main/skills/gemini-neon-100x-prompting/index.html) 打开）：

[![gemini-neon-100x-prompting 预览](skills/gemini-neon-100x-prompting/assets/preview.png)](https://htmlpreview.github.io/?https://github.com/MikeChongCan/mike-stack/blob/main/skills/gemini-neon-100x-prompting/index.html)

每个 `SKILL.md` 都很短，细节在 `references/`。安装：把 `skills/<名字>` 复制到 `~/.claude/skills/<名字>`。

## Mod

### carry

`/carry [行数] [备注]` 把当前工作带到新会话：

1. 把对话导出到 `~/.claude/carry/<session-id>-<时间戳>.txt`（每次一个新文件，因为 `/export` 不覆盖已有文件）。
2. 运行 `/clear`。如果你用 `/rename` 给会话起了名字，新会话会用同一个名字。
3. 让新会话读导出文件的末尾（默认 400 行），然后继续。

超过 100 行时，由子代理读取，返回摘要和行号范围。

安装：把 `mods/carry` 复制到 `~/.claude/local-mods/carry`。

## 许可证

[MIT](LICENSE)
