# WT-DMA 当前版本维护交接

这份文档面向接手日常维护、构建、发布和后续 M0～M7 开发的人。当前
目标已暂停；工作树保持为已提交、可回退的版本。没有把未测试的预览消费
实验留在代码里。

如果接手者完全没有 DMA 背景，先读 [从零实现交接](dma-from-zero-onboarding.md)，
再按本文的维护命令和发布边界操作。

## 接手基线

| 项目 | 当前值 |
| --- | --- |
| 仓库 | `D:/CodexWork/wt-replay-missile-warning` |
| 分支 | `codex/m3-doc-count-sync` |
| 远端 main | 交接时运行 `git ls-remote origin refs/heads/main` 核对 |
| 游戏绑定 | `aces-2.63.0.15`，x64 MSVC Release |
| 当前干净发布包 | `D:/CodexWork/releases/wt-product-20261218-139433e`（产品代码基线 `139433e`；之后仅有文档提交） |
| 发布包模式 | Observe，默认不打开设备和输入 |
| 工作树状态 | 交接时应先运行 `git status --short`，必须为空再构建 |

发布包的 ZIP SHA256 是
`71104c2a3f8e403ed2284ffc81d4b984b73ff3b2101b74e64e9c642cd8b23d65`，EXE
SHA256 是
`acd3d2d8998700dbe226640f47fc74bbaa4ad856ce16ddc20111951337ae91ec`。
当前提交主要是维护交接文档，没有改变产品代码；重新发布时仍以新包
manifest 的提交和哈希为准。

## 代码分层

- `wt-dma/src/app`：启动、唯一采集 owner、Session 调度、观察/回放边界。
- `wt-dma/src/transport`：DMA 读取器、代码 hash/租约/同帧证明、selected
  context/projectile/world/source 和导弹读取。
- `wt-dma/src/assist`：Weapon/Aim typed context、WE pixel/legacy 控制、
  prediction、proposal、设备会话和导弹缓存逻辑。
- `wt-dma/src/render`、`src/menu`、`src/geometry`、`src/cover`：绘制、菜单、
  几何和场景/碰撞观察。绘制开关不应决定 AIM 必需来源是否采集。
- `wt-dma/tests` 和各目录 `CMakeLists.txt`：合成契约和 WE reference 回归。
- `wt-dma/docs/STATUS.md`、`SUPPORT.md`、`LAUNCH.md`：当前状态、支持矩阵、
  构建/启动入口。`handoff/2026-12-18` 保存每次增量的证据和缺口。

PureDMA/WE 代码是参考或离线算法来源。只读反编译结果不能直接变成生产
能力；新字段必须先由当前游戏版本的唯一 DMA owner 实读，再进入能力表。

## 构建、测试和打包

使用现有 x64 build tree：

```powershell
cmake -S wt-dma -B D:/CodexWork/wt-replay-missile-warning-msvc `
  -G "Visual Studio 17 2022" -A x64 -DWT_ENABLE_AIM=ON -DBUILD_TESTING=ON
cmake --build D:/CodexWork/wt-replay-missile-warning-msvc --config Release --target wt_live -j 4
ctest --test-dir D:/CodexWork/wt-replay-missile-warning-msvc -C Release --output-on-failure
```

源码变更后按受影响目标缩小测试范围，但不得为了变绿删掉严格的来源、
父复核、租约、预算或竞态断言。当前最相关的回归名包括：

```text
selected_launch_diagnostics_regression
selected_launch_context_regression
selected_launch_projectile_regression
selected_launch_world_regression
selected_launch_source_regression
pixel_tracking_regression
device_session_regression
aim_context_regression
typed_prediction_regression
aim_solution_regression
missile_collector_regression
menu_regression
```

干净源码发布：

```powershell
pwsh -NoProfile -File wt-dma/tools/Package-Product.ps1 `
  -Build D:/CodexWork/wt-replay-missile-warning-msvc `
  -Output D:/CodexWork/releases/wt-product-<commit>
pwsh -NoProfile -File D:/CodexWork/releases/wt-product-<commit>/Start.ps1 `
  -Runtime D:/CodexWork/wt-dma/runtime `
  -LaunchDiagnostics Group -CheckOnly
```

`Package-Product.ps1` 要求 tracked 源码干净，会拒绝混合提交；输出目录和
同名 ZIP 必须不存在。发布包不含 runtime DLL、DMA 地址/凭据、菜单、模型、
原始游戏文件或 evidence。

## 运行与实机边界

只读探针使用本机忽略目录的 `local/Start-SourceProbe.ps1`，它会检查已知
owner、创建私有 evidence 目录并启动 Observe/Group。不要在已有 owner 时
再开第二个 DMA 进程。只读启动示例：

```powershell
& D:/CodexWork/wt-dma/local/Start-SourceProbe.ps1 `
  -Prefix maintenance-check -Duration 20
```

检查 `session.json` 的最终 `acquisition` 字段，不把滞后的 `status.json`
当作最终结果。不要打印完整原始 JSON；只提取有界计数、状态和时间。Live
模式、KMBox、物理按住、总开关、最终 preflight 和设备发送需要用户明确
配合，维护者不能因为 Observe/ACK/合成测试通过就自动开放能力。

## 已确认的当前能力

- `.15` core、selected context、projectile、world 和 source reader 有
  完整代码 hash、同 Memory/Frame/epoch/generation、原始租约和首末复核。
- BTR-82AT 专用只读轮次实读 20.049 秒：67 次 selected poll，20 个
  projectile/world 完整，20 个 selected bundle admitted，19 个 bundle
  frame 通过最终发布检查；0 输入、0 重连、0 计账异常。
- 普通 BTR 物理炮管路径另有正样本：WorldVerified、selected muzzle/actual
  axis 和角度配对通过；mechanical model、UI 对齐、响应和命中仍未验收。
- WE pixel/KMBox 主线、配置仓库、物理按住和不确定发送锁已保留。
- 导弹缓存/关系和静态 selector 诊断已接入；唯一“本车当前锁定”目标证据
  仍未闭合，因此告警不会凭稳定 key 或 tracking 值发布安全结论。

## 明确未完成的事情

1. `latest_preview` 尚未消费 selected group bundle；不要直接把 bundle 映射
   成物理炮口、desired 轴或控制权限。
2. actual/desired motor 的窄来源、UI sight 对齐、多炮口和主副武器切换
   仍需当前版本实读与逐类验收。
3. M1 慢跟随的收敛、过冲、机械滞后和分层性能尚未完成。
4. 飞机、直升机、舰炮、特殊武器、真正本车导弹锁定和全载具/全武器验收
   尚未完成。
5. M7 最终 legacy 清理、统一发布和完整支持矩阵仍未完成。

## 每次维护提交的流程

先 `git fetch origin main`，确认本地改动和远端状态；读 `AGENTS.md` 和
当前 `STATUS/SUPPORT/LAUNCH`。把来源、算法、控制和菜单改动拆成可回退的
小提交。先构建/跑受影响回归，再做一次有界 Observe 验证；记录实际分母、
无效原因、owner/输入状态和未闭合语义。只提交显式源码、测试、文档和
有界 handoff；提交后 `git push origin HEAD:main` 并用 `git ls-remote`
核验远端。不要 force-push，不要提交原始 DMA/身份/设备配置/凭据/二进制。

接手者的第一步不是重新做全套实机采样，而是核对远端提交、构建身份、
最近 handoff 和当前支持矩阵，再选择一个明确缺口继续。
