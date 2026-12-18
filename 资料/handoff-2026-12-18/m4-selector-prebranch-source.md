# M4 selected selector：bit2 前置分支的独立来源

日期：2026-12-18。接续 `ad46154` 与 [desired/control 来源审计](m4-group-desired-control-next.md)。本代理改动范围仅 selected context/header/test、bounded context diagnostics、一个既有 selected source 组合 fixture，以及本文件。没有修改 Session、types/CMake、共享状态/任务书、物理控制 gate；未构建、执行测试、提交或操作游戏/DMA/设备。root 负责共享验证与唯一 owner 的后续只读复验。

## 为什么不能只删 bit2 gate

root 新的 BTR-82AT 只读窗口已越过先前 state2：state0/control predicate true，`.15` core及 selected context/projectile/world 的 4/13/26 项代码块通过，但 context 在 1 batch / 13 requests / 171B 后返回 `selector_prebranch_unsupported`。这个结果只证明 `U+0x58 & 2` 置位，不说明后续特殊选择实际发生。旧 cache 仍 OwnerUnavailable，不能借其制造上下文。

本次先完整复核已有 `.15` `0x5526e0`（818B）及 `0x533c70`（440B）的磁盘 hash 与解码，哈希精确匹配 `weapon_layout.hpp::gun26315_anchors[1/0]`。函数 RVA/字节数/hash 和详细谓词记录在上述审计。无新原始字节、数据库或动态来源被当作验收。

selector `0x5526e0` 的返回值为 **signed group index**；getter `0x533d18` 提供 `DL=1`，调用后从 `manager+0x368` 按24B record索引，再读该组第一gun。它不是motor slot、physical active muzzle或common-control identity。

## 实现的确切子集

保留所有原 non8001/full18000、原本车==candidate、registry、native state、direct mode、manager、physics、成员/slot backlink、availability 和原租约条件。bit2清零时读集合与原simple结果不变。bit2置位且当前stricter native active状态通过时：

1. 新读 `P=[U+0x25b0]`，必须是真实有效指针；继而读 `u8(P+0x300)`。不能用默认null/zero代表native已否定prebranch。
2. state **不等于1**，走原普通 requested/fallback。state是原始byte，2/255不当作1。
3. state等于1，且现有支持的direct mode已成立、mode!=24时，以native unsigned比较判requested=`i32(U+0x2c70)`是否在已守卫group范围内。只有有效requested才读取该record `+0x14` type；requested负值不会解引用type，普通DL=1可用 `U+0x2c48` 回退。非负越界最终仍由实际group范围拒绝。
4. requested type不等于23，继续普通选择；只有type==23才读 `i32(U+0x4080)`。因为getter传DL=1，实际返回为 override>=0 ? override : fallback。这个实际group仍经过同样的范围、完整有界成员、vtable/owner/group/slot、slot backlink和availability验证。

`requested_group` 保留原请求，`group_index/group_identity` 表示真实effective group，两者可能不同。新 `selector_source` 明确 ordinary_requested、ordinary_fallback、type23_override、type23_fallback；`fallback_used` 按实际分支的负值回退形成。没有把special4080伪装成requested，更没有从车型推断此路径。

virtual alternate-mode、mode24、replacement getter、未知member family及原先所有其他不支持分支继续拒绝。selector的 `[U+0x25b0]+300==1` 与控制helper的 `[owner+0xf98]+300!=0` 不是同一来源，本次未混入remote/control判定。

## consumed inputs 与 proof

新增runtime字段包含 P identity、可选 raw state、可选requested type、可选override与selection source枚举。字段仅在native受支持子分支实际需要时读取，全部进入同一 Capture 的前后guard、sealed typed equality和原依赖重验。requested type与实际selected record可以是不同两条依赖；即使数值恰巧相同，branch与原字节也不被丢弃。

仍沿用 same private Memory / originating connection / exact parent / original Frame 的100ms lease，3ms cooperative deadline与 **12 batches / 128 requests / 8192 bytes** 不变。新增P pointer合入原第二批，P state与可用alternate byte同批读取；额外type/override只在需要时进行，完整type23分支预计最多10批，不靠增加budget容纳。实际计数与耗时由root定向测试验证。

后代 projectile/world/body 不需要新public proof旁路；继续通过 `SelectedLaunchContextReader::same_proof/current/sealed_copy/revalidate`，因此自动继承这些新依赖。public bool、type或override不能单独建立context。

bounded `selected_context_summary` 仅在完整guard通过时公开selection source、consumed state/type/override、原requested/fallback与实际group；不输出P地址。失败仍是unknown/null，不能把未守卫partial字段当来源。input/cache-execution仍false。

## 定向检查已写内容，尚待root执行

既有真实context synthetic fixture扩展：state0/2/255 fallthrough；state1 type22；negative/unsigned越界requested；type23 override正值、零、负值、INT_MIN；requested组1→实际组2与实际成员0..3；special负值→真实fallback；invalid override/fallback拒绝；bit2-clear不读P/override；direct context短路alternate、mode24/virtual-mode继续拒绝。

新增四个consumed依赖（U25b0、P300、requested type、U4080）的初读/终检missing、终检竞态、后续原proof revalidation变更；新typed字段/branch seal篡改；原所有identity/lease/budget/lifetime检查保留。此前“bit2 set不读P并拒绝”的断言改为“未知P必须读取并以pointer_invalid拒绝”，没有把其删除后当成功。

既有 `selected_launch_source_tests.cpp` 另加一个真实组合：requested type23组1，通过U4080选择实际组2，在原collector/private parent下走真实context→body/projectile/world→admitted effective launch。断言真实actual group key/body存在，而physical gun_feedback/control_ready未建立；没有构造public证明或fake physical WeaponKey。

本代理只执行diff空白检查，无错误。随后 root 完成共享 MSVC Release 产品链接，并运行两项定向回归：`selected_launch_context_regression` 通过 **769 checks / 0.09 s**，`selected_launch_source_regression` 在加入代码准备调度后通过 **211 checks / 0.04 s**；相关 CTest 均通过。selected source peak 仍为 **44 batches / 532 requests / 9660 requested bytes**，没有因 prebranch 或 body 观察增加预算。**这些是 root 的构建/合成回归结果，不是动态 BTR 验收。** root 将在 clean package 后，以原唯一 owner、输入关闭复核 BTR 新分支及下一个具体缺项；实读未通过前不称 BTR 发射来源已闭合。

## 控制边界不变

这项变化只恢复已存在getter选择语义的Observe来源。它不提供desired sight、paired native radians、common-control、完整physical barrel或KMBox授权。effective group依旧只支持ActualBarrel只读求解；UI cursor与NativeGunChain后续验收顺序见前述审计，不以本次selected context通过代替。
