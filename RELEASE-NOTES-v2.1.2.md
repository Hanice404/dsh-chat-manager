# dsh-chat-manager 2.1.2 · DSH 0.3.0-rc.3 兼容

在 fork `main` 的 **2.1.1**（macOS / DSH 0.2.2-rc.5）基础上，做 **DSH 0.3.0-rc.3**（Cordis 4.2.1）适配。
保留 2.1.x 全部新功能：会话菜单「**归档清理…**」+ `shell.overlay` 面板（含 `PanelBoundary` 错误边界
与 hooks 转发修复），以及 `settings.section` 设置页入口。

## 相对 2.1.1 的改动

- **宿主请求门禁**：0.3 移除了 `connection.requestRejection(req)`，改用 `connection.admit(req)`：
  `{ peer }` 放行、`{ rejection }` 原样返回 401/403/503；旧 API 保留为回退；都没有则 fail-closed。
- **会话日志路径**：0.3 的 `sessionPersistence` 接缝不再声明 `resolveCurrentLog()`；优先读
  `stat()` 快照的 `location.path`，回退 `resolveCurrentLog()`，都拿不到即拒绝删除（不触碰文件）。
- **客户端菜单迁移**：0.3 移除了 `ctx.contextMenus` 客户端服务；「归档清理…」「永久删除」两项
  改挂到官方仍保留的 `sidebar.workspaces.session.menu.item` 列表 slot
  （id `dsh-chat-manager.archive-cleanup` order 490、`dsh-chat-manager.delete` order 500），
  客户端 `inject` 去掉 `contextMenus`。
- **`sessions.refresh()`**：0.3 客户端服务无此方法，存在才调用。
- **元数据**：`version` `2.1.2`；`engines.dsh` `^0.3.0-rc.3`；`@deepseek-ai/cordis` peer `4.2.1`；
  7 个 `@deepseek-ai/dsh-client-*` peer `0.3.0-rc.3`；`compatibility.json` 增加 `0.3.0-rc.3`
  并设为 `latestTested`；README 安装版本同步为 2.1.2。

宿主 `src/` 与 2.0.7（已验证的 0.3 适配）一致；其余 2.1.1 代码未动。

## 兼容性依据

- 0.3.0 升级指南 `v0.3.0-rc.1`、`v0.3.0-rc.2`、`v0.3.0-alpha.1` 各条（电脑操作改内置设置与默认开启、
  Chat 预设工具、`client-ui-rewind` 移除等）均不涉及本插件使用的接口。
- 运行时 `cordis_inspect` 实测（0.3.0-rc.3）：`connection.admit()` 与 `PeerAdmission` 类型未变；
  `workspace/session-activity` waterfall 事件仍在。
- 安装后路由探针（本机 `desktop` profile）：
  `POST /plugins/dsh-session-delete/archive-search` → **401**（插件自身认证门禁）、
  `/delete` → **401**、未知路径 → **405**（对照）。

## 安装

```powershell
$dsh = 'D:\Program Files\DSH\resources\runtime\cli\bin\dsh.cmd'
& $dsh plugin --profile desktop add "file:<下载路径>\dsh-chat-manager-2.1.2.tgz"
```

安装后刷新页面；会话右键菜单出现「归档清理…」与「永久删除」。卸载：
`& $dsh plugin --profile desktop remove dsh-chat-manager`（不会删除任何会话）。

## 已知限制与风险

- **永久删除不可撤销**，也不是安全擦除（不含外部附件、缓存、日志、备份、云端副本、非 JSONL 存储）。
- 仅接受「未加载 + 当前格式 + 本机 JSONL」的会话；删除期间持有官方独占写入句柄并复核身份。
  未完成的清理会把目录保留在 `<session-root 同级>/.dsh-session-delete-*` 隔离区。
- 本次发布**未执行真实删除测试**；客户端菜单迁移为静态改造，需在界面刷新后确认菜单项与面板渲染。
- 目标环境为本机 DSH 0.3.0-rc.3 / Windows；未在 macOS / 0.2.2-rc.5 重新验收（那由 2.1.1 覆盖）。

## 资产校验 / Asset checksum

```
sha256  dsh-chat-manager-2.1.2.tgz  88382fe28813174474b35f6d35aaf038075d9741d5a00f29fbbc86309d4670cc
```

---

# dsh-chat-manager 2.1.2 · DSH 0.3.0-rc.3 compatibility

Built on fork `main` **2.1.1** (macOS / DSH 0.2.2-rc.5) and adapted to **DSH 0.3.0-rc.3** (Cordis 4.2.1).
All 2.1.x features are kept: the session-menu **Archive cleanup…** entry opening a `shell.overlay`
panel (with the `PanelBoundary` error boundary and the hook-forwarding fix), plus the
`settings.section` settings page.

Changes versus 2.1.1:

- Host request fence now uses `connection.admit(req)` (`{ peer }` admits, `{ rejection }` is passed
  through), keeping `requestRejection` as a fallback and failing closed otherwise.
- The transcript path is read from the `stat()` snapshot's `location.path` first, falling back to
  `resolveCurrentLog()`, which the 0.3 persistence seam no longer declares.
- DSH 0.3 removed the `ctx.contextMenus` client service; the two menu entries now register on the
  still-supported `sidebar.workspaces.session.menu.item` slot (`dsh-chat-manager.archive-cleanup`
  order 490 and `dsh-chat-manager.delete` order 500), and `contextMenus` is dropped from `inject`.
- `sessions.refresh()` is called only when present (absent in the 0.3 client sessions service).
- Version `2.1.2`; `engines.dsh` `^0.3.0-rc.3`; cordis peer `4.2.1`; the seven
  `@deepseek-ai/dsh-client-*` peers `0.3.0-rc.3`; `compatibility.json` records `0.3.0-rc.3` as
  `latestTested`; README install specs updated.

Compatibility evidence: no 0.3.0 upgrade-guide item touches the surfaces this plugin uses
(`cordis_inspect` confirmed `connection.admit()` / `PeerAdmission` unchanged and the
`workspace/session-activity` waterfall event still present on 0.3.0-rc.3). After installation the
archive-search and delete routes answer `401` behind the plugin's own fence and an unknown path
answers `405`.

Permanent deletion is irreversible and is not secure erasure; only unloaded, current-format local
JSONL sessions are accepted, with an exclusive official write handle held through the operation. No
real deletion test was run for this release. Target: DSH 0.3.0-rc.3 on Windows (macOS / 0.2.2-rc.5
was covered by 2.1.1).
