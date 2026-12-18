# M4 `.15`：同 Unit / 同 slot 的 desired → actual motor 静态闭合

日期：2026-12-18。接续 [下一来源与接线条件](m4-selected-control-next.md)。本次仅新增本文；只读本地 `D:/Lenovo/Downloads/aces (3).exe` 和源码，不改 reader、控制、测试、共享状态或配置，不构建、运行产品、访问 DMA/KMBox、提交或推送。root 继续独占实时来源与设备。

## 结论与当前实机边界

`.15` 已可闭合同一个真实 motor slot 的数值语义：`+d0/+d4` 是以 **degrees** 表示的 yaw/pitch 目标状态；ordinary 更新读取它们，按本槽 actual/积分状态推进，再经 applied cache、锁定/父从来源选择、yaw wrap，写本槽 `+78/+7c` 和其 backlink gun 的 Y/P。它们不是实际角，也不是未经处理的 UI 射线。原两个短 anchor 不足以单独覆盖整个 desired producer/consumer；本文给出新定位、确切条件与有界 code gate 建议。

root 在本轮通知：`d0a0a39` 的新实读已经恢复 BTR 普通物理来源，`aim_telemetry.launch=WorldVerified`、`selected_gun=observed_selected_mechanical_axis` 且 selected_gun_verified、`actual_shot=actual_selected_barrel` 有效。因此先前的 cache OwnerUnavailable 只属于此前窗口，**不是当前 BTR 永久限制**。这条通知没有给出 desired pairing/chain model 的全部正断言，不据此宣称 desired/control 已验收；新的独立 selected group 仍有原可选预算余量问题，也未自动与普通 physical proof 配对。

最小后续可先在已有普通正来源上核对 `angle_pairing_verified`、`sample.source_verified`、`desired_world_model_valid` 及真实两轴 lock/parent/remote 结果，不必为了再次得到 physical actual 重建读取入口。独立 selected collector 的 motor source 仍须满足前文的 exact Memory/context/bundle 联合 proof，不能借这次普通正样本省略配对。

## 镜像与解码边界

本次重新计算镜像 SHA256：`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`。PE machine=`0x8664`，timestamp=`1797497316`，SizeOfImage=`141877248`，ImageBase=`0x140000000`。使用既有 Python pefile/Capstone；未执行镜像、导出原始字节或建立数据库。下文均为该镜像 RVA，不从 `.71`/`.9` 平移推断，也不代替当前运行模块的 online code verification。

从 PE exception table 的完整起点解码以下函数，覆盖到精确 end；三项核心函数的所有函数内 direct-jump target 都落在解码 instruction boundary。未对其未知 virtual call 建立伪返回值。

| `.15` 函数 `[begin,end)` | bytes | SHA256 | 本文用途 |
| --- | ---: | --- | --- |
| `15d4dd0..15d8ebe` | 16622 | `1e1375758142440807f616e95ec2cfbc293241ebdb07fdab442d2355cfa4cbc5` | 完整 slot motor 更新；3208条指令、384个函数内direct jump边界通过 |
| `15db0c0..15de861` | 14241 | `3e54cec26d3d62e3504e0ebb715e651c1f136d175925fe2f388da0a559e985f4` | manager 的同slot目标生产/更新caller；2715条、382个内部direct jump |
| `1623110..1624fb9` | 7849 | `ab550e1b733b45e64f8f6428386fe8cdbb756a58288b5fc8569bdb551d2b9123` | 外层真实slot枚举与ordinary/18000分派；1574条、244个内部direct jump |
| `15c02f0..15c08b3` | 1475 | `7872824f7d9d465ba902bf57540fb2fcd00ac28a7bd0889be34164d4ed0dc071` | 输入方向到两轴角输出，读本slot backlink gun的既有静态因子 |
| `15d49b0..15d4dc1` | 1041 | `4c0f73fa192030f5dc7bfd57fbf3028cba637eea6fdd597ca125cc3b6567980c` | 单轴有限响应推进helper；有真实current/rate指针与target参数 |
| `4d4fb0..4d5130` | 384 | `3b9b09c7f250c36d0a4d70a0ba8cf0c3d358c5ba0e8bab9c367a4231a8837488` | 同Unit指定slot的显式desired setter及关联slot传播 |

这不是全镜像所有写入点的穷举。为避免将同偏移的无关结构当motor，本次额外以 slot stride 做候选导航，未把候选数或未完成的广域搜索作为验收；最终结论仅采用上表已核对的实际 manager/slot 数据流。没有重跑全 anchors、WE corpus 或产品测试。

## 1. 同 Unit、同 slot 如何传入

`1623110` 的入口保存 manager 到 `r14`，真实 owner 来自 `manager+278`。在 `162324a..162343b` 先按 owner F94 区分 `8001` 与 `18000`；不满足相应来源的分支退出，不能仅凭车型归类。

- 一条 `8001` caller 在 `1623b70..1623bb0` 直接取 `r9=[manager+1e0]+i*2a0`，把同 manager、原 owner、其 `owner+c80` 对象和原 slot index `i` 传给 `15db0c0`。callee 保存 `r9` 为 `rbx`，对 `rbx+d0/d4` 的写入与后续传给更新器的 slot 是同一对象。
- 当前 full18000 子集走 `1623c32` 起的真实slot循环，`r12=[manager+1e0]+i*2a0`；slot `+110==0` 会跳过该更新。通过后 `16243d7..16243dd` 直接调用 `15d4dd0(manager, r12, ...)`。这条支路不会先绕到上述 `15db0c0` desired producer；它消费本槽已存在的 desired 状态。不能为当前 BTR 假定执行了8001的方向生产分支。
- 更新器 `15d4e44` 固定 `r13=rdx` 为该slot，后续从 `r13+10` 取gun；`15d51b4..15d51b6` 保存原caller slot index，linked路径也用此index解析对应slot。

因此动态绑定仍需 manager owner、slot array/count、gun owner/group/slot及 `slot+10` 往返；单独给出整数slot0不充分。ordinary调用链证明对象关系，不证明当帧实际执行或该desired刚刚更新。

## 2. desired 的真实写入与单位

### 方向生产和显式setter

`15db0c0` 的已解码方向分支在 `15db44e` 或 `15db824` 调用 `15c02f0`，参数为同 manager、同slot、已经形成的输入方向和两个输出指针。helper先取 `[slot+10]` 的gun，结合 owner相关变换及gun固定因子，把角计算结果分别写输出；`15c069a`、`15c081f`、`15c0850` 实际乘 `57.2957763671875`，所以输出为degrees。caller按360度包裹，在 `15dbadd/15dbaee` 写同slot `d0/d4`。此后还有条件扰动、归零与恢复逻辑，不能把中间helper结果当最终desired。

独立显式setter `4d4fb0` 用 Unit `+1038 → manager+1e0 → index*2a0` 解析slot，`slot+28a!=0` 时不写；否则把输入 `xmm2/xmm3` 分别写 `d0/d4`。随后查询Unit关联表，并对其中每个实际关联slot重复该写入，也各自检查 `+28a`。这证明一个调用可传播给多个真实slot，**不证明当前 selected group 就是该关联集合或共享mouse命令**。本次未确认此入口所有 virtual caller的业务名称，不把它命名为UI写入器。

### motor 自身也会修改 desired

`15d4dd0` 在 `15d4f7d..15d4fcb` 可执行：

```text
slot.d0 += slot.d8 * dt
slot.d4 += slot.dc * dt
slot.e0 += dt
```

该块由真实 owner `+58/+8c` 和按slot查找的 `owner+228` 列表条件选择：state byte等于1时进入；非1时，仅相关type/list路径进入，其他跳到 `15d4fd4`。`d8/dc` 因而是这条路径的角速度状态，不是本次新增的物理实际角来源。不要把代码旧buffer标签的 `d8/dc` 与 `.15` slot真实desired `d0/d4` 混用。

此外，`15dbf04/15dbf51` 可对已写desired加条件扰动；slot `+298` 与 manager `+244/+245` 状态路径可清零 `d0/d4`。另一manager路径在 `15de4ef/15de500` 写最终目标后也有相同归零/过渡逻辑。motor后部限位/跟随处理还会在 `15d8e70/15d8eb0` 写回desired，再回到本函数的推进流程。这些都支持“native目标状态”，不能承诺它等于玩家原始视线或永远不受限位/稳定/父从逻辑影响。

### 未执行不等于采样新鲜

motor入口 `15d4e3b` 检查 **slot+158**：非0即返回；还检查传入dt，0或不满足阈值条件的值不推进。这是 **slot+158**，不是gun的P矩阵 `gun+158`。现有 source pair读取不执行native，也没有consumer完成事件时间；静态路径不能给旧desired续租。新增来源应至少记录入口抑制状态作为诊断/保守拒绝依据，并继续使用原采样/lease和真实current检查；不以相等两次读推断producer刚执行。

## 3. ordinary actual 消费与 Y/P 写入

更新器先在 `15d5ba8` 把本槽 `78/7c` 一对旧实际角复制到 `80/84`，再在 `15d5bc9/15d5bd2` 将本槽 `d0/d4` 载入 `xmm8/xmm9` 并保留目标副本。这在同一个原函数内把actual状态与desired目标连接起来。

排除下文的override/parent/remote后，ordinary路径保留当前slot的两个角。native会使用机械限位、速率/加速度和相关稳定状态计算有效目标，不是直接令actual=desired：

- yaw在 `15d6a4e` 指向本槽速率 `e4`，current指针为本槽 `78`，在 `15d6a7b` 调用 `15d49b0`；helper用target-current误差、dt和速率推进，写回current和rate，必要时收敛到target。
- pitch在 `15d6f4a/15d6f51` 明确传本槽 `e8` 与 `7c` 给同helper，`15d6f70` 调用。native循环/夹取/机械限制仍属于原实现，不需要为“完整拦截”另设计算法。
- 末段 `15d6fc3..15d7007` 依据是否采用parent及两轴lock选择实际角来源：无parent时source slot为当前slot；yaw lock!=0取source `88`，pitch lock!=0取source `8c`，否则保留实际 `78/7c`。锁定快照是在lock变化时由原actual写入 `88/8c`；不能只读取desired而忽略lock。
- `15d70f5` 先写 applied `98/9c`，yaw经360度remainder/wrap后在 `15d714a` 写 `78`，pitch在 `15d7150` 写 `7c`。随后经 `slot+10` 的gun写Y=`gun+f8`、P=`gun+158`。若applied/dirty比较表明无需更新，原函数可跳过矩阵重写；来源reader应继续独立核对actual矩阵和integrator一致性，不能用applied cache代替失败矩阵。

矩阵写入实际使用 `+0.01745329238474369`（RVA `722f638`）转换yaw、`-0.01745329238474369`（`723bd64`）转换pitch，再写对应sin/cos布局。负的pitch转换是native矩阵布局的符号，**不表示应给当前 `GunAngles.desired_rad.pitch` 再额外取反**；既有 `pitch_matrix`/`evaluate_native_axis` 的同chain约定负责此形状。degrees→radians只转换一次。

## 4. 两个 parent、remote与特殊目标覆盖的精确边界

### 当前槽 yaw parent `+16a`

`15d5cef..15d5dc4` 可在gun virtual `+220` 返回true、caller原slot不是native选出的slot、`slot+16a>=0` 且等于该native选出slot等额外条件下改用另一目标。host已要求 `16a==-1` 时，这条目标override直接被排除，不需猜native所选slot或virtual返回值。

后续yaw分支仍在 `15d6229`、`15d6a89` 再查 `16a`，非负可结合父槽actual `78` 和当前 `+108` 比例；`15d663e` 起还有remote/mode相关的父槽速率补偿。负值使这些父槽读取不被消费。保守same-slot subset应坚持**精确-1**，不把任意负值当已建立语义。

### pitch/control parent `+16c` 与 remote source slot

以下控制流从完整 `.15` 更新函数确认，比原289B片段的口头概述更精确：

```text
S = current_slot
U = manager.owner
if U exists && (U.flags94 & 0x18008) == 0x18008:
    if byte([U+0xf98]+0x300) != 0:
        linked = [U+0x4070]
        S = linked.manager.slots[original_slot_index]
        // linked mode index有效时先调用其mode-object virtual+18；
        // mode24在本函数中的具体跳转不同，不能在host伪造返回值。
        if S.parent16c >= 0 && parent_gun exists && parent_gun.virtual220():
            goto ordinary_current_update
        g = S.gun.virtual220()
        if g && U.parent406c >= 0:
            parent_index = U.parent406c
            goto adopt_parent
parent_index = S.parent16c
if parent_index == -1:
    goto ordinary_current_update
adopt_parent:
    // 从当前manager的对应父槽取得实际角；另做mount pitch补偿/限位。
```

具体分支：owner为空、mask不满足或remote byte=0，分别由 `15d5dd5/15d5ded/15d5e05` 跳 `15d5ed7`，此时 `S=current_slot`；`S+16c==-1` 由 `15d5ee3` 跳 `15d607b`，才进入当前槽独立更新。否则 `15d5f44/15d5f48` 会把父槽actual一对拷入当前 `78/7c`，pitch再叠加gun mount差值并夹取；desired配对不能仍按独立本槽解释。

远程激活时，`S` 来自linked Unit。即使linked mode24，代码在跳 `15d5ed7` 前也已经建立linked的 `S`，因此**不能仅以mode24说remote未使用**。最窄方案继续拒绝该模式。若确实验证 linked==U、original slot准确回到当前slot、`S.parent16c==-1`，而 `U.parent406c<0`，则无论virtual220结果如何都会走普通当前槽；这支持已有same-Unit negative-linked-parent例外的本版本依据。未验证的linked identity/slot、非负override或未知virtual结果不能照此放行。

raw F94 `0x18008` / `[U+f98]+300!=0` 与selector的 `[U+25b0]+300==1` 仍是不同依赖。本槽 `16a/16c` 都为-1只排除了本槽父从；若remote另选linked slot，它们不能单独排除linked parent。对首个source-only增量，真实否定remote path最简单；若使用same-Unit例外，必须guard完整linked/parent/slot关系。

以上是numeric来源分派，不证明多个motor共享mouse控制、当前UI射线等于desired barrel，或native本帧一定已经消费该目标。

## 5. 建议的有界 online code gate

下表是**未加入生产**的新anchor候选，不要求将上述大函数整段每帧读取。每段均从完整函数起点解码后裁剪，所列新code span首尾均为instruction boundary，最大952B，可沿现有每轮至多一个≤1024B块的双读SHA warmup。选择生产subset时应覆盖其真实consumer链，而非只选有 `d0/d4` 字样的几条写入；未知分支继续拒绝。已有selector/geometry/pose/world锚点继续各自负责。

| RVA / bytes | SHA256 | 覆盖 |
| --- | --- | --- |
| `15d4e3b / 409` | `ed63272fc975cab0ff004eaa5dce4ded526a75be6ff67747c1f42837d501972f` | 入口抑制、dt及desired速率积分 |
| `15d5ba8 / 327` | `043a7771ecaa2aed9a8b90bd349ef283f049fe7424de4c251e5608b0296d49d2` | 旧actual快照、desired载入和native候选slot解析 |
| `15d5cef / 217` | `698b16c91be2e1b496c8f34bb22bd9c4247f3e1d7ca17b6a1bd4f2075e271690` | 当前槽16a目标override与current actual指针建立 |
| `15d5dc8 / 335` | `ef5904fff37f3a61e24bf01a5bd293a80d71d2b2012b19fdc726ff9271ca268a` | 原remote anchor加完整父槽选择入口，覆盖原段后续分派 |
| `15d5f17 / 356` | `6b621acb64a48ec71f4eb17712a7a8f5aa65a43a3866563d8bb491b939f007fb` | adopt-parent实际角复制、mount差值/限位与跳回 |
| `15d65db / 429` | `7662d269dd671432a5ca94fbb19b925cec8be840874b4b87d07ba56e876a8a24` | full18008和16a相关额外父槽补偿条件 |
| `15d6a47 / 91` | `526a7c25fdfc9392aa380d5629e3c2a751bd97a97478bcdfd402a98713ac5a68` | yaw目标/current/rate推进call |
| `15d6f45 / 194` | `c5c9461d296e1d0de6c748d3f8230785fbb026fb587d74af9c003d197afd587d` | pitch推进call和两轴lock/source选择 |
| `15d7007 / 365` | `986e55c8d705281ea9c44e2a63ab8da18e2a18c048870c213a487b02e18df341` | applied/dirty检查、actual写回、yaw wrap |
| `15d7174 / 306` | `1954902f80fcf9935ffcb1ced8d433a8cef80de3934c32c522b0dd283bd97743` | backlink gun的完整Y/P写入 |
| `15d4a09 / 952` | `79ab8cf008c3755463d3fe6c4bc68d7d2c4683c6e337e070c12b8d2b8669d8cb` | 单轴helper参数消费/推进/write/return |
| `15dbad4 / 60` | `c5385e5fbb0a0e82782b0bf6a2f91e3a5accb592dd150727ac68d3b9168b37fc` | manager同slot两轴desired写入；不单独证明其所有上游 |
| `1623b70 / 95` | `07292e4bd6e74d5ac164ab17a193a7850c902ce4a55781fb489e6a0383748b02` | 8001路径的真实slot对象、index与manager caller |
| `1623c32 / 78` | `3a9083c87611a5086f4bac8f1c17e3da134f8a436099032ea1506184fee1690b` | 18000路径的真实slot循环起点 |
| `16243b4 / 46` | `4b127faf8dd4c8a62b9066a0b719e8e26279f9566d97e5e77dde575714fee51f` | 18000原slot/index直接传更新器 |
| `15d8e49 / 117` | `4fa006160955285e31c5096f0d5b940cc96804c31cc71e4997583cedae370541` | 特定限位结果写回actual/desired后回到本函数 |
| `4d4fb0 / 384` | `3b9b09c7f250c36d0a4d70a0ba8cf0c3d358c5ba0e8bab9c367a4231a8837488` | 显式same-Unit slot setter与关联slot传播 |

单位常量可独立绑定：`722f634/8B`=`57.2957763671875, 0.01745329238474369`，SHA256 `8149874ef24259f50af6f58da4ffb2978d19bffda3129ad9bbf5aea6ed0d4f4e`；`723bd64/4B`=`-0.01745329238474369`，SHA256 `598c3a75db78318662a158b4e1df51ba5bd16ee42c5131250a8027047a7df99c`。它们是镜像常量证据，不是动态灵敏度或像素增益。

现有 `gun26315_anchors` 的 `15d5dc8/289B` hash本次再次匹配，止于 `15d5ee9`；现有 `15d70f5/439B` hash也匹配，但它的终点 `15d72ac` **在一条instruction内部**。后者仍可作为已有exact-byte gate，不应从终点独立反汇编或把它当完整函数边界；新组合建议使用上表对齐span补全前后语义，不在本文改其生产配置。

如果将来必须证明上游“方向如何变成desired”，应补 `15c02f0` 的完整变换/角输出与具体caller分支覆盖；仅 `15dbad4/60B` 或显式setter只能证明目标写入。当前读取并重组已测desired，不需要复制native方向求逆、机械推进或引入新的拦截算法。

## 6. 本轮实际关闭与仍需的验证

已关闭的是 `.15` 的同slot字段语义与ordinary numeric消费链、两轴degrees与Y/P符号、完整remote/parent选择的保守subset依据，以及新code gate的确切边界/hash建议。未声明“全局所有desired writer已穷举”，未证明UI producer、多人/多motor共同control、物理多炮口选择、新group desired归约、consumer完成事件或其时间戳。

下一实现继续按 [来源接线说明](m4-selected-control-next.md)：先利用当前普通physical正来源做只读actual/desired断言；需要独立collector时再增加窄的sealed motor观察，保留同Frame、同Memory/connection/module base、exact context/bundle、20ms、原100ms lease、child3ms/parent原8ms、锁定/父从/remote及最终guard。slot入口抑制与native状态值必须实读，不能取磁盘/车型默认。

计算与来源验收完成前保持控制关闭；后续仍复用已有WE tracking/calibration、单位匹配模型与确认账本/KMBox传输，逐事件验source/target切换、松开要求、待确认不连发及拒绝/过期/重复/不确定写入。本文没有新的live paired desired或响应验收结果，不开放capability，不以静态闭合替代实机正样本。
