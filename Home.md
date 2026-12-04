# 随问 · dsh-plugin-btw

在输入框里用 `/btw 问题` 旁问一句，答案在浮层卡片里流式出现——**不进对话，也不进会话日志**。每次交换落到 `%DSH_HOME%/storages/btw/<sessionId>.jsonl`，卡片把同一会话的交换排成矩阵，可以标段尾，也可以把任意一条写成临时 markdown 挂回输入框，或长按「附件」（或 `Shift+点击`）直接下载成 markdown 文件。同一条随问因重试产生的旧答案，可在问题与答案之间的版本条里切换查看（只读，关闭后回到当前）。

- 版本：0.9.0（tag `v0.9.0`；npm 包 `@pipefactory/dsh-plugin-btw` 已发布 0.9.0，插件页可一键更新；安装见 [Install](Install)）
- 平台：仅 DSH Web GUI（`dsh.client.platform = "web"`）

## 一屏能力

| 能力 | 怎么用 |
|---|---|
| 触发 | 输入框敲 `/` 选「随问」，或直接 `/btw 问题` 回车 |
| 读答案 | 浮层卡片，SSE 流式；问题下方一行显示这一版用的模型 / 思考强度 |
| 切换旧版 | 问题与答案之间的版本条：`«` 最旧、`‹` 上一版、`›` 下一版、`»` 最新；中间显示 `Y / X` 和该版模型；切版只读，关闭后回到当前 |
| 回看 | `[` / `]` 翻页，或点卡片上的竖条 |
| 段尾 | 点「段尾」标记；标了的记录不再进追问上下文，但记录本身还在 |
| 追问 | 直接问「上一个回答里的 X 是什么」——上一轮作为普通 assistant 轮次在上下文里 |
| 导出 / 下载 | 短按「附件」→ `%TEMP%\btw-<会话短id>-<n>.md`，并作为附件挂到输入框（不会自动发送）；长按 500ms（或 `Shift+点击`）→ 浏览器下载目录多一个同名 `.md`，不写 `%TEMP%`、不挂输入框 |
| 模型 | 跟随会话当前模型；卡片显示实际应答的 provider / model / effort |

## 数据在哪

- 记录：`%DSH_HOME%/storages/btw/<sessionId>.jsonl`（`DSH_HOME` 缺省 `~/.dsh`），一台机器一个目录，与 profile 无关；卸载插件不会删。
- 导出：短按写 `%TEMP%` 临时文件；长按/`Shift+点击` 交给浏览器下载目录，同名由浏览器去重。
- 随问走独立 `llm` 请求，**不经过压缩管线**，所以长会话只带「最近的、装得下的」那段（预算硬上限 190K tokens）。

## 导航

- [Install](Install) — 两步安装与六条校验
- [Architecture](Architecture) — 两个半包、八条路由、存储格式
- [Troubleshooting](Troubleshooting) — 排障清单
- [Releases](Releases) — 版本线与发版记录

## 维护

本页是 GitHub wiki 的发布面；本地工作副本在运营仓库的 `wikis/`，改动经 `npm run wiki:push` 发布。安装的完整版以仓库里的 `INSTALL.md` 为准。
