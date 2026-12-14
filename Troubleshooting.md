# 排障

按症状查。每条都先确认「装上了没有」——见 [Install](Install) 的五条校验。

## `/` 菜单里没有「随问」

先分清“装没装上”：

1. 插件页（侧栏 Plugins）能看到 `@pipefactory/dsh-plugin-btw` 且已启用 → 包在，问题在客户端半，继续下面几步。
2. **强刷页面**（`Ctrl+Shift+R`）。改名/升级后浏览器可能还在用旧的启动清单，旧清单指向已不存在的模块地址（`plugins/??…client.js` 404）。
3. 打开 DevTools Console：若出现 `duplicate factory registration for "dsh-plugin-btw"` 或 `already executed without registering "@pipefactory/dsh-plugin-btw"`，说明装的是 **0.7.0**——它的客户端模块 id 没随包名改成 scoped 名，整块客户端半被模块系统丢弃；升级到 0.7.1。
4. 路径/手动安装的再核对：`<profile>/cordis.patch.yml` 末尾有 `- insert: - id: btw`（`name` 为 `@pipefactory/dsh-plugin-btw`），且没有重复 id；不要同时把包加进 `dsh.profile.bundles`。
5. 还不出现就看 Network 里 `client.js` 是否有 404，并把 Console 第一条红色错误贴到 issue 里。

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

## 选中答案文字没有出现「追问」/ 追问被拒

- 只有答案区（含错误/空态说明）的选区会触发；问题气泡、页眉、矩阵、版本条、页脚和按钮里的选区不会。
- 答案还在流式输出或正在重试时不出现；等作答结束再选。
- 点「追问」时如果输入框已有草稿、挂着附件、或正在发送，会拒绝并把原因放在卡片下方；先发掉/清空再点。只有输入框里只剩一个空的 `/随问`/`/btw` 胶囊时可以直接覆盖。
- 刷新后胶囊应恢复（`matchClaim`）；如果看到字面 `/随问 …` 且回车被当普通消息发出，说明客户端半还是旧版（刷新/更新插件），或宿主没有提供 `matchClaim`。
- 光标应在所选文字末尾继续写；如果焦点进了输入框但光标没到末尾（个别宿主/浏览器不采纳 DOM 选区），点一下输入框末尾即可。

## 主对话里选中文字没有出现「随问」/ 随问被拒

- 入口只在提供宿主公开子槽 `conversation.chat.selection-actions` 的版本出现（DSH 0.3.0-rc.2 验证）；DSH 0.2.2-rc.5 等旧宿主只有「引用文本」，没有这个子槽，也不会报错；确认内置的 `message-quotes` 没被关闭。插件的 `/btw`、卡片「追问」不受影响。
- 只有宿主给出选区胶囊的文字才可以：已显示的用户消息、已定稿的助手正文/推理区。工具调用与结果、注入上下文、流式或被打断的助手文字、Markdown 控件（复制按钮等）、跨两条消息的选区都不会出现「随问」；不可继续的 subagent、已移除的会话整条胶囊都不出现。
- 点「随问」时如果输入框已有非空草稿、挂着附件、或正在发送，不会执行：选区与胶囊保留，顶部出现约 4 秒的宿主样式告警说明原因，草稿与附件不会被改；清空或移除后再点。输入框里只剩空的 `/随问`/`/btw` 胶囊时可以直接覆盖。
- 点成功后胶囊与选区收起（btw 卡片开着也会关），该会话的输入框出现 `/随问` 胶囊 + 所选文字，焦点在文字末尾；**不自动发送**，回车才发并只进 btw 自己的记录。在右侧栏会话里点则回填它自己的输入框、询问它自己的 session，不动中间主会话的草稿。
- 刷新后胶囊由 `matchClaim` 恢复；如果看到字面 `/随问 …` 且回车被当普通消息发出，说明客户端半是旧版或宿主没有提供 `matchClaim`。光标没落在末尾时可点一下输入框末尾。

## 「附件」键没反应 / 下载没开始

- 先看卡片下方是否出现红色浮框（动作失败走浮框，不占页脚）。
- **短按与长按的分界是 500ms**：不到 500ms 是短按（写 `%TEMP%` + 挂输入框）；按住期间移动超过 8px、滚动页面或指针离开按钮都会取消，且这次点击会被吞掉（既不下载也不挂附件）。`Shift+点击` / `Shift+Enter` 是长按的键盘等效入口。
- 短按的导出路径依赖 `%TEMP%` 可写；同一条随问的写入按路径串行排队，连点会排队而不是并发。长按不写 `%TEMP%`，只把 `Blob` 交给浏览器；浏览器拦截下载时会短暂红 `✕` 并显示「下载失败」。
- 长按成功只短暂显示 `↓`（不会新增输入框附件卡）；如果看到 `✓` 那是短按的反馈。
- 附件挂到输入框用的是 `conversation.createDrafts` + `addAttachments`，重复点会替换旧卡，输入框里始终只有一张。

## 挂上附件后回车，附件没跟着走

0.6.0 起附件只走胶囊：`/` 菜单选「随问」，把问题写在胶囊后面，附件留在输入框里，回车时一起提交。

- **直敲 `/btw 问题`**：宿主只把行文本和「附件个数」交给插件，插件按契约**拒绝**并提示从 `/` 菜单进入。草稿与附件都还在输入框里，重新走一次胶囊即可。
- **胶囊里问题为空**：会提示「先写问题，附件已保留」，回车不会发出任何请求。
- **附件被宿主拒绝**：claim 没声明 `attachments: true` 时宿主在事务前就拦下（旧客户端会这样）；确认 Host 半是 0.6.0（`meta: true` 的 `version`）。
- **输入框里只有一张附件卡**：宿主按会话维护草稿附件，重复挂会替换而不是累加。

## 带附件的随问报 400（附件没有随本次随问发送）

路由在**开流之前**校验，任何一条不通过就整批不发，`error` 是逐行人话，`details` 是错误码数组：

| code | 含义 |
|---|---|
| `ATTACHMENTS_UNSUPPORTED` | 部署没有附件服务，或附件后端不是本地库（`readFileStream` 不可用） |
| `ATTACHMENT_TOO_MANY` | 附件超过 20 个，或文件超过 10 个 |
| `ATTACHMENT_IMAGE_TYPE` / `ATTACHMENT_IMAGE_TOO_LARGE` / `ATTACHMENT_IMAGES_TOO_LARGE` | 图片不是 png/jpeg/webp/gif、单张或合计超过宿主 `imageLimits` |
| `MODEL_NO_IMAGE_INPUT` | 目标模型的 `inputModalities` 不含 `image`；换视觉模型，或去掉图片。预检在 `saveImages` 之前，图片不会写进附件库 |
| `ATTACHMENT_NOT_STAGED` | 文件回执不在本会话的暂存区（刷新过页面、换过标签页、或客户端没等上传完就提交） |
| `ATTACHMENT_FILE_TOO_LARGE` / `ATTACHMENT_TEXT_TOO_LARGE` / `ATTACHMENT_EMPTY` | 单文件超过 8 MiB、正文超过 60,000 字符/份或 200,000 字符合计、文件是空的 |
| `ATTACHMENT_UNSUPPORTED_FILE` / `ATTACHMENT_NOT_UTF8` | PDF/Office/压缩包等二进制，或不是合法 UTF-8 文本 |
| `TEXT_BUDGET_EXCEEDED` | 附件正文占满了整个上下文预算，历史已经裁到 0 仍装不下；换更小的附件或换窗口更大的模型 |

附件可能已经落在宿主附件库里（内容寻址、没有删除/GC 接口），但**不会**进 jsonl 的正文：记录里只有名称/类型/大小/尺寸摘要，0.8.0 起再加一个 opaque `attachmentId`（只用于重试重放，不是路径、也不是可外传的地址）。

## 重试：旧答案、附件与失败

- 「重试」原地覆盖当前记录的答案，不新增竖条；旧答案在 jsonl 的 `attempts` 里（最多 5 份）。卡片打开时，问题与答案之间的版本条可以「最旧 / 上一版 / 下一版 / 最新」切回这些旧版（最多 6 版）；卡片打开且没在编辑草稿时 `←` / `→` 也能逐版（空输入框也算，有草稿时键归输入框）。
- 切版是只读的：不写记录、不改当前答案，关闭或刷新后回到当前；复制/短按导出/长按下载取正在看的那一版，非最新版文件名带 `-v<k>`。只有一版时同一条横线显示 `1 / 1 · model · effort`，没有四键。
- 翻到失败的旧版会显示当时的错误，复制/附件/导出对该版禁用；当前失败记录仍保持“只复制问题”的旧行为。
- `POST /api/btw.attempts` 读失败（坏行/权限/磁盘）时只在点版本键时提示「版本读取失败」，当前答案照常显示。客户端已刷新但宿主没重启时这条路由是 404，重启 `dsh web` 即恢复。
- 多标签页：版本列表在打开时读一次；另一标签页重试后，本标签页要重新打开卡片才看到新版本。
- 新记录（0.8.0 起）带 `attachmentId`，重试会按引用重发附件，不再要求重挂胶囊。升级前写的旧记录没有 id：重试照常进行，但卡片里提示「本次没有带附件」，答案可能不再引用附件。
- 附件库被手工清理：文件重读会 400（开流前），图片在模型调用中失败；两种都恢复旧答案、记录不变。
- 重试失败/被取消：卡片恢复旧答案，记录不变，卡片下方给原因；重试中刷新会让流中止，同样不写记录。
- 重试成功但写盘失败：Host 日志 warn；卡片重读文件后回到旧答案（以文件为准）。
- 多标签页同时重试同一条：写盘排队，最后完成的覆盖先完成的；`attempts` 按完成顺序追加，文件不会写坏。
- 降级到 0.7.1 后，旧版 `setTail` 重写会丢掉 `attempts` 与 `attachmentId`；降级前先备份 jsonl。

## 复制按钮显示红色 ✕

`navigator.clipboard.writeText` 被拒（非安全上下文 / 无用户激活 / 权限策略）后会降级 `document.execCommand('copy')`；两条都失败才显示 ✕ 并读屏播报「复制失败」。用 `http://127.0.0.1` 或 `https` 访问可回到主路径。

## 宿主编译/加载报认证错误

路由要求 `peer.principal.kind === 'owner'`。浏览器同源 fetch 带 HttpOnly 签名 cookie 即可；用 Node 直接打接口需要自己铸 caveat cookie。

## 记录去哪了

`%DSH_HOME%/storages/btw/<sessionId>.jsonl`（`DSH_HOME` 缺省 `~/.dsh`）。与 profile 无关；卸载插件不会删；想清空就删这个目录。

随问默认模型设置在同目录的 `settings.json`；删掉它即回到「跟随会话」。
