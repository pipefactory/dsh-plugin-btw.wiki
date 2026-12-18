# 发布

版本线遵循 semver，tag 为 `vX.Y.Z`，与 `package.json.version` 一致。每个版本的完整记录在运营仓库的 `releases/<X.Y.Z>.md`（与 tag 同源），本页只做索引与规则说明。

## 当前索引

| 版本 | 日期 | 类型 | 摘要 |
|---|---|---|---|
| 0.15.0 | 2026-12-19 | minor | btw 浮框按会话绑定（#64）+ 卡片追问自动成链（#62）：A 开框切 B 不可见、回 A 恢复原问答/版本；A 流式中切 B 后台续跑、B 中提问不取消 A；关闭只隐藏不中止；追问真正发出时自动清段尾并延续链。GitHub/tag/Release 与 npm 0.15.0 已发布，真实 `web` profile 经插件管理服务 HMR 更新到 0.15.0，`verify-release.py --version 0.15.0` 10 pass / 0 warn / 0 fail |
| 0.14.0 | 2026-12-16 | minor | 选区「随问」/卡片「追问」回填 `/随问` 命令胶囊 + 宿主引用胶囊，回车仍为纯文本（保留自动空格）；GitHub/tag/Release 与 npm 0.14.0 已发布，真实 3080 GUI 从 0.13.0 经插件页原地更新验收通过（主对话回填、卡片追问、刷新恢复） |
| 0.13.0 | 2026-12-15 | minor | 主对话选区随问：宿主选区胶囊「引用文本」后多「随问」→ 该会话输入框 `/随问` 胶囊 + 所选文字、焦点末尾、不自动发送；输入框忙时顶部告警并保留选区/草稿；GitHub/tag/Release 与 npm 0.13.0 已发布，真实 GUI 从 0.12.0 热更新验收通过（主会话、拒绝告警、刷新恢复） |
| 0.12.0 | 2026-12-15 | minor | 选中答案文字可追问：选区下方「追问」→ `/随问` 胶囊 + 所选文字、焦点末尾、不自动发送；GitHub/tag/Release 与 npm 0.12.0 已发布，真实 GUI 从 0.10.1 热更新验收通过 |
| 0.11.0 | 2026-12-10 | minor | 新随问默认标为段尾，取消段尾即恢复追问；tag/Release 与 npm 0.11.0 均已发布；真实 GUI 未单独验收（真实 profile 直接升 0.12.0） |
| 0.10.1 | 2026-12-05 | patch | 版本条单版 1/1、16px medium 四键、空草稿 `←/→`；`apply()` 每次覆盖旧 style，热更新不必硬刷；GitHub/tag/Release 与 npm 0.10.1 已发布；真实 GUI 热更新验收通过 |
| 0.10.0 | 2026-12-05 | minor | 随问支持切换重试产生的答案版本：E2 版本条、只读切版、`btw.attempts`、`-v<k>` 导出名；GitHub/tag/Release 与 npm 0.10.0 已发布；真实 GUI 待强刷验收 |
| 0.9.0 | 2026-12-04 | minor | 「附件」键长按/Shift+点击下载 markdown（问题 + 答案 + 附件清单），短按保持挂输入框；GitHub/tag/Release 与 npm 0.9.0 已发布；维护者真实 GUI 验收通过 |
| 0.8.0 | 2026-12-03 | minor | 随问原地重试：覆盖当前记录、旧答案进 `attempts`、附件按 durable ref 重放、错误态统一；GitHub/tag/Release 与 npm 0.8.0 已发布 |
| 0.7.1 | 2026-11-30 | patch | 修复 0.7.0 的客户端模块 id 回归：`/` 菜单与 `/bt` 恢复「随问」 |
| 0.7.0 | 2026-11-30 | minor | 发布到 npm（`@pipefactory/dsh-plugin-btw`）：插件管理器原生探测版本、一键更新、失败回滚；已被 0.8.0 取代，2026-12-03 deprecated |
| 0.6.1 | 2026-11-30 | patch | 插件管理器显示中文名「随问（btw）」：locale 元数据随包发布 |
| 0.6.0 | 2026-11-30 | minor | 随问可带输入框附件：文本文件内联进 prompt、图片成图片块、记录摘要与导出附录 |
| 0.5.0 | 2026-11-29 | minor | 随问可单独选模型与思考强度（齿轮菜单、全局默认、warning） |
| — | — | — | 尚无更早的正式条目 |

> 说明：源码 v0.4.26 只存在于运营工作区的只读快照中；v0.5.0 是首个入库版本（tag 已推送）。v0.6.0 已通过 PR #10 合并（merge `6bd93bb2`）并推送 tag `v0.6.0`；GitHub Release 页面已创建（非 draft）。v0.6.1 已通过 PR #14 合并（merge `def0dfd5`）、推送 tag `v0.6.1` 并创建 Release。v0.7.0 已通过 PR #16 合并（merge `33c324a`）、推送 tag `v0.7.0`、创建 Release，并发布到 npm（首次发布经 npm staged publishing 批准，`0.0.0-stage` 是 npm 的占位版本）；但 0.7.0 有客户端模块 id 回归，`/` 菜单没有「随问」。v0.7.1 已通过 PR #21 合并（merge `dad4afb3`）、推送 tag `v0.7.1`、创建 Release，发布到 npm（`latest` = 0.7.1）；已在本机用插件页从 0.7.0 更新到 0.7.1，菜单恢复。v0.14.0 已通过 PR #61 合并（merge `e92a4c1`）、推送 annotated tag `v0.14.0`（tag object `79bbba24`）、创建 GitHub Release，并发布 npm `@pipefactory/dsh-plugin-btw@0.14.0`（`latest=0.14.0`）；真实 3080 GUI 从 0.13.0 经插件页原地更新到 0.14.0（未手动刷新，提示「已更新到 0.14.0 新版本已经开始运行」），验证主对话选区「随问」与卡片「追问」回填 `/随问` + 宿主引用胶囊、回车为纯文本问题并保留自动空格、F5 后两胶囊恢复且仍按纯文本随问。v0.8.0 已通过 PR #27 合并（merge `8a07afc`）、推送 annotated tag `v0.8.0`（tag object `5f0897e`）、创建 GitHub Release，并发布 npm `@pipefactory/dsh-plugin-btw@0.8.0`（`latest=0.8.0`；维护者 web 2FA）。0.7.0 已于 2026-12-03 在 npm 上标记 deprecated（消息指向 0.8.0）。v0.9.0 已通过 PR #31 合并（merge `6848f5e`）、推送 annotated tag `v0.9.0`（tag object `0debe90`）、创建 GitHub Release，并发布 npm `@pipefactory/dsh-plugin-btw@0.9.0`（`latest=0.9.0`；维护者 web 2FA）；维护者在真实 GUI 验收通过。v0.10.1 已通过 PR #43 合并（merge `65287ba`）、推送 annotated tag `v0.10.1`（tag object `cc1702d`）、创建 GitHub Release，并发布 npm `@pipefactory/dsh-plugin-btw@0.10.1`（`latest=0.10.1`）；真实 GUI 从 0.10.0 热更新（不硬刷）验收通过。v0.11.0 已通过 PR #47 合并（merge `ae26167`）、推送 annotated tag `v0.11.0`（tag object `7d2f6f4`）、创建 GitHub Release，并发布 npm 0.11.0；真实 GUI 未单独验收（真实 profile 直接升到 0.12.0）。v0.12.0 已通过 PR #53 合并（merge `5d776f2`）、推送 annotated tag `v0.12.0`（tag object `8e402d5`）、创建 GitHub Release，并发布 npm `@pipefactory/dsh-plugin-btw@0.12.0`（`latest=0.12.0`）；真实 3080 GUI 从 0.10.1 经插件页更新到 0.12.0（无刷新），选中追问、焦点末尾、不自动发送、回车发送、正常刷新恢复胶囊均通过。

## 发版规则

1. 代码合入 `main`，`package.json.version` 递增。
2. 在运营仓库写 `releases/<X.Y.Z>.md`：变更、兼容性、验证清单、回滚。
3. `git tag vX.Y.Z` 并推送 tag。
4. 本页索引加一行，`npm run wiki:push`。
5. 关闭相关 issue（`status: done` 并补关闭记录），`npm run issues:push`。

## 版本类型

| 类型 | 判定 |
|---|---|
| `patch` | 修复缺陷、调参、文案；数据格式与接口不变 |
| `minor` | 新增能力；旧记录仍可读；宿主接口不变 |
| `major` | 宿主要求的公开接口变化，或 jsonl 格式不兼容 |

## 兼容性

安装基线：DSH `0.2.2-rc.5`、Node `24.12.0`、Web GUI。每个版本的兼容性、验证清单与回滚写在对应 release note（运营仓库 `releases/<X.Y.Z>.md`，随 tag 维护）；本页只做索引。
