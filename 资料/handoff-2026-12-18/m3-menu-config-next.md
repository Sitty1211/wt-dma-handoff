# M3：生产菜单与配置接线只读审计及下一增量

日期：2026-12-18。审查基线：`487a932`。已读根 `AGENTS.md`、任务书6.7/6.8及相关M3交接。先只读完成下述审计，随后按root转交的明确授权实施本文末尾最小菜单增量。源码行号均为审查基线，菜单插入后位置会顺延。未构建测试、未启动产品或操作DMA/KMBox；未改正在验收的clean包和私有配置。

## 已经接通，应保留

| 项目 | 源码与调用证据 | 结论 |
| --- | --- | --- |
| 三项独立准备偏好 | `src/menu/imgui_menu.cpp:782` 的三个checkbox直接改 `automatic_setup.connect/restore_profiles/calibrate`；`:439` 的 `changed` 校验后提供settings update；`src/app/main.cpp:793` consume→apply，`:723` `assist.configure`；`src/assist/service.cpp:663` 自动连接、`:670` 手动恢复、`:681` `PixelSetup::automatic_tick` | 不是仅声明或离线配置，生产菜单已接。无需重做connect-only/restore-only/measurement状态机。 |
| 版本化保存与旧配置迁移 | `src/menu/config.cpp:313` 写 `automatic_setup` schema1，`:368` 严格解码；`:382` 旧 `we_auto_setup` 仅迁移连接与恢复，不开启calibrate；`:388` 清除telemetry | 旧bundled开关可迁移，三项新字段已是权威配置，live master不进入保存。 |
| 手动操作 | `imgui_menu.cpp:821` 连接/断开、master、标定、停止和载入动作；`main.cpp:794` 取actions，`:797` 仅live转给Service；`service.cpp:670` restore、`:674` request calibration | 既有动作继续复用，菜单不能自行连接设备、读取模型文件或发送输入。 |
| 像素/legacy单位与参数分离 | `imgui_menu.cpp:957` 两分支分别改pixel百分比/步数与legacy毫秒/count/s/count/s²/rad；`config.cpp:46` `control_json`、`:53` `decode_control`，写schema1及独立对象；`assist/control_context.cpp:13`/`:14` typed adapters；`service.cpp:691` pixel消费，`:933` legacy消费 | 各后端参数和cap已实际消费。旧顶层参数仅在缺少control对象时迁移，新对象缺项用独立默认。不能再把“菜单参数迁移”笼统记为未实现。 |
| 活动后端的设置变化 | `assist/controller.cpp:7` `same_control_settings` 只比较当前后端参数；`service.cpp:766` 决定是否disarm，准备偏好另经`:767` `configure_preferences` | inactive后端编辑不重置当前跟随的实现已存在。菜单当前只显示活动分支，正常编辑无需切后端；不必新增第二套控制状态。 |
| 多context仓库 | `assist/we_profile.cpp:56` 读旧单profile/新repository；`:139` 原子保存、逐个直接匹配替换、最多8项；`:168` 根据当前context载入且拒绝多匹配；`assist/we_runtime.cpp:161` install后内存最多8项；`pixel_setup.cpp:78` 自动恢复、`:110` 完成后保存；`service.cpp:292` 从既有私有设备配置路径派生模型路径 | 存储和恢复已生产接通。无须为“支持多视图”增加手工profile选择器、扩大匹配容差或重做仓库。磁盘完整库存管理UI目前没有，但任务书不要求手工挑选不匹配模型。 |
| 只读/回放边界 | `main.cpp:721` 将传给Service的三偏好清零；`:797` 不转发回放/Observe的AIM actions；`imgui_menu.cpp:820` Observe时禁用动作；`:894` 将Observe事实送入菜单，`:874` 另送replay | 输出禁止由生产宿主保证；菜单应解释当前不生效，不能借UI改动放开这些gate。 |

上述结论来自实际字段/调用检查，不是本轮新跑的验证结果。已有menu205项配置迁移、control-context47项和WE/Service状态机回归证据仍可引用原[M3控制配置交接](m3-control-settings-units.md)与[准备仓库交接](m3-setup-profile-repository.md)，无需为本次审计重复运行。

## 可确定的菜单缺口

1. **像素分支仍显示legacy缓存语义及计数。** `imgui_menu.cpp:831` 在两后端共用“本次连接已测视角：N/8｜自动恢复：X”，`:832` 共用“退出／重连／游戏绑定代次变化清空”。`service.cpp:425` 的pixel N实际为 `we.profiles()`，可含从磁盘恢复而非本次测得的模型；X只在`:287` legacy mapping恢复时增加。`WePixelRuntime::stop`（`we_runtime.cpp:237`）不清profiles，磁盘仓库更是跨进程持久，匹配仍由当前设备指纹/武器/视图决定。pixel菜单的计数来源与清空描述错误，不能据此更改runtime去清模型。

2. **当前模型具体不匹配维度未呈现。** `we_runtime.cpp:260` 构造每项 `build/device/control/feedback/view_mode/viewport/scale/context_valid/usable`，`:267` 发布 `profile_matching.source_available/stored/current_matches/entries`；Service已把完整 `we.status()` 放进 `Status::we_pixel`（`service.cpp:380`）。菜单仅`:803` 显示泛化“没有匹配当前武器与视图的模型”、`:845` 显示raw reason，没有任何 `profile_matching` consumer。用户无法分清分辨率/缩放、设备、武器控制或构建不匹配。可直接消费已有bool，无需额外采样或暴露私有control_key/input_key。

3. **磁盘保存与当前可用模型的呈现不够明确。** `PixelSetup::save_completed`（`pixel_setup.cpp:110`）成功与失败分别返回 `pixel_model_saved_master_off` / `pixel_model_ready_save_failed`；后者仍可能有可用内存模型。菜单`:818` 只显示raw `last_action`，通用“已测视角”容易被当成磁盘已保存。`service.cpp:418` 的 `model_save_attempted_id` 只表示尝试，不能被新UI当成成功证明。最低改动是把现有已知成功/失败action明确翻译为“本机已保存”或“当前模型可用但保存失败”；若需要跨后续action持久显示存储结果，应另加有界显式storage outcome，不能推断。

4. **保存的偏好和当前禁止输入模式未分开说明。** Observe的三个checkbox（`:782`）仍可编辑/保存，但Service实际值由`main.cpp:721`清零；这可以是保留未来live偏好的设计，菜单应说明“保存偏好，当前Observe不执行”。回放动作只由宿主`:797`丢弃，而菜单BeginDisabled只检查`observe_only`，虽然RuntimeStatus已有`replay`，回放按钮仍看似可用。最小呈现改动用 `observe_only || replay` 禁用动作并给当前模式说明，不改宿主许可。此为可见行为与真实执行不一致，不是已发现输出越权。

自动准备原因映射也有小缺项：`pixel_setup.cpp:64` 的uncertain、`:70`的视图账本容量、`:91`的重试等待，以及load/install拒绝会落入菜单`:807`的“正在等待准备条件”。可在后续小增量集中纯reason→说明映射，保留未知reason作为诊断，不制造新的自动重试按钮。

## 推荐下一次可实现提交

**先做“按后端显示真实模型状态”的纯菜单增量。** 范围可限于 `wt/menu.hpp` 的展示结构、`src/menu/config.cpp`或新小型菜单状态投影、`imgui_menu.cpp` 和现有menu局部测试；Service/Runtime/KMBox保持不改。

- legacy保留原本次连接cache/count/restore语义；pixel改显示“运行时模型 N/8、当前匹配 M”，明确N不是磁盘库存或本次标定次数，不再借用legacy恢复计数和清空说明。
- 从已有 `we_pixel.profile_matching` 形成有界、只读、无身份原值的维度报告：没有新鲜来源、无模型、唯一匹配、歧义及各项不匹配原因。多个profile可分别列匿名序号和失败维度；不能把“有一个control匹配、另一个viewport匹配”拼成完整匹配。
- 统一现有setup/restore/save理由的产品说明；显式区分已测且当前匹配、已尝试保存、已保存、保存失败。不加profile绕过、删除、重新标定或设备动作。
- 当前Observe/回放与保存偏好分别标注；动作禁用条件跟宿主一致。pixel/legacy参数控件及schema不搬动、不新设共享单位。

只需给新展示投影增加有意义的局部检查：多个profile的失败维度不能合并成匹配、缺来源不冒称mismatch、保存attempt不冒称成功、legacy计数不泄漏到pixel、Observe/replay动作展示。不要重复已通过的完整连接/脉冲/ACK/uncertain/物理按住套件来证明文案。

这份提交能闭合确定的菜单事实错误与“具体不匹配项可解释”缺口；它不完成M3全部公共后端编排/配置整理，也不替代真实菜单操作、私有配置迁移、多视图恢复、物理设备响应和手感验收。实机验收保留为单独证据项，不把尚未实机验收的已实现功能误报为未实现。

## 本次已实施的最小菜单增量

按后续授权仅改 `wt-dma/src/menu/imgui_menu.cpp`，没有建立新的展示schema或状态组件，没有修改Runtime/Service/配置schema/设备：

- legacy保留本次连接视角数与真实角度缓存恢复计数，标题明确“角度”；pixel不再借用这个恢复次数或“退出重连清空”说明。
- pixel直接读现有 `profile_matching.stored/current_matches`，显示“运行时像素模型N/8、当前匹配M”；来源缺失显示匹配待定，刚切到pixel但尚无后端状态时也不回退显示legacy数量。
- 匹配详情最多读取8项，按匿名模型序号逐项呈现版本、输入设备、武器与控制方式、反馈来源、视图模式、原生分辨率和投影缩放等失败维度；每项独立，不拼接不同模型的部分成功。未知字段标待确认，无当前来源不报告模型不匹配。多个匹配明确拒绝自动选取，唯一匹配也不代表输出已获许可。
- 说明运行时数量不等于本次测量次数或磁盘库存；配置了存储时，仅陈述“成功保存的模型会保留，使用前按当前条件匹配”，不从save-attempt ID冒称已保存。不清模型、不新增自动动作、不在刷新中统计恢复。

审计缺口3的具体save action翻译、4的Observe/replay偏好/动作说明和setup理由统一仍留下一增量，避免扩大本次低影响展示修改。现有三偏好和两后端参数控件保持原位。

按root要求，单纯文案与现有字段投影不另造镜像测试，也未重复状态机/发送回归。定向 `git diff --check` 通过。代码已冻结，产品共享链接由root统一验收，结果待补；未提交推送。本次没有实机菜单、恢复、标定或响应验收。

root已完成共享Release产品链接，未发现新增编译错误。该验证不代替实机菜单画面、恢复或设备响应验收。
