# M4 selected world：复用 exact projectile parent 的代表资源链

日期：2026-12-18。接续 root 已记录的 BTR projectile 动态正样本：20.087秒、1906 valid / 4 invalid、0输入/errors；projectile完整guard、17 batches / 122 requests / 1114B、2.6166ms，30mm、970m/s、mass0.4、drag约0.25687及环境/速度有效。world代码26/26但动态12 batches / 111 requests / 1065B超时，父source也超时。此为root已有唯一owner记录，本代理没有新增采集。

本轮范围为 selected world header/source/test和world diagnostic summary；为资源命名空间一致性，另对projectile private proof增加module-base/build绑定与一个窄sealed-copy overload。未改Session、source collector/tests、控制、预算、租约；未构建、测试、提交或操作DMA/设备。

## 复用什么，不复用什么

world开始时仍要求原Frame/context/projectile的current、same-Memory exact pairing，然后用 `SelectedLaunchProjectileReader::sealed_copy(memory, projectile, expected_module_base)` 取得真正私有sealed副本。首个 `c.parent(projectile)` 全依赖读取保留。

world对实际group成员继续实读vtable/slot父链所绑定的gun、descriptor、lane、native admission flags、descriptor lane_count和signed16/uint32整数条件。仅当gun恰为sealed parent的selected identity，且当前descriptor/lane/slot与该parent精确匹配，才允许借其**element-zero资源链**：container、element-zero、handle、resource identity、order value、原resource_sampled_ns。新 `SelectedWorldResourceSource::SelectedProjectileParent` 明确其lineage。

其他成员保持原breadth traversal、bank/count/chunk/entry、resource +8独立读取，并标记 `ObservedMember` 和自身原resource采样时间。没有以共组/相同数值/相同slot猜测可借父字段；没有借父shell速度、环境或step domain作为world几何。

代表成员也仍执行其真实descriptor整数/lane_count/admission、muzzle population、stored/mechanism条件、全部computed transform/roll/explicit muzzle读取，以及原group reduction/world quaternion。最后 `c.guard()` 和第二个 `c.parent(projectile)` 保留，借来的资源依赖由该exact parent的完整重验覆盖。parent资源任一字节在几何期间变化，最终仍拒绝；public ready bool或手写resource tuple不能替代private proof。

`Capture::read` 另支持同一Capture已捕获span对完整子span的复用。inline container位于已捕获lane+b0/16中时不重新读该8B；最终guard仍覆盖原较大span。没有跨poll缓存，没有大额geometry预取，也没有新可选bank预读。

## 为什么额外绑定 module base

同一Memory和context proof不能单独说明资源bank的模块命名空间。projectile private proof现在记录创建reader的 `module_base/build`；world必须显式匹配其自身base，才能复用资源链。窄overload不公开proof、不提供Boolean setter，也不修改原dynamic code/source门槛。

测试用真实同Memory、同一原context和test-only代码准备的alternate-base projectile reader生成真实private资源proof；其数值可有效，但world在own member读取前以 `selected_projectile_binding_unavailable` 拒绝。不是只篡改public base字段做一个无效负例。

## 预算、时刻与诊断

child3ms、parent<=8ms及原100ms Frame lease不变；不重置deadline，不跨poll partial。代表资源时间原样继承父resource_sampled_ns，不能改为world read-start；world的local transform时间仍独立。lineage和原sample字段加入member seal，新增phase/elapsed/phase物理计数也加入typed seal。

`SelectedWorldPhase` 标记code、parent_before、members、descriptors、auxiliary、lanes、containers、handles、banks、entries、resource_geometry、muzzles、final_guard、parent_after、numeric、complete。dispatch前标记，finish实测本次/失败phase的elapsed与batch/request/bytes；无新来源能力或租约。JSON只显示phase、有界耗时/计数及从exact projectile parent借资源的成员数量，继续current=false、diagnostic_only=true、input_eligible=false，不输出地址/身份。

单代表BTR路径省去world自身container/handle/bank/entry/resource值五级重复链；首尾parent依然各读完整原链。多成员路径只减少代表字段和inline子span重复，不把其他成员的资源当同一炮口或共同控制。

## 定向回归已写内容

- 真实单代表组合world<=12 batches；resource16/element/bank-count仅保留首尾parent两次，无world重复resource+8读取，且geometry/group输出原值。
- 代表资源的完整tuple/lineage及原stamp与sealed parent相等；另一个真实成员仍独立查表、有自己的资源stamp；partial速度父不自动变成world readiness。
- 初始parent资源missing拒绝；几何期间父资源变化在parent_after拒绝；慢geometry记录实际muzzles phase和计数。
- 真正alternate-base私有父拒绝；same-Memory/lifetime/Frame、父proof替换、所有原missing/races继续运行。
- lineage/stamp/phase/elapsed/counters篡改不能通过sealed_copy。

本代理仅执行diff空白检查，无错误；上述是已写测试，不是通过声明。root将统一构建world/projectile/source与Release产品并运行相关定向回归，再决定唯一owner只读复验。此项只缩短world动态资源来源链，不提供desired sight、physical WeaponKey、共同control或发送权限，不扩大M4/M5支持矩阵。

## root 统一验证

Release 产品及三个受影响测试目标已构建。CTest 三项通过，0.17秒：projectile1457项（峰20 batches /128 requests /1154B），world341项（峰18 /334 /7128B），source211项（峰40 /517 /9532B）。world的单代表组合断言为不超过12批次；多成员峰值不能当成实机单代表耗时。原source测试及严格代码预热断言未修改。module-base替代reader、父资源首末变化、原时间和typed seal新增检查均通过。实机同窗完整bundle仍待本轮只读复验。
