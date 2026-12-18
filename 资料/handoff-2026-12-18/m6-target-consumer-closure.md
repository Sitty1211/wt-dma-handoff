# M6：`.15` target interface、tracking 保持与撤回的最小静态闭环

日期：2026-12-18。接续 [M6 唯一目标审计](m6-unique-local-target-next.md)，工作树基线 `671d4c4993b80406fa76fdd062177083a274732a`。本增量只读现有本地 PE、源码及交接，只新增本文件。没有构建、提交、运行游戏/产品、读取实机、连接 DMA/KMBox；root 继续是唯一采集 owner。没有重跑上游 corpus 或原 32 个 anchors。

## 本次新增结论

**`guidance+0x124/+0x128` 不能作为“本轮新选中且唯一”的无条件证明。** 已闭合三条具体原因，而非仅保留泛泛的字段未知：

1. Unit target-interface 的 key producer 返回 `0xffff0000 | (uint16(Unit+0x8) & 0x7ff)`；它只有 11 位 slot，不携带 Unit generation/full id。
2. 具体 update 的 gate 为零时，原生明确发布 tracking=false，但保留 `+0x124/+0x128`。另一个无解分支在计时阈值内也保留这两个字段，返回 false、另行输出 key=-1。
3. `guidance+0xd4==3` 映射到 wrapper mode 8。此模式本轮没有成功扫描时仍可按既有方向外推，并在原计时窗口内发布 tracking=true。因此 `tracking=true + 稳定 key + 非负 metric` 也不能被重新盖成本轮成功选中事件。

原生“保持期间仍 tracking”是否应算业务上的当前目标，需要先明确该分支的身份、原生产时间及撤回规则。本次没有把保持直接判成目标已消失，也没有以原生保持阈值扩大 WT 租约。`target_verified`、`target.enabled`、`verified_unique_target` 与 `publish_target` 均不因本记录而启用。M6 仍未完成。

## 静态镜像与方法

本地只读镜像：`D:/Lenovo/Downloads/aces (3).exe`。本次单独核对 PE SHA256 为 `a9e6be91cc98a023a19be1107563fd08abfbc0aef27ed71bf545b6052747028b`；资源 `FileVersion/ProductVersion=2.63.0.15`，image base `0x140000000`。这不是当前运行游戏版本的实读证明。以下全部地址是此 `.15` 的 RVA。

使用本地 pefile/Capstone，从函数起点解码，再按已解码指令地址取所列分支；用 PE exception table 核对函数区间：`0x5386450..0x5387a58`、`0x3e02580..0x3e05cb7`、`0x3dff800..0x3e01caf`（结束地址不包含）。只记录反汇编语义、版本、条件与 RVA，没有把 PE bytes、动态身份 bytes 或转储加入仓库。

记号：`G=guidance`；`S=G+0xe0`；`P=*(S+0x58)`，这是被分析函数使用的参数指针，不在本记录中猜测其完整类型。

| 状态字段 | 与 guidance 的关系 | 本次可证实的用途 |
| --- | --- | --- |
| `S+0x20` | `G+0x100` | wrapper 在失败/外推分支累加输入时间差，成功路径可归零；不是 key 的生产时间戳 |
| `S+0x40` | `G+0x120` | 子配置序号，按 `0x168` 步长用于扫描/参数选择 |
| `S+0x44/+0x48` | `G+0x124/+0x128` | 保存 key/分支 metric；存在成对清除、成对更新、单字段更新和保持 |
| `S+0x58` | `G+0x138` | `P`；相关保持阈值读取 `P+0x354`，本次未猜其单位或赋默认值 |

## Unit key producer 到 resolver 的身份闭环

| RVA/指令 | 新确证 |
| --- | --- |
| `0x1104aa5` 取 vtable；`0x1104aac` 写 `[Unit+0x15f8]=0x1406ce2730`；`0x1104ab3` 写 `[Unit+0x1620]=Unit` | resolver 返回的 `Unit+0x15f8` 确有对应的 Unit target-interface 构造实现；interface `+0x28` 指回 Unit。构造更早的 `0x1104a88` 是基接口 vtable `0x6ce2830`，不能当最终实现 |
| vtable `0x6ce2730` 的 `+0x18 -> 0x11011c0`；`0x11011c0..0x11011d2` | 依次取 `[interface+0x28]`、`uint16[Unit+8]`，`and eax,0x7ff`，`or eax,0xffff0000` 后返回。该 key **不是完整 Unit id，也没有 generation** |
| vtable `+0x40 -> 0x1101280`；`0x1101288..0x11012ca` | 取 owner Unit，把传入的 float 时间转换 double，调用 `Unit+0x50` 子接口的 vtable `+0x90`；将三个 double 结果转 float 输出。它是按输入时间请求的位置，不能把 metric 当未经时间处理的原始距离字段 |
| resolver `0x67ce6e/0x67ce77`；`0x67ce7f`；`0x67ceae..0x67cec0` | 拒绝 `-1`，区分 Unit namespace 与 Rocket namespace；Unit 分支取 key 低 16 位作为 registry slot，检查 count 后取当前 slot 指针 |
| `0x67cf49..0x67cf6d`，成功 `0x67cfa7` | 非空 Unit，检查 `+0x88/+0x8c`、控制 mask `+0x90 & 0x1000014` 后返回 `Unit+0x15f8`；**没有将 key 中的 generation 与 Unit 比较的步骤**，因为 producer 本来就没有生成该信息 |

含义：即使 key 原值完全一致，slot 后来复用也可能解析成新的 Unit。原生 slot token 的完整 32 位相等不能替代 WT Frame 中 slot/address/full id/control/lifecycle 的前后 guard。运行时还必须验证命中此具体 interface 实现；本次静态 ctor 不能证明任一实读对象必然具备这个 vtable。Rocket namespace 仍独立 unsupported，不能转成其 owner Unit。

## 选中块、bool 与最终发布不是一个值

### 确认 bool 的 ABI，避免把 wrapper 的 eax 当 tracking

state 地址关系沿用前审计的 `0x538669a: r12=G+0xe0`。具体调用 `0x5386b01` 前，`0x5386aa2/0x5386aaa` 把 `&caller_stack[0xb7]` 放到 caller `rsp+0x58`。`0x3e02580` 的八次 push 和 `sub rsp,0x418` 后，`0x3e02606` 从 callee `rsp+0x4b8` 取出该指针到 `r15`，`0x3e0262a` 先置 `*r15=0`。

`0x5386b0a` 随后读取的就是 stack `+0xb7`；主完成路径 `0x5387255` 再取它，`0x5387276` 写 `G+0x4d`。第二调用点 `0x5387823` 使用相同的 by-reference bool。**`0x3e02580` 的返回 eax 不是此 tracking 契约**；下层 `0x3dff800` 才在 `0x3e0187a` 以 `eax=ebx` 返回其分支 bool。

### 成功写 key 的分支

`0x3e00e30` 调用 `0x3df22d0`。接着要求其 bool 非零、输出 count `stack+0x2e0` 非零，并通过若干数值门槛；门槛失败转到 `0x3e01134`。通过后：

| RVA | 对同一成功输出块的消费 |
| --- | --- |
| `0x3e0106b..0x3e0107c` | 写出三维方向输出 |
| `0x3e010a5..0x3e010b6` | 取输出第一条 interface（`stack+0x2e8`），调用 vtable `+0x18`，写 `S+0x44` |
| `0x3e010b9..0x3e01110` | 用同一 interface 的 `+0x40`、输入时间及输入位置计算欧氏距离，写 `S+0x48` |
| `0x3e01115..0x3e0112f` | 再调用 interface key，把 key 写入独立的 caller key 输出，置 `bl=1`，进入公共返回 |

这证明了此分支 key 与本次方向/距离输出的联系，超出了“任意候选 raw32”的程度。但这里仅检查 **count>0**，没有检查 count==1；`0x3e00f0e..0x3e00f49` 另可输出最多八条 contributor key/权重。不能从第一 interface、第一 contributor 或非零 count 补出“全部信号只对应一个本车目标”的资格。`0x3df22d0` 内部结果语义及具体实际分支仍需闭合。

### 无解先保持，超阈值才成对清除

成功块的失败入口已具体定位：`0x3e00e3b`（selector bool==0）、`0x3e00e49`（count==0）及 `0x3e00e71/0x3e00e84/0x3e00eb5`（数值门槛未通过）转至 `0x3e01134`。

该入口 `0x3e01134..0x3e01182` 写默认方向/输出量；`0x3e01188..0x3e011a0` 比较 `S+0x20` 与 `P+0x354`：只有有限正常值下的 **前者大于后者** 才写 `S+0x44=UINT32_MAX, S+0x48=-1.0f`。`jbe 0x3e011a4` 跳过清除（也包含 unordered 比较，不能用 NaN 冒充有效保持）。随后无条件向独立 key 输出写 `-1`，`0x3e011b2` 置 `ebx=0` 返回 false。

因此这个分支可以同时具有：本轮返回 false、caller key 输出=-1、内存 `S+0x44/+0x48` 仍是旧值。八字节稳定读取不会区分它与刚成功写入的值。不能把保持值的本次 reread 时间当生产时间。

### 本次闭合的实际 hold consumer：mode 8 可以在扫描失败后保持 tracking=true

`0x538668e..0x5386697` 使用表 `0x7377fc8`，状态 `G+0xd4` 的 0..4 分别映射为 wrapper mode **5,6,7,8,6**。因此 `G+0xd4==3` 调 `0x3e02580` 时实际传入 mode 8，而不是 dispatch table 的 1..4 分支。

该 mode 经 `0x3e02b13 -> 0x3e03111 -> 0x3e05213`。以 update 第二参数 context 的输入 flag `+0xc4==0`（wrapper `bpl==0`；caller `0x5386a69/0x5386ab5` 传入）为明确分支条件：

1. `0x3e054de/0x3e054e1` 允许本轮扫描，`0x3e0555b` 调 `0x3e01cb0`。后者 `0x3e01d00..0x3e01d77` 逐子配置调用 `0x3dff800`，遇第一条返回 true 即停；全部失败返回 false，零配置也返回 false，并写 `S+0x40`。
2. `0x3e05564/0x3e05566` 在该扫描 false 时跳 `0x3e0571b`。这不是本轮成功选择；另有扫描 true 但后续控制计算失败也落到此入口。
3. `0x3e05725..0x3e05792` 使用已有状态推进 `S+0x28 += dt*S+0x2c`、`S+0x34 += dt*S+0x38`，再按配置限制。`0x3e05802` 调 `0x3347660`；该函数 `0x3347791/0x3347797/0x334779d` 写回推进/归一化后的 `S+0x8/+0xc/+0x10` 方向，`0x334796a/0x3347974` 更新角度状态，未以 interface 重新生产 `S+0x44/+0x48`。
4. `0x3e05807..0x3e05818` 输出既有状态；`0x3e0581c..0x3e05834` 累加 `S+0x20 += dt`，比较 `P+0x354`，执行 `setb al`；`0x3e05837/0x3e0583a` 以 `bpl | al` 写 by-reference tracking。有限正常值且 `bpl==0` 时，本轮即使扫描 false，只要**累计值仍小于阈值，tracking 输出仍为 true**。
5. caller `0x5386b0a..0x5386b18` 根据该输出继续状态 3；正常完成路径最终 `0x5387276` 发布 `G+0x4d`。同一 update 的 `0x5387279..0x538728a` 把 `S+0x8/+0x10` 方向复制到公开输出 `G+0x2c/+0x34`，证明保持路径进入了实际 guidance 输出，而非只供 UI 显示的独立字段。

`dt` 在 wrapper 入口由两个输入记录 `+0x28` 相减而来。本记录不为 `P+0x354` 猜秒数，也不把 timer 归零或 `G+0x4d` 的 reread 时间当 key 原时间。这个闭环足以否定“tracking=true 必然等于本轮重新选中”，尚不足以决定原生保持期间唯一目标关系应发布多久。

### 明确撤回 tracking、仍保留 key 的另一入口

具体 update `0x53864db/0x53864df` 检查 `G+8`。为零时转 `0x53865e0`，只清 `G+0x50` 和 `G+0x58`，`xor eax,eax` 后直接到 `0x538726b`，最终 `0x5387276` 发布 tracking=false。公共尾部至 `0x538745b` 没有清 `G+0x124/+0x128` 的调用或写入。此路径还跳过 `0x3e02580`，不能假设 wrapper 的 reset 帮它清除候选块。

反过来，wrapper `r8d==0` 或输入时间差不足门槛走 `0x3e026b8..0x3e02771`，才会同时清 `S+0x44/+0x48`。这是不同入口的不同契约。

## key 的 native consumer 已追到哪里

不是再用 contributor 第一项充当消费证明：

- `0x3dffffa..0x3e00004` 直接以 **保存的 `S+0x44`** 调 resolver，结果到 `r15`。非空分支并不直接把它作为控制目标；先查询当前候选列表，再在 `0x3e00410` 比较列表是否包含该 interface。随后 `0x3e011b9..0x3e01230` 按 eligibility 分支可把该 interface 加入候选列表。
- `0x3e01237..0x3e01250` 将此列表和 count 放入 selector 请求，`0x3e014c9` 调 `0x3df13d0`。这是“保存 key -> 当前 interface -> 资格/候选 -> 方向选择”的真实消费，足以确认保存值参与选向；它仍不是无条件唯一目标声明。
- `0x3e01769` 的成功路径只更新 `S+0x48`，`0x3e01779/0x3e017dc` 把结果 interface key 写到 **独立 caller key 输出**，没有像 `0x3e010b6` 那样重写保存 key。其失败路径 `0x3e017cd` 也只把 metric 写为 -1。故两个 selector 分支不能共用“每次 tracking 成功就同时更新保存 key/metric”的假设。
- 当前 key 还与单独的 `S+0x3c` 引用一起参与候选资格。这里只记录其真实使用位置，不把 `S+0x3c` 猜成 WE guidance index，也不假定所有实读都走本文成功写 key 分支。

## 下一步精确定位与运行时门槛

本轮已形成新的 consumer/保持/撤回证据，下一轮不需重做全 anchors 或 corpus：

1. **先决定 selector 分支资格。** 从 `0x3dffe6c` 的全局 byte gate（RVA `0x7ec26c6`）开始，区别落入 `0x3e00e30 -> 0x3df22d0` 的新 key 分支与 `0x3e014c9 -> 0x3df13d0` 的保存引用分支。追两函数的输出 `result+0x8`（本 caller `stack+0x2e0` count）、`result+0x10`（`stack+0x2e8` 第一 interface）及方向输出，确认什么时候是单目标、多个信号/贡献或被历史引用约束。不要只加一个 count==1 读数便默认语义成立。
2. **区分 producer 事件与 hold。** root 后续同窗实读至少还需 `G+8`、`G+0xd4`、`S+0x20/+0x40/+0x44/+0x48`、原 `P`/阈值及末 guard；在已证明的分支中辨别本轮扫描成功、保持与撤回。`S+0x4c` 在 `0x3e01565..0x3e0157c` 是按另一个状态 byte 的转换写时间，不能尚未证明就当 key 时间戳。
3. **保留完整身份及原时间。** Unit key 只有 slot。必须将 Unit interface/owner、registry header/slot、Unit full id/control/lifecycle、本车完整 `EntityKey` 与同一导弹 ECS/guidance 身份配对；slot 复用、指针/类型/源变化、未知分支或读失败均不能沿用旧 key 的采样时间。两次相等读取只证明稳定，不能建立以上事件时间。
4. **再由唯一 owner 验收。** 本车/其他目标、目标切换、脱锁保持与超过原阈值、gate 关闭、对象消失、本车/slot 替换都需要原窗口真实样本。当前静态 `.15` 身份不能替代实际宿主版本匹配。保持期间是否继续报告目标，以及如何在 WT 原租约内撤回，必须根据闭合后的业务语义决定；本记录不授权任何发布开关、设备发送或额外 DMA owner。

本次完成的是静态来源与状态语义增量；产品当前仍是候选诊断。没有将 WE target-record、双样本缓存或 contributor 唯一性当成 WT 原生目标来源的替代证明。
