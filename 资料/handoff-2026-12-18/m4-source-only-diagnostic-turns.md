# M1/M4：Group 只读来源专用轮次

日期：2026-12-18。基线：`d0a0a39`。本项只在已有明确 `--launch-group-diagnostics` 的Observe诊断模式下重排采集轮次，不增CLI、配置、DMA owner、预算、租约或控制许可。root负责统一构建与实读；本组件代理未构建、运行产品、连接DMA/KMBox或提交推送。

## 为什么调整

已有20秒只读记录有64次selected poll，其中projectile24次dynamic但complete为0、world没有dynamic、bundle为0，body实际发布35次。当时普通physical AIM来源已经恢复，每轮常规读取约4ms；独立selected来源自身约6.5ms时，继续排在普通AIM及可能的producer之后，会消耗同一8ms绝对窗口。代码准备、历史guarded、完整bundle和实际发布仍以独立计数为准，不由末次summary判断整段运行是否成功。

## 生产改动

只修改 `wt-dma/src/app/session.cpp`。将原Group collector整块收拢为局部 `poll_group_sources(const Frame&)`，保留selected/producer首位轮换、同一source wrapper、两个来源独立代码暖机、返回结果计数、源复制后最终current复核和实际发布计数，避免复制第二套来源编排。

在原AIM attempt的调度门槛通过后，若显式Group、非calibration priority且250ms probe轮次到期，执行 `source_only_turn`：

- 直接从本轮 `frames_.get(aim_start,75ms)` 获得原visual carrier，复制原sequence/epoch/build/registry/local/geometry及原采集时间，仅设置当前 `telemetry_generation=aim_generation`。
- 明确清除复制帧中的launch、admitted launch、owner/selected body、gun feedback/inventory、reticle和activation字段；这些必须由本轮各自独立source reader证明，不能冒用上轮或普通core的可选来源。原registry/local physics读取上下文保留，不填猜测值或刷新采集时刻。
- 不调用普通LaunchReader、motor/selected-gun、activation、camera/reticle或collision读取。共用同一个 `optional_begin+8ms` 原绝对截止，唯一 `source_memory.begin`，child原3ms和aggregate限制不改。
- 仍轮换selected/producer谁先，成功bundle后不执行无关第二链；body与bundle各自在复制前后按同原Frame与实时clock复核current，预算/deadline仍需满足。仅真正current的body/launch enriched Frame可发布，`control_ready`契约不变。
- 没有visual、准备未完成、来源拒绝、预算不足或异常时，不发布虚假空source，不清除旧的普通AIM mailbox，也不reset普通aim_follow。已发布帧仍由消费者原lease撤回，不延长保留时间。

其他轮次继续原普通AIM。原25ms `next_aim_ns`、20ms非collision阈值和100ms冷却不改，Group到期后不会在同一轮再补普通AIM。M1 attempt按实际工作记录stage，source-only只出现真正执行的独立source阶段；末尾budget-expired来自本轮source wrapper，不借用上轮 `AimReadBudget.expired`。原 `base_frame_published` / `final_frame_published` 不伪标成功；独立 `enriched_frame_published` 记录只读source发布。

`aim_telemetry` 和Group报告明确 `source_only_turn=true`、`ordinary_aim_sampled=false`，Group还记录原source frame sequence/epoch/原时间/generation、first probe、真实调用及enriched publication。普通轮次的 `ordinary_aim_sampled` 仅在实际开始普通frame处理后为true，不把“原本计划采样”记成已读取。

## 验证及未完成项

静态检查完成：与HEAD旧普通分支逐行忽略缩进比较，Launch/motor/selected-gun/activation/camera/reticle/asset/collision/普通发布块保持原文；source wrapper原绝对deadline的begin仅一处；selected body shared_ptr调用保留箭头，`Frame source`使用值访问。定向 `git diff --check` 通过。没有为局部调度搬移新增镜像测试；root统一产品链接及适当现有回归，结果待补。

本次尚无新构建的实读正样本，不声称world/bundle已闭合或变快。成功enriched发布也不等于preview/求解实际消费：`latest_preview` 当前另有physical feedback/inventory优先路径，本项按root要求不修改它；后续需独立核对group preview真实消费。普通控制、真实设定轴和各车型/武器实机验收继续单列，不因只读采集轮次改进宣称M1/M4完成。

root统一Release产品已链接，保留既有session key shadow warning，无新增编译错误。独立审查确认原core registry/身份/时间、单owner、唯一绝对预算、复制后current、无发布/异常不清旧帧和旧expired不跨轮次；preview消费缺口单列。已有source/计数/控制实现未改变，未为搬移重跑原向量。下一步仅一次受影响只读实采。
