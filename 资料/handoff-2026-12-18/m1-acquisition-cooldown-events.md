# M1：AIM 采集冷却事件诊断

日期：2026-12-18。基线：`ad46154`。本项只记录已有采集调度，不调整调度、来源租约、WE 控制或输入策略，不宣称已定位实际慢跟随原因。

## 实现与边界

`AimAcquisitionDiagnostics` 是 worker 所有的纯有界事件组件；输入均为调用方明确提供的 host monotonic 时间、原始 frame 的 sequence/epoch/generation/采集起止时间和宿主已执行的调度决定。无设备、文件、时钟读取、来源续租或新 DMA owner，也不返回采样许可或计算新的 `next_aim_ns`。不记录实体、武器、设备地址或身份原值。

Session 在原来的 `noncollision AIM work >20ms → aim_finished+100ms` 分支记录事件；原条件、普通25ms采样间隔、100ms冷却与原始控制门槛保留。每次 attempt 记录 total/collision/noncollision work、原 cooperative read budget 与 expired 标记、normal/scheduled deadline、原始 source frame 时间、触发时 carrier age、base/final publication 事实和 calibration priority。诊断显示 host 条件是否一致，但不替代宿主决定。

后续每个真正被执行的调度检查，分别记录：deadline 尚未到的机会数；仍在普通采样间隔内的重叠；projectile turn/optional budget 的独立重叠；普通间隔已过且没有其他 gate 时的 cooldown-only skip；deadline 已到但其他 gate 仍阻止尝试的机会。相同 iteration 不重复累计。这些是被观察的调度机会和首末时刻，不是积分暂停时长；多项 gate 重叠也不强行选一个作为根因。

下一次真实 attempt 独立闭合事件，报告实际 start/finish→resume gap、scheduled deadline→resume overshoot；没有下一次尝试时保留 awaiting，停机/断连/disable/换调度/verified rebind 单独闭合为 interrupted，不能把计划等待时长当作实际恢复。事件只保留最近16项，有累计/淘汰计数；计数使用 saturating uint64。run 只在成功版本核验后的 bind/rebind epoch 起点开始，run 计数重置、session 累计保留；同 epoch 的状态抽样不建立新 run，跨 run 不关联旧的待恢复事件。

诊断位于顶层 `aim_acquisition_diagnostics`，无需改配置或再次标定。逐次更新只有固定计数和有界事件，普通 JSON 发布最多20Hz，冷却触发、disable、verified run 起点和run结束强制发布。序列化在原 `aim_finished` 时刻之后，避免将这份报告的构造计为触发它的 AIM work；run结束保存最终完整累计。

## 如何解读

`cooldown_events >0` 仅证明该分支被执行；`cooldown_only_skip_opportunities >0` 证明有实际调度机会单独被该 deadline 拦截；`resumed_ns` 才证明后续采样确实恢复。仍需将这些原时刻与现有30秒 `diagnostic_window` 的 source/target/profile持续时间、pause reasons、dispatch/API cadence、pixel error 和 actual/desired axes 对齐，才可评估是否与来源间断或慢跟随重合。该诊断不把冷却计划直接等同于 source expiry，也不把 ACK 或按住当作机械响应证据。

## 验证

新增纯 `aim_acquisition_diagnostics_regression` 检查事件累计、重叠 gate、重复观察、原 frame 时间/预算、scheduled 与 observed gap 分离、恢复/中断、跨run重置、错误时钟、宿主决定保留和16项容量/累计淘汰。生产插桩与组件使用同一实现，不另写日志镜像。root 统一 MSVC 构建新目标通过，定向 CTest **1/1、75项纯检查通过**（测试0.05秒，CTest总0.06秒）；定向 `git diff --check` 通过。随后与 selector prebranch 增量统一完成 Release 产品链接；后者两项相关回归通过（context769、source197检查，0.13秒）。

本组件未启动产品、DMA 或 KMBox，未发送输入、未改私有配置/模型、未独立构建或提交推送。root 本轮的20秒旧版只读 baseline 不包含新诊断，不能当作本事件组件的实时验证。M1 实际慢跟随归因、实时30秒有效场景和后续速度/响应验收继续开放。
