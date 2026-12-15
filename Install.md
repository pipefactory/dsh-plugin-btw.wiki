# 安装

插件是纯 JS 包，**没有 npm 依赖，不需要编译**。完整版以仓库里的 [`INSTALL.md`](https://github.com/pipefactory/dsh-plugin-btw/blob/main/INSTALL.md) 为准；本页是读者版速查。

## 前置

- 已装好 DSH（`dsh` 0.3.0-rc.2 验证；0.2.2-rc.5 的既有功能也验证过，但没有主对话选区入口所依赖的公开子槽 `conversation.chat.selection-actions`，旧版只少这个入口），知道 profile 名（常见 `web`），profile 目录在 `~/.dsh/profiles/<profile>/`（Windows：`%USERPROFILE%\.dsh\profiles\<profile>\`）。选区回填优先调用宿主公开的 `conversation.input.for(...).insertQuote` 生成引用胶囊（0.3.0-rc.2 有）；拿不到或插入被拒时自动退回 `/随问` + 纯文本回填，不会因此装不上或报错。
- 包已发布到 npm 公共注册表：`@pipefactory/dsh-plugin-btw`（public，`npm view @pipefactory/dsh-plugin-btw version` 可查）。
- 改代码就用本地绝对路径装（软链，改完即生效）；Git 地址只用于装未发布的提交。
- npm 安装需要联网；本地路径安装不需要。

## 一条命令装（npm，推荐）

```powershell
dsh plugin --profile web add @pipefactory/dsh-plugin-btw
```

跑完不用再手改 `<profile>/cordis.patch.yml`。这一步做了三件事：profile 的 `dependencies` 多一行 `"@pipefactory/dsh-plugin-btw": "^0.7.0"`；`dsh.profile.bundles` 自动多一项 `@pipefactory/dsh-plugin-btw`；宿主挂载该 bundle 时读包自带的 `cordis.patch.yml`，于是 `id: btw` 只有一处。

想固定版本就加 `@`：`add @pipefactory/dsh-plugin-btw@0.7.0`——定版依赖仍是 registry spec，照样能被插件页更新。

核对：

```powershell
dsh --profile web --dump-config | Select-String -Context 1 'id: btw'
```

看到 `# == @pipefactory/dsh-plugin-btw` / `- id: btw` 就行。

### 生效

重启 DSH（`dsh web`），或触发 profile patch 重载；然后**刷新浏览器页面**——浏览器半随插件下发，不刷新看不到新代码。

## 更新

从 npm 装的副本由 DSH 的插件管理器负责更新，插件本身不发请求、不检查版本：

1. 打开侧栏 **Plugins** → 已安装；有新版时卡片与详情页出现「可更新」标记和「更新到 x.y.z」按钮，顶部还有「N 个插件可更新」。
2. 确认后管理器先停旧版、再装目标版本；**装失败会自动把旧版装回来**。
3. 标准 profile 默认挂载 `hmr`，更新后无需重启；没有 `hmr` 时会提示重启后生效。

两个边界：比对发生在**打开/刷新插件页**时，不是后台轮询，也不会在角落弹提示；若 profile 的 pnpm 启用了 `minimumReleaseAge`，安装/更新时 pnpm 会提示把该版本加入 `minimumReleaseAgeExclude`（DSH 的安装输出会列出具体条目）。**Git 地址与本地路径来源的副本不参与比对**——要自动更新请用 npm 来源。

## 本地 checkout（改代码时用）

把 checkout 的**绝对路径**交给插件管理器：

```powershell
dsh plugin --profile web add D:\path\to\dsh-plugin-btw\codebase
```

它写的是 `"@pipefactory/dsh-plugin-btw": "link:D:/…/codebase"`，之后改代码不用重装。路径必须写绝对路径（相对路径会被拒：`plugin-manager: a local path must be absolute`）。也可以写成显式软链 `add "link:D:/path/to/dsh-plugin-btw/codebase"`，两种等价；重复执行是幂等的，若上一次用另一种来源装过，pnpm 会提示 `Replaced … from a different source`，可以忽略。

代价：checkout 挪位置或删掉，profile 就指向空，`/` 菜单里的「随问」消失，需要放回或重装。

## Git 地址（装未发布的提交）

仓库已公开：`https://github.com/pipefactory/dsh-plugin-btw`，匿名 HTTPS 就能装。插件管理器把参数原样转给 pnpm：

```powershell
# 显式 git+https
dsh plugin --profile web add "git+https://github.com/pipefactory/dsh-plugin-btw.git"

# GitHub 简写（走 codeload 的匿名 HTTPS）
dsh plugin --profile web add "github:pipefactory/dsh-plugin-btw"
```

要固定版本可以在 spec 后加 `#v0.7.0`（tag）或 `#<40 位 commit>`。**Git 来源的副本不参与插件页的版本探测**；要长期跟着更新走，用上面的 npm 来源。

SSH 只在你有已登记的 key 时需要：

```powershell
dsh plugin --profile web add "git+ssh://git@github.com:pipefactory/dsh-plugin-btw.git"
```

| 路线 | 检查 | 不满足时 |
|---|---|---|
| 匿名 HTTPS（默认） | `git ls-remote https://github.com/pipefactory/dsh-plugin-btw.git` | `ERR_PNPM_GIT_RESOLVE_FAILED`；多为网络/代理 |
| SSH（可选） | `git ls-remote git@github.com:pipefactory/dsh-plugin-btw.git` | 需要已登记的 key；沙箱里还可能是 `couldn't create signal pipe, Win32 error 5` |

`git@github.com:owner/repo.git`（SCP 写法）一定失败——pnpm 12 把 `github.com:` 当协议名，报 `ERR_PNPM_UNSUPPORTED_PROTOCOL`；`github:owner/repo` 简写走匿名 HTTPS，公开仓可用（私仓是 404）。

## 手动路线（插件管理器装不了时）

1. 把整个 checkout 放进 `<profile>/node_modules/@pipefactory/`，并**把目录名落成 `dsh-plugin-btw`**（即 `<profile>/node_modules/@pipefactory/dsh-plugin-btw/package.json` 存在）：

   ```powershell
   New-Item -ItemType Directory -Force "$env:USERPROFILE\.dsh\profiles\web\node_modules\@pipefactory" | Out-Null
   Copy-Item -Recurse <checkout> "$env:USERPROFILE\.dsh\profiles\web\node_modules\@pipefactory\dsh-plugin-btw"
   ```

   `<checkout>` 是这份代码所在目录（克隆后通常就叫 `dsh-plugin-btw`）。命令里显式写了目标名，源目录叫什么都不会装成 `codebase`。
2. 在 `<profile>/cordis.patch.yml` 末尾顶格追加：

   ```yaml
   - insert:
       - id: btw
         name: '@pipefactory/dsh-plugin-btw'
   ```

> **别混用**：走手动路线就不要再把包装进 `dsh.profile.bundles`，否则 `id: btw` 插两次，profile 加载失败（整个 GUI 白屏）。之前用一条命令装过的，先 `dsh plugin --profile web remove @pipefactory/dsh-plugin-btw`。手动路线也拿不到插件页的更新提示。

## 六条校验

1. 输入框敲 `/`：菜单里多一行「随问」（分叉图标）。
2. 敲 `/bt` 按 `Tab`：变成 `/随问` 胶囊；后面写问题回车，浮层卡片流式出答案。
3. 直接 `/btw 这里是什么模型`：卡片右上角胶囊显示当前会话模型名。
4. 点卡片页脚「附件」（短按）：`%TEMP%` 多一个 `btw-<会话短id>-<第几条>.md`，输入框多一张文件卡（不会自动发送）。
5. 对同一条**长按「附件」500ms**（或 `Shift+点击`）：浏览器下载目录多一个同名 `.md`；不写 `%TEMP%`、不挂输入框。挂了附件时内容末尾有 `## 附件` 清单。
6. 问完之后 `<DSH_HOME>/storages/btw/<会话 id>.jsonl` 多一行。

宿主侧自证：`POST /api/btw.ask` 带 `{"sessionId":"…","meta":true}` 返回诊断 JSON，其中 `version` 是本版插件版本号。

## 卸载

- 一条命令装的：`dsh plugin --profile web remove @pipefactory/dsh-plugin-btw`，重启 DSH、刷新页面；`dependencies` 与 `dsh.profile.bundles` 都会被摘掉。
- 手动路线装的：删掉 `cordis.patch.yml` 里的 `insert` 段，再删 `<profile>/node_modules/@pipefactory/dsh-plugin-btw`。

记录不自动删：想连记录一起清掉，删 `~/.dsh/storages/btw/` 整个目录。

## 已知边界

- 依赖宿主公开接口：`connection.fetch.register`、`sessions`、`llm`、`inputTriggers.registerSource`、`slots`、`conversation.createDrafts`、`conversation.input.for(actx).addAttachments`。DSH 大版本升级后若这些接口变了，插件要跟着改。
- 随问走独立 `llm` 请求、**不经过压缩管线**，上下文按模型基础窗口收预算；超长会话只带最近的、装得下的若干轮。
- 只对 Web GUI 生效。
- 路径安装是软链：checkout 挪位置后 profile 指向空，需要放回或重装。
- Git 地址与本地路径来源不参与插件页的版本探测与一键更新。
