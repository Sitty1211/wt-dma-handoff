# M1：保留冷却触发 attempt 的子阶段证据

日期：2026-12-18。基线：`671d4c4`。本项补齐 M1 事件归因证据，不调整采样调度、冷却阈值、来源租约、控制策略或设备权限。

## 原缺项

`8876578` 的真实只读运行中，seq155 的净 AIM work 为196.7442ms；已有 Pipeline 将其定位到 `optional_aim` 196.8661ms。紧接的seq156 `reader_capture` 为119.069ms，覆盖finish→下一attempt的119.3454ms，期间没有调度检查，因此不能把100ms冷却单独定为间断根因。该触发轮的 `aim_telemetry` 后来被其他轮覆盖，retained status/session中的seq456/514子报告无法说明seq155具体卡在哪个子阶段。

另有一个原有记录盲区：`LaunchReader::annotate` 在cold immutable-code核验未完成时提前返回，内部 `LaunchReport.elapsed_ns` 和常规 batches 仍为零，即使外层真实调用已发生不可抢占的 `Memory::batch`。本增量不修改 reader 的验收或时效，只在其真实外层测量。

## 实现

`AimAcquisitionAttempt` 增加固定11槽 stage 数组和同一owner的整轮 IO 差值。Session 用小型栈上 scope 包住实际调用：

- `launch_reader`、`motor_code`、`selected_gun`；
- `activation`、`camera_refresh`、`reticle`、`asset_binding`；
- `collision`、`ordinary_group_source`、`selected_group_source`、`schedule_probe`。

每项只复制同一host monotonic的start/finish、exception标志，以及同一Memory owner前后 `stats()` 差值：batches、fields、spans、requested span bytes、incomplete fields和batch wall时间。scope会记录正常返回、cold-code早退和异常展开；不读取设备、不调用额外DMA batch、不使用读者内部elapsed或生命周期累计来代替本轮值。总IO也在同轮起止取差，不以其他status轮次拼接。

这些scope互不嵌套，stage wall可相加；JSON/summary/锁以及其他未覆盖工作保留为 `uninstrumented_host_wall_ns`，不能冒称vendor读取。核心geometry发生在AIM attempt之前，继续由原Pipeline记录，不重复纳入本轮；AIM内资源绑定和collision分别记录。`collision` scope包括其原有记账和报告，原 `collision_work_ns` 的调度排除定义不变，不能用新scope替换原条件。

触发冷却时，组件拷贝该attempt的固定值并保留在 `events[].trigger.stage_evidence`，随后普通attempt或rebind不能覆盖。每项未执行时 `observed=false`、elapsed和IO为null，不能当作测得零成本。IO累计倒退时delta为unknown；stage跨attempt、时间倒退或相互重叠时，和/余量为unknown，原宿主attempt依然照常处理。`owner_batch_wall_ns` 指Memory batch包装的墙钟时间，含clear/prepare/execute/copy；不是设备硬件执行时间，也不能拆成某个vendor子调用。

分母明确为**这一个触发attempt**。没有跨轮stage百分位、可用率或性能提升结论。普通 `last_completed_attempt` 只保留原小摘要，清除stage/IO细节；正常轮次不构造新的stage JSON。沿用最多16事件、饱和累计、普通≤20Hz发布，以及触发/断连/结束强制发布。报告构造仍在原 `aim_finished` 之后；没有复用诊断时钟推进源时间、next deadline或控制状态。

## 验证

只扩展现有 `aim_acquisition_diagnostics_regression`：触发轮的拷贝保留、后续普通轮/rebind不覆盖、跳过阶段与零值分离、同owner IO差值及rollback未知、异常时仍保留外层wall、stage跨轮/重叠拒绝加总，以及只在触发事件输出详细分母。没有为日志逐行镜像实现编写测试。root统一MSVC Release产品链接及3/3相关CTest通过（总0.11秒）；本项96检查/0.06秒，projectile1457/source211检查也通过。未重复无关已建立回归。

本组件代理未构建、运行产品、连接DMA/KMBox、发送输入或提交推送。下一次真实触发仍需读取新事件才能确认具体调用；本项本身不声称已解释历史197ms，也不要求用户重复标定或重复旧场景采样。
