# 安装

插件是纯 JS 包，**没有 npm 依赖，不需要编译**。完整版以仓库根目录 [`INSTALL.md`](https://github.com/pipefactory/dsh-plugin-btw/blob/main/INSTALL.md) 为准；本页是读者版速查。

## 前置

- 已装好 DSH（`dsh` 0.2.2-rc.5 验证过），知道 profile 名（常见 `web`），profile 目录在 `~/.dsh/profiles/<profile>/`（Windows：`%USERPROFILE%\.dsh\profiles\<profile>\`）。
- 包没上 npm 注册表（`private`），所以只写包名装不到；交给插件管理器的是**本地绝对路径**或 **Git 地址**。
- 路径安装不需要联网。

## 一条命令装

```powershell
dsh plugin --profile web add D:\my-playground\dsh-plugin-btw\codebase
```

跑完不用再手改 `<profile>/cordis.patch.yml`。这一步做了三件事：profile 的 `dependencies` 多一行 `"dsh-plugin-btw": "link:D:/…/codebase"`；`dsh.profile.bundles` 自动多一项 `dsh-plugin-btw`；宿主挂载该 bundle 时读包自带的 `cordis.patch.yml`，于是 `id: btw` 只有一处。

路径必须写绝对路径（相对路径会被拒：`plugin-manager: a local path must be absolute`）。也可以写成显式软链 `add "link:D:/my-playground/dsh-plugin-btw/codebase"`，两种等价；重复执行是幂等的，若上一次用另一种写法装过，pnpm 会提示 `Replaced … from a different source`，可以忽略。

核对：

```powershell
dsh --profile web --dump-config | Select-String -Context 1 'id: btw'
```

看到 `# == dsh-plugin-btw` / `- id: btw` 就行。

### 生效

重启 DSH（`dsh web`），或触发 profile patch 重载；然后**刷新浏览器页面**——浏览器半随插件下发，不刷新看不到新代码。

## 用 Git 地址装（另一台机器）

私有仓是 `git@github.com:pipefactory/dsh-plugin-btw.git`，命令写成：

```powershell
dsh plugin --profile web add "git+ssh://git@github.com/pipefactory/dsh-plugin-btw.git"
```

两条前提缺一条都会在 pnpm 那步失败：

| 前提 | 不满足时 |
|---|---|
| `git ls-remote git@github.com:pipefactory/dsh-plugin-btw.git` 能通 | `ERR_PNPM_GIT_RESOLVE_FAILED` + `git ls-remote failed`；沙箱里还可能是 `couldn't create signal pipe, Win32 error 5` |
| 配了 `git config --global url."git@github.com:".insteadOf "https://github.com/"`（pnpm 12 会改走 HTTPS，得让 Git 换回 SSH） | `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS` |

三种 Git 写法里，`git@host:owner/repo.git`（SCP 写法）一定失败——plugin manager 把这个 spec 原样转给 `pnpm add`，而 pnpm 12 把 `github.com:` 当协议名，报 `ERR_PNPM_UNSUPPORTED_PROTOCOL`；`github:owner/repo` 简写走匿名 HTTPS，私仓是 404。

## 手动路线（插件管理器装不了时）

1. 把整个 checkout 放进 `<profile>/node_modules/`，并**把目录名落成 `dsh-plugin-btw`**（即 `<profile>/node_modules/dsh-plugin-btw/package.json` 存在）：

   ```powershell
   Copy-Item -Recurse <checkout> "$env:USERPROFILE\.dsh\profiles\web\node_modules\dsh-plugin-btw"
   ```

   `<checkout>` 是这份代码所在目录（本工作区里是 `D:\my-playground\dsh-plugin-btw\codebase`）。命令里显式写了目标名，源目录叫什么都不会装成 `codebase`。
2. 在 `<profile>/cordis.patch.yml` 末尾顶格追加：

   ```yaml
   - insert:
       - id: btw
         name: 'dsh-plugin-btw'
   ```

> **别混用**：走手动路线就不要再把包装进 `dsh.profile.bundles`，否则 `id: btw` 插两次，profile 加载失败（整个 GUI 白屏）。之前用一条命令装过的，先 `dsh plugin --profile web remove dsh-plugin-btw`。

## 五条校验

1. 输入框敲 `/`：菜单里多一行「随问」（分叉图标）。
2. 敲 `/bt` 按 `Tab`：变成 `/随问` 胶囊；后面写问题回车，浮层卡片流式出答案。
3. 直接 `/btw 这里是什么模型`：卡片右上角胶囊显示当前会话模型名。
4. 点卡片页脚「附件」：`%TEMP%` 多一个 `btw-<会话短id>-<第几条>.md`，输入框多一张文件卡（不会自动发送）。
5. 问完之后 `<DSH_HOME>/storages/btw/<会话 id>.jsonl` 多一行。

宿主侧自证：`POST /api/btw.ask` 带 `{"sessionId":"…","meta":true}` 返回诊断 JSON，其中 `version` 是本版插件版本号。

## 卸载

- 一条命令装的：`dsh plugin --profile web remove dsh-plugin-btw`，重启 DSH、刷新页面；`dependencies` 与 `dsh.profile.bundles` 都会被摘掉。
- 手动路线装的：删掉 `cordis.patch.yml` 里的 `insert` 段，再删 `<profile>/node_modules/dsh-plugin-btw`。

记录不自动删：想连记录一起清掉，删 `~/.dsh/storages/btw/` 整个目录。

## 已知边界

- 依赖宿主公开接口：`connection.fetch.register`、`sessions`、`llm`、`inputTriggers.registerSource`、`slots`、`conversation.createDrafts`、`conversation.input.for(actx).addAttachments`。DSH 大版本升级后若这些接口变了，插件要跟着改。
- 随问走独立 `llm` 请求、**不经过压缩管线**，上下文按模型基础窗口收预算；超长会话只带最近的、装得下的若干轮。
- 只对 Web GUI 生效。
- 路径安装是软链：checkout 挪位置后 profile 指向空，`/` 菜单里的「随问」消失，需要按原路径放回或重装一次。
