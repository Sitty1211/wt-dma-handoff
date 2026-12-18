# M4 selected source：避免动态弹药读取饿住 world 代码准备

日期：2026-12-18。本代理改动仅 `selected_launch_source.hpp/.cpp`、其既有回归和本文件，不改 child reader、Session、预算、来源证明或控制门槛；未构建、执行测试、提交、读取游戏/DMA或操作设备。root 负责共享构建、提交与唯一owner后续只读复验。

## 实读触发与问题

root 报告 prebranch 增量后的 20.107 秒只读窗口：510 valid / 4 invalid，0 输入、重连、错误。BTR context 已有动态正样本：prebranch state1，requested=-1、fallback19，slot0、member1，context_ready/physics成立，8 batches / 64 requests / 736B。projectile 在15 batches / 53 requests / 495B后 `selected_projectile_budget_expired`，source整体23 batches / 117 requests / 1231B且超预算；world未被调用，代码准备未完成，body也正确因父预算超时撤回。此信息来自root既有唯一owner，不是本代理新增采集。

此前 collector 每次依次调用 context→projectile→world。三个reader各自先按4/13/26 chunks warm code；一旦前面的code准备完成，那个reader即转动态payload。于是 projectile 动态阶段可能耗尽父8ms，world尚余的不可变校验永远得不到调用。增加source预算或给world虚构parent均不能解决来源边界。

## 最小调度改变

每轮仍先运行原 `context_.poll(frame, end)`，完成时立即用private Memory提取独立body，不给body添加projectile/world的无关前置条件。

collector私有保存 projectile/world **仅代码进度**：verified/rejected、verified chunks/total和code status。这些字段只来自child原poll返回，用于决定下一次调度，不带动态guard、identity、pose、resource或private proof，也不构造公开授权开关。

1. projectile代码未完成：只让其原poll验证下一个chunk，然后结束本轮；不启动world或完整弹药读取。
2. projectile代码已完成、world代码未完成：跳过projectile动态payload，用本轮**真实context**和明确不可用/无proof的projectile参数调用world原poll。其已有code分支在任何来源访问之前双读并hash一个chunk，然后结束本轮。未制造valid context、projectile proof或synthetic Frame。
3. world最后一个chunk通过的当轮仅返回代码准备完成；下一轮才按原流程执行真实context→projectile→world动态采集，所有child仍执行自己的code/source/private-parent gates。
4. child代码rejection保留该reader原latch；collector不重复其失败读取。当前context/body若仍valid且未超父budget，继续作为独立观察；不会因child代码拒绝变成完整launch。预算超时/lease失效依旧撤回body和bundle。

read budget仍为child3ms、collector<=8ms及原absolute deadline；batches/requests/bytes上限未变，不新增读取、线程、owner或额外live revalidation。动态阶段的原输入与调用次数不变，pure body提取不改变读取计数。

准备时输出的projectile/world retained部分仅包含code metadata，所有动态readiness/proof仍缺失；source `code_verified`可成立而 `guarded/admitted_launch`为空。这是代码准备完成，不是当前来源可用。Frame/body与实际弹药各自的原时间和lease不被这些metadata刷新。

## 回归改动与待执行验证

原 synthetic fixture 的私有test-only prime helper同步其child code状态与collector调度metadata，保持既有完整真实context/projectile/world/proof组合路径。生产没有新增code bypass或public设置接口。原“context有效而child代码未完成/拒绝仍可保留body”检查未删除、未改为准备全隔离；弹药payload失败body独立性的检查也保留。

新增有意义场景：

- context/projectile已准备，world首chunk hash拒绝；预置projectile动态字段读取失败与9ms迟延触发点，但world准备期间两者均不得访问，body仍current，迟延不被触发。
- world拒绝后的后续poll只继续真实context/body，不重复world失败hash或projectile动态payload。
- world最后chunk为已知FLT_MAX常量；测试只提供该数学常量、由**原world child真实双读与SHA256**完成最后一个chunk（其余code gate沿既有test-only priming）。当轮不得读取弹药payload或制造world proof；下一轮必须真正访问故意缺失的弹药字段并拒绝，修复真实fixture字段后再由原三child成功生成bundle。
- preparation同样遵守已过父deadline，不读任何字段、不产生body/bundle；原动态lease/private-parent/lifetime/预算/切换等回归继续覆盖。

root随后统一构建 `wt_selected_launch_source_tests` 与 Release 产品，并运行
`selected_launch_source_regression`：**211 checks passed，0.04 s**，峰值仍为
44 batches / 532 requests / 9660 bytes。代码准备调度因此只经过合成/地址重映射回归，不能称作BTR弹药/world动态闭合。后续唯一owner在输入关闭场景复核：world26项应能独立推进，准备全通过后再看弹药动态3ms超时的真实下一瓶颈；本次不放宽那个独立限制。
