# M3：像素准备宿主与发送边界

日期：2026-12-18。基线`6f35dd0`。总任务仍覆盖M0～M7。

## 生产组件

`PixelSetup`从Service移出本机profile路径、保存尝试ID、最多16个自动准备视图、每视图最多3次尝试、2秒重试窗口、自动暂停和恢复原因。它接收明确的连接、物理状态、原source/feedback时间、停车/静置事实与WePixelRuntime；只在授权偏好或手动入口下恢复文件、请求准备和保存已完成模型，不连接设备或发送移动。纯runtime仍不读文件。

`pixel_preflight`是纯函数，接收proposal、计划帧、最新native帧、完整目标保持、连接/物理观察、视图和明确时刻。它保留原有连接代次、physical epoch、50ms报告、proposal过期、标定松键/停车、master/hold/完整目标、plan_current、配置revision、停止、采集epoch/sequence/generation、准星来源/对齐、前台、武器身份、相机投影/profile和最新选择复核。缺项均拒绝，并返回具体原因供现有控制trace记录。

Service仍拥有device、最终monitor轮询、HoldSession、latest-frame同步、真实clock、实际发送和逐次确认。preflight在这些观察下使用统一调用时刻，发送前仍以真实dispatch时刻再次复核proposal expiry。通过preflight不代表已发送、ACK或命中；已写/不确定账本继续由runtime保留，不恢复待发命令。

## 行为和验证

本次是职责迁移，未调速度、平滑、步长、租约或来源偏移，也没有开启新车型/多炮口。已有取消、偏好变更停止、物理移动中断、response-tail、未知/不确定发送不重放及手动入口语义均保留。按用户指令，不为搬移代码新增镜像测试，不重复全量回归。MSVC Release产品与现有WE宿主回归目标构建通过，`we_runtime_regression`的175个检查通过（41.48秒），涵盖恢复不发脉冲、偏好撤回、物理保持/释放、最终轮询拦截和uncertain不重放；全部使用合成帧与设备，没有实机控制。

M3仍未整阶段完成：进一步backend/device编排与配置schema、三项偏好及多context菜单实机验收继续保留。M1近处目标与速度场景也仍待准备；本增量未进行设备连接或DMA采集。
