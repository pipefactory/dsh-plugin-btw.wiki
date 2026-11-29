# 架构

两个半包：**Host 半**跑在 DSH 宿主里，**浏览器半**随插件下发到 Web GUI。两边只通过七条自建 HTTP 路由通信，不依赖上游包的私有接口。

> 实现细节（含每一条修复的来龙去脉）在仓库 README 的 [`实现结构`](https://github.com/pipefactory/dsh-plugin-btw/blob/main/README.md#实现结构) 一节；本页是索引与形状。

## 目录与职责

| 文件 | 职责 |
|---|---|
| `lib/index.js` | Host 半：注册路由、读取会话上下文、解析目标模型、读写设置、独立 `llm` 请求、SSE 输出 |
| `lib/client.js` | 浏览器半：`/` 菜单行、胶囊、回车提交、浮层卡片、齿轮菜单、矩阵、段尾、附件、导出 |
| `lib/store.js` | 纯 Node 的 jsonl 追加存储：记录、段尾、分页 |
| `cordis.patch.yml` | 宿主挂载声明（`insert: - id: btw`） |

## 七条路由

| 路由 | 方向 | 请求 | 响应 |
|---|---|---|---|
| `POST /api/btw.ask` | 客户端 → Host | `{ sessionId, question, provider?, model?, reasoningEffort?, maxTokens?, meta? }` | `text/event-stream`：`model`（可带 `warning`）→ `reasoning`/`delta`/`usage` → `done` 或 `error` |
| `GET /api/btw.settings` | 客户端 → Host | — | `{ v, mode, provider?, model?, reasoningEffort? }` |
| `POST /api/btw.settings` | 客户端 → Host | `{ mode: 'follow' }` 或 `{ mode: 'model', provider, model, reasoningEffort? }` | 保存后的设置；400 带 `{ error, code }` |
| `GET /api/btw.models?sessionId=` | 客户端 → Host | `sessionId` 可选 | `{ groups, failures, session, fallback }`，模型条目带 `reasoning.efforts/defaultEffort` |
| `POST /api/btw.history` | 客户端 → Host | 分页读记录参数 | 历史记录页（不要求会话还活着） |
| `POST /api/btw.tail` | 客户端 → Host | `{ sessionId, id, tail }` | `{ ok: true, page }`；缺 `id` → 400，记录不存在 → 404 `btw: no such record` |
| `POST /api/btw.export` | 客户端 → Host | `{ sessionId, index, markdown }` | `{ ok, path, name, bytes }`；写 `%TEMP%\btw-<会话短id>-<index+1>.md`，先写 `.tmp` 再 `rename` |

认证：路由要求 `peer.principal.kind === 'owner'`，同源 fetch 带 HttpOnly 签名 cookie 即可。

## 存储

- 路径：`%DSH_HOME%/storages/btw/<sessionId>.jsonl`；`sessionId` 需匹配 `/^[A-Za-z0-9._:-]{1,200}$/`。
- 一行一条记录，`v: 1`，字段 `{ at, question, answer, error, provider, model, effort, seq, anchor, id, tail }`。
- 同一会话写入串行排队；`readPage` 给 `{ records, hasOlder, total }`（`limit` 默认 200、上限 1000）；坏行跳过。
- 段尾是记录自己的 `tail: true`，不是独立位置表——追加新记录不会让标记错位。
- 随问默认设置是**独立文件** `%DSH_HOME%/storages/btw/settings.json`，全局一份，`v: 1`；`{"mode":"follow"}` 或 `{"mode":"model","provider","model","reasoningEffort"?}`。不能并入 jsonl：`setTail` 会按 normalized records 重写整个文件，没有 `q` 的行会被丢掉。

## 模型解析顺序

`/api/btw.ask` 依次取：

1. 请求体显式 `provider` + `model`（客户端不发，留给脚本/自动化）；
2. `settings.json` 的 `mode: "model"`；
3. 会话 `modelSelection` 投影的 `next ?? lastUsed`（`/model` 切换后即使还没发消息，这里也是新模型）；
4. `request/header` 的 `config`；
5. 最近一次 `request/context`；
6. 部署默认 `agentDefaultModel.currentSelection()`。

都取不到才 409 `MODEL_UNRESOLVED`；payload 只给 provider/model 之一 → 400 `MODEL_ROUTE_INCOMPLETE`。目标确定后用 `llm.resolveModelInfo()` 取 `contextWindow`、`defaultMaxTokens` 和 `reasoning` 档位；请求的 effort 不在列表里会降级到 `defaultEffort`，并在 `model` 帧带 `warning`。

## 上下文怎么取

`ctx.sessions.get(sessionId).deriveMessages()` 拿到派生消息后做**投影**：只留可见文字、`tool` 结果转 user 文本、丢弃空消息、相邻同角色合并、丢掉开头 assistant、末尾删掉所有非 assistant 消息。投影后按 `budget = min(0.9 × contextWindow, 190000)` 从最新往回装（`contextWindow` 取**目标模型**的窗口，不再用会话旧窗口），单条文本截到 16000 字符，估算乘 1.3。

为什么这么保守：随问走独立 `llm` 请求、**不经过压缩管线**，网关按模型**基础窗口**（实测 199999 tokens）拒绝超限请求（`413 side_request_payload_too_large`），而会话报告的窗口可能是 524288。

## 客户端

- 一条注册：`ctx.inputTriggers.registerSource({ trigger: '/', name: 'btw', order: -20, candidates, onPick, matchEnter })`，同时承担菜单行、胶囊接受、回车提交三件事。
- 卡片挂在 `shell.overlay` 槽位（`slots.register`，`id: 'btw.card'`，`order: 40`）。
- 所有颜色/圆角/模糊取自 `--dsw-*` token，切换浅/深主题自动跟随，没有 JS 订阅。
- Markdown 用平台 seed 模块 `@deepseek-ai/dsh-client-ui-primitives` 的 `MarkdownText`；模块缺失时回落纯文本。
- 页眉模型胶囊只读显示本条历史模型；旁边齿轮打开自绘的两级菜单（portal 到 `body`，向下弹、空间不足时翻转），设置全局随问默认。客户端 `ask()` 仍只发 `{sessionId, question}`，设置由 Host 每次读取，避免多标签页缓存不一致。

## 兼容性

见 [兼容矩阵](https://github.com/pipefactory/dsh-plugin-btw/blob/main/docs/compatibility.md) 与 [Releases](Releases)。
