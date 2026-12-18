# M4 projectile：有条件 bank 预取、动态合批与失败阶段诊断

日期：2026-12-18。基线 `671d4c4`。本代理改动范围为 `selected_launch_projectile.hpp/.cpp`、既有 projectile tests 和 `launch_diagnostics.cpp`；root 独立恢复 source warmup fixture 的严格首次 hash 双读/后续零读取断言。未修改 Session、collector、普通来源、物理控制、租约或预算。本代理未构建、执行测试、提交或访问 DMA/游戏/设备；下列共享构建/回归由 root 执行。

## 本次变化

`Capture::lookup` 对首次尚未捕获的 logical bank，把固定 `bank+0x60` count 与固定 chunk-pointer 槽放在同一物理批次读取。count 是必需依赖，其失败始终返回 `read_incomplete`；chunk-pointer 在 count 范围判定通过前只是一份本轮局部候选字节：

- count/range 排除 special entry 时，chunk-pointer 不被消费，不因其 unreadable、null、无效值或后续变化增加来源拒绝，也不加入 private proof。
- count/range 允许消费时，chunk-pointer 必须读取成功；即使值为 known-null，也加入同一 Capture 的最终 guard、sealed dependency 和之后的 proof revalidation。
- 仅在成功且真正消费的 pointer 值通过原范围检查后才解引用其 entry；没有对未知/无效 pointer 执行后续读。
- 所有物理预取，包括未消费或失败的8B请求，都计入实际 batch/request/byte预算。既有同 Capture 同地址/尺寸复用不跨 poll、不刷新时间。

进一步将完整支持路径必需的 physics vtable 指针并入 resource16 批次；已知 vtable 的 `+0x80` getter 与 speed/environment 初始flags同批；只有 getter 匹配时，velocity payload 与条件 config root 同批。若 raw环境flags关闭config分支，则 velocity 与必需的环境数值同批。config/settings 的短路字节、native300 speed分支、速度有限性和所有未知来源拒绝继续保留。

资源、环境与速度保留各自首次payload前的原时间，最终 guard覆盖完整 consumed inputs；首尾 context parent revalidation均保留。child仍使用一次性绝对3ms deadline，parent仍<=8ms，不按阶段重置、不跨poll保存partial、不延长原100ms Frame lease。只有完整private proof才能使projectile/world/admitted launch可用。

## 有界失败阶段诊断

新增 `SelectedProjectilePhase` 枚举，在各操作 dispatch前标记 code、parent_before、descriptor、selected_element、early_special、element_zero、ballistic_resource、speed_special、speed_environment、config、settings、velocity、final_guard、parent_after和complete。失败时保留真实在途phase。

`elapsed_ns` 是本次poll实测耗时；`phase_elapsed_ns` 及 phase batch/request/bytes 是当前phase开始后实际记录的耗时和物理IO计数，含失败/可选预取。它们不提供source readiness、不续租、不假设设备事务或完成时刻。所有新typed字段纳入原private seal，篡改后不能复用proof。

`selected_projectile_summary` 输出phase名称、有界毫秒/计数，继续 `diagnostic_only=true/current=false/input_eligible=false`；未输出address、owner/identity、rawbytes或凭据。代码准备阶段只报告其实际phase，不伪造dynamic ready。

## 回归与实际结果

新增synthetic检查包括标准actual路径批次数及具体小批次合并关系（排除“所有dependency最终guard同批”这种无效证据）；未消费chunk读取失败/变化允许known absence，count失败必拒绝，已消费chunk失败/null变更必拒绝；descriptor/config超时保留dispatch phase、实际物理计数及无ready；新增diagnostic字段的typed seal篡改。既有64种环境短路、special正负bank/early gate与native300、missing/race、private parent、same Memory/lifetime/lease测试保留。

root 的共享 MSVC Release 产品链接通过。相关 **3/3 CTest通过，总0.11秒**：

| root运行的目标 | 实际结果 |
| --- | --- |
| selected projectile | **1457 checks / 0.06s**，peak **20 batches / 128 requests / 1154B** |
| selected source | **211 checks / 0.04s**，peak **41 batches / 533 requests / 9668B** |
| M1 diagnostics | **96 checks / 0.06s** |

source旧peak为44 batches / 532 requests / 9660B；新结果少3个批次，可选预取多1个请求、8B，仍在原界限内。标准fixture的独立批次及同批断言也通过，因此没有只以全套peak数推定优化成功。root恢复的source warmup严格断言（首次world hash2次、后续0次，且无动态projectile读取）也通过。

本次结果证明合成来源/proof语义与读取调度回归，不是实时性能或发射能力验收。最新BTR此前context/body有效、world代码26/26，但projectile仍因3ms超时；须由root既有唯一owner输入关闭地复验本增量，用新增phase信息确认实际耗时和下一来源缺项。不能因batch减少或body有效声称projectile/world动态闭合，更不扩大M4/M5控制支持矩阵。
