# 发布

版本线遵循 semver，tag 为 `vX.Y.Z`，与 `package.json.version` 一致。每个版本的完整记录在运营仓库的 `releases/<X.Y.Z>.md`（与 tag 同源），本页只做索引与规则说明。

## 当前索引

| 版本 | 日期 | 类型 | 摘要 |
|---|---|---|---|
| — | — | — | 尚无条目 |

> 说明：源码 v0.4.26 目前只存在于运营工作区的只读快照中，尚未入库；代码入库**不算发版**，首个条目等真实发布时补。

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

安装基线：DSH `0.2.2-rc.5`、Node `26.4.0`、Web GUI。完整矩阵见 [兼容矩阵](https://github.com/pipefactory/dsh-plugin-btw/blob/main/docs/compatibility.md)；`docs/` 尚未入库前，以运营仓库本地版本为准。
