# M4 selected：从有效组发射参考接到真实 actual/desired 的下一来源

日期：2026-12-18。代码基线 `54d4c74`。本次仅新增本文件，读取既有源码及交接；未改生产、测试、共享状态或计划，未构建、执行测试、提交，未访问游戏、DMA、KMBox 或其他运行进程。root 负责构建、唯一 owner 实读与提交。本文件不增加能力，也不把旧“完整拦截求解器”名称解释为新增算法要求。

## 当前证据与本次最小缺口

selector bit2/prebranch 已实现，不再是待开发项。root 最近已报告当前 BTR 上独立 context/body 通过：prebranch state=1，requested=-1，普通 fallback 到 group19，representative 为 slot0、成员数1。selected projectile 也已取得完整正样本：`NativeCachedPreview` 48Hz、30mm、970m/s、质量0.4kg、drag 约0.25687，环境和独立继承速度有效。这些是 root 的既有只读结果，本代理没有重新采集。

在 `487a932` 的窗口，world 仍在最终 `parent_after` 超父预算，未发布完整 bundle。`54d4c74` 合并成员资格通过后的 header/固定几何批次；root 已报告 world/source 两套定向回归通过（367/211 项，2/2、0.09秒）。最新 [唯一 owner 实读](m4-geometry-batch-live.md) 已运行20.133秒、1931有效/4无效帧、零输入/重连/绘制错误：retained projectile仍完整；world降到9批/153请求/2045B、1.8426ms，但仍在最后 `parent_after` 的首批context检查触及原聚合截止，retained source共34批，未发布完整bundle。该最后一条保留观察不能证明整段零成功，也没有逐次selected-source分母。root正处理原optional窗口内诊断顺序、发布/格式化边界和逐次计数，未扩大期限。**完整发射来源和控制仍未验收。** 批次与选择依据另见 [几何同批](m4-world-geometry-header-batch.md) 与 [前置选择实现](m4-selector-prebranch-source.md)。

当前计算来源即使获得完整正 bundle，仍只建立 **effective group actual reference**。下一最小缺口是：以该真实 selected context 的 exact proof，绑定同 Unit/同 slot 的 actual 与 desired motor 反馈及其变换语义，再证明其与 UI 控制来源的关系。不是补一个 `control_ready=true`，也不是再恢复一套弹道算法。

## 三种来源不得混同

| 来源 | 目前能表示什么 | 不能据此推出什么 |
| --- | --- | --- |
| `NativeSelectedGroupReference` | 实际 selected group 经 native 成员资格、资源过滤、炮口样本归约后的有效 world origin/axis；配独立弹药、环境、继承速度 | 唯一 physical active muzzle、物理 `GunFollowIdentity`、desired axis、所有成员共用控制 |
| 物理 actual/desired feedback | 已验证同 slot 的 Y/P 实际角、desired 角和同一 `NativeGunChain` 的重组方向 | 尚未证明的其它 slot/父从/remote、全部炮口、相机或准星控制映射 |
| UI reticle/camera ray | 真实 UI pixel 与相机生成的 sight origin/direction，保留自己的来源和时刻 | desired barrel、effective group desired reference，或该射线必然由当前 mouse 驱动 |

特别是 default muzzle count=0：新 world 按 native group 调用取 pre-muzzle local transform，**不追加旧 selected 物理分支的 inline `gun+0x188`**。即使 group 只有一个成员、一个贡献样本，effective reference 与旧物理 muzzle 仍未自动等价。不能以 member_count=1 或 actual 轴近似相等跳过此来源差别。

`EffectiveLaunchKey.control_identity` 是现有 context 身份的一部分，不是已验证 mouse/common-control 的证明。representative 的 slot0 也只是受支持 getter 的实际第一成员；slot 同值不能代替完整 owner/manager/group/member/physics/资源链匹配。

## 已有实现可直接复用的部分

- `src/assist/launch_source.cpp::observe_actual_launch` 优先既有物理来源，再接受当前 admitted bundle；group 路径保留 effective origin/axis、模型与速度，不生成 weapon/desired。
- `src/assist/aim_context.cpp::make_weapon_snapshot` 的 group 分支保留独立参数、速度、环境原时刻后直接返回，明确 `effective_group_control_feedback_unavailable`；不产生 physical key、selected muzzle、paired radians 或 native geometry。
- `src/assist/prediction.cpp::group_launch` 校验 bundle、完整来源字段、同 Frame 与原 lease，并拒绝 group 上夹带 physical key/desired/native geometry/control。group 求解只接受 ActualBarrel，`solution_valid` 可以成立，`Plan.valid` 仍不成立；WE pixel/非 ActualBarrel 继续拒绝。
- `src/transport/gun_selection.cpp` 已有 actual Y/P 形状与 integrator 一致性、desired 配对和 native chain 重组。其入口先要求成功的旧 `LaunchReport`，BTR 的 cache OwnerUnavailable 会先阻断；不可伪造报告来借这个入口。
- `src/ballistics/gun_kinematics.cpp::evaluate_native_axis` 已有同一 ordinary chain 的两角方向、导数和既有逆解使用接口。可抽共享纯计算 helper；读取、身份与 seal 必须由新来源自行完成。

当前 `SelectedLaunchWorldMember` 公开的是成员/资源/资格/样本计数，不是公开的完整 motor/chain。world 内部读过矩阵，不等于下游可凭成员地址自行读取并继承原 proof；需要明确新增窄的 sealed 数据接口或在同一 capture 内补齐，不能从诊断字段反造证明。

## 最小 source-only 增量

建议新增独立的私有 `SelectedMotorFeedback` 观察（暂定名，尚未实现），由 `SelectedLaunchSourceReader` 的既有 private `BudgetMemory` 发起。先只支持有证据的 same-Unit/same-slot 普通配对，不扩 mode24、未知 linked/parent、stored/default mechanism 等分支。它可在 motor 语义完整而 launch 尚未可组合时输出有界只读诊断；进入预测/控制的配对必须同时有真实 admitted bundle。

对于本次 BTR，真实一成员/slot0 令一个 motor 成为最小候选。先读取并验证下表字段，而不是先实现多 motor 平均方向。字段为 `.15` 的 **真实 slot-relative** 偏移，详证与已有 anchor 见 [desired/control 审计](m4-group-desired-control-next.md)。

| 字段 | 最小配对条件 |
| --- | --- |
| slot `+0x10` | 与 context 中 exact 成员 gun 双向回链；匹配 manager slots、slot index/stride 和完整 owner/group |
| slot `+0x78/+0x7c` | actual/integrator yaw/pitch，degrees；分别与 gun Y `+0xf8`、P `+0x158` 的形状/实测角一致 |
| slot `+0x98/+0x9c` | applied staging cache，仅诊断；不替代 actual/integrator 或失败的矩阵 |
| slot `+0xd0/+0xd4` | ordinary desired yaw/pitch，degrees；有限且满足已有边界，显式转 radians，不把 actual 当 desired |
| slot `+0x90/+0x91`、`+0x16a/+0x16c` | 两轴 lock 都为0，signed parent 都为-1；未知或不支持值拒绝配对 |
| slot `+0x10c` | roll，radians；不是旧 buffer 标签字面 `+0x114` |
| gun A `+0x98`、D `+0x128`、B `+0xc8`、mount `+0x1d0`、实际 muzzle header/Q 与 owner pose | 保留 rigid/finite、原相乘顺序、逐样本语义；实际 Y/P 和 desired 重组使用同一测得 chain/owner，而非 entity-kind 默认值 |

remote 判定必须额外保留真正 consumed 的 raw F94：完整 mask `0x18008`，以及需要时 `[U+0xf98]+0x300 !=0`、linked Unit `U+0x4070` 与 parent `U+0x406c`。现有 context 的 `owner_flags94_masked` 只有 `0x18001`，不能判 bit8；selector 的 `[U+0x25b0]+0x300==1` 也不能替代 remote predicate。先支持真实否定 remote path 的 subset；已有“同 Unit 且 linked parent<0”的普通路径只有在相关 native 语义和 exact 依赖均已复核时才复用，不把所有 linked 当相同。

现有 `gun26315_anchors` 中 `0x15d5dc8/289B`、`0x15d70f5/439B` 支持已记录的 helper/actual writer 片段，**未闭合全部 desired producer 和 linked/parent consumer**。新增 reader 仍须在线核对相关 code gate；静态/旧 reader 通过不能代替本车当前 desired 来源验收。最先缺的是同 slot desired 生产/消费、parent/remote 来源与 actual chain 的真实配对，不是 actual 世界轴的另一种估计。

## 同 Frame、身份、私有证明与时间契约

新增来源至少共同满足以下条件；任何一条失败只保留不可用原因，不保留可送控制的数值。

1. **同 carrier。** 使用真实 live Frame，sequence、epoch、telemetry_generation、build、原 started/finished 与 exact local `EntityKey` 全匹配；非 replay，owner 仍为唯一 original-local/candidate，registry 与 active/control 状态沿现有 context 检查。不构造 synthetic Frame 让 revalidate 通过。
2. **同来源身份。** exact context 包括 consumed selector branch/requested/fallback/type/override、manager、actual group、完整有界成员/slot backlink、representative、physics 和原 owner pose。与 bundle 的 `EffectiveLaunchKey` 及 sealed projectile/world 匹配，保留 descriptor/resource/element-zero/lane/ammo 与完整参与集合；不能只比 group_index/slot 或数值弹速。
3. **同 Memory、connection 和 module base。** 在 collector 的 exact private `BudgetMemory` 上取原 sealed parent；不能改用外层 Session Memory，不能跨 reader connection、模块基址或游戏构建复用。需要新增字段时私有 proof 同时封存其原始依赖、全部 typed/derived 数值、坐标/单位/来源种类与原时刻；public bool、复制的 key 或相同公开 tuple 不能 mint proof。
4. **同联合历史窗口。** motor payload 必须被实际执行的 parent/依赖首尾 guard 覆盖；原 actual 因子、desired、lock/parent/remote、member/slot/owner/physics 变化均撤回。不在 compose 后单独读两个 desired float，再以同 Frame 标签拼接。可复用同 capture 中原已 guard 因子，或以窄 revalidation 形成联合 bracket，但必须证明 exact 依赖和覆盖顺序；不能删除末 parent guard 省时间。
5. **保留原时间。** motor、owner pose、world local qualification、弹药、环境、速度、UI/camera 各自保留保守原采样时刻；不得把读取结束、compose、当前轮或 UI 新帧时间写回旧来源。沿用适用来源之间的20ms skew、原 `Frame.started_ns+100ms` 最短 lease；新观察只能缩短共同有效期。
6. **原 acquisition 预算。** 不新增 owner/线程；child 3ms、parent 原绝对8ms及现有 batch/request/byte上限不扩大。新增 motor 前后 guard 的真实成本需要统计。晚到读取完成后撤回，不用延长 lease 或只看平均耗时通过。world 的 `local_sampled_ns` 仍是 members 初读前的整个资格/姿态窗口起点，不推进到更晚的几何 dispatch。
7. **可消费的是精确配对。** 应有窄的 `current`/`sealed_copy`/`same_proof`/`paired_with` 契约，消费端同时验证 exact bundle 与 motor/control parent。跨 Frame 可继续使用既有计算快照节奏，但保留该快照原 proof/lease；它不自动授权跨 Frame 沿用控制或向新 target 发送旧 proposal。

这些契约证明的是有界、首尾相干的历史观察，不表示读取期间游戏冻结，也不表示所有字段在同一 CPU 时刻产生。

## desired reference 与 UI 的后续验收

第一步先独立发布 paired member actual/desired，只读比较实际 chain 轴与 desired 重组轴；保持 `common_control_verified=false`。一个 motor 下多个 explicit muzzle，可复用同一实测角重组各炮口，但 physical active muzzle 和 native group default/reference 的调用语义仍分别验证。多个 motor 则需要每个实际参与成员的 desired/control 证明；actual 相等、desired 数值相等或同 group 均不是共同控制证明，不能平均 actual 补出 desired。

如果 native 与实测最终证明的是 UI sight 控制，应新增明确的 desired-sight/control-source variant，与 effective launch reference 配对；如果证明能按同 native 样本语义重组 desired group reference，再明确其 source kind。二者都不能冒充既有 `DesiredBarrel`/physical muzzle。不要先为未证实控制量设一个虚构“group yaw/pitch”。

`AimReticleReader` 与 `bind_we_reticle_ray` 已有真实 pixel、camera、双读、100ms/20ms检查，可直接作为独立 sight candidate。现有 alignment 证据来自 T-55 第三人称/optics，不能扩大为 BTR 当前模式或全载具控制证据。下一场景需确认当前 mouse 驱动哪条视线、该视线和选中 motor/挂载的来源关系、倍率/模式/武器切换后的失效；相机 origin 与 effective muzzle origin 的近距 parallax 保留。`view_mode=0` 仍是宿主 UI-pixel 分支标签，不是新读出的 native optics mode。

## 完整控制接线需要同时改的边界

| 调用点 | 新 variant 必须补齐的内容 |
| --- | --- |
| `LaunchSource` / `WeaponSnapshot` / `AimContext` | effective 计算来源与 motor/sight/control 私有配对分开表示；给真正验证的 desired reference、原时刻和共同有效期，不制造 `WeaponKey`、`selected_muzzle` 或旧 `gun_feedback` |
| `prediction.cpp` / `AimSolution` | 按明确 direction/source kind 消费对应 desired proof、origin/axis/model；保留 actual-only group 路径和 exact bundle 寿命检查。现有 group gate 拒绝额外 desired，需增加受类型约束的新分支，不能只删拒绝或置 `Plan.valid` |
| `WeFeedbackBuilder` | 真实 UI/camera 与新 control proof 配对；现在强制 physical `gun_feedback`/chain/source_verified/desired、`selected_desired_barrel`，target key含 `k.weapon`。新增 variant需携带相应 reference-screen compensation 语义，不只替换字符串 |
| source token / target key / profile | runtime token覆盖 build、owner/epoch/generation、selector/实际 group/成员/slot/资源版本、control来源、UI/display、view/mode及目标变化；持久 profile仅保存可解释稳定 control/geometry/build/device/viewport/scale语义，不保存raw身份地址，也不自动套用 T-55 physical profile |
| `PixelTrackingComponent::parked` | 目前取旧 gun_feedback 的 owner TM与 `f.launch` 继承速度；新路径用 exact paired owner pose/独立 velocity 及原时间，保留真实静止阈值、姿态比较和 release/quiet 条件 |
| `pixel_preflight` / Service 最终发送 | 当前比较 latest physical gun identity；新路径比较最新 Frame 上同 source kind/control/key、original proof/lease、UI/display/current reticle/view、应用激活、目标重选、master与physical hold、revision/停止状态。旧 source proposal不能在新来源上发送 |

WE 像素 tracking/calibration、匹配 pixels/count 的增益/延迟/时间常数、已有模型保存加载、pending/confirm/release 与 KMBox 最终传输继续复用；radians/count 不接受 pixels。新 control来源的模型必须匹配新的稳定语义。native-angle backend另需真实链与逆解绑定，不随 pixel variant 自动开放。

## 验收顺序与不扩大的结论

1. root 先完成当前可选预算调度/计数增量，以唯一 owner、输入关闭的有界窗口记录逐次 world/bundle 结果及具体拒绝；沿用已记录的 `54d4c74` retained失败，不以每两秒status抽样算成功率，本文件不预写新结果。
2. 补所需的 desired producer/consumer/remote 证据，再实现窄的 source-only motor 观察及 exact pairing。定向宿主检查覆盖角度单位/矩阵一致性、两类 remote predicate、lock/parent拒绝、default/explicit语义、same proof/Memory/base/Frame/租约/20ms、全部新增依赖读取失败/终检变化/篡改和预算超时；不因文档而启动全套构建或实读。
3. 由 root 的既有 owner 在输入关闭状态取得当前 BTR paired actual/desired 和 UI 的独立正样本；观察武器/来源/模式/倍率切换与 missing/stale/future 样本撤回。只读正样本不能称响应/控制已验收。
4. 来源成立后再完成上述所有消费点的显式 variant 与模型匹配。逐事件验证 source/target变更、松开/取消/master关闭、待确认不连发、拒绝/过期/重复/不确定发送和恢复需释放；使用现有 explicit confirmation 与输出账本，不能重放旧 proposal。
5. 响应验收沿用当前会话已授权设备边界，由 root 按真实当前场景执行；本交接不自动发送脉冲或移动。性能、方向、连续性、适用时弹着与支持矩阵各自记录，不把发送成功写成命中证明。

本次交付仅为下一来源与接线条件。没有新的 live motor/desired、共同控制或完整发射验收结果；不结束 M4/M5，不扩大 supported capability。WE 原版恢复、当前 WT 功能和部分 C++ 复用继续分别计量，不因某个纯计算模块或定向回归通过而宣称完整 WE 控制服务接入。
