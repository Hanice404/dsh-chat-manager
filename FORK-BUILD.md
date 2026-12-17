# Fork build 2.0.7 — 适配 DSH 0.3.0-rc.3

## 2.0.7 相对 2.0.6 的改动（仅元数据）

DSH 从 0.3.0-rc.1 升到 **0.3.0-rc.3**（Cordis 4.2.0 → **4.2.1**）。

- 升级指南 `v0.3.0-rc.1`（rc.1→rc.2）只有「电脑操作改为内置插件设置」；
  `v0.3.0-rc.2`（rc.2→rc.3）只有 Chat 预设工具、computer-use 技能、CUA 默认开启、CUA 原生构建清理四条。
  均不涉及本插件使用的接口。
- 运行时实测（`cordis_inspect`）：`connection.admit()` 签名与 `PeerAdmission` 不变；
  `workspace/session-activity` 事件仍在；2.0.6 在 rc.3 上已正常挂载（路由 401/405）。
- `package.json`：版本 `2.0.7`；`engines.dsh` `^0.3.0-rc.1` → `^0.3.0-rc.3`；
  `@deepseek-ai/cordis` peer `4.2.0` → `4.2.1`；7 个 `@deepseek-ai/dsh-client-*` peer `0.3.0-rc.1` → `0.3.0-rc.3`。
- `compatibility.json`：`releaseTargets` 增加 `0.3.0-rc.3`，`latestTested` 改为 `0.3.0-rc.3`。
- `src/`、`lib/client.js` 与 2.0.6 逐字节一致。

---

# Fork build 2.0.6 — 适配 DSH 0.3.0-rc.1

## 基线

在 2.0.5（基于 npm `dsh-chat-manager@2.0.4`）之上，按 DSH **0.3.0-rc.1** 的实际接口改造。

## 本次改动

### 1. 宿主：请求门禁换到 `connection.admit()`

DSH 0.3 移除了 `ctx.connection.requestRejection(req)`，改为：

```ts
admit(request: ConnectionTrustRequest): { readonly peer: PeerScope } | { readonly rejection: 401 | 403 | 503 }
```

`src/host/delete-session.mjs` 的 `hostRequestFence` 现在优先使用 `admit()`，把 `rejection`
原样返回给 HTTP 边界（401/403/503），`{ peer }` 视为放行；`requestRejection` 作为旧宿主的回退保留，
两者都不存在时仍然 fail-closed 返回 `false`。

### 2. 宿主：会话日志路径改由 `stat()` 快照解析

0.3 的 `sessionPersistence` 接缝只声明 `create/open/flush/stat/list`，不再承诺
`resolveCurrentLog()`。新增 `currentLogPath(persistence, sessionId, snapshot)`：

1. 优先 `snapshot.location.kind === 'jsonl'` 的 `snapshot.location.path`；
2. 回退到旧宿主的 `persistence.resolveCurrentLog(sessionId)`；
3. 两者都拿不到 → 返回 `undefined`，后续路径校验失败即拒绝删除（fail-closed）。

后端身份校验放宽为：**声明了 `name` 就必须是 `session-persistence-jsonl`**；未声明 `name` 时
只要求 `open`/`stat` 存在。真正的安全保证仍是路径三段式校验、格式校验、独占写句柄和前后身份比对。

### 3. 客户端：`ctx.contextMenus` → 遗留会话菜单 slot

0.3 的客户端服务表里已经没有 `contextMenus`（现有：layout / locale / sessions / slots / theme /
timer / uiWorkspace / workspaces）。会话菜单改回官方仍在提供的列表 slot：

```
sidebar.workspaces.session.menu.item      ("Legacy external Session menu rows … before the built-in Archive action")
```

注册项 `{ id: 'dsh-chat-manager.delete', order: 500 }`，组件沿用 `{ sessionId, displayTitle, useMenuOpenState, useWorkspaces }`
属性，仅在会话处于归档集合时渲染「永久删除」。客户端 `inject` 列表相应去掉 `contextMenus`。

### 4. 客户端：`sessions.refresh()` 兼容

0.3 的客户端 `sessions` 服务没有 `refresh()`；改为存在才调用，否则跳过（官方可观察量自行更新）。

### 5. 版本与兼容声明

| 项 | 2.0.5 | 2.0.6 |
| --- | --- | --- |
| `version` | `2.0.5` | `2.0.6` |
| `engines.dsh` | 无 | `^0.3.0-rc.1` |
| `@deepseek-ai/cordis` peer | `4.1.0` | `4.2.0` |
| 七个 `@deepseek-ai/dsh-client-*` peer | `0.2.2-rc.5 \|\| rc.4 \|\| rc.3` | `0.3.0-rc.1` |
| `compatibility.json` | rc.5 / rc.4 / rc.3 | `0.3.0-rc.1`（latestTested 同步） |

`engines.dsh` 存在时由它单独决定兼容性，DSH peer 依赖不再参与判定。

## 安装与验证

```powershell
$dsh = 'D:\Program Files\DSH\resources\runtime\cli\bin\dsh.cmd'
& $dsh plugin --profile desktop add 'file:E:\DeepSeek_Harness\APP\builds\2.0.6\dsh-chat-manager-2.0.6.tgz'
```

`dsh plugin add` 只完成依赖安装，**不会让运行中的宿主重新组合**；随后用插件管理器的
enable 动作（条目 `include:ui-workspace-session-delete`）才触发重载。

实测（DSH 0.3.0-rc.1，profile `desktop`）：

- 已装版本 `2.0.6`，`package.json` 与 `dsh.profile.bundles` 均含该插件；
- `POST /plugins/dsh-session-delete/archive-search` → **401**（插件自身的 `admit()` 门禁，
  说明新 API 路径生效；门禁失效会退化成 403）；
- `POST /plugins/dsh-session-delete/delete` → **401**；
- 未知路径 `/plugins/not-a-real-route/x` → **405**（对照）；
- 五个源文件 `node --check` 全部通过。

## 未验证 / 风险

- 客户端 UI 未做真实浏览器验收：`sidebar.workspaces.session.menu.item` 的组件属性、
  `ui.MenuItemButton` / `ui.Modal` / `ui.IconTrashOutlineRegular` 是否仍在
  `@deepseek-ai/dsh-client-ui-primitives` 中导出，只能靠刷新页面后的实际渲染确认。
- 未执行任何真实删除；删除路径（`admit` 之后的写句柄、`stat().location` 解析、隔离区）只做了静态校验。
- 同 profile 的 `dsh-notify-me@1.28.10` 被宿主判定与 0.3.0-rc.1 不兼容（要求
  `>=0.2.0-rc.1 <0.3.0-0`），下次启动会被拒绝加载，除非对其授予版本豁免或升级。
