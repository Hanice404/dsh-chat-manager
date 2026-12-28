# dsh-chat-manager 2.1.3 · DSH 0.4.0-rc.1 兼容

在 2.1.2 基础上适配 **DSH 0.4.0-rc.1**（Cordis 4.3.0）。保留 2.1.x 全部功能：
会话右键菜单「**归档清理…**」（打开 `shell.overlay` 面板，2.1.1 的 hook 转发修复与 `PanelBoundary` 错误边界）、
「**永久删除**」、`settings.section` 设置页入口，以及宿主侧 `connection.admit()` 门禁 + `currentLogPath()` 解析。

## 本版改动（仅元数据与文档，运行代码零改动）

- `version`：`2.1.2` → **`2.1.3`**
- `engines.dsh`：`^0.3.0-rc.3` → **`^0.4.0-rc.1`**
- `@deepseek-ai/cordis` peer：`4.2.1` → **`4.3.0`**
- 7 个 `@deepseek-ai/dsh-client-*` peer：`0.3.0-rc.3` → **`0.4.0-rc.1`**
- `compatibility.json`：`releaseTargets` 增加 `0.4.0-rc.1`，`latestTested` 改为 `0.4.0-rc.1`
- `README.md` / `README.en.md` 安装版本改为 `2.1.3`；`FORK-BUILD.md` 增补 0.4 核对记录
- `src/`（4 个文件）与 `lib/client.js` 与 2.1.2 逐字节一致

## 为什么只是声明过期

DSH 0.4.0-rc.1 的 `engines.dsh` 检查拒绝了 2.1.2：bundle 行没有挂载（rows 为空），两条插件路由从 401 退化为 405。
对照 0.4.0-rc.1 自带升级指南（`v0.4.0-alpha.1` ~ `v0.4.0-alpha.3`、`v0.3.0-rc.4`）与运行时 `cordis_inspect` / asar 内源码逐项核对，
插件使用的接口均未发生破坏性变更：

| 插件使用的接口 | 0.4.0-rc.1 核对结果 |
| --- | --- |
| `connection.admit(req)` / `PeerAdmission` | 签名与 `{ peer } \| { rejection }` 类型不变 |
| `sessionPersistence.stat()`（`formatStatus` / `header` / `location.path`）、`open('write')`、`config.root` | 仍在；`resolveCurrentLog` 仍由 JSONL 后端提供 |
| `workspaceRegistry.archivedSessionIds` / `unarchiveSession` / `unpinSession` | 仍在 |
| `sessions.get`、`agents.get`、`webServer.register({kind:'exact'})` | 仍在 |
| `sessionQuery.searchSessions` / `filterEvents`（含 `SESSION_QUERY_SEARCH_DISABLED` 回退） | 仍在，`session-query-sqlite` 默认 `openAt: startup`；0.4 新增的 `ctx.sessionSearch` 是侧边栏的新路径，不影响本插件 |
| `workspace/session-activity` waterfall | 仍在 |
| 客户端 `sidebar.workspaces.session.menu.item` slot（`useMenuOpenState` / `useWorkspaces`）、`shell.overlay`、`settings.section` | 契约不变 |
| `ui.MenuItemButton` / `Modal` / `Button` / `IconTrashOutlineRegular` | 仍由 `dsh-client-ui-primitives` 导出 |
| 客户端 `sessions` 服务无 `refresh()` | 插件已做存在性判断（2.0.6 起） |

0.4 新增的 `SessionPersistence.capabilities()` / `reserveDeletion()`、`workspaceRegistry.deleteSession()`
是可选的新官方删除 API，本插件仍走自己经过验证的「独占写句柄 + 隔离区 + 身份复核」路径，不调用它们，不受影响。

## 安装

```powershell
$dsh = 'D:\Program Files\DSH\resources\runtime\cli\bin\dsh.cmd'
& $dsh plugin --profile desktop add "file:<下载路径>\dsh-chat-manager-2.1.3.tgz"
```

安装后在官方插件界面启用 `dsh-chat-manager`（或刷新页面 / 重启 DSH），会话右键菜单出现「归档清理…」与「永久删除」。

## 验证情况（本机 DSH 0.4.0-rc.1 / Cordis 4.3.0 / Windows）

- `dsh plugin --profile desktop add` 退出码 0，无兼容性拒绝；
- 启用 bundle 后插件挂载：`POST /plugins/dsh-session-delete/archive-search` → **401**、
  `POST /plugins/dsh-session-delete/delete` → **401**（插件自身 `admit()` 门禁），未知路径 `/plugins/not-a-real-route/x` → **405**；
- 安装文件 7/7 与构建目录哈希一致；5 个源文件 `node --check` 通过。

## 未验证 / 风险

- 未执行任何真实删除；未做浏览器内点击验证（客户端菜单/面板渲染需刷新页面后人工确认）。
- **永久删除不可撤销**，也不是安全擦除（不含外部附件、缓存、日志、备份、云端副本、非 JSONL 存储）。
- 仅接受「未加载 + 当前格式 + 本机 JSONL」的会话；未完成的清理会把目录保留在
  `<session-root 同级>/.dsh-session-delete-*` 隔离区。
- 0.4 改变了工作区存储（v3 环境）与内容搜索主路径；本插件只读取 `workspaces.items` / `archivedSessionIds`
  并在原 slot 渲染，按源码核对兼容，但未在 0.4 上做端到端 UI 验收。

## 资产校验 / Asset checksum

```
sha256  dsh-chat-manager-2.1.3.tgz  4cedee3f748ffe99ff34a07df91c3d48f60c8667f8f4ed551f9934b807aced6d
```

---

# dsh-chat-manager 2.1.3 · DSH 0.4.0-rc.1 compatibility

Built on 2.1.2 and adapted to **DSH 0.4.0-rc.1** (Cordis 4.3.0). All 2.1.x features are kept: the
session-menu **Archive cleanup…** entry opening the `shell.overlay` panel (with the hook-forwarding fix
and `PanelBoundary`), **Delete permanently**, the `settings.section` page, and the host-side
`connection.admit()` fence plus `currentLogPath()` resolution.

Changes (metadata and docs only; runtime code unchanged):

- `version` `2.1.2` → **`2.1.3`**
- `engines.dsh` `^0.3.0-rc.3` → **`^0.4.0-rc.1`**
- `@deepseek-ai/cordis` peer `4.2.1` → **`4.3.0`**
- the seven `@deepseek-ai/dsh-client-*` peers `0.3.0-rc.3` → **`0.4.0-rc.1`**
- `compatibility.json`: `releaseTargets` adds `0.4.0-rc.1`, `latestTested` becomes `0.4.0-rc.1`
- README install specs updated to `2.1.3`; `FORK-BUILD.md` records the 0.4 review
- all four `src/` files and `lib/client.js` are byte-identical to 2.1.2

Why only the declarations: DSH 0.4.0-rc.1 refused 2.1.2 through `engines.dsh` (bundle rows empty, both
plugin routes fell back from 401 to 405). Against the 0.4.0-rc.1 upgrade guides, runtime
`cordis_inspect` and the sources inside `app.asar`, every surface the plugin uses is unchanged:
`connection.admit()` / `PeerAdmission`; `sessionPersistence.stat()` (`formatStatus`, `header`,
`location.path`), `open('write')`, `config.root`, `resolveCurrentLog`; `workspaceRegistry.archivedSessionIds` /
`unarchiveSession` / `unpinSession`; `sessions.get`, `agents.get`, `webServer.register`; `sessionQuery.searchSessions` /
`filterEvents` with the `SESSION_QUERY_SEARCH_DISABLED` fallback (`session-query-sqlite` still defaults to
`openAt: startup`; the new 0.4 `ctx.sessionSearch` is the sidebar path and does not affect this plugin);
the `workspace/session-activity` waterfall; the client `sidebar.workspaces.session.menu.item` slot,
`shell.overlay`, `settings.section`, and the `dsh-client-ui-primitives` exports
`MenuItemButton` / `Modal` / `Button` / `IconTrashOutlineRegular`. The new 0.4
`SessionPersistence.capabilities()` / `reserveDeletion()` and `workspaceRegistry.deleteSession()` are
optional official APIs; this plugin keeps its own verified exclusive-handle + quarantine + identity
re-check deletion path and does not call them.

Verified on DSH 0.4.0-rc.1 (Cordis 4.3.0, Windows): `dsh plugin --profile desktop add` exits 0 with no
compatibility rejection; after enabling the bundle, `POST /plugins/dsh-session-delete/archive-search` and
`/delete` answer **401** behind the plugin's own `admit()` fence, an unknown path answers **405**; installed
files match the build hashes and all five sources pass `node --check`.

Not verified: no real deletion was performed, and the browser UI (menu items and overlay panel) was not
clicked through in 0.4. Permanent deletion is irreversible and is not secure erasure; only unloaded,
current-format local JSONL sessions are accepted, with an exclusive official write handle held through
the operation.
