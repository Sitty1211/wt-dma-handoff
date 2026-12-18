# M4 selected projectile：动态读取分段可行性审计

日期：2026-12-18。基线 `6ca3dad` 及现有 selected-code preparation 调度。本文仅新增只读分析，未改 selected projectile reader、共享类型、测试、构建、配置、Session，未提交或访问游戏/DMA/KMBox。root 已记录新的 BTR 只读结果：context 有动态正样本，projectile 仍可能在其独立 3ms 窗口内 `selected_projectile_budget_expired`；这不是 partial 参数可直接消费的证据。

## 当前 reader 为什么不能安全地跨 poll 保存 partial

`SelectedLaunchProjectileReader::poll` 的 proof 边界是原子性的：

1. 先用同一 private `Memory` 对 selected context 做 `sealed_copy/current`，并在 payload 前 `Capture::parent` 重验完整 context proof；
2. 一个 `Capture` 收集 descriptor/lane/count、selected element、special/resource bank、resource fields、speed element、environment globals、physics getter/velocity 等所有 consumed dependencies；
3. 最终 `c.guard()` 重读每一个 dependency，再次 `c.parent(parent)`、检查原 100ms Frame lease；
4. 只有字段齐全时才设置 `guarded`, `parameters_known`, `resource_fields_valid`, `muzzle_speed_valid`, `environment_values_valid`, `inherited_velocity_valid`，并创建 private `SelectedLaunchProjectileProof`。`sealed_copy/current/revalidate/paired_with` 都要求该完整 proof。

因此以下做法都不安全：

- 把 `mass/caliber/speed/environment/velocity` 逐次写入一个公共 partial 对象，后续以 bool 拼成 ready；
- 在下一 Frame 用同一 selected identity 续读旧 descriptor/resource 地址；这会跨 sequence/epoch/generation、weapon switch、group switch 和原 Frame lease；
- 只保留字段值而丢弃 `Capture::fields` 的原 bytes、同一 parent proof、Memory connection 或 final guard；
- 用 previous sample 的 origin/velocity/lease 填缺失字段；会把新采样时刻与旧来源混在一起；
- 让 world reader 接收 partial projectile 作为真实 parent；world 的 `paired_with/current` 必须继续拒绝缺 proof、跨 Memory、跨 Frame 的输入。

当前 child 的 `code_chunk_` warmup 可以跨 poll 保存，因为它只表示 immutable anchor hash 的进度；dynamic payload 不具有这个性质。新 source scheduler 已正确把 warmup metadata 与 dynamic proof 分开。

## 最小安全分段形态：同一 poll 的 bounded stages

如果后续实读仍证明 projectile 3ms 是稳定瓶颈，最小可实施方案不是跨 poll partial，而是**同一 source poll、同一 Frame/context parent、同一 private Memory 下的内部 stage**。所有 stage 共用原 poll 起点的同一个绝对 child 3ms deadline，并受 collector 的绝对 <=8ms parent deadline 约束；不得每进入一个 stage 就重置3ms预算。最终只在全部 stage 成功后生成一个 proof。

建议的内部阶段顺序：

| 阶段 | 主要依赖 | 完成条件 | 缺失/失败行为 |
| --- | --- | --- | --- |
| A descriptor | gun identity/backlink、descriptor、lane、raw count、ordinal、container、selected element/handle | selected element、element-zero identity 和所有读取 bytes 有界 | 撤回整个 dynamic observation；不得将 stale element 留给下一 Frame |
| B resource/speed | element-zero handle、positive/negative bank、resource identity、resource +0/+4/+8/+0xc、speed special/element +0x20 | mass/caliber/drag/order/speed branch 完整、finite、bounds通过 | 保留 context/body诊断；projectile proof 无效 |
| C environment | raw flags、density/gravity globals、height threshold、native mode conversion inputs | raw flags 和数值均同一窗口、finite、native mode contract通过 | 不以 zero/旧环境替代 |
| D inherited velocity | physics vtable/getter +0x80、physics +0x1710、identity/owner | velocity finite、same physics identity、same parent | `inherited_velocity_valid=false`，整体 projectile 不 ready |
| E final | A-D所有 field bytes、parent proof、Frame roots/lease | 一次 final guard 重读所有 stage dependency，并再次 parent revalidate | 丢弃所有 partial，保留有界 reason/计数 |

每个 stage 的结果必须是 collector 私有、不可公开构造的 partial token，携带：原 Frame sequence/epoch/generation/build、context proof identity、Memory/connection lifetime、source owner/group/selected identity、stage sampled/finished times、最短原 lease、所有 dependency address+bytes（地址不能出 JSON）。stage token 不能进入 `SelectedLaunchWorldReader`、`AimContext` 或 Service；只可由同一 collector 的下一 stage 消费。

## 为什么不建议跨 poll partial

跨 poll 只有在重新定义来源合同后才可能：需要固定 parent Frame（不接受新 sequence）、保留 context private proof 和所有 dependency bytes、在原 `Frame.started_ns+100ms` 内完成全部 stage，并在每次继续前同一 Memory revalidate。实时 Session 以新 Frame 轮询，BTR 场景中通常无法保证这几个条件；跨 Frame 续读会让结果无法通过现有 `current` 和 `paired_with`，也会把武器切换/owner变化误接到旧 descriptor。

若未来产品确实要跨 poll warm dynamic，必须显式建立 `SelectedProjectileContinuation` 私有对象：

- continuation 绑定不可变 Frame/context proof 和原 lease；新 Frame 只允许丢弃 continuation，不得续期；
- 每次 stage 前后都用同一 Memory 对 parent/context、registry、selected identity、group/member、descriptor/resource roots 做完整 revalidation；
- continuation 的 public view 只有 `stage`, `status`, `sampled_ns`, `valid_until_ns` 和缺项枚举，不暴露 partial numeric values给预测/控制；
- 完成 E stage 后才生成现有 `SelectedLaunchProjectileProof`，继续走不变的 `sealed_copy/current/paired_with/revalidate`；
- 任一 stage 超时、未来时间、dependency race、weapon/group/Frame变化、connection失效或 lease到期，销毁 continuation 和所有 partial。

这已经是 child reader 的接口级重构，不能用两个 bool 或把 `Capture::fields` 移到类成员来轻率实现。它还需要新的 synthetic races、Frame/weapon switch、same-Memory/lifetime、parent lease 和 downstream world pairing 测试。

## 当前建议与验收顺序

本轮不改 selected projectile。先用已冻结 scheduler 让 world immutable code chunks 独立完成，然后在新的 BTR 只读窗口确认：

1. context/body 是否在 child dynamic 超时时仍正确保留；
2. world 26 个 immutable anchors 是否可在不读取 projectile payload 的情况下完成；
3. code 全准备后，projectile 3ms 动态失败的具体阶段/读取计数/字段缺项；
4. 是否有稳定、重复出现的单阶段瓶颈，值得同 poll stage 化；
5. 若瓶颈跨多个阶段，是否有足够同一 Frame/lease 窗口容纳 A-E，而不是假设跨 poll 可续读。

在这些证据之前，最安全的行为仍是保留完整 context/body观察、报告 projectile partial/unavailable 原因、让 world/projectile proof 和 admitted launch 保持 false。不能用当前真实 BTR 的 context positive、body pose、code warmup 或 partial resource bytes宣称发射参数已 ready，更不能将其送入 WE prediction/control。

本报告没有新增测试结果、动态字段或支持矩阵结论。
