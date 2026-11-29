# 架构

两个半包：**Host 半**跑在 DSH 宿主里，**浏览器半**随插件下发到 Web GUI。两边只通过四条自建 HTTP 路由通信，不依赖上游包的私有接口。

> 实现细节（含每一条修复的来龙去脉）在仓库 README 的 [`实现结构`](https://github.com/pipefactory/dsh-plugin-btw/blob/main/README.md#实现结构) 一节；本页是索引与形状。

## 目录与职责

| 文件 | 职责 |
|---|---|
| `lib/index.js` | Host 半：注册路由、读取会话上下文、投影消息、独立 `llm` 请求、SSE 输出 |
| `lib/client.js` | 浏览器半：`/` 菜单行、胶囊、回车提交、浮层卡片、矩阵、段尾、附件、导出 |
| `lib/store.js` | 纯 Node 的 jsonl 追加存储：记录、段尾、分页 |
| `cordis.patch.yml` | 宿主挂载声明（`insert: - id: btw`） |

## 四条路由

| 路由 | 方向 | 请求 | 响应 |
|---|---|---|---|
| `POST /api/btw.ask` | 客户端 → Host | `{ sessionId, question, provider?, model?, reasoningEffort?, maxTokens?, meta? }` | `text/event-stream`：`model` → `reasoning`/`delta`/`usage` → `done` 或 `error` |
| `POST /api/btw.history` | 客户端 → Host | 分页读记录参数 | 历史记录页（不要求会话还活着） |
| `POST /api/btw.tail` | 客户端 → Host | `{ sessionId, id, tail }` | `{ ok: true, page }`；缺 `id` → 400，记录不存在 → 404 `btw: no such record` |
| `POST /api/btw.export` | 客户端 → Host | `{ sessionId, index, markdown }` | `{ ok, path, name, bytes }`；写 `%TEMP%\btw-<会话短id>-<index+1>.md`，先写 `.tmp` 再 `rename` |

认证：路由要求 `peer.principal.kind === 'owner'`，同源 fetch 带 HttpOnly 签名 cookie 即可。

## 存储

- 路径：`%DSH_HOME%/storages/btw/<sessionId>.jsonl`；`sessionId` 需匹配 `/^[A-Za-z0-9._:-]{1,200}$/`。
- 一行一条记录，`v: 1`，字段 `{ at, question, answer, error, provider, model, effort, seq, anchor, id, tail }`。
- 同一会话写入串行排队；`readPage` 给 `{ records, hasOlder, total }`（`limit` 默认 200、上限 1000）；坏行跳过。
- 段尾是记录自己的 `tail: true`，不是独立位置表——追加新记录不会让标记错位。

## 上下文怎么取

`ctx.sessions.get(sessionId).deriveMessages()` 拿到派生消息后做**投影**：只留可见文字、`tool` 结果转 user 文本、丢弃空消息、相邻同角色合并、丢掉开头 assistant、末尾删掉所有非 assistant 消息。投影后按 `budget = min(0.9 × contextWindow, 190000)` 从最新往回装，单条文本截到 16000 字符，估算乘 1.3。

为什么这么保守：随问走独立 `llm` 请求、**不经过压缩管线**，网关按模型**基础窗口**（实测 199999 tokens）拒绝超限请求（`413 side_request_payload_too_large`），而会话报告的窗口可能是 524288。

## 客户端

- 一条注册：`ctx.inputTriggers.registerSource({ trigger: '/', name: 'btw', order: -20, candidates, onPick, matchEnter })`，同时承担菜单行、胶囊接受、回车提交三件事。
- 卡片挂在 `shell.overlay` 槽位（`slots.register`，`id: 'btw.card'`，`order: 40`）。
- 所有颜色/圆角/模糊取自 `--dsw-*` token，切换浅/深主题自动跟随，没有 JS 订阅。
- Markdown 用平台 seed 模块 `@deepseek-ai/dsh-client-ui-primitives` 的 `MarkdownText`；模块缺失时回落纯文本。

## 兼容性

见 [兼容矩阵](https://github.com/pipefactory/dsh-plugin-btw/blob/main/docs/compatibility.md) 与 [Releases](Releases)。
