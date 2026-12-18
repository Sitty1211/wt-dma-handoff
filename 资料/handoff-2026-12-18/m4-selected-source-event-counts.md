# M1/M4：selected 来源与实际发布事件计数

日期：2026-12-18。基线：`54d4c74`。只统计已有唯一采集owner的实际调用和发布边界，不新增源读取、改变lease/预算或授予input许可。原始身份、设备地址、玩家信息不进入报告。

## 组件与接线

新增 `wt/selected_launch_diagnostics.hpp` / `src/transport/selected_launch_diagnostics.cpp`。`launch_diagnostics::SelectedLaunchCounters` 用固定Context/Projectile/World三类与固定计数字段，无字符串map、事件队列或不受限存储，累计使用saturating uint64。

root负责Session接线。对象放在采集worker外层；成功版本核验后的connection epoch调用 `begin_run(epoch)`，同epoch重复调用不重置，新epoch清零全部分母及待发布关联。每次真实 `SelectedLaunchSourceReader::poll` 后调用 `observe_poll(epoch, selected.read_started_ns, selected_poll_facts(selected))`；没有调用selected的probe不调用该API。返回bool只表示记账是否接受，不得作为source/Frame/input操作许可。

`selected_poll_facts` 只复制当次返回结果，不读时钟、Memory或私有proof，不重新解释为current。每个child以自身 `read_started_ns` 存在才计为called；collector保留的code metadata没有这个时间时仍是NotCalled。Projectile/World以原有phase分为CodePreparation、Dynamic、RejectedBeforePhase；Context无phase，使用既有code状态及固定code-verification返回状态区分。最后一个code chunk完成虽然code_verified=true，仍属于准备，不是假定dynamic已经尝试。当前code hash mismatch计作本次准备失败，既有code_rejected直接返回计作pre-phase拒绝。

每个child独立给出called / not_called / code_preparation / dynamic_attempts / rejected_before_phase，以及code结果、guarded、complete。guarded/complete的分母是实际dynamic attempts；未调度不是失败，准备也不是动态失败。Context complete需要guarded/context_ready/representative/physics；Projectile complete需要guarded及parameters/resource/speed/environment flags+values+valid/inherited velocity；World complete需要guarded/representative/local pose/world reference和非零sample count。这些仅描述返回字段完整性，不代表物理炮口、native执行、控制来源或实机验收。

poll层还分别累计selected polls、整体code状态、parent budget expired、返回body source和admitted bundle。expired parent下仍可保留历史guarded child事实，但不能由此获得current或发布信用；collector已经撤回的body/bundle不会被计数器恢复。

## 发布不是admission

`observe_publication(epoch,poll_id,facts)` 只接受该run最后一次真实poll的一次结果，防止绘制/2秒status/重复上报膨胀计数。调用方在原发布位置重新执行body/bundle的 `current(source_frame,now)` 与预算/deadline检查，实际 `aim_frames_.publish(enriched)` 后才把 `enriched_published=true`。即使不发布，也可传入该次真实发布检查的结果；完全没尝试selected时不调用。

报告分别给出publication checks、poll曾返回payload的candidates、发布边界body/bundle current、预算与deadline拦截、publishable opportunities、实际enriched Frame次数和其中body/bundle次数。opportunity必须有poll返回的对应payload、当前证明、开放预算和截止时间；admission不自动成为publication。若调用方报告实际发布却没有这些fresh事实，仍保留actual count并增加 `publications_without_fresh_evidence`，不隐瞒矛盾或把它当有效bundle发布。

publication是本机enriched Frame发布次数，不是下游消费、输出、命中或95%场景可用率。计数器不保存raw key或扩大时间；旧poll/跨run/重复结果拒绝只影响bookkeeping，不能据此抑制或重放原设备操作。root可在已有Group约4Hz的报告边界发布 `selected_launch_counts`，没有每帧大JSON。

## 验证

新增 `selected_launch_diagnostics_regression`，使用明确标注的合成accounting事实，无DMA/设备/产品：检查准备最后chunk与dynamic分母分离、uncalled缓存metadata、当前hash失败/既有拒绝、guarded与complete独立、parent预算过期不擦历史、source admission不等于publish、opportunity/current/actual publication、仅body发布、无fresh证明的实际发布矛盾、重复/旧poll/错run/零id拒绝及run reset。测试没有伪造私有来源proof、改既有reader逻辑或重跑旧source求解向量。

本组件代理仅完成独立header/source、transport CMake目标、测试和本文，未改Session、world/projectile/control。root统一接线、构建和定向验证；结果待补。未build、运行产品、操作DMA/KMBox或提交推送；本项不提供新的实时正样本。

root已接入真实Session selected poll与复制后current/原deadline检查及实际publish位置。Release产品链接，新增38项exact-event合成检查通过（1/1，0.07秒），旧source/control向量未重跑。新的实机逐调用统计待同一owner受影响窗口。
