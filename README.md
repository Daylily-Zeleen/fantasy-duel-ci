# fantasy-duel-ci

《幻想对决》的 CI 仓库：从私有源仓库 `Daylily-Zeleen/fantasy-duel` 拉取代码，在 CI 上构建、
测试与导出各平台产物。源仓库保持私有，本仓库只存放工作流。

## 必需配置

本仓库 Actions Secrets 需要：

| Secret | 说明 |
|---|---|
| `FANTASY_DUEL_SRC` | Fine-grained personal access token，仅授予 `Daylily-Zeleen/fantasy-duel` 的 **Contents: Read** |

子模块 `cpp/third/godot-cpp` 是公开仓库，由匿名身份拉取，不需要该 token。

源仓库不需要任何 secret 或工作流改动。

## 触发方式

源仓库是私有库，本仓库收不到它的 push 事件。因此由本仓库的 `Watch` 工作流主动轮询：

- `Watch` 每 10 分钟查一次源仓库 `master` 的最新提交。
- 若该提交还没有对应的 `Build` 运行，就 `workflow_dispatch` 触发 `Build`（构建 debug + release）。
- 去重依据 `Build` 的 run-name（含源提交 SHA），无需额外状态文件。

`Build` 也可以手动触发：Actions → `Build` → Run workflow，输入源仓库的 ref（分支/标签/提交）
与构建目标（debug / release / 两者）。手动触发不受 `Watch` 去重影响。

同一平台的运行串行化：新的 `Build` 取消正在进行的旧 `Build`；`Watch` 本身不重叠。

## 构建缓存

godot-cpp 的 SCons 内容寻址缓存存放在 `$SCONS_CACHE` 并持久化到 Actions Cache。缓存键绑定：

- godot-cpp 子模块提交
- `cpp/build_profile.json` 的哈希

绑定类裁剪或 godot-cpp 升级后缓存自动失效。

## 产物

`fantasy-duel-windows-x86_64`：`project/core/bin/windows` 中的 DLL（SConstruct 安装产物）。

## 注意

本仓库是公开仓库：Actions 日志与 artifact 对登录用户可见，而构建的源码来自私有仓库。
源仓库内容不宜公开时，需要把本仓库转为私有，或改用自托管 runner。

## 现有工作流

| 工作流 | 平台 | 说明 |
|---|---|---|
| `watch.yml` | — | 轮询源仓库，发现新提交就触发 `Build` |
| `build.yml` | Windows x86_64 | MSVC 构建 debug / release GDExtension |
