# 安装

插件是纯 JS 包，**没有 npm 依赖，不需要编译**。完整版以仓库根目录 [`INSTALL.md`](https://github.com/pipefactory/dsh-plugin-btw/blob/main/INSTALL.md) 为准；本页是读者版速查。

## 前置

- 已装好 DSH（`dsh` 0.2.2-rc.5 验证过），知道 profile 目录：`~/.dsh/profiles/<profile>/`（Windows：`%USERPROFILE%\.dsh\profiles\<profile>\`，常见 `web`）。
- 不需要联网安装。

## 两步安装

### 1. 让 profile 能解析到这个包

任选其一：

- **拷贝**：把 `dsh-plugin-btw/` 整个放进 `<profile>/node_modules/`，即 `<profile>/node_modules/dsh-plugin-btw/package.json` 存在。
- **链接**：包放任意目录，在 `<profile>/package.json` 的 `dependencies` 加 `"dsh-plugin-btw": "link:/absolute/path/to/dsh-plugin-btw"`，执行一次 `npm install`；或 Windows 下 `cmd /c mklink /J node_modules\dsh-plugin-btw D:\plugins\dsh-plugin-btw`。

### 2. 在 profile 的 `cordis.patch.yml` 末尾追加挂载

```yaml
- insert:
    - id: btw
      name: 'dsh-plugin-btw'
```

顶格写 `- insert:`（它是新的列表项）。包自带的 `cordis.patch.yml` 就是这段内容。

> **不要**同时把它加进 profile `package.json` 的 `dsh.profile.bundles`：包自带 patch 与手写 `insert` 会产生重复 id `btw`，profile 加载失败。

### 3. 生效

重启 DSH（`dsh web`），或触发 profile patch 重载；然后**刷新浏览器页面**——浏览器半随插件下发，不刷新看不到新代码。

## 四条校验

1. 输入框敲 `/`：菜单里多一行「随问」（分叉图标）。
2. `/bt` 按 `Tab`：变成 `/随问` 胶囊；后面写问题回车，浮层卡片流式出答案。
3. 直接 `/btw 这里是什么模型`：卡片右上角胶囊显示当前会话模型名。
4. 点卡片页脚「附件」：`%TEMP%` 多一个 `btw-<会话短id>-<第几条>.md`，输入框多一张文件卡（不会自动发送）。

宿主侧自证：`POST /api/btw.ask` 带 `{"sessionId":"…","meta":true}` 返回诊断 JSON，其中 `version` 是本版插件版本号。

## 卸载

1. 删掉 `cordis.patch.yml` 里的 `insert` 段。
2. 删掉 `<profile>/node_modules/dsh-plugin-btw`（或 `dependencies` 里那行）。
3. 重启 DSH。想连记录一起清掉，删 `~/.dsh/storages/btw/` 整个目录。

## 已知边界

- 依赖宿主公开接口：`connection.fetch.register`、`sessions`、`llm`、`inputTriggers.registerSource`、`slots`、`conversation.createDrafts`、`conversation.input.for(actx).addAttachments`。DSH 大版本升级后若这些接口变了，插件要跟着改。
- 随问走独立 `llm` 请求、**不经过压缩管线**，上下文按模型基础窗口收预算；超长会话只带最近的、装得下的若干轮。
- 只对 Web GUI 生效。
