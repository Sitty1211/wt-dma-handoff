# M5 selected context 的独立 native body 观察

日期：2026-12-18。接续 `m5-next-live-adapter.md`。本增量仅恢复可审查的原本车姿态观察，不启用飞机机体、固定挂载、直升机炮塔、舰炮控制或新的求解能力。原 cache `OwnerBodyPoseSnapshot` 保留。其他代理的 M3/M6、AimSolution 生产修改和共享 STATUS/任务书未改动；root 另负责 `types.hpp` 与 transport CMake 的两处接入、共享构建、提交和推送。

## 实现边界

新增 `wt/selected_body_source.hpp`、`src/transport/selected_body_source.cpp` 的 `SelectedBodySource`：

```cpp
const OwnerBodyPoseSnapshot& pose() const noexcept;
const char* source() const noexcept;
bool current(const Frame&, uint64_t now) const noexcept;
```

没有公开构造器、默认构造器、复制构造器或公开 proof 注入入口。仅 `SelectedLaunchSourceReader` 可以构造它；对象私有保留完整 `SelectedLaunchContextObservation`，包括原 shared private proof，另保留 collector 的 weak lifetime。外部仅持有 `shared_ptr<const SelectedBodySource>`，从 `pose()` 拷出的 public snapshot 不能构造或替换这个对象。

collector 在 `context_.poll` 后立即调用窄的 `observe_body`。它用**自身私有 BudgetMemory** 执行 `SelectedLaunchContextReader::sealed_copy` 和当前 Frame 验证，不能由 Session 外层 Memory 代替。这个过程只查已有 proof 与原 tuple，不调用 revalidate、不添加任何 DMA read，不执行 native 函数，也不等待 projectile/world code gate 或 payload 成功。

`pose()` 直接保留同一原本车 owner/physics、Frame sequence/epoch/generation/build、`owner_world_tm`、pose 首读前的 `pose_sampled_ns`、mandatory `guard_finished_ns`、原 `valid_until_ns`。不从 selected world 的 group 合成结果取 body，不重跑/复制 pose decode，不用当前时刻填旧来源。basis 继续为 `native_physics_tm_unverified_airframe`，source 标签为 `selected18000_context_original_local_physics`。

`current(frame, now)` 是纯函数式的原 proof / Frame / owner / registry / connection / lease 检查，不读取时钟或内存。它表示该原采样在同一 carrier Frame 与原租约内仍可用；不声称后续 physics 始终不动，也不替代下游 live preflight。collector 完成时在预算过期或原 context 不再 current 时撤回对象。后续 projectile/world 的普通缺项或尚未通过 code gate，不会抹去独立 body；整个 collector 超时则撤回。

没有给失败 context 保留 pose：simple getter、原本车/candidate、registry、physics getter、依赖终检或时效失败仍不生成 body。支持范围仍是已经存在的 `.15` non8001/full18000 simple selected context；没有新增 ordinary adapter 或放宽该来源。

## 发布与控制隔离

`SelectedLaunchSourceObservation::body_source` 与 `admitted_launch` 是两个独立结果。body 不写入 LaunchState，不改变 `guarded`、projectile/world readiness、active muzzle、Airframe/Mount/ControlFamily 或 capability。它也没有进入 Plan、WE firing source、AimSolution、像素控制、KMBox 或任何输入授权路径。

root 为 `Frame` 增加独立 `selected_body_source` 观察字段。Session 只在**已有 Observe/Group 的 selected source poll 段**，在原绝对 optional deadline 内，将 current body 放进同一个 source Frame 的 enriched copy；无需 admitted launch 同时成立。原 selected launch 的检查与赋值条件保留，body 不制造一个 admitted launch。原 cache `frame.owner_body_pose` 不被替换或删除。

`report_["selected_body_source"]` 仅输出 availability、source/basis 标签、Frame/build/原时间和 lease，并明确 `current_in_source_frame_at_collection` 与记录时刻；不输出实体/physics 地址、world transform、坐标、原 pose 或真实身份。airframe axis、mount semantics、input eligible 明确 false。这个 status 是原采样报告，后续使用必须继续验证原 lease，不能将保留的 JSON 有效标志视为永久当前来源。

## 定向回归准备

扩展的是已有 `selected_launch_source_tests.cpp` 的真实组合 fixture，仍用地址重映射 SyntheticMemory，不在产品添加 test proof bypass。新增断言覆盖：

- 不可公开构造或复制 sealed body；从真实 context 提取原 owner/physics/TM/三个原时刻，区别 body 与 group world transform。
- 提取、seal 验证与多种 `current` 调用前后 read 记录数量不变；源 peak counts 应与既有值相同。
- public context flags 没有 proof、修改过的 public context、另一 collector 的真实 context/private Memory 均不能创建 body。
- 原 Frame/local/registry/sequence/epoch/generation/build 变化、未来检查、原租约边界和 collector/context lifetime。
- 仅 context code gate 已准备，而 projectile/world code gate 失败时 body 独立存在；真实弹药字段读取缺失时 body 保留，launch 不成立。
- 初始 pose 终检竞态、candidate-only root、已过父 deadline、下游超时撤回 body；不增加发射/反馈或输入事实。

依 root 要求，同一真实 group prediction fixture 另加四项 AimSolution 断言：可解释真实只读 group 结果，但不产生 native request；篡改 Plan sequence、owner 或 requested direction 会按 root 新增的生产 gate 拒绝。未改 `aim_solution.cpp` 或其独立测试。

本代理仅做 source/diff 检查，没有构建、执行测试、提交、游戏/进程读取或设备动作。随后 **root 执行了共享 MSVC Release 产品链接和两项定向 CTest，均通过**：`selected_launch_source_regression` 为 190 检查、0.05 秒；`aim_solution_regression` 为 38 检查、0.05 秒。root 报告该次两项 CTest 总耗时 0.07 秒。selected source 的 peak 仍为 **44 batches / 532 requests / 9660 requested bytes**，与原组合一致，新增 body 提取未增加读取。

root 随后仅将 Session 新增局部变量更名为 `body_pose`，消除新引入的 shadow warning，没有改变行为；该单一命名调整将在下一 clean packaging 中重新编译。新增与修改文件的 `git diff --check` / 新文件 no-index check 没有空白错误。以上验证全部是共享构建与合成回归，没有 DMA 或设备实机操作，也没有新增平台动态验收。

## 仍需验收

新观察没有飞机/直升机/舰船动态正样本，未证明 airframe forward/up、固定/可转挂载、父从控制、共用瞄准命令或射界。须由既有唯一 DMA owner 输入关闭地验收代表场景，核对 native 轴与独立真实机体/武器/视线反馈；之后再另行命名并接入对应 WE 来源。它不完成 M5，也不扩大支持矩阵。
