# M5 下一实时来源适配：复用现有本车 physics proof

日期：2026-12-18。研究基线 `bc5fe8a`，并读取当前工作树；其他代理正在修改的 Service、导弹和文档未改动。本次只新增本文件，未构建、提交、操作游戏/进程/DMA/KMBox，未下载或执行游戏二进制。WE 历史目录在本工作树的 sparse checkout 中不可见，使用本地 Git `HEAD:path` 读取已有追踪证据；本机 `D:/CodexWork/wt-we020-reference`、`wt-we021-reference` 的 Python 仅用于交叉阅读，没有重新执行原指令或增加验收计数。

## 建议先做的最小增量

**在现有采集器内部，从已通过的 selected context / ordinary world proof 提取原本车 native body 观察；保留原父 proof、身份、时间与租约，不新增 DMA reader，不要求完整 admitted launch，也不启用 airframe/mount/control capability。** 旧 `LaunchReport::original_pose` 可作为已有第三来源继续保留，不能成为前两路的前置条件。

这比再次建立 `platform_capability` 契约更接近当前缺口：纯契约已经存在，缺的是可供 aircraft/heli/ship 对照的真实原本车姿态及其来源关系。目前没有足够证据把它直接传成 WE `airframe_basis`，更没有证据赋予固定挂载、直升机炮塔或舰炮共同控制语义。root 应先完成这个观察增量，再由既有唯一 DMA owner 在代表场景中验收。

## 三条现有 parent 的 owner、门槛和原时间

| parent | 真实 owner 与 pose 来源 | 独立性 / 当前限制 | 正确保留的时刻与 proof |
| --- | --- | --- | --- |
| `SelectedLaunchContextObservation` | 唯一活动 Frame local 的完整 `EntityKey`；必须同时等于 `.15` original-local `module+0x804dda8` 和 candidate `+0x804ddb0`；physics 直接取同一 Unit `+0xc88` | 不读 `control+0x2150/+0x2158/+0x2850`，不依赖 LaunchReport、projectile/world 成功。要求 non8001/full18000、受支持 simple getter、manager/group/member/slot 和 mode/context；未知分支仍拒绝。context 可以在后续弹药/world 失败时独立有效 | `pose_sampled_ns` 在首次 pose 批次前记录；`guard_finished_ns` 是全部 consumed dependency 终检完成；`valid_until_ns = Frame.started_ns + 100ms`，不续期。`current(frame, context, now)` + `sealed_copy(memory, context)` + exact private proof；必要时在原绝对预算内 `revalidate` |
| `LaunchWorldSourceObservation` | ordinary producer parent 的 owner，已绑定 Frame local、original-local==candidate；随后从该 owner `+0xc88` 读 physics；输出 `owner_world_tm` 和独立 `world_group_tm` | 不要求旧 cache/LaunchReport。当前实现仍要完整 ordinary group/member/schedule/representative/local-pose 链后才完成并 seal world；不能用一份失败 world 的 public `physics_verified` 或残留 TM 作为已验证 body | body 用 `physics_sampled_ns`（保守取 world read start）和 `physics_guard_finished_ns`；parent `sampled_ns` 是更早 producer start，不能把两者混名；过期界取原 parent `valid_until_ns`。保留 world/member/schedule/producer exact proof。`sealed_copy(world)` **只校验 seal/connection，不单独检查当前 Frame/时效**，仍须完整 Frame owner/sequence/epoch/generation/build、parent pairing、lease 与原 proof revalidation |
| `LaunchReport::original_pose` / `Frame::owner_body_pose` | 旧 cache owner 首先匹配 candidate 或 original physics；只有 `owner_matches_original` 时才生成 body，candidate-only 成功 launch 不能伪装原本车 body | body 解码独立于后续弹药/环境/速度验证，但**尚不独立于 cache owner**，见下节。不能为了得到 body 放宽 cache launch 门槛 | `sampled_ns` 是 pose 首读前，`finished_ns` 是 mandatory guard 完成；`valid_until_ns = min(Frame.started_ns+100ms, pose_sampled_ns+100ms)`。`make_owner_body_pose` 复核 report/local identity、Frame、原时间和 native-basis 标签，不增加 DMA 读取；没有前两路那样的私有 Memory/connection proof，保持来源级别区别 |

三路输出都是 native physics pose，不是物理炮口。普通 world 的 `world_group_tm` 与 selected world 的 `world_result.world_tm` 是 group-local 与 owner-world 合成后的有效发射参考，**不能当作 body basis**。body 应取其对应的 `owner_world_tm`，并保留同一个 owner/physics parent。

另外，仓内目前普通独立链的实际类名是 `LaunchProducerGroupsReader` → member/schedule/pose → `LaunchWorldSourceReader` / `LaunchProducerSourceReader`，没有独立定义的 `LaunchContextReader`。不要因泛称“ordinary context”再造一套已有组件。

## LaunchReader 的具体 guard 顺序及可改范围

`src/transport/launch.cpp` 当前顺序如下（行号随 root 并行改动可能移动）：

1. `annotate` 约 625–635：先清 `frame.owner_body_pose`，再通过完整 launch immutable code gate。失败不得沿用旧 pose。
2. 约 694–708：读取 game/original-local/candidate roots；candidate 必须为有效指针。随后同批读 control、original Unit physics、candidate physics，**三者都要求有效**。
3. 约 713–734：读取 `control+control_owner` 与原 launch tuple；设置 matches-original/candidate。`report.owner==0` 当场 `OwnerUnavailable` 返回，pose 尚未读取；owner 不等于两路 physics 则 `OwnerMismatch`。匹配 candidate 优先选择 candidate physics。
4. 约 735–778：才读取 pose/vtable/virtual `+0x58`，验证 getter，然后双读根、id、两路 physics、control owner、vtable/getter、pose 和 launch bytes；任何变化/过期都失败。
5. 约 781–789：仅 matches-original 且 pose decode 成功时保存 `original_pose`。约 791 后才验证弹药 launch scalars；所以 InvalidLaunch 仍能保留 body，但 OwnerUnavailable 没有 body。
6. 约 892：通过 `make_owner_body_pose(report,frame,finished)` 发布，后者仍要求 `owner_binding_observed/owner_matches_original` 及 report.owner 一致。

因此，“独立于弹药”不能写成“独立于 cache”。当前 OwnerUnavailable 不能单凭 `Frame.owner_body_pose` 诊断飞机姿态缺失。**首个增量无需改这条顺序或削弱其中任何 gate**：从另外两条已有独立 proof 提取观察即可。只有在代表场景证明三路都不能提供 body、而原本车 physics 独立存在时，才另立 scoped 工作，把共有 original-local/registry/physics guard 抽为共享来源；不要删除 cache-owner 条件后继续把其结果放进 LaunchState。

## 精确来源与独立静态锚点

当前 `.15` binding 的原始 x64 PE 身份已记录在 `handoff/2026-12-17/aces-2.63.0.15-source-restoration.md` 和 M4 audit：SHA256 `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`。本次没有重读 PE 或重新声称动态验证。以下为现有已独立绑定的代码和字段，不是跨版本通用地址：

| 锚点 / 字段 | 已建立的语义 | 尚未建立的语义 |
| --- | --- | --- |
| `launch26315_anchors[0]`：RVA `0x33fe970`, 112B, hash `b71095d36a363579dc72b34ce52e1b5456251b1cb95a430226dbb765b0b4594f` | physics virtual `+0x58` 实现，转到 physics `+0x2d70` 原 pose | 飞机的机头/机翼方向、控制方式 |
| `[1]`：`0x5763d0`, 418B, hash `27d5e41a91b982fc34b89794ea01e8d9205f9a2102e71fba50da4cc9cd39d160` | double XYZ + float XYZW 40B → 48B native TMatrix；复用 `native_pose::decode`，包括原零 quaternion 分支 | 零 quaternion 特例不能视为实际飞机姿态测得正常；正交也不能证明控制语义 |
| Unit `+0xc88`；physics `+0x2d70` | 原本车 physics 与其 native world pose | Unit visual `+0xc4c`、Entity display TM 不可静默替代它 |
| `gun26315_anchors[0/1]`：`0x533c70` / `0x5526e0` | getter 和 selector 的已支持分支；selected context 另校验 Unit vtable/getter、group/slot backlink、availability | 原始 group index/type 不是 fixed/turret/naval-control 枚举 |
| `launch26315_anchors` 与 `m4-world-forward-native-audit.md` 的 `0x34b9630` consumer、`0x34b98a0` world composition、`0x34c0472` quaternion conversion | 发射 world composition 与 native +X launch forward；owner basis 三组为 `tm[0..2]`, `[3..5]`, `[6..8]`，translation `[9..11]` | launch +X 不能独自证明所有 aircraft/heli body forward/up 定义；group reference 也不等于真实物理多炮口 |

selected context 自己只需四个现有 getter/selector/physics/decode code chunks；不要为了 body 观察再等待 selected projectile/world 的全部 code chunks。普通 world 的来源门槛保留其原链，不凭这张表构造假 parent。

## WE source、hold、mount/group 各自实际含义

WE 计算镜像 SHA256 `9225707003893ac98f7bb2ae69e422f2bcfc6958896d18515463741c2ff4d8b1`，原指令证据见 Git `handoff/2026-12-15/wareyes-5.0.9.1/analysis/ida_general/{general.asm,report.json}`，以及 `handoff/2026-12-17/we-hold-evidence/hold.asm`。这些是 **WE 自有 snapshot 字段，不是 WT .15 offsets**。

- `0x1d34f8..0x1d39c1` 来源选择：snapshot `+0xa9c` 表示 body basis 可用，九浮点 basis 从 `+0xa78` 开始，第二组 `+0xa84..0xa8c` 用于沿 up 偏移自身位置 `+0xb98..0xba0` 两单位。`+0xac0` 有武器时优先使用 `+0xaa0` origin 和 `+0xaac` direction。只在 own type 为“飞机”且无武器时尝试 body；`0x1be510` 调用 `0x116020` 验证 basis，再取第一组为 normalized forward，origin 为自身位置。其他 own types 无武器走 gunsight。camera aim-origin/aim-direction 与发射 origin/direction 各自独立。
- `we020::firing_source` 保留上述顺序。当前生产 `prediction.cpp` 始终供给已验证 `source.weapon`，因此 body fallback dormant。`source.aircraft = owner_kind==0` 目前只用于既有 WE 计算组合，不能借此制造 body/control 事实。直升机/UAV 在 **target** 的 `airborne_type` 中成立，不代表 WE own-airframe fallback 自动支持直升机。
- hold-source 是上一空中目标的 **评分角修正**，不是机体保持控制。`0x1d3b96..0x1d3be0` 从发射 origin 高度与 model mass/diameter/drag 得到系数；`0x1d3fa3..0x1d41b8` 要求 previous ID、原角大于正 cone、目标是飞机/直升机/UAV，身份匹配的 confirmed velocity（snapshot `+0x754/+0x738/+0x740/+0x748`）优先，普通目标有效速度次之；匹配历史几何时使用原位置。积分命中且 miss-angle 改善才置 flag。C++ `hold_drag/hold_geometry`、`choose_velocity` 与 `GeneralHistory` 已有纯计算，可复用；不要把当前 target position 改名为原 hold_position 或把新 stamp 赋给旧 source。
- 当前 `selection.cpp` 已有可选 prior-airborne keep：只有已验证 selected launch 才取 hold coefficient/inherited velocity，再使用当前目标 velocity。它与 WE 完整历史位置/confirmed velocity 组合仍有区别。`OwnerBodyPose` 没有补齐这条 hold-target 身份/历史链，飞机作为目标与飞机作为驾驶平台是两项验收。
- `.15` `SelectedLaunchContextReader` 的 actual selected group、`gun+0x1d0` mount TM、`gun+0x200` muzzle population、slot `+0x10c` roll、NativeGunChain 的 Y/P、锁定/parent/remote 字段有各自 native 几何用途。**名称含 mount、角度为零、锁定标志、第一成员、group type 或 flag mask 均不足以定性 FixedMount、HelicopterTurret 或 common-control group。** 当前 parent/remote 不支持分支应继续拒绝，不能以本车 pose 替代外部炮塔方向。
- `we020::NavalSequence` 是舰船目标候选、历史测速、目标/参考平面与 dispatch 的纯组合，不是舰炮组硬件控制适配器。它没有提供 WT selected group→各 tower/muzzle/共用瞄准命令/射界 的来源映射。WE `model_class` 0/1/2/5 与 native drag mode 不同，原 `field20/field9b0/field730/...` 与两份 80-unit 时钟不能填成 WT 同名偏移或统一 Frame 时刻。已有 M4 effective group 是发射计算参考，也不自动证明 naval common-control。

## root 可直接实施的窄模块边界

建议名 `OwnerBodyObservation`（或扩展现有 `OwnerBodyPoseSnapshot` 的来源封装），而非 `AirframeSnapshot`。不要再次复制 pose decode、WE source 数学或 capability evaluator。

1. **提取发生在各 collector 内。** `SelectedLaunchSourceReader` 和 `LaunchProducerSourceReader` 都持有私有 `BudgetMemory`，其子 proof 绑定的是这个精确 Memory，不是外部 Session 的 Memory。Session 不能把外层 Memory 传给 `sealed_copy` 来假装同源。给 collector 增加窄的提取/结果成员，内部调用现有 public sealed/current 接口，保留原 context/world 的共享 proof；无需增加任意 friend、公开 proof constructor 或复制一个伪 Frame。
2. selected 首选：context 完成 `current + sealed_copy` 即可得到 body；不因 projectile/world 失败丢弃它。最好在 context 通过后立即捕获该观察，后续若超绝对预算/lease则不发布。ordinary 从真正 sealed、paired、current 的 world 抽取 owner pose；旧 report 仅在原 `make_owner_body_pose` 成立时保留。不同来源可并列诊断；消费时选一份完整 parent，不把三份字段拼成“更完整”新 observation。
3. 结果保留完整 owner key、physics identity（只在内存）、build/sequence/epoch/generation、native transform、原 body sample/guard 时刻、原 lease、来源枚举和原 parent token。语义标签继续 `native_physics_tm_unverified_airframe`。三路的 parent 存活期、精确 Memory proof 能力和失败原因不同，不将旧 report 包装成已有 private proof。
4. 内存中可计算三根 **unnamed native axis candidates** 与 selected weapon actual/desired axes、reticle ray 的关系，给 representative aircraft/heli/ship 对照使用。公开 telemetry 只输出有界 availability、原时间、来源、norm/orthogonality/角度残差，不序列化原地址、身份、world TM/坐标或原始 pose。named forward/up、fixed mount、common control 和 firing sector 继续 absent。
5. 发布点：Session 目前约 `1577` 的 `owner_body_pose` status 只检查旧 LaunchReport；约 `1697` 已有独立 selected source poll 和 `selected_context_summary`，即使无 admitted launch 仍拿得到 selected context 结果。先从这个位置增加独立 body status / observation；若交给 assist immutable Frame，必须为**相同 source Frame** 构造 enriched copy，按原 sequence/epoch/generation/build 和未过期 parent 发布，不能把观察塞到 `latest` 的另一帧。不要复用仅在 admitted_launch 成功时执行的发布条件阻断 body，也不要以 body 发布使 launch/capability 成功。
6. 最小改动范围建议：collector 的窄提取结果/接口、独立纯 body admission/composition 文件、Session 的现有 source diagnostics/publish 边界及有针对性的 synthetic source 测试。无需先改 `prediction.cpp`、control Service、KMBox、平台分类、已有 ordinary/selected source admission 或旧 LaunchReader guard 顺序。

下一增量测试应验证：三个 parent 的精确 owner/Frame/lease、private Memory 与连接 lifetime、parent tamper、同一公开 tuple 不同 proof、过期/未来/超预算、candidate-only 不能替换原本车、弹药/world 失败而独立 selected context 仍可诊断、body 发布不增加 `admitted_launch`/prediction/follow；不能只用 identity TM 测试来声称飞机轴成立。

## 动态验收仍缺什么

本报告无新增动态正样本。现有 T-55 body 观察只证明该车原本车 tuple；现有 selected context 的已记录连接曾因 `local_identity_unavailable` 拒绝，617 synthetic 检查不能取代飞机/直升机/舰船真实来源。

唯一 owner 后续应输入关闭，在各代表场景确认完整 local/candidate/registry/physics 关联、原始时刻、连续姿态与视角/载具切换失效；用独立已知机头/机翼/甲板方向和既有实际武器/视线来源检验轴方向与符号。挂载固定/可转、父从控制、共用命令和射界须另取当前 native consumer/control 证据与动态反馈，不能只以方向短时相等证明。完成这些之后才设计命名 Airframe/Mount/Naval adapter，映射 WE source，最后再做各控制模式 profile、方向/响应/松开与不确定写入验收。

文档以 `git diff --no-index --check -- /dev/null handoff/2026-12-18/m5-next-live-adapter.md` 检查（新增未暂存文件也实际纳入），通过；没有执行代码测试。此增量不宣称 M5 完成、不扩大支持矩阵。
