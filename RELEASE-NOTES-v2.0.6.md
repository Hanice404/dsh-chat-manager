# dsh-chat-manager 2.0.6 · DSH 0.3.0-rc.1 兼容

Fork 构建。在 2.0.5（基线 npm `dsh-chat-manager@2.0.4`）之上，按 DeepSeekRuntime **0.3.0-rc.1** 的实际
接口完成适配。

## 为什么必须改

0.3.0 移除了本插件依赖的三处接口：

| 变化 | 后果 |
| --- | --- |
| `ctx.connection.requestRejection(req)` 移除，改为 `admit(request): { peer } \| { rejection: 401 \| 403 \| 503 }` | 旧的请求门禁全部 fail-closed，删除与搜索接口会被一律拒绝 |
| 客户端 `ctx.contextMenus` 服务移除 | 会话右键菜单项不再注册，删除入口消失 |
| `sessionPersistence` 接缝不再声明 `resolveCurrentLog()`；`@deepseek-ai/cordis` 升至 `4.2.0` | 删除前的路径解析会判定为不支持的存储 |

## 本版改动

1. **请求门禁**：`hostRequestFence` 优先使用 `connection.admit()`，`{ peer }` 视为放行、`{ rejection }`
   原样返回给 HTTP 边界；保留 `requestRejection` 作为旧宿主回退；两者都不存在时仍 fail-closed。
2. **会话日志路径**：新增 `currentLogPath()`，优先读取 `stat()` 快照的 `location.path`，回退
   `resolveCurrentLog()`，两者都不可用即让后续路径校验失败（拒绝删除，不触碰任何文件）。
3. **客户端菜单**：改回官方仍在提供的 `sidebar.workspaces.session.menu.item`（列表 slot，渲染在内建
   Archive 动作之前），客户端 `inject` 去掉 `contextMenus`。
4. **`sessions.refresh()`**：0.3 客户端服务无此方法，改为存在才调用。
5. **版本声明**：`2.0.6`；新增 `engines.dsh: "^0.3.0-rc.1"`；`@deepseek-ai/cordis` peer 改 `4.2.0`；
   七个 `@deepseek-ai/dsh-client-*` peer 改 `0.3.0-rc.1`；`compatibility.json` 的
   `releaseTargets` / `latestTested` 指向 `0.3.0-rc.1`。存在 `engines.dsh` 时由它单独决定兼容性，
   DSH peer 依赖不再参与判定。

运行逻辑的其余部分（路径三段式校验、格式校验、独占写句柄、前后身份比对、隔离区与部分完成上报）
未改动。

## 安装

```powershell
$dsh = 'D:\Program Files\DSH\resources\runtime\cli\bin\dsh.cmd'
& $dsh plugin --profile desktop add 'file:<下载路径>\dsh-chat-manager-2.0.6.tgz'
```

`dsh plugin add` 只完成依赖安装，不会让运行中的宿主重新组合；之后需要在插件管理器里对该条目执行一次
启用（条目 id `include:ui-workspace-session-delete`）或重启 DSH，插件才会挂载。

卸载：

```powershell
& $dsh plugin --profile desktop remove dsh-chat-manager
```

## 验证情况

DSH 0.3.0-rc.1 / Cordis 4.2.0 / Windows，profile `desktop`：

- `dsh plugin add` 通过依赖与兼容性校验，退出码 0；
- 插件挂载后 `POST /plugins/dsh-session-delete/archive-search` → **401**、
  `POST /plugins/dsh-session-delete/delete` → **401**（插件自身的 `admit()` 门禁；
  门禁失效时会退化为 403，故 401 证明新 API 路径生效）；
- 未知路径 `/plugins/not-a-real-route/x` → **405**（对照，排除假阳性）；
- 五个源文件 `node --check` 全部通过。

## 未验证与风险

- 客户端 UI 未做真实浏览器验收：`sidebar.workspaces.session.menu.item` 的组件属性、
  `ui.MenuItemButton` / `ui.Modal` / `ui.IconTrashOutlineRegular` 是否仍由
  `@deepseek-ai/dsh-client-ui-primitives` 导出，只能由实际渲染确认。
- 未执行任何真实删除。删除路径在 0.3 上的写句柄、`stat().location` 解析、隔离区流程只做了静态校验。
- **永久删除不可撤销**，也不是安全擦除：不含外部附件、缓存、日志、备份、云端副本、非 JSONL 存储。
- 未完成的清理会把会话目录保留在 `<session-root 同级>/.dsh-session-delete-*` 隔离区。

---

# English summary

Fork build of `dsh-chat-manager` 2.0.6 on top of 2.0.5 (baseline: npm `dsh-chat-manager@2.0.4`),
adapted to DeepSeekRuntime **0.3.0-rc.1**.

0.3.0 removed three surfaces this plugin used: `connection.requestRejection(req)` is replaced by
`admit(request): { peer } | { rejection }`, the client `ctx.contextMenus` service is gone, and
`sessionPersistence` no longer declares `resolveCurrentLog()` (`@deepseek-ai/cordis` moved to 4.2.0).

Changes: the request fence now uses `connection.admit()` with `requestRejection` kept as a legacy
fallback and fail-closed otherwise; the transcript path is read from the `stat()` snapshot first with
`resolveCurrentLog()` as fallback; the client menu registers on the still-supported
`sidebar.workspaces.session.menu.item` slot; `sessions.refresh()` is called only when present; version
is 2.0.6 with `engines.dsh: ^0.3.0-rc.1`, cordis peer 4.2.0 and client peers 0.3.0-rc.1.

Verified on DSH 0.3.0-rc.1 (Cordis 4.2.0, Windows): the package installs without a compatibility
rejection, both HTTP routes answer `401` through the plugin's own `admit()` fence, an unknown path
answers `405`, and all five source files pass `node --check`. The browser UI was not visually
verified, and no real deletion was performed.

Permanent deletion is irreversible and is not secure erasure.
