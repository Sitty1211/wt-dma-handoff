# M6：`.15` 唯一目标到本车确认的首要缺项

日期：2026-12-18。审计源码：`ad46154fbb55758059d4c04060fde84b937c1d43`。本项只读源码、已有 WE 证据和本地游戏 PE，只新增本文件；没有构建、提交、启动产品、连接 DMA/KMBox 或操作 root 的唯一采集 owner。当前宿主游戏版本由 root 的实时 owner 核对；本文件的 `.15` 是独立静态镜像身份，不代表当前场景实读。

## 结论与首要卡点

当前首要缺项是**当前游戏的唯一目标引用语义及其有效/撤回生产闭环**，不是 WE 索引谓词或更多缓存统计。`native_rocket_reader.cpp` 在已知具体制导类型中能 guarded 读取候选 `guidance+0x124/+0x128`，但所有生产路径都明确不填写 `Sample.target/target_verified/target_sampled_ns`；`.15` profile 的 `target.enabled=false`、`verified_unique_target=false`，候选 `publish_target=false`，构造器还会拒绝 `publish_target=true`。因此“未出现本车警报”不能被解读为目标读取已经返回空。

需要先证明：候选 key 在具体制导类型与当前执行分支里确实代表当前选定目标，而不是历史保持值、信号候选、转发中间值或另一 Rocket；还要证明 tracker、key、分支结果及目标身份的配对、失效和原时间。之后才由唯一 owner 取得真实本车目标正样本及目标转移/脱锁/消失样本。不得通过改 profile、重复同时间戳、放宽租约、`target_me=true`、单个 contributor 或 opposing source 绕过此缺口。

## 现有实际读取与 consumer

源码定位：`wt-dma/src/transport/native_rocket_reader.cpp` 的构造器、`annotate_guidance()`、`poll()`；`wt-dma/config/rockets-aces-2.63.0.15.json`；`wt-dma/src/assist/missile_warning.cpp::target_state()`。

| 现有事实 | 范围与门槛 | 不能推出的结论 |
| --- | --- | --- |
| `Rocket+0x718` 指向 guidance，`guidance+0x4d` 发布 seeker tracking | 独立原代码锚点、具体 vtable/update、Rocket EID/row/object/state/pointer 与末 guard | `true` 不证明目标为本车；`false` 也不证明全场无威胁 |
| `guidance+0x124` uint32 key、`+0x128` float metric 的8字节候选块 | 仅 `contributors_vtable=0x6ce5308` 具体类型；两次块相等，且完整 guidance guard 通过才记 `observed` | 不是所有制导类型的通用目标字段；`observed` 不表示 key 非空、tracking 真或目标语义已验收 |
| 候选 key 的 Unit 分支 | 非 `UINT32_MAX` 且 `key>=0xffff0000`，低16位取 registry slot；与当前 Frame 实体、slot/address/id/control 及原 registry header 末 guard 配对 | 不是 WE int16 指导索引；不能直接映射成 WE `+0x34` 或复用 `.71` 地址 |
| `probe.local_matches` | tracking 真、metric 有限非负、key 可解析为受 guard Unit，且完整 key 等于 Frame 本车且存活 | 仍是候选诊断；不会写 `target_verified`。合成 fixture 已有 local_matches=1，但它不是实机确认 |
| `guidance+0x80` count 和 `+0x84` 的8字节贡献记录 | 正权重 Unit 关联；全集合不能解析时只保留已证明的正存在 | 列表含本车、列表只有一条、第一条与本车相同，都不是唯一当前目标 |
| 最终本车告警 consumer | `target_verified`、非空完整 `EntityKey`、原目标时间新鲜且与导弹/本车时间满足 skew，完整 key 等于本车 | CPA、接近、owner army、WE ETA/关系不能填补目标来源 |

Reader 当前还保守排除 Rocket key 的 Unit 映射：`key<0xffff0000` 不经 owner Unit 转换。原生 resolver 对此有独立 Rocket target-interface 分支；把另一 Rocket 的 owner 当本车会混淆“目标是某导弹”与“目标是本车”。

## 已核对的 `.15` 静态 producer/consumer

使用现有本地 pefile/Capstone 直接读取 `D:/Lenovo/Downloads/aces (3).exe`，未执行镜像。SHA256 重新核对为 `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`，image base `0x140000000`。现有 guidance profile 的 **32/32** 独立磁盘 anchors 重新匹配；这是静态字节核对，不是本次在线代码核对或动态目标验收。下列地址均为 `.15` RVA。

| 指令证据 | 确认的最小事实 |
| --- | --- |
| `0x538669a`：`r12=guidance+0xe0`；`0x5386b01` 和 `0x5387823` 将该状态传入 `0x3e02580` | 当前选中具体制导 update 的 state 子对象与候选 `+0x124/+0x128` 地址关系已成立：`0xe0+0x44/+0x48` |
| `0x3e02580..0x3e05cb7` 的多处分支调用 `0x3dff800`，如 `0x3e028e2/0x3e02c82/0x3e02df2/0x3e030bd/0x3e04ce4` | 选中状态经过分支/扫描转发；不能只见一条写指令便断言所有分支都产生相同意义的当前目标 |
| `0x3e010b3` 调用所选接口 `vtable+0x18`，`0x3e010b6` 将 eax 写入 state `+0x44`；`0x3e010cc` 调用接口 `+0x40` 取得位置，`0x3e010cf..0x3e01110` 作三轴差、平方和、sqrt，写 state `+0x48` | 至少此明确分支的 key 来自被选接口，metric 为该分支的距离计算；metric 不是原生唯一性有效位或时间戳 |
| `0x3dff918` 写 state `+0x44/+0x48 = UINT32_MAX/-1.0f`；`0x3e00a92/+0x3e00a99`、`0x3e00b01`、`0x3e011a0` 等分支写无目标/回退状态；`0x3e01769` 另写 `+0x48` 后输出接口 key | 哨兵与保持/其他分支确实存在；必须逐分支恢复新鲜性、key/metric 是否同步更新和 bool 输出含义，不能用稳定8字节或非负 metric 替代 |
| `0x5387255` 从 update 的栈输出 `+0xb7` 取值，`0x5387276` 写 guidance `+0x4d`；`+0x4c` 则单独由内部 `+0xd4>=2` 产生 | tracking bool 有独立生产路径；当前探针的 tracker/key 两次 guard 证明本次读取一致，尚未证明同一个原生选中事件及其撤回语义 |
| `0x3dffffa..0x3e00004` 以 state `+0x44` 调用 `0x67ce60`；该 resolver 边界为 `0x67ce60..0x67cfaf` | key 有真实 native consumer，可继续沿它闭合身份，不能当任意 raw32 slot |
| `0x67ce6e` 拒绝 `-1`，`0x67ce77` 分 `>=0xffff0000` Unit 与较小 Rocket key；Unit 路径取全局 game、slot vector `+0x350/count+0x360`，检查 `Unit+0x88/+0x8c/+0x90` 后返回 `Unit+0x15f8` | 当前 Unit probe 的 namespace/control 门槛有独立 native 对照；完整 Unit 身份仍须 registry/slot/id/lifecycle guard，不以 slot 单独证明 |
| resolver 的 Rocket 路径调用 `0x66c4d0`，再检查 Rocket 自身状态/模板时间并可能返回 `Rocket+0x4c8` | 对方仍是 Rocket target interface；其 owner Unit 不等于目标 Unit |
| `0x159413f` 一带只消费 tracking/类型输出；`0x1594630..0x15947c2` 消费贡献列表第一条 key，比较 Unit 低位身份和显示上下文 | 这两块既有 anchors 支持 tracking/关联展示，不提供“唯一选中目标为本车”的额外许可 |

本地历史 `D:/CodexWork/wt-263-adaptation/target-review-20261217` 的 `0x53817b0/0x3dfd8e0/0x3dfab60` 是 `.9` 导航资料。本次用 `.15` 实际 PE 独立重解了以上对应函数和锚点；历史地址没有直接投入当前产品读取。

## WE 已恢复规则为何不能代填当前来源

已读本地原交接 `outputs/WE-MissileTargetMe-20261217/evidence/we-missile-target-me.md` 与 `outputs/WE-MissileOwnUnit-20261217/evidence/we-missile-own-unit-context.md`（位于 `C:/Users/Lenovo/Documents/Codex/2026-12-15/wareyes-5-0-9-1-d`），并对照仓库 `we_missile.hpp/.cpp`、`probe_we_missile_target_me_native.py`、`probe_we_missile_target_record_native.py` 与现有组合检查。未重复执行 corpus。

- WE `guidance_resolver_window` 来自 `0xa5a5c3..0xa5a64b`：prepared 导弹 `source_flag_30` 或 guided_bomb、guidance_valid、flag31/32、非零且1000 ms内原指导时间，才允许调用 resolver。它只是“可调用”，不是“返回目标”。
- WE `target_me_gate` 来自 `0xa5b342`、写决策 `+0x4c`：类别/模式、非 self source、resolver 已允许、本车 Unit 新鲜、非负本车 int16 index 与导弹 guidance index 相同。它**不要求 resolver 返回唯一行，也不要求双样本 cache 已确认**。现有组合检查明确有 `target_me=true` 而 resolved/confirmed row 均为空的歧义用例。
- WE `resolve_target` 对准备好的 Unit 集合按同 index 过滤类别、状态、排除 helper、双 motion 样本/位置/速度和1500 ms，第二个合格候选导致歧义。索引0有效；不能复用关系 conflict 扫描的 index>0 条件。
- WE `update_target_record` 来自 `0xa5a733..0xa5a95f`，只稳定已经解析的 identity/address/generation/index，至少两个不同 guidance source stamp 后确认；重复时间不能增加样本。它不识别当前 WT 某字段是不是目标。
- WE 本车扫描是第一条地址相同 Unit 提供 team/index/generation，再独立判断新鲜；与目标解析的“第二条即歧义”不同。不能用 WT registry slot 或 `EntityKey.id` 猜 WE prepared int16 index/generation。
- 上述 WE 1000/1500 ms 是原算法 prepared 规则，不能扩大当前 WT 150 ms 源租约或替代末 guard。即使纯计算返回 `target_me` 和 `confirmed_row`，缺少当前字段语义映射与真实正样本时仍不得设置 WT `target_verified`。

## 如何区分没有尝试、返回空、partial 与语义未知

现有 status 中零值有条件，不能无条件写成“目标为空”。`poll()` 每次重建 status；无 guidance 节点本身有意义，不能用上一批补零或补结果。

| 可见状态/条件 | 正确判读 |
| --- | --- |
| source 未 ready、空 base sample、未建立 guidance root，因此根本未调用 `annotate_guidance()` | 本批目标未尝试；不是目标为空。需先看 base `state/accepted`、query/row/guard 结果 |
| `guidance.state=disabled` 或 `guidance_no_remaining_budget` | 可选 stage 未执行动态目标读取；前者还可能是配置/限额/tokens为空。预算耗尽不证明目标不存在 |
| `code_pending_samples>0`、unknown vtable 或 profile/code rejected | 该具体类型未有完整可用代码证据；不是读取返回空 |
| `null_guidance>0` 或 `observed=0` | 只能按当前 stage 解释。`null_guidance` 会计入零初始化 pointer，包括 pointer read 未成功的情形；header 失败也可被跳过，现有汇总没有逐对象暴露全部失败原因。不能仅凭此字段宣称已 guarded 证明空指针/无目标 |
| `selected_target_probe.observed>0` | base/具体类型/候选8字节前后相等；没有要求 tracking、key 非哨兵或 metric 有效。读到的是稳定候选块 |
| `observed>0, tracking=0` | tracker未真、key为哨兵或 metric不合格均可能；这几个原因没有在现有 probe 汇总中分开。历史样本另有 `tracking_verified=1, tracking_true=0`，故能说明那次 tracker为假，不能说明全场无目标 |
| `tracking>0, guarded_units=0` | 候选 key 在 Rocket namespace、Unit未在当前Frame、registry/slot/id/control guard不通过等均可能；不是已经解析出“其他目标”或“空目标” |
| `guarded_units>0, local_matches=0` | 本次符合探针门槛的 Unit 未匹配本车；仍是候选语义，不是原生唯一目标关系的正式“ConfirmedOther” |
| `local_matches>0` | 本车候选正样本，仍 `publishes_target=false`。先验收 producer/consumer 与目标转移/脱锁，再谈 target publication |
| `partial_enumeration=true`、collector `fresh_partial_union=true`、guarded单页空 | 未覆盖完整 supported Rocket population；缓存消失/单页没有目标不等于全场无威胁。全局 complete-empty 与单导弹 unique-target 是两个独立证明 |
| probe key 读到 `UINT32_MAX` 且前后稳定 | 仅该候选字段的哨兵已观察；在分支/生命周期语义闭合前仍不升级为整个导弹或全场“无目标”证明 |

此前 [15.15 秒只读验收](m6-rocket-readonly-acceptance.md) 已有 source ready、一个原生样本、tracking_verified=1/tracking_true=0、probe observed=1/local_matches=0、partial scan。这排除了“那一批完全未尝试候选块”，但不证明 guarded Unit 分支完成、唯一目标为空或没有本车威胁。原文没有给出足够字段把所有零值拆开，本次不凭空补齐。

## 下一最小静态与实读顺序

1. **先闭合具体类型的选中与失效分支。** 只针对 `0x6ce5308 → 0x5386450 → 0x3e02580 → 0x3dff800`，追每个 bool 输出（尤其 update 栈 `+0xb7`）、state `+0x44/+0x48` 写入/保持/清除、状态 `guidance+0xd4` 与各早退分支。保留 branch-specific 资格，不能按全类型通用字段启用。
2. **定位 key interface 的最小身份 producer。** 从 resolver 返回 `Unit+0x15f8` 和 `Rocket+0x4c8` 的 vtable 构造写入，定位虚函数 `+0x18` 的 key 生产与 `+0x40` 位置生产；证明 Unit key 的 low16 slot 与全 key/version如何配对、何时失效。只需要解析 Unit 分支便能先推进本车目标；Rocket分支继续明确unsupported，绝不转其 owner。
3. **找真正选中 consumer，而不是再找贡献列表。** 对 state `+0x44` 经 `0x67ce60` 重新使用的位置恢复分支条件与输出；若只证明“信号候选/保持”，继续追本类型的最终制导方向/状态消费，确认它在控制分支内决定跟踪对象。若找不到，则保持候选，不为凑功能把它命名为 target。
4. **沿用已有生产 guard 扩展实读，root 唯一 owner 执行。** 在闭合语义后，使用同一次原窗口的 ECS full EID/lifecycle/object、active/state、guidance pointer/concrete vtable/update、原 key/metric/tracking/所需分支状态与末 reread，目标 Unit registry/slot/full id/control/local key及原采样时刻；观察需时独立，不能 restamp collector缓存。先只读，不通过配置直接发布。
5. **真实验收再启用 capability。** 至少本车/其他目标、转移、脱锁、消失、本车替换和 source identity变化；任何读失败、未知分支、过期或更换撤回。若借用 WE target_record，它只增加双时间稳定性，不能替代1～3；目标发布仍遵守 WT 原租约。partial scan允许经验证的单个正警报，但永远不能作全场无威胁结论。

本次没有新增统计契约、目标reader、WE字段猜测或产品开关。M6及整M0～M7仍未完成。
