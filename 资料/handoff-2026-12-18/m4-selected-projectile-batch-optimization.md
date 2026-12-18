# M4 selected projectile：同一 Capture 的确定性 batch 合并

日期：2026-12-18。范围仅 `src/transport/selected_launch_projectile.cpp`，接续 `3e15bd1`；未改 child source contract、tests、Session、collector、预算、lease、提交或设备。root 负责构建和回归。

## 已实现的两个合并

当前 projectile reader 的 `Capture::read` 每次调用都会发起一个 batch，但字段会留在同一个 `Capture::fields` 中并由最终 `c.guard()` 重读。因此可以合并不依赖彼此返回值的读取：

1. speed special lookup 已结束后，若未命中 native300，element-zero `+0x20` speed 与环境初始 flags `module+0x8055830/+1` 在一个 batch 读取；speed branch 只决定是否加入该 spec，不改变环境短路。二者最终都由同一 guard 覆盖。
2. density/gravity 的 config/settings 短路及指针解析完成后，若 gravity 仍 enabled，settings `+0x38` 与 gravity/density/height globals 和 physics pointer 在一个 batch 读取；settings pointer、gravity branch、physics identity 均已在此之前确定。若 gravity disabled，则不读取 `+0x38`，保留原短路语义。

这两个合并不跨 poll、不重置 child 3ms deadline、不延长 parent 8ms deadline、不改变原采样 timestamp。所有 addresses/bytes 仍留在 Capture，最终 `c.guard()` 和 `c.parent(parent)` 保持原顺序；private proof、same Memory/connection 和原100ms lease不变。预计标准 BTR 路径从原约13个 child batches 降至约11个，实际计数由 root 构建/回归确认。

## 明确保留的依赖链

- descriptor/container/selected element → handle → positive/negative bank count/table/entry 仍逐值解析，不能预读未知 bank 地址；selected_index==0 时 Capture 自带 exact-address/size 去重，未新增特殊分支。
- resource identity → resource16 仍在 identity解析后读取；speed special positive/negative lookup依赖 handle及bank分支，不能跨前置值合并。
- environment raw flags → config pointer/flags → settings pointer/flags 的短路顺序未变；未把不可消费的 config/settings byte读成默认零。
- physics vtable → virtual `+0x80` 判断 → inherited velocity payload 仍逐值依赖；不能在 vtable 未读前合并 velocity。
- 最终依赖 race、missing read、same-key source change、parent revalidation和lease expiry仍走原错误路径；partial numeric fields不进入 `guarded/parameters_known`。

未增加诊断字段，避免把 batch 数量变化当成来源能力。实现只减少 transport batch overhead，不改变字段来源、模型、实际/设定方向或控制 gate。

本代理未构建或执行测试；没有 tests/source fixture 改动。root 应运行既有 projectile/source regressions并核对 peak batch/request/bytes及所有 race/short-circuit 结果，再决定是否保留本优化。
