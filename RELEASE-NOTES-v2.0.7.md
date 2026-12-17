# dsh-chat-manager 2.0.7 · DSH 0.3.0-rc.3 兼容

Fork 构建，基于 2.0.6。DSH 从 0.3.0-rc.1 升到 **0.3.0-rc.3**（Cordis 4.2.0 → **4.2.1**）后，
本版只更新版本与兼容性声明；`src/` 和 `lib/client.js` 与 2.0.6 逐字节一致。

## 兼容性核对

- rc.1 → rc.3 的升级说明只涉及电脑操作（CUA）改为内置插件设置、Chat 预设工具、CUA 默认开启和原生构建清理，不涉及本插件使用的接口。
- 运行时确认 `connection.admit()` 签名与 `PeerAdmission` 类型、`workspace/session-activity` 事件仍在；2.0.6 在 rc.3 上可正常挂载（插件路由 401，未知路径 405）。

## 本版改动

- `package.json`：版本 `2.0.7`；`engines.dsh` 改为 `^0.3.0-rc.3`；`@deepseek-ai/cordis` peer 改为 `4.2.1`；七个 `@deepseek-ai/dsh-client-*` peer 改为 `0.3.0-rc.3`。
- `compatibility.json`：`releaseTargets` 增加 `0.3.0-rc.3`，`latestTested` 改为 `0.3.0-rc.3`。
- `FORK-BUILD.md`：补充本版说明。

## 安装

从本 Release 下载 [`dsh-chat-manager-2.0.7.tgz`](https://github.com/Hanice404/dsh-chat-manager/releases/download/v2.0.7/dsh-chat-manager-2.0.7.tgz)，然后：

```powershell
$dsh = 'D:\Program Files\DSH\resources\runtime\cli\bin\dsh.cmd'
& $dsh plugin --profile desktop add 'file:<下载路径>\dsh-chat-manager-2.0.7.tgz'
```

`dsh plugin add` 只完成依赖安装；需要启用该插件条目或重启 DSH 后才会挂载。

卸载：

```powershell
& $dsh plugin --profile desktop remove dsh-chat-manager
```

## 验证情况

DSH 0.3.0-rc.3 / Cordis 4.2.1 / Windows，profile `desktop`：

- 安装 2.0.7 退出码 0，无兼容性拒绝；profile 的依赖与 bundles 均指向 `dsh-chat-manager-2.0.7`。
- 插件挂载后 `POST /plugins/dsh-session-delete/archive-search` → **401**，`POST /plugins/dsh-session-delete/delete` → **401**（插件自身的 `admit()` 门禁）。
- 未知路径 `/plugins/not-a-real-route/x` → **405**（对照）。
- 五个 JavaScript 源文件 `node --check` 全部通过；安装包内 19 个文件与构建目录逐一比对一致。

## 未验证与风险

- 客户端 UI 未做真实浏览器视觉验收，刷新后仍应实际确认归档菜单与设置入口正常渲染。
- 未执行任何真实删除。永久删除不可撤销，也不是安全擦除。
- 2.0.7 是面向 DSH 0.3.0-rc.3 的 2.0.x 兼容分支版本；仓库 `main` 上的 2.1.x 系列保持不动。

## 资产校验

```text
sha256  910fef1a8c95fb283251585ed741b0591253f446d9c66574f0e44df39b7bacf3  dsh-chat-manager-2.0.7.tgz
```

---

# dsh-chat-manager 2.0.7 (English summary)

Fork build based on 2.0.6. DSH moved from 0.3.0-rc.1 to **0.3.0-rc.3**, with Cordis moving from 4.2.0 to **4.2.1**. This release updates only version and compatibility metadata; `src/` and `lib/client.js` are byte-for-byte identical to 2.0.6.

Changes: version `2.0.7`; `engines.dsh: ^0.3.0-rc.3`; the Cordis peer is `4.2.1` and the seven DSH client peers are `0.3.0-rc.3`; `compatibility.json` adds `0.3.0-rc.3` and sets `latestTested` to it; `FORK-BUILD.md` records the review.

Verified on DSH 0.3.0-rc.3 / Cordis 4.2.1 on Windows (desktop profile): installation exited 0 without a compatibility rejection, both plugin routes answered 401 through the plugin's own `admit()` fence, an unknown path answered 405, all five JavaScript files passed `node --check`, and the 19 files in the tarball match the build directory. The browser UI was not visually re-tested and no real session deletion was performed. Permanent deletion is irreversible and is not secure erasure.

This is a 2.0.x compatibility-line release for DSH 0.3.0-rc.3; the newer 2.1.x line on `main` is left untouched.
