# fantasy-duel-ci

《幻想对决》的 CI 仓库：从私有源仓库 `Daylily-Zeleen/fantasy-duel` 拉取代码，在 CI 上构建、
测试与导出各平台产物。源仓库保持私有，本仓库只存放工作流。

## 必需配置

本仓库 Actions Secrets 需要：

| Secret | 说明 |
|---|---|
| `FANTASY_DUEL_SRC` | Fine-grained personal access token，仅授予 `Daylily-Zeleen/fantasy-duel` 的 **Contents: Read** |

子模块 `cpp/third/godot-cpp` 是公开仓库，由匿名身份拉取，不需要该 token。

源仓库 `Daylily-Zeleen/fantasy-duel` 需要反向的一个 secret，用于提交后通知本仓库：

| Secret | 说明 |
|---|---|
| `FANTASY_DUEL_CI_DISPATCH` | Fine-grained personal access token，仅授予 `Daylily-Zeleen/fantasy-duel-ci` 的 **Actions: Read and write** |

## 触发方式

- 手动：Actions → `Build` → Run workflow，可指定源仓库的 ref（分支/标签/提交）与构建目标
  （debug / release / 两者）。
- 源仓库提交后触发：源仓库的 `.github/workflows/ci.yml` 在 push 时调用本仓库 `Build` 工作流的
  `workflow_dispatch`，传入该次提交的 SHA，因此构建的就是对应提交。
- 修改本仓库工作流文件时自动运行一次，用于验证工作流本身。

私有源仓库无法被本仓库的 `push` 感知：跨仓库触发必须由持有本仓库写权限的一方发起
（`workflow_dispatch` 需要 `Actions: write`）。因此，源仓库的 push 事件由源仓库自己的工作流转发。

同一平台的运行串行化：新运行会取消正在进行的旧运行。

## 构建缓存

godot-cpp 的 SCons 内容寻址缓存存放在 `$SCONS_CACHE` 并持久化到 Actions Cache。缓存键绑定：

- godot-cpp 子模块提交
- `cpp/build_profile.json` 的哈希

绑定类裁剪或 godot-cpp 升级后缓存自动失效。

## 产物

`fantasy-duel-windows-x86_64`：`project/core/bin/windows` 中的 DLL（SConstruct 安装产物）。

## 现有工作流

| 工作流 | 平台 | 说明 |
|---|---|---|
| `build.yml` | Windows x86_64 | MSVC 构建 debug / release GDExtension |
