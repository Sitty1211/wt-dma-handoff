# M4 selected18000：selector 前置分支与 desired/control 下一来源

日期：2026-12-18。基线 `ad46154`。本次只新增本文件，未改代码、共享文档、配置或现有来源门槛，未构建、提交、联网、运行游戏/DMA/设备。本地 `.15` PE 仅以 pefile/Capstone 有界只读解码四个**已有独立 hash**的 span；未执行原程序、未保存数据库、未新增原始字节或身份信息。现有 reverse 技能已先读；所列技能偏协议/API，不据此增加抓包、进程或设备操作。

## 首要阻塞已变为真实 selector prebranch

root 报告新的唯一 owner 只读窗口：`.15` core 通过，本车 BTR-82AT，state 0、control predicate true；selected context/projectile/world 的 4/13/26 个代码块均通过。context 在 **1 batch / 13 requests / 171B** 后返回 `selector_prebranch_unsupported`；旧 cache 为 OwnerUnavailable，新 body/launch 均未取得。无 KMBox 动作。

这轮证据只说明 native `U+0x58 & 2` 非零，从而碰到当前 host 的保守拒绝；**不证明 native 最终采用特殊 group，不证明 group type 23，更不证明 remote/common control**。此前 state 2 阻塞已消除，不应继续用旧状态解释这次失败，也不应为同一 BTR 结果重复大范围读取。

最小下一来源应先完整复现下面受支持的 **direct-mode selector prebranch**，再观察 native member/control 配对；现有 effective group 的 actual-only 求解与控制仍分开。

## 已有 anchor 的有界静态复核

磁盘文件：用户既有本机 `D:/Lenovo/Downloads/aces (3).exe`，既有完整 SHA256 为 `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`。本次实际核对 x64、timestamp `1797497316`、image size `141877248`，及下表四段精确 SHA256；没有重算整个文件或把这些结果称为 live 字段验证。

| `.15` RVA / bytes | 本次比对的现有 hash | 可证明的范围 |
| --- | --- | --- |
| `0x5526e0` / 818 | `1b01f21af1b36bb777277e2fe0d85df78f100a8b805596b971401e27e86cfbad` | 完整 selector 的 prebranch、模式、type23、4080 与普通请求/回退控制流 |
| `0x533c70` / 440 | `29c6fc60bdd5e480b1b7001f8e026893babd908643e19e7f2582d0a06bca83ed` | getter 用 `DL=1` 调 selector、取实际 selected group 第一成员、availability replacement 分支 |
| `0x15d5dc8` / 289 | `b4e814e348de04e3417303e2ab9ce37dffea35c22d4b2124298bfb90a3acbbd2` | manager owner/remote flag/source slot/parent 解析的**已有函数内片段**；不是完整函数或所有 linked 分支闭合 |
| `0x15d70f5` / 439 | `db45014b1836be70f0121e8c2a9d1146f04ec9f9b0d874fa6a3bf1a566c064ae` | 应用角缓存、slot actual/integrator 与 gun Y/P 矩阵写入片段；不是 desired 字段全部 producer 的新证明 |

以上 hash 已存在 `include/wt/weapon_layout.hpp::gun26315_anchors`。新 reader 应复用其 live hash verification，不建立“disk 检查通过即免 live code gate”的开关。physics/decoder、group/world 和 reticle 的已有独立 anchors 继续各自负责。

## selector 的精确前置分支

U 为已完整绑定 Frame original-local==candidate 的 Unit，C=`[game+0x400]`，M=`[U+0x1038]`。getter 在 `0x533d15..0x533d1a` 明确调用 `0x5526e0(U, true)`，第二参数的 `DL=1` 影响负值回退。以下为本次直接解码确认的控制流，不是由车型推断：

```text
if !(u8(U+0x58) & 2): goto ordinary_selector
if u32(U+0x88)==0 && u16(U+0x8c)!=13: goto ordinary_selector
if u32(U+0x90) & 0x1000014: goto ordinary_selector
P = u64(U+0x25b0)
if u8(P+0x300) != 1: goto ordinary_selector
mode = resolve_mode(game/context/alternate)  // 下文；不假设固定值
if mode == 24: goto ordinary_selector
if M == null: goto ordinary_selector
requested = i32(U+0x2c70)
if unsigned(requested) >= native_group_count: goto ordinary_selector
if u32(group_record(requested)+0x14) != 23: goto ordinary_selector
special = i32(U+0x4080)
return special >= 0 ? special : i32(U+0x2c48) // getter 的 DL=1

ordinary_selector:
    // 当前 reader 已拒绝 flags90 的 state fallback 位和 mode24，
    // 且只支持直接 C+488 的模式来源。在该受支持子集内：
    return i32(U+0x2c70) >= 0 ? i32(U+0x2c70) : i32(U+0x2c48)
```

关键 RVA：`0x5526e6` 检查 bit 2；`0x552718..0x552726` 读取 P/+300；`0x5527aa` 直接 mode；`0x5527b0` 排除 24；`0x5527c1..0x5527f3` requested 范围和 type23；`0x5527f5..0x55280f` special/fallback；普通入口 `0x552814`，普通 requested/fallback `0x5529f1..0x552a0b`。

`resolve_mode` 与现有 context 的模式证据相同：读取 `[game+0x410]` 可选对象 `+0x5e9`；alternate root=`[module+0x8022460]`。context flag 非零，或 alternate root 为空，或 alternate `+0x60==0`，走直接 `C+0x488`。否则通过 `[U+0x4070]+0x1bbc` 索引 C 的 `+0x2e0/+0x2f0` mode-object 表，并 virtual `+0x18` 解析；这条 virtual-mode 分支仍未实现，应继续拒绝，不调用 native。首个新增 subset 也继续拒绝 mode24，避免顺带扩展其 getter manager `+0x5a8/+0x5b8`、linked selector 等复杂分支。

现有 context 在读取 state/U+58 后立刻拒绝，因此这次 1-batch BTR 样本**尚没有** P/+300、direct mode/context、requested group/type 或 special4080 的已验证值。当前 name、state0、masked18000 或 code anchors 全通过均不能补这些值。

## 可实施的最小 prebranch collector 增量

继续扩展 `SelectedLaunchContextReader`，无需绕回受 cache owner 阻断的 `inspect_selected_gun`，也不新增 DMA owner。保留当前 owner/registry/native state/selector/getter/manager/physics 的 private proof 及原绝对预算。

1. bit2 清零时保持当前 simple 分支。bit2 置位且当前 stricter active-state 通过时，捕获 `U+0x25b0` 和 consumed `P+0x300`；native 未显式判 P 空，但 host 必须检查有效指针/范围、成功读取并纳入前后 guard。未知读取不能当 `!=1`。
2. `P+300 !=1` 时，prebranch 被真实否定；仍用现有 direct-mode 路径和普通 requested/fallback，所有 consumed 字段保留同一个 context proof。不要因 byte 非零就当等于1。
3. `P+300==1` 时，在现有 direct mode 解析通过且 mode!=24 后，按原 unsigned 范围检查 requested。requested 为负时 native prebranch 不读取该 group/type，普通 DL=1 可回退；非负越界最终仍会被现有实际 selected-group 范围拒绝。不要解引用越界 requested record。
4. requested 在范围内且其 `record+0x14 !=23` 时仍走普通分支。只有等于23时，捕获 `U+0x4080` 并按上面 true-argument 规则取 effective group。**requested record 和实际 effective selected record 可以不同，二者都要被正确捕获/guard。** effective group 继续有界、非空，所有实际成员 owner/group/slot/vtable 与 slot backlink 必须匹配它，availability replacement 分支仍拒绝。
5. 保留原 raw `requested_group`/`fallback_group`，增明确 `selector_source`（ordinary requested / ordinary fallback / special4080 / special fallback）及按 consumed path 可选的 P/status/type/special。不要复用 `fallback_used = requested<0` 表达 special 的负值回退，不要把 U4080重命名为 requested。私有 seal/current/same_proof/revalidate 和后代使用的 exact parent 比较必须覆盖新字段、原依赖字节及 branch，即使最终数值相同也不能混淆来源。
6. root 既有 owner 输入关闭地采一段有界结果即可回答 BTR 的实际子分支。先保留独立 body/context/launch readiness，再看 projectile/world 的具体下一个失败。新正样本不自动晋升控制；若 budget不足先记录有界拒绝，不能延长 lease 或删除 guard。

最小 synthetic 增量应覆盖 P/+300 的0/1/2/读取失败与竞态、bit2两路径、type23/非23、special正/负、requested负/越界、requested record≠actual record、direct-mode context/alternate consumed 分支、mode24与virtual-mode拒绝、各新依赖原 proof 重验/篡改和完整真实后代组合。不应只给 public observation 新增一个 `prebranch_supported=true`。

## selected representative、group 与物理控制身份

getter `0x533d4f/0x533d52` 返回实际 selected group 的**第一 gun**；availability 不满足时还有 `0x533d85..0x533e26` 的同 slot-role replacement，现有 context 对该分支明确拒绝。因此 `SelectedLaunchContext.selected_identity/selected_slot` 目前是已支持 getter 的 representative，不是“所有炮共同控制这个 slot”的证据。

selected projectile 从 descriptor 资源、element-zero speed 和环境读取其参数；selected world 则按 representative 的**实际 group**、resource 阈值与 per-member admission 取样并 reduce，native world quaternion 后得到有效发射参考。group key 完整绑定 member/resource/descriptor/element/group/owner 和 exact parent，但仍是 `NativeSelectedGroupReference`，不是 physical `GunFollowIdentity`。不将它塞到 `WeaponKey`，不把平均 actual 方向填成 desired，也不以 `selected_body_source` 的 native body 代替炮塔轴。

## 旧 selected-gun 的两个多源拒绝属于什么

| 当前 `inspect_selected_gun` 拒绝 | 已可观察 | 拒绝的真正边界 |
| --- | --- | --- |
| `.63 group_count!=1` → `multi_gun_cache_source_unbound` | 最多4个实际成员的 bounded owner/group/slot/backlink 和 declared muzzle metadata | 缺旧 cache 与唯一 physical selected/active barrel 的来源绑定，以及 per-member actual/desired/control 配对。不是 C++ 不会合成多矩阵；M4 新 world 已能计算 effective group。该旧入口还要求 `LaunchReport.success()`，所以 cache OwnerUnavailable 时更早就没有读取这些 payload |
| 单 gun `muzzle_count>1` → `multiple_muzzles_unsupported` | 最多4个 explicit local rigid muzzle TM inventory | 旧 feedback identity/NativeGunChain 只有一个 verified muzzle/desired axis，未选择或证明完整物理集合和控制目标。不是这些 explicit TM 数学不可组合；新 group reader可按原 native call取全部样本。但仅选第一muzzle或伪造平均physical muzzle会改变来源含义 |
| 多于host预算、unreadable/count/pointer/backlink/matrix错误 | 没有完整可靠 inventory | 这是实际 bounds/source/numeric 拒绝，不能当“有枚举就支持” |
| stored/default/mechanism/linked 不支持 | 只知道相关 pointer/flag或部分本车字段 | 缺该 native 分支的 producer/坐标/父从来源；不能用 inline default、同车矩阵或假virtual返回替代 |

新 group 数学与旧 physical feedback 的职责不同，因此不删除旧 `muzzle_count<=1` gate，也不将新的 group 结果反向包装成旧 selected source。

## 真实 motor/desired 与 NativeGunChain 已知字段

以下为 `.15` 实际 **slot-relative** 地址，消除代码中沿用旧 buffer 标签的歧义：`slot_motor=0x78`，当前代码的 `motor[old_offset-0x80]` 要再加0x78。

| `.15` 字段 | 当前含义与限制 |
| --- | --- |
| slot `+0x10` | gun backlink；不能只信 gun+0x24，必须 round trip |
| slot `+0x78/+0x7c` | actual/integrator yaw/pitch（degrees）；gun Y=`+0xf8`、P=`+0x158` 的形状/角度独立配对 |
| slot `+0x98/+0x9c` | applied angle cache；不同 staging，不能在actual矩阵失败后fallback替代 |
| slot `+0xd0/+0xd4` | 当前 ordinary binding 的 desired yaw/pitch（degrees），显式转radians；本次没有补出其所有control producer/linked分支的新证明 |
| slot `+0x90/+0x91` | yaw/pitch lock bytes，当前 same-slot desired pairing要求都为0 |
| slot `+0x16a/+0x16c` | signed parent/follower selectors，当前same-slot要求都为-1 |
| slot `+0x10c` | roll radians；不是旧标签字面slot+0x114 |
| gun A `+0x98`、D `+0x128`、B `+0xc8`、mount `+0x1d0`、explicit Q=`[gun+0x200]+48*i` | 组成 NativeGunChain 的静态/挂载因子；native computed L=A×Y×D×B×P，另加roll/mount/Q；default group sample与旧selected inline+188的调用语义不同 |

本次复核的 `0x15d70f5` 片段明确写 slot+98/+9c，经yaw wrap写+78/+7c，再写 gun Y/P。这支持“actual矩阵/积分器与applied cache分层”的已有事实，**没有读取 desired+d0/+d4 的完整producer**，不能用该片段一口气宣称full18000的desired配对已经成立。

`0x15d5dc8` 片段从 manager+278 owner 检查完整 F94 mask `0x18008`，另取 `[owner+0xf98]+0x300 !=0`、linked Unit `+0x4070`、index `+0x1bbc`、C mode表和linked manager slots，再解析 slot parent `+0x16c`、gun virtual `+0x220`。**这个 remote 指针/非零谓词与 selector 的 `[U+0x25b0]+300==1` 不同。** 现有 context公开 `owner_flags94_masked` 仅含 `0x18001`，不足以判断bit8；控制适配必须另保留其真正consumed raw F94/remote dependency。unknown parent/linked/native virtual结果继续拒绝。

NativeGunChain 与 `evaluate_native_axis` 已能在已验证same-slot语义上，将测得desired yaw/pitch重新组成world方向并作局部逆解；它不是多自由度 group controller，也不证明多个 slot 收同一个mouse命令。各gun的实际axis相等、desired角数值相等或共享owner/group均不足以证明共用control source。

## UI 准星可以复用什么，还缺什么

`AimReticleReader` 的 `.15` anchors 是 `0x17a15e4/61B`、`0x17a1499/27B`、`0x18c86e0/34B`；UI root=`module+0x80956a8`，display root=`+0x80966b8`，真实pixel=`ui+0xd94`，viewport=`display+0x20`。已有双读、100ms租约与20ms camera skew；`bind_we_reticle_ray` 复用camera+pixel生成独立aim-origin/aim-direction，不增加读取。

这些是**真实 UI cursor 与相机射线**。代码的 `alignment_verified`依据T-55第三人称/optics用户验收，不代表BTR当前模式、所有炮组、飞机/舰船均完成画面与control映射。`view_mode=0` 是宿主UI-pixel分支标签，不是新读到的native optics/control mode。

UI射线可以作为下一只读 `desired sight candidate`；不能直接改名 `desired barrel/group direction`。至少要在BTR实际direct-mode/group上证明：当前mouse控制该视线，视线对应哪一受控slot/挂载；同source切换/倍率/weapon变化会失效；已配对desired motor/world响应与该视线关系符合nativeconsumer和实测。camera ray的origin与effective muzzle origin不同，近距parallax也不能通过把direction直接相等解决。

## 从 ActualBarrel readonly 到控制的最小分步方案

**A：先解开真实prebranch上下文。** 按上面subset扩context，取得当前BTR真实selected group/physics/body/launch；保留所有private proof。此时无需改prediction或控制，即能检查下一来源。

**B：独立只读 member-control 观察。** 在 `SelectedLaunchSourceReader` 的同一个private BudgetMemory/原绝对期限内，增加窄的 `SelectedGroupControlObservation`（名称建议）：持有原 selected context proof和有效group key；逐个实际成员/slot读same-slot的actual Y/P、desired+d0/+d4、lock/parent、必要remote/linked来源和完整静态chain、原ownermodel；清楚记录每个member/muzzle，保留原时刻/20ms窗口/最短租约。先只支持可独立证明的same-Unit/same-slot、lock=0、parent=-1、无未知remote override；其余给出具体拒绝。不要复用旧LaunchReport来伪造“WorldVerified”才能调用gun_selection；可抽共享纯几何/angle配对helper，来源依然由新collector自己seal。

将真实reticle/camera样本作为**独立paired candidate**，在同Frame/lease下输出desired-sight对actual/desired-member方向的有界残差。即使这些成员角都可观察，也先保持 `common_control_verified=false`：需要native命令消费/父从映射和代表场景响应，才能决定是selected representative视线、单motor多muzzle，还是多motor共同命令。此增量不平均actual代desired，也不先设计一个虚构group角。

**C：计算来源与控制来源分别命名。** 对单motor多explicit muzzle，真实一个desired yaw/pitch及全muzzle chain是较小候选；对多motor group，没有共同控制证明前可逐member只读计算desired候选，不能把它们reduce为已验证common desired。若真正控制量是UI sight，应设独立 `DesiredSight` / `ControlSourceKey`，由effective launch加真实sight/control proof组成，不创建physical WeaponKey。只有native/动态证明可重组desired group reference后，才可按匹配的geometry/model/source semantics送WE求解；ActualBarrel预览继续保留。

**D：最后才接像素控制。** 当前明确阻塞在：

- `make_weapon_snapshot` 的group分支刻意不生成key/selected_muzzle/desired/nativegeometry。
- `prediction.cpp` 对group+WE pixel返回 `effective_group_desired_direction_unavailable`，group `Plan.valid=false`，原AimSolution还检查private bundle生命周期/身份，不允许附带native请求。
- `WeFeedbackBuilder` 强制单gun_feedback/chain/desired配对，以physical `k.weapon/slot/ammo/muzzle`建立source token/profile/target key，prediction还要求 `selected_desired_barrel` 标签。不能只把该字符串替换为group标签就称反馈成立。
- `PixelTrackingComponent::parked` 和 `pixel_preflight` 也依赖旧gun_feedback；最新帧preflight比较physical identity。它们需要新增显式source-kind的group control proof/owner/geometry/lease/latest-frame检查，不能填假的gun_feedback来绕过。

上述调用点需共同改为显式selected/group control variant。group模式的runtime token要覆盖effective source/control proof语义、owner/epoch/generation、真实group/member/resource/selection、UI/display/视图和切换；持久化profile只能含可解释稳定chain/control语义、build/device/viewport/scale，不能保存raw地址，也不能自动复用T-55单炮profile。pending/confirm/physical hold/source change/unknown write继续用已有WE controller与KMBox最终传输，不复制服务或放宽门槛。只有这些条件及独立响应验收成立后，才开放group像素跟随；native-angle backend另需其真实逆解模型，不随pixel接入自动启用。

## 本次交付与未验证点

本次静态增量实际新增的是四个已有anchor span的有界复核、完整prebranch子集与具体新增guard字段、group desired/control可实施边界。没有新增算法、运行代码、测试计数或实机正样本。

首个下一实施点是 **U+25b0/+300、requested type23、U+4080 的真实selector闭合**。BTR哪条子分支、desired producer/父从关系、真实UI sight映射、共同control及响应均仍待唯一owner验证。本报告不扩大支持矩阵，不将effective group求解、独立body或UIcursor读取成功升级为可发送input。
