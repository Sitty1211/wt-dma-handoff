# M4 调度诊断与 M5 本车姿态观察

日期：2026-12-18。基线`9047667`。本增量继续来源恢复，不启用多炮、飞机机体跟随或新的设备动作。

## M4：原生调度的实读边界

当前 `.15` producer 的轮换间隔和时钟分支已由磁盘PE直接核对。新增独立只读 `LaunchScheduleReader`，只支持`.15`，在采集线程既有Memory上执行；先逐块双读并核对producer与first-entry gate代码哈希，再以250ms最短间隔采样。诊断检查本车/注册表/控制/physics owner关联和根、interval、分支flag/context选择、cache resource关系的最终guard。运行时钟两次读取允许前进，拒绝非有限、倒退或超过100ms的同次跨度，不把正在运行的clock作字节相等guard。

这项观察没有计算first-entry gate、过滤后的成员集合或ordinal。`selection_ordinal_available`、`active_member_bound`、`producer_freshness_verified`和`input_eligible`保持false。缓存资源指针只报告是否存在，不输出原始地址；绝对时钟不输出。受guard保护的clock分支与interval仍不足以证明cache更新时刻或实际炮口。

入口为显式 `--launch-schedule-diagnostics`，要求live窗口、`--observe-only --aim-telemetry`。普通启动默认不采。Session在正常AIM帧发布后才使用原8ms可选读取预算的剩余部分，单次最多3ms；失败不会撤回已发布Frame。数据probe有独立批次/请求/字节上限；代码验证单次最多4096字节、2批，累计全范围hash通过前不读字段。cooldown不刷新原采样时刻或把旧值重新标为当前valid。`last_observation`单独保留最后通过的诊断及其原frame/sample/finished时刻，固定`current=false`和全部控制能力false，避免慢速status抽样只能看到cooldown而丢掉已经观察到的分支值。

## M5：现有本车physics pose独立快照

`OwnerBodyPoseSnapshot`从现有LaunchReader已经读取并最终守卫的original-local physics pose构造，不增加DMA读取。保留完整本车/physics身份、sequence/epoch/telemetry generation/build，使用pose首读前的保守原时间、强制guard完成时刻和未延长lease。每次annotate入口清空旧快照；candidate-only owner不能替换original-local body。

姿态解码先于弹药参数验证，已验证body tuple不因缺弹药或环境字段被误删；反过来body存在也不使弹药/炮口/控制有效。basis仍明确为`native_physics_tm_unverified_airframe`，没有宣称已核对飞机forward/up，也未写入WE airframe fallback。Session只输出有界状态/时间/约束，不输出原始实体地址、TM或坐标。

## 验证与未完成项

本轮只运行新增或实际改动的来源检查和产品构建；无关既有测试不重复。MSVC Release产品与两项来源检查目标构建通过，首轮launch-observation 40项和schedule 36项通过（合计0.07秒）；新增保留诊断后只重建并复核schedule相关部分，不重复body检查。实机启动前已确认无其他已知采集owner，headless诊断组合在采集前拒绝。

首轮20.14秒实读在T-55AM-1通过`.15`核心和全部3个调度代码chunk，63次data probe全部通过、0次拒绝；original-local body快照有效且仍标native basis/unverified airframe。status最终处于cooldown，故该轮只能证明采样次数和body状态，不能从最终JSON推断具体interval或clock分支。连接/master/moves/input reports均为0。读取结束进程已退出，原始记录只在本机ignored目录。

补入原时刻诊断保留后，schedule检查37项通过；12.10秒短采新增35次通过、0次拒绝。最后保留观察的`interval_seconds=0.5`、`clock_branch=alternate_root`、`cache_resource_present=true`，同poll clock delta为0（不代表跨poll或全局不推进）。各值保留自己的frame/sample/finished时间，固定`current=false`。这与磁盘默认interval -1不同，不能拿静态初值推断游戏配置。first-entry gate、实际轮换ordinal、producer更新时效和active物理炮口仍未验证。

两段实际读取均为同一设备owner分时运行，前一进程退出后才启动下一段；无KMBox连接/master/moves/input reports。记录期间前台状态为inactive，场景资格仍unknown，故不算可操控跟随场景或M1响应验收。第二段T-55AM-1的原本车姿态通过原guard和lease；也不能推定飞机轴语义已经验证。raw session、私有菜单及有界本机summary位于ignored构建目录，未提交。

M4仍缺真实参与集合、每样本变换、resource/组姿态/物理多炮口的实时绑定；M5仍缺飞机/直升机/舰船代表场景的实读和控制。M1近处目标与响应验收继续等待，不将新diagnostic、单车姿态或离线函数等同全载具支持。所有原始采样、私有配置和游戏文件留本机，不提交。
