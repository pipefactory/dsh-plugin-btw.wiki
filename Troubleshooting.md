# 排障

按症状查。每条都先确认「装上了没有」——见 [Install](Install) 的四条校验。

## `/` 菜单里没有「随问」

1. 确认 `<profile>/cordis.patch.yml` 末尾有 `- insert: - id: btw` 段，且没有重复 id。
2. 确认没把包同时加进 `dsh.profile.bundles`（重复 id 会让 profile 加载失败）。
3. 刷新浏览器页面：浏览器半随插件下发，不刷新看不到新代码。

## 首刷白屏，或整批插件都没注册

宿主把同一批插件的 `client.js` 拼成**一个** combo 脚本，共享顶层作用域。本包早期版本顶层写 `const PLUGIN_ID`，与别的插件撞名，整段变成 `SyntaxError: Identifier 'PLUGIN_ID' has already been declared`，于是这一批插件全部没注册。0.4.26 已把整个文件包进 `;(() => { ... })()`，顶层只剩一次 `window.__ModuleLoader__.load(...)`。

自测：`node --check lib/client.js`，再取宿主真正下发的 combo 做一次 `node --check`。

## 刷新后还是旧代码（热重载不生效）

- Host 半：dsh-hmr 监听的是 profile patch 文件，**不监听工作区源码**。改 `lib/*.js` 不会自动重载；把 patch 里 btw 条目临时加 `disabled: true`，等约 6s，去掉，再等约 8s。
- 浏览器半：直接刷新页面即可。
- 确认版本：`done` 帧里的 `version` 是 Host 半常量；或 `POST /api/btw.ask` 带 `{"meta": true}` 看 `version`。

## 随问用的不是我刚选的模型

1. 先看页眉齿轮的悬停提示：`随问默认：跟随会话` 表示用会话当前选择；`随问默认：provider / model · effort` 表示被 btw 全局默认覆盖。齿轮右上角有圆点即后者。
2. 设置是**全局**的：在另一个会话或标签页里设过，也会影响这里。打开齿轮选「跟随会话」可清除。
3. `/model` 切换后即使还没发普通消息，0.5.0 也会按 `modelSelection` 投影解析；如果仍是旧模型，确认 Host 半确实是 0.5.0（`meta:true` 的 `version`）并已重启。
4. 设置文件损坏会静默回退到跟随；检查 `%DSH_HOME%/storages/btw/settings.json` 是否是合法 JSON（BOM 已兼容）。

## 模型/思考强度不可用

- 模型失效：`/api/btw.ask` 返回 400 `MODEL_UNAVAILABLE`，卡片不显示模型胶囊，页脚多一个「设置」；点它重选模型或改回跟随。
- 强度失效：返回 400 `EFFORT_UNAVAILABLE`；如果强度是“降级可用”的场景（请求值不在列表），Host 会改用模型 `defaultEffort` 并在卡片里显示一行 warning，不阻断回答。
- 请求体只给 `provider` 或只给 `model` → 400 `MODEL_ROUTE_INCOMPLETE`。

## 长会话被网关拒（`side_request_payload_too_large` / `CONTEXT_WINDOW_EXCEEDED`）

随问不经过压缩管线，网关按模型**基础窗口**校验整个 payload。0.5.0 起预算按**目标模型**的 `contextWindow` 计算，同时保留 `MAX_CONTEXT_TOKENS = 190000` 硬上限、`ESTIMATE_SAFETY = 1.3`。若仍被拒，先看 `meta: true` 返回的 `estimatedTokens` 与 `budget`，再考虑调参（`maxTokens` / 换更小模型）。

## 卡片打开了但没有答案 / 答案被截断

- 模型调用失败时流仍会正常结束，失败藏在 `finish.reason`；Host 半会转成 `error` 帧并显示。看到错误文案先重试一次，再查 provider/model 是否可用。
- 答案为空且记录来自文件（`live: false`）时，卡片显示「这次随问没有产生答案」——那是历史记录本来就空，不是本次失败。

## 「附件」键没反应

- 先看卡片下方是否出现红色浮框（动作失败走浮框，不占页脚）。
- 导出路径依赖 `%TEMP%` 可写；同一条随问的写入按路径串行排队，连点会排队而不是并发。
- 附件挂到输入框用的是 `conversation.createDrafts` + `addAttachments`，重复点会替换旧卡，输入框里始终只有一张。

## 复制按钮显示红色 ✕

`navigator.clipboard.writeText` 被拒（非安全上下文 / 无用户激活 / 权限策略）后会降级 `document.execCommand('copy')`；两条都失败才显示 ✕ 并读屏播报「复制失败」。用 `http://127.0.0.1` 或 `https` 访问可回到主路径。

## 宿主编译/加载报认证错误

路由要求 `peer.principal.kind === 'owner'`。浏览器同源 fetch 带 HttpOnly 签名 cookie 即可；用 Node 直接打接口需要自己铸 caveat cookie。

## 记录去哪了

`%DSH_HOME%/storages/btw/<sessionId>.jsonl`（`DSH_HOME` 缺省 `~/.dsh`）。与 profile 无关；卸载插件不会删；想清空就删这个目录。

随问默认模型设置在同目录的 `settings.json`；删掉它即回到「跟随会话」。
