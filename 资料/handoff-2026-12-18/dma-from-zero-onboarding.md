# 从零开始实现 War Thunder DMA：现有资料整合交接

这份文档给没有 WT-DMA 背景的维护者使用。目标是先建立一个可信的、只读的当前游戏版本读取器，再逐步增加来源和功能。不要把旧版地址、WE 离线算法、单车样本或一次 ACK 当成新版本的生产能力。

## 1. 先建立正确的边界

项目的唯一 DMA acquisition owner 在 `wt-dma/src/app/session.cpp`。它负责连接 VMM/DMA、验证游戏进程和版本、读取 Frame、维护采集节奏和租约。其他模块只消费带有来源时间、Frame sequence/epoch、telemetry generation、身份和失效时间的不可变观察。

```text
游戏进程
  -> CodeGuard/VmmMemory + verify_build
  -> core Frame（本车、对象、相机、注册表、时间）
  -> transport reader（武器/炮管/弹药/世界/导弹）
  -> typed AimContext / WeaponSnapshot / capability
  -> prediction / target point / presentation
  -> Service final preflight
  -> KMBox DeviceSession（只有 Live 且所有门槛通过才可能发送）
```

绘制、菜单、WE reference 和 KMBox 都不是 DMA owner。AIM 的“能计算”也不等于“能控制”；控制还需要真实的 physical hold、当前目标、模型、来源、lease、最终 preflight、确认和不确定发送锁。

## 2. 资料入口顺序

按下面顺序阅读，不要从几十份历史 handoff 反推当前状态：

1. [STATUS](../../wt-dma/docs/STATUS.md)：当前版本、已确认能力和缺口。
2. [SUPPORT](../../wt-dma/docs/SUPPORT.md)：按载具/武器族区分枚举、预测、跟随和实机验收，四列不能互相代替。
3. [ARCHITECTURE](../../wt-dma/docs/ARCHITECTURE.md)：模块边界、Frame、typed context、控制和设备安全。
4. [LAUNCH](../../wt-dma/docs/LAUNCH.md)：CMake、打包、启动、Observe/Live、Home 和私有运行库边界。
5. [2026-12-18 任务书](../../wt-dma/docs/plans/2026-12-18-project-reorganization.md)：M0～M7 的完整定义和验收台账。
6. [维护交接](maintenance-handoff.md) 和 [任务交接摘要](task-transfer-summary.md)：当前提交、发布包、命令、实读证据和下一缺口。

## 3. 第一阶段：只读 DMA 最小闭环

### 3.1 准备环境

需要 Windows x64、Visual Studio 2022/MSVC、CMake、PowerShell 和已经配置好的本机 DMA/VMM runtime。runtime、内核镜像、游戏文件、设备配置和凭据不在 Git 仓库内；接手者必须通过安全渠道获得自己的合法运行环境，不能从源码猜测或提交这些文件。

```powershell
git clone https://github.com/Sitty1211/driver-source-review-history.git
cd driver-source-review-history
git checkout main
cmake -S wt-dma -B D:/CodexWork/wt-replay-missile-warning-msvc `
  -G "Visual Studio 17 2022" -A x64 `
  -DWT_ENABLE_AIM=ON -DBUILD_TESTING=ON
cmake --build D:/CodexWork/wt-replay-missile-warning-msvc `
  --config Release --target wt_live -j 4
```

### 3.2 先做无设备 CheckOnly

```powershell
pwsh -NoProfile -File wt-dma/tools/Package-Product.ps1 `
  -Build D:/CodexWork/wt-replay-missile-warning-msvc `
  -Output D:/CodexWork/releases/wt-product-<commit>
pwsh -NoProfile -File D:/CodexWork/releases/wt-product-<commit>/Start.ps1 `
  -Runtime D:/CodexWork/wt-dma/runtime -CheckOnly
```

预期结果：build identity 与 profile 哈希通过、`mode=Observe`、`observe_only=true`、`device_opened=false`。CheckOnly 不连接 DMA、不创建证据文件，也不打开 KMBox。

### 3.3 读代码的最小路径

- `wt-dma/include/wt/build_layout.hpp`：支持的游戏构建 ID 和布局选择。
- `wt-dma/src/host_capture/codeguard.cpp`：找到游戏、核对模块/代码身份。
- `wt-dma/src/app/session.cpp`：唯一 owner、Frame 采集、租约和 optional stage 调度。
- `wt-dma/src/transport/frame_reader.cpp` 及相关 reader：core 对象、相机、注册表和本车身份。
- `wt-dma/src/transport/launch.cpp`、`gun_selection.cpp`、`gun_motor.cpp`：当前炮管、actual/desired 机械来源和代码锚点。
- `wt-dma/src/transport/selected_launch_context.cpp`：selected nonordinary context 的 private parent、slot、group 和 physics proof。

新增字段时必须做到：代码 hash 双读、真实地址/宽度与 native 语义核对、同一 Memory/Frame/epoch/generation、原始 sampled time、依赖列表 final guard、失效和预算错误路径。public ready bool 或合成 tuple 不能 mint private proof。

## 4. 第二阶段：从一个字段到一个来源

每个新 reader 按以下小循环完成：

1. 先写静态语义和当前 `.15` code anchor，保留未知分支为拒绝。
2. 用地址重映射的合成 fixture 检查成功、缺失、变化、父替换、跨 Frame、超时、错误宽度和 final guard。fixture 不能冒充实机证据。
3. 编译受影响目标和对应 CTest；不要通过删断言或放宽租约来变绿。
4. 在唯一 owner 上做一次有界 Observe/Group 采集，记录实际分母、phase、requests/bytes、有效/无效、owner、输入状态和最终状态。
5. 只有动态同窗来源成功，才把该字段放入能力报告；没有成功就保持 `unknown`/`unavailable`，不把旧车或旧版本数据套过来。

推荐的现有来源顺序是：

```text
core context
  -> selected projectile（质量/口径/阻力/真实速度/环境/继承速度）
  -> selected world（成员资格/资源/炮口姿态/世界原点和轴）
  -> private AdmittedLaunchBundle（同窗只读计算参考）
  -> actual/desired motor + UI sight（仍待补齐）
  -> prediction / control（最后才考虑）
```

当前 `.15` 的 selected source 正样本记录在 [m4-source-only-live](m4-source-only-live.md)：20 个 projectile/world 完整观察和 20 个 admitted bundle，但 bundle 仍是 `control_ready=false`。它说明读取链闭合，不能说明物理炮口、desired 轴、屏幕对齐或控制。

## 5. 实时运行的安全顺序

### Observe/Group

只读来源诊断：

```powershell
& D:/CodexWork/wt-dma/local/Start-SourceProbe.ps1 `
  -Prefix onboarding-check -Duration 20
```

脚本会检查已知 owner；已有 owner 时不要启动第二个进程。最终证据读私有 `session.json` 的 `acquisition`，而不是只读中途的 `status.json`。不要打印完整 JSON、地址、玩家身份或设备信息。

### Live/KMBox

只有维护者已经确认当前来源、模型和用户授权时才进入 Live。Live 仍要求：

- 用户物理按住锁定键，松开立即停止；
- 当前目标、当前载具/武器/视图和模型全部匹配；
- source/target/Frame/epoch/generation 没有变化或过期；
- 最终 preflight 通过；
- 一次 proposal 至多一次实际发送和确认；
- 未确认、拒绝、过期或不确定发送绝不重放；
- DMA owner 仍唯一，且没有跨帧续租或从渲染缓存恢复旧命令。

新人阶段不应开启 Live、自动标定或 KMBox。先把 Observe 的来源证据做完。

## 6. 现有资料索引

### 当前代码/测试

- `wt-dma/include/wt/build_layout.hpp`：构建布局和 `.15` 入口。
- `wt-dma/src/transport/selected_launch_context.cpp`、`selected_launch_projectile.cpp`、`selected_launch_world.cpp`、`selected_launch_source.cpp`：当前 selected 链。
- `wt-dma/src/transport/selected_launch_diagnostics.cpp` 和对应 test：实际 poll、准备/动态、guarded/complete、bundle/publication 分母。
- `wt-dma/src/assist/prediction.cpp`、`aim_context.cpp`、`launch_source.cpp`：typed context、有效 bundle 和预测边界。
- `wt-dma/src/assist/service.cpp`、`device_session.cpp`、`pixel_preflight.cpp`：控制和设备最终边界。
- `wt-dma/tests/selected_launch_*_tests.cpp`、`aim_*_tests.cpp`、`pixel_tracking_tests.cpp`、`device_session_tests.cpp`：合成契约。

### 重要 handoff

- `m0-m7-build-boundaries.md`、`m7-install-components.md`：产品/reference/legacy 的打包边界。
- `m1-trigger-stage-evidence.md`、`m1-follow-cadence-review.md`：慢跟随和采集阶段诊断；没有凭空指定速度策略。
- `m2-aim-context.md`、`m2-typed-direct-kernel.md`、`m2-point-m3-control-boundaries.md`：typed context 和求解器边界。
- `m3-device-session.md`、`m3-control-proposal-host-protocol.md`、`m3-setup-profile-repository.md`、`m3-menu-config-next.md`：设备、模型、配置和菜单。
- `m4-btr-selector-readonly-observation.md`、`m4-selected-motor-static-closure.md`：`.15` selected/source 和 actual/desired motor 静态语义。
- `m4-world-parent-resource-reuse.md`、`m4-world-geometry-header-batch.md`、`m4-source-only-live.md`：世界来源优化、合批和真实正样本。
- `m5-platform-capability-contract.md`、`m5-selected-body-observation.md`：飞机/直升机/舰炮准备边界；没有把 body pose 当 airframe axis。
- `m6-warning-coverage-diagnostics.md`、`m6-selector-branch-closure.md`、`m6-target-consumer-closure.md`：导弹缓存、selector 分支和本车目标缺口。
- `m4-selected-control-next.md`：下一步 actual/desired/UI paired source 的精确条件；不要用 group world reference 代替 physical muzzle。

## 7. 不应直接搬运的旧资料

- `.44/.71` 和旧 `R*` 文档只能用来了解历史问题；不能把偏移或能力直接迁移到 `.15`。
- WE/PureDMA 反编译只提供算法或静态分支线索；没有当前 host 的同窗读和 code guard 就不能启用生产功能。
- 旧实机截图、ACK、一次车辆验证和回放结果不能证明全载具/全武器。
- 本机 `runtime/`、`local/`、`evidence/`、KMBox 配置、模型和原始 exe 不应提交，也不应复制进公开交接包。

## 8. 接手后的第一周建议

1. 只读 CheckOnly，确认自己的游戏版本/profile 与 `.15` 一致。
2. 构建 `wt_live` 和 selected 三个来源回归，确认没有本地环境污染。
3. 用 20 秒 Observe/Group 复现一次 source counts；只记录有界摘要。
4. 选择一个明确缺口：建议先实现严格的 selected bundle 只读 preview consumer，或补同 slot actual/desired motor source；不要同时改来源、求解、控制和菜单。
5. 新提交必须包含：代码/测试、受影响回归、必要 handoff、远端 hash 和未完成语义。完成后再由用户决定是否进行 Live/KMBox 验收。

这份文档和 `maintenance-handoff.md` 是维护入口；其余历史文件是证据，不能反向覆盖当前 STATUS/SUPPORT 的结论。
