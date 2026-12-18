# M6：`.15` selector gate、单胜者与聚合方向的静态闭环

日期：2026-12-18。接续 [target consumer 闭环](m6-target-consumer-closure.md) 与 [唯一目标首要缺项](m6-unique-local-target-next.md)。本次只读本地 `.15` PE 与既有交接，只新增本文件；未改生产、测试、状态或计划，未构建、运行游戏/产品、连接 DMA/KMBox 或提交。root 继续独占实时采集和设备。本文不重复已闭合的 slot/generation、tracking 保持与撤回结论，也不授权启用 target capability。

## 新结论

1. **全局 gate 不是“单目标/多目标”直接开关。** `module+0x7ec26c6 == 1` 走 `0x3df13d0` 聚合；不等于 1 时先解析保存的 `S+0x44`，解析成功仍走聚合，解析失败才走 `0x3df22d0` 单胜者选择。聚合另有两个不同 caller，不能只检查此前记录的 `0x3e014c9`。
2. **`0x3df22d0` 确实选择一条胜出 interface，并把该 interface 的信号方向送入同次 caller 输出。** 此 caller 将结果 count 清零；selector 最多追加一个胜者、权重固定为 1。成功后，caller 用同一个 interface 写保存 key、计算距离并输出 key。这提供了“本次 acquisition 的单个选中 interface”静态依据，强于 contributor 第一项；它不表示候选集合只有一个。
3. **`0x3df13d0` 的第一 interface 是贡献表首项，方向是聚合结果。** 它的表最多保存前 16 条通过项，并在这些项内按强度排序；表满后的通过项仍继续参与方向/标量计算。caller 最多再发布 8 条。尤其在超过 16 条时，首项也不保证是全体通过项中的最强者。
4. **保存 key 不随每次当前方向更新。** 全局 gate 为 1 的聚合成功分支写保存 key=-1；保存引用可解析的聚合分支不重写保存 key，却可输出另一首项的 key。一次单胜者 acquisition 写 key 后，后续 update 可以直接改走聚合。当前稳定 `gate/key/metric/tracking` 仍不足以标识本轮经过哪个 selector、是否由该 interface 单独决定最终方向，或本轮成功事件的原时间。

因此，M6 的剩余缺口已收窄为**把具体 selector 成功事件、最终控制接受及原时间，与可读取的持久状态配对**，再由唯一 owner 完成动态身份和切换/脱锁验收。不能把本次静态单胜者发现直接变成对 `G+0x124` 的通用发布许可。

## 镜像、记号与复核方法

本地镜像 `D:/Lenovo/Downloads/aces (3).exe`，本次重新计算 SHA256：`a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`。它与前审计已核对资源版本 `2.63.0.15` 的镜像一致；不代表当前运行宿主版本。image base `0x140000000`，下文均写 RVA。

使用现有 pefile/Capstone，在内存中从函数起点解码，按解码后的地址取分支；exception table 核对边界：

| 函数 | `[begin,end)` |
| --- | --- |
| 单 interface evaluator | `0x3de9c20..0x3debc0a` |
| 聚合 selector | `0x3df13d0..0x3df22c8` |
| 单胜者 selector | `0x3df22d0..0x3df27dc` |
| 本次分析的 caller | `0x3dff800..0x3e01caf` |

另外对 caller 的已解码控制流作只读可达性检查：从 gate==1、gate!=1、保存引用解析为空/非空的四个入口，停在三个 selector callsite；结果分别严格为 `{0x3e007fc}`、`{0x3e00e30,0x3e014c9}`、`{0x3e00e30}`、`{0x3e014c9}`，四项均通过。`0x3dffe6c` 的 RIP-relative operand 独立计算确为 `0x7ec26c6`。未重跑 anchors、corpus 或产品测试，未写入原始镜像 bytes/反汇编转储。

记号沿用前文：`G=guidance`、`S=G+0xe0`、`P=*(S+0x58)`。selector 请求 `Q=caller_stack+0x128`；结果 `R=caller_stack+0x2d8`。`E` 是单个 interface 经 `0x3de9c20` 得到的临时结果。以下将 `E+0` 称为“强度/评分标量”，只描述其比较、加权用途，不猜物理单位。

## 1. gate 与保存引用决定三个实际 callsite

`0x3dffe6c` 比较全局 byte 与 1，`0x3dffe73` 不等时跳 `0x3dfffbd`。磁盘初值为 1；它只是初始化证据，不能当运行时常量或读取值。

| 实际入口条件 | 选取/构造列表 | selector callsite | 成功后的保存 key 行为 |
| --- | --- | --- | --- |
| `gate==1` | `0x3dffe79..0x3e00283` 建列表，可使用独立 `S+0x3c` 引用并补充扫描结果；`0x3e00569..0x3e00588` 将该列表放入 Q | **`0x3e007fc -> 0x3df13d0`** | `0x3e00a92` 明确写 `S+0x44=-1`；`0x3e00a99` 另写 metric，`0x3e00aa9` 只把结果首项 key 送到独立 key 输出 |
| `gate!=1` 且 `resolve(S+0x44)!=nullptr` | `0x3dffffa..0x3e00004` 解析保存 key；`0x3e00021` 起查询列表，`0x3e003f7..0x3e00429` 检查保存 interface 是否已在表内，资格分支可加入；`0x3e01237..0x3e01250` 将列表放入 Q | **`0x3e014c9 -> 0x3df13d0`** | `0x3e01769` 只写 metric；`0x3e01779/0x3e017dc` 将结果首项 key 写独立输出，**不将它写回 S+0x44** |
| `gate!=1` 且 `resolve(S+0x44)==nullptr` | `0x3e0001b -> 0x3e00430`；可通过 `S+0x3c` 的资格分支建表，或 `0x3e00b25..0x3e00ba8` 扫描；`0x3e00bad..0x3e00bc6` 将列表放入 Q | **`0x3e00e30 -> 0x3df22d0`** | caller 全部数值门槛通过后，`0x3e010a5..0x3e010b6` 用结果第一 interface 写保存 key；距离和独立 key 输出均使用此 interface |

`resolve` 为空包括哨兵、对象/slot 不可解析或被 resolver 拒绝，不能仅命名为“首次发射”；`S+0x3c` 的业务名称仍为 unknown。上述列表建立函数的资格规则未在本次全部展开，不把它们自动称为可攻击敌人全集。

两个聚合分支的差异很实际：gate==1 时，**成功跟踪并输出当前首项 key，同时保存 key 仍为 -1** 是原生合法结果；gate!=1 的保存引用分支则可保留旧 key，同时输出不同首项 key。不能用 `S+0x44` 的“非空/未变”反推 selector 的种类或输出身份。

## 2. 结果 count、interface 与方向的真实布局

三个 caller 均在调用前将 `R+0x8` 清零：`0x3e007de`、`0x3e00e11`、`0x3e014ab`。`0x3df13d0` 入口的 `0x3df1444..0x3df144e` 只初始化 `R+0/+4`，没有替 caller 清 count。不能把 selector 抽离后假定任意复用 R 都自动清空。

| 结果字段 | 已证实语义 |
| --- | --- |
| `R+0x8` uint32 | **保存到结果表的记录数**，不是输入候选数或所有通过的信号数 |
| `R+0x10 + i*0x10` pointer | 第 i 条 interface |
| `R+0x18 + i*0x10` float | 此条的权重/强度，随 selector 不同：单胜者写 1，聚合先写 `E+0` 再乘总强度倒数 |
| `R+0x110/+0x114/+0x118` float3 | 由单 interface 或聚合产生的信号方向量；caller 再按输入记录的旋转运算输出三维方向 |
| `R+0x134/+0x138/+0x13c` | 成功和 caller 数值门槛中的标量；不是目标数量、原时间或唯一性有效位 |

`R` 是短命的 native 栈对象，不是新增的 guidance 固定偏移。`R+0x134` 等绝不能套成 `G+0x134`。`S+0x50` 是传给 evaluator/selector 的 in/out 状态块（`0x3e00e1c`、`0x3e014a3`），其业务含义与“本轮成功事件标志”仍为 unknown。

## 3. `0x3df22d0`：选一个 interface，再输出其方向

### 选取过程

`0x3df2354..0x3df23cd` 遍历 `Q+0x8` 的 interface 数组，长度来自 `Q+0x10`。每次把当前 interface 放入独立 evaluator 请求 `+0x8`（`0x3df23cd..0x3df23e4`），`0x3df246a` 调用 `0x3de9c20`。

evaluator 返回 false 则跳过。返回 true 后，先对 `E+0` 形成有小量门槛的倒数，再将 `E+0xc/+0x10/+0x14` 乘该倒数（`0x3df2477..0x3df24bf`）。`0x3df24c5..0x3df24ea` 要求 `Q+0x38 * E[0] > (*(Q+0x140)+0x88) + E[4]`，`0x3df24f0/0x3df24f4` 又要求 `E[0]` **严格大于** 当前最佳评分。

最佳评分初始为 0。通过时 `0x3df2510..0x3df2542` 覆盖保存向量、相关标量及 best interface。**评分相等时保留先遇到项**；它没有“第二个合格候选导致歧义”的规则。多个候选都合格仍可选出一个胜者，不能拿 `R.count==1` 证明只有一个候选。

### 输出与 caller 的同一 interface 闭环

最终数值条件通过且 best interface 非空时，`0x3df26bd..0x3df26f8` 最多追加一条记录，interface=best、weight=1。由于本 caller 已清 count，这次被接受的非空结果 count=1。`0x3df2700..0x3df271b` 将同一最佳 evaluator 的方向等结果写入 `R+0x110` 起的块，`0x3df2769..0x3df276d` 生成 selector bool。

可选 `0x3df2573..0x3df268f` 会调用附加计算，并影响最终标量门槛；它没有改选 interface，也没有用另一个 interface 替换 `R+0x110` 的胜者向量。对这些配置不猜名称或数值。

caller 要求 selector bool、`R.count>0` 及额外数值门槛均通过（`0x3e00e39..0x3e00eb5`），再执行：

- `0x3e00f4b..0x3e0107c` 从 `R+0x110` 取方向、作输入旋转并输出；
- `0x3e010a5..0x3e010b6` 取同一条 `R+0x10` interface，调用 `vtable+0x18` 写 `S+0x44`；
- `0x3e010b9..0x3e01110` 用该 interface 的 `+0x40` 及同次输入位置计算距离；
- `0x3e01115..0x3e0112f` 再取该 interface key 写独立输出，返回本层 true。

这可证明**一次被接受的该分支将单个 interface 级胜者作为方向来源并发布其保存 key**。方向是 evaluator 的信号方向量：下层 evaluator 本身会加权处理输入、变换和修正（如 `0x3deb064..0x3deb0f5`、`0x3deb233..0x3deb329`），不把它额外命名为未经处理的 Unit LOS、单位长度向量或最终导弹速度。

## 4. `0x3df13d0`：表项、总聚合与首项可分离

每个 `Q+0x8` interface 经 `0x3df156f..0x3df1638` 调同一个 evaluator。evaluator 返回 true 后：

1. `0x3df169f..0x3df16a7` 检查 `R.count<=15`；可保存时，`0x3df1700..0x3df1745` 按 `E+0` 从大到小插入记录，写入 interface 和强度，count 加一。
2. 表已有 16 条时，直接到 `0x3df1777`。该处继续到 `0x3df17d4..0x3df1848`，照常累加方向、强度和其他标量，**不会替换表中弱项或停止聚合**。
3. `0x3df19a9..0x3df1a01` 形成总强度倒数，并把累计的向量乘该倒数，写 `R+0x110`。`0x3df2009..0x3df20ef` 再将已保存表项强度乘同一倒数，形成公开权重。
4. `0x3df1a70` 起，两个及更多内部样本还进入分散程度/误差计算；这些额外计算影响 `R+0x11c/+0x120/+0x128/+0x130`，进一步说明这里不是直接复制第一 interface 的方向。

所以 `R.count==16` 只能说明表已满，不能区分恰好 16 条与更多；权重总和可能小于 1，因为表外通过项仍进入分母。第一 interface 来自保存表排序，**方向不能归属到它一项**。

还存在可选附加 evaluator 输出：`Q+0x3d==1` 时 `0x3df2232..0x3df229b` 可把附加向量和强度加入总聚合而不追加 interface。此次三个 caller 均明确将 `Q+0x3d=0`（`0x3e005f8/0x3e00c3b/0x3e012c5`），不能将其他调用点或以后版本的 count 语义反套进来。当前这三个 caller 中，若能证明**同一次成功、有限正常数值且完整的 R.count==1**，可证明 interface 级方向聚合只有一条通过项；它依然只是该事件的单贡献来源，不会自动把持久 `S+0x44` 改成这一项，也不证明最终 wrapper 接受它。

caller 从 R 输出 contributor 时另截为最多 8 条（`0x3e00900..0x3e0093c`、`0x3e00f0e..0x3e00f49`、`0x3e015d0..0x3e0160d`）。因此：

- 发布 count=8 不是“全体恰好八个”；首项或已发布八项无法恢复完整方向来源；
- 发布 count=1 也必须先证明该输出属于本轮正确的 selector/成功控制事件，不能直接替代本车唯一目标证明；
- `gate!=1 + 保存 key 非空 + contributor 第一条匹配保存 key` 仍可能是混合方向；保存引用只参与候选资格，并未使聚合函数只消费它。

## 5. root 可执行的只读契约与仍缺的事件证据

### 可立即加入同窗诊断的持久字段

沿用现有 ECS、Rocket、guidance 具体类型、Unit 完整身份与末 guard，仅由 root 在现有连接上扩展同一轮有界读取；本记录不改 reader 或 profile：

| 同窗字段 | 能支持的结论 / 限制 |
| --- | --- |
| 模块相对 `+0x7ec26c6` byte，前后相等 | 当前算法 gate 值；不是已执行 callsite 的标志。未知版本或 code guard 不通过则拒绝解释 |
| `G+8`、`G+0xd4`、`G+0x4d`；`S+0x20/+0x40/+0x44/+0x48` | 更新 gate、mode、tracking、计时/配置与保存引用的联合状态；保持和撤回规则沿用前审计，不能用 reread 时间制造新事件 |
| 原 `P` 指针、配置数 `P+0x10`、实际 `S+0x40` 对应子配置及已有相关门槛 | 原调用环境是否仍同一配置。配置 index 越界、P 改变或读取失败撤回本次解释；不猜默认阈值 |
| `S+0x3c` 与 `S+0x50` 起 8 bytes，可选诊断 | 原样标注为独立引用 / selector in-out 状态，业务含义仍 unknown，不将其命名为 native event stamp |
| `G+0x80` count 与 `G+0x84` 起最多 8 条 key/weight，完整头和块末 guard | 仅当前已发布贡献诊断；要求 count<=8、key 身份和权重合法。`0x53864d1` 每次具体 update 开头先将 count 清零，`0x538688e` 的该块经 wrapper 末参数传给下层。清零、填入和最终 tracking 发布并非原子事务，稳定两次读取仍不能把半次/上次 update 盖成当前成功选中事件 |

即使这些字段全部稳定，也不能从“非空保存 key 可解析”推导**上一次**执行了保存引用分支：单胜者成功刚写入它后，下一次才会按新值分流。反过来，当前 resolve 失败不证明本轮已经完成一次新的 acquisition。读取 snapshot 可以细化诊断，尚不足以重建原生执行历史。

### 允许的 branch-specific 解释

| 若未来取得同一 native 事件的证据 | 能提升到的静态资格 | 仍需唯一 owner 的实机验收 |
| --- | --- | --- |
| 精确证明 `0x3e00e30` 的本次成功及后续 caller/wrapper 控制接受，结果 count=1、interface/key/方向同事件 | 单 interface 级选中胜者；可继续按 Unit interface 完整身份去证明本车目标 | 当前宿主 code/profile、完整身份、原生产时间、切换/脱锁/消失和撤回；不以其他候选存在否定原生单胜者选择 |
| 精确证明 `0x3e007fc` 或 `0x3e014c9` 成功，完整结果 count=1、`Q+0x3d=0`、数值正常，最终控制接受且本次输出 key 有持久配对 | 本事件单个 interface 的聚合来源 | 保存 key 与首项是否相同必须单独证明；现有 key 不会自动提供配对。仍需决定该来源是否符合当前业务“目标”定义及原时间 |
| count>1、表满/发布截断、只有首项、只见保存 key、保持、未知分支或无法对应事件 | 贡献/历史候选或 unknown | 保持 `target_verified=false`，不作 unique target 或 ConfirmedOther/全场空目标结论 |

**当前没有在上述持久字段中找到已闭合的“本轮 selector 成功及其 key 原时间”标志。** `R` 和本层独立 key 输出是栈/参数契约，不能仅按 transient stack 地址新增 DMA 固定字段。`S+0x4c` 已知是另一个状态转换时刻，也不能顶替该证明。下一最小静态工作应追 wrapper 对本层独立 key 输出的实际消费、是否有持久的成功/身份发布点；若不存在，则明确记录静态路径可证、只读持久观察仍有事件辨识缺口，而非扩充统计或猜字段。

本次使单胜者与聚合的算法边界明确，但没有取得当前游戏动态正样本，未形成 target publication 的完整许可。M6 仍未完成。

## 6. 续查：独立 key 在 wrapper 的去向、控制拒绝与事件时间缺口

本节是上一节“下一最小静态工作”的完成记录，范围仅为已锁定的 wrapper/caller 及其两个直接控制 helper。没有扩大扫描、修改产品或取动态样本。

### mode 8 没有把独立 key 输出交给 guidance caller

`0x3dff800` 的独立 key 输出指针来自该函数栈 `+0x550`，对应其 caller 的出参槽 `+0x60`。mode 8 的具体链路是：

| 指令 | 同一 key 指针的传递 |
| --- | --- |
| wrapper `0x3e054f4/0x3e054fc` | 将 `&wrapper_stack[0x170]` 放入传给 scan 的 caller 槽 `+0x50` |
| scan `0x3e01d0d/0x3e01d15` | 取 scan 栈 `+0x110`（上述指针），放入调用 `0x3dff800` 的槽 `+0x60` |
| `0x3e01115..0x3e0112f` 或 `0x3e017d4..0x3e017dc` | 单胜者或聚合分支将其当前输出 key 写入该指针；它不是 `S+0x44` 的别名 |

从 mode 8 入口 `0x3e05213` 走到公共返回 `0x3e02775`，对已解码直接控制流作可达性复核，覆盖 **308 条指令**：没有读取 `wrapper_stack+0x170` 的 key 值，也没有写 `S+0x3c`。该模式仅将此地址传给 scan，**随后不持久化或转发该独立 key**。`0x3e05883` 读取同一栈偏移的 float 属于另一个 mode 的路径，不可跨路径混用。复核通过。

guidance caller 两个 `0x3e02580` 调用点（`0x5386b01/0x5387823`）向 wrapper 传出的末四个指针分别用于 tracking bool、方向、附加向量/量及 contributor 块；wrapper 没有把上述独立 key 作为一个新出参交回它。caller 的 `stack+0x11c` 是 float3 方向输出，**不是 key**；`0x53876bc..0x53876dc` 明确按 float 取其三个分量。caller 最终仍通过 `0x5387276` 发布 tracking、`0x5387279..0x538728a` 发布 `S+8/+0xc/+0x10` 的方向；没有在该尾部新增“独立 key + 生产时刻”持久对。

另一些 wrapper 分支确能持久化独立 key：配置 `P+0x32c==1` 时，`0x3e05900/0x3e05907` 把其局部 `stack+0x128` 写入 `S+0x3c`；实际 mode 7 的 `0x3e04c74..0x3e04ce4` 以局部 `stack+0xf4` 接 key，`0x3e04b34..0x3e04b4b` 的成功分支可将它写入 `S+0x3c`。这些写入均没有伴随 key 专属的原事件时间。前一个分支来自 mode 3，不能套给当前 guidance table 的 mode 8；mode 7 的已保存引用也不能冒充下一轮 mode 8 新输出。本次不把 `S+0x3c` 升格为“当前唯一目标”。

### 单胜者成功之后，控制计算仍能拒绝；新写 key 不回滚

在 mode 8 中存在明确的完整反例路径：

1. `0x3e0555b -> scan -> 0x3dff800 -> 0x3e00e30` 的单胜者成功，先在 `0x3e010b6` 写 `S+0x44`，`0x3e01110` 写 metric，随后返回 true。
2. wrapper `0x3e05564/0x3e05566` 接受 scan 的 true，但还要在 `0x3e055f2` 调 **`0x3e01e80`** 控制计算。该函数边界由 exception table 复核为 `0x3e01e80..0x3e0246b`。
3. 控制函数可因数值/控制门槛拒绝，例如 `0x3e02210/0x3e02213`、`0x3e02227/0x3e0222e`、`0x3e02318/0x3e0231a`（直接方向 helper false）或 `0x3e023b6/0x3e023ba` 等路径，进入 **`0x3e02406` 写 `S+0x24=1`、返回 false**。
4. wrapper `0x3e055fb/0x3e055fd` 随即跳入原有 `0x3e0571b` 保持分支。保持推进方向并累加 `S+0x20`，`0x3e05834..0x3e0583a` 仍可输出 tracking=true。**没有回滚刚由单胜者写入的 `S+0x44/+0x48`**，也没有持久保存独立 key 所属的成功事件。

这使“新 key + tracking=true”也不够：其中 tracking 可以来自控制拒绝后的保持，而 key 来自本次已完成、却未通过后续控制计算的 acquisition。direction 最终从被保持/推进的状态发布，不能仅靠 key 的变化声称它与单胜者方向已共同被控制接受。

`S+0x24`（即 `G+0x104`）现可给出更准确、但严格限定的解释：**在 `0x3e01e80` 的调用中，它是控制计算失败/恢复状态**。该函数成功路径 `0x3e02368` 写 0，失败路径 `0x3e02406` 写 1；成功后 mode 8 `0x3e0570a` 将 `S+0x20` 清零，再 `0x3e05713` 写 tracking=true。直接控制 helper `0x33470b0` 与保持 helper `0x3347660` 的状态写入范围也已复核在 `S+0..+0x1c`，不会暗中补写 key 或专属时间。

但 `S+0x24==0` 不是所有模式通用的“本轮新成功”位：没有进入该控制函数的扫描失败/跳过分支可保留它，其他模式有状态复制/复位和不同接受路径；即使 mode 8 本次成功，它也不区分先前是单胜者还是聚合。不能单独据此启用唯一目标。

具体地，gate==1 的 `0x3e007fc` 聚合结果、gate!=1 且保存引用可解析的 `0x3e014c9` 聚合结果，也可由同一 scan 返回 true 并进入上述控制计算。控制成功同样清 `S+0x24` 和 timer，但前者已将保存 key 写 -1，后者仍保留可能与当前首项不同的旧 key。两者扫描/控制失败也可进入同一保持路径。因此新失败位、timer、tracking 的组合没有额外提供 selector 来源或 key 配对；最终 `G+0xd4==3` 还可能刚由其他 mode 转入，不能当作上次执行 mode 的记录。

### 哪些时间/标志已被排除，哪些诊断值得保留

| 字段或组合 | 本次证据后的解释 |
| --- | --- |
| `S+0x24` 与 `S+0x20` | 可补充同窗诊断，区分已知 mode 8 的控制失败/接受和保持计时；不是 native selector branch ID、单调成功序号或 key 的原生产时间。只有已证明本次 mode 8 完成、有限正常且正 dt 的前提下，成功清 timer 与保持增 timer 才可帮助区分分支；snapshot 自身不提供此前提 |
| `S+0x4c` | 此前已证实是 `S+0x50` 从 false 到 true 时，抄输入记录 `+0x28` 的时刻。它发生在 selector/caller后续接受门槛之前；`0x3e05213..0x3e05226` 又把它用于超时清 `S+0x50`。不是每次选中 key 的时间 |
| `G+0xd8` | caller 在状态转到 2 的 `0x5386656/0x5386e27` 抄 context `+0xc0`；它是该状态转移输入时刻，单胜者写 key 和 mode 8 接受时没有同步重写它 |
| `G+0x50`、tracking、公开方向、contributor 块的本次 reread 时刻 | 都不能替代缺失的原成功时刻；本轮可重写方向或保持 tracking，而保存 key 属于别次 acquisition。已有采样租约不得从 reread 延展 |

可将 `G+0x104` 加到上一节 root 的只读诊断契约，并保留其严格限定的控制失败语义；`G+0xd8` 如被读取，仅标注状态转移时刻。**本次在这条完整的 mode 8 selector→控制→guidance 发布链中，没有发现可恢复“本轮 `22d0` 成功、该方向被最终接受、同一 key 的原生产时间”的持久字段组合。** 这是已有写入与消费路径支持的缺口判断，而非尚未多扫几个统计值。

据此不能通过近似时间、稳定 key、timer 归零、控制失败位清零或 contributor 第一项开启发布。当前可落地结果是更准确的分支/拒绝诊断；若后续要闭合事件时间，应另找实际原生持久发布对象或明确版本化事件来源，仍由 root 唯一 owner 以同窗动态证据验收。此次没有为此增加任何采集 owner、注入/执行动作或近似字段。M6 仍未完成。
