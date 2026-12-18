# M3：像素后端准备与状态组件

日期：2026-12-18。基线：`bc5fe8a`。本项仅是 M3 的可审查生产组件增量，不代表整个 M3、实时来源、设备响应或全载具验收完成。

## 生产边界

新增 `PixelTrackingComponent`，从 `Service` 收拢四脉冲标定开始时的 owner pose、停车/姿态容差判断、准备请求推进、运动中止、显式 master 启用判定和后端状态投影。它没有设备、文件、线程、锁、时钟读取或指令队列；不持有总开关，也不替代真实物理按住状态。

同文件的纯 `pixel_connection` 只复制 host 提供的连接代次、monitor evidence generation、原 `polled_ns`、button level、前台观察和显式时刻。WE 的 connection `epoch` 仍为 device generation，`generation` 仍为 monitor evidence generation，不能交换。校准时任意鼠标按键均算 held；跟随时仅使用配置的物理 hold button。重新构造连接事实不会刷新原报告时间。

`PixelSetup` 继续拥有准备偏好、请求策略、恢复/保存和磁盘仓库；`WePixelRuntime` 继续拥有来源 token、pixel 模型、tracking/calibration proposal、响应历史和 ACK/uncertain 账本。原 runtime 算法与 gain/delay/tau、速度、平滑、步长、来源年龄和输入租约没有调整。

Service 继续负责连接/监听、主开关状态、物理按住和完整目标身份、target latch、clock、latest-frame 同步、最终 `pixel_preflight`、`HostControlLedger`、`DeviceSession` 的唯一发送与 `we.confirm`。编排顺序保留：先恢复/请求/自动准备，再准备/姿态/master 决策，再 latch 目标、runtime tick、send/confirm、完成准备/保存、输出状态。该组件不排队、不重放、不使 profile 安装自动开启 master。

准备过程仍用已有 tick 时刻判断 runtime 请求和 quiet 时间；停车来源另外接收 Service 在 setup/profile IO 后重新取的 `pose_now_ns`，避免 IO 使旧速度观察被当成新观察。最终 send 路径的 `we_parked` 仍独立读取真实 clock，并对计划帧与最新帧分别检查；实际 dispatch 前的原 proposal expiry 复核保持原位置。

## 验证

新增 `pixel_tracking_regression`，使用合成、地址重映射帧和明确时刻，无 DMA/KMBox IO。检查连接事实和原时钟/代次、未知/未来/过期前台拒绝、准备时的 quiet/parked 要求、owner 旋转/平移容差、非有限/移动来源拒绝、缺 carrier 不制造 owner-moved 证据、请求消费后不重启、profile 安装不启用 master、显式启用和 host hold 的不同职责、待确认不产生第二条 proposal、ACK 后松开停止、source switch、duplicate written ACK 进入 uncertain、uncertain 不重放。

root 统一 MSVC Release 产品链接通过，7/7 相关 CTest 通过，总用时 41.54 秒。新增 pixel 组件 **55 项**检查通过（0.04 秒）；已有 WE runtime **175 项**（41.53 秒）、Service **269 项**（22.52 秒）、legacy **1942 项**（0.01 秒）通过，导弹 collector/display/native reader 相关回归也通过。时间为并行套件各自用时，不相加作为总时长。定向 `git diff --check` 通过。

没有启动运行产品、实际 DMA owner 或 KMBox，没有实机输入，没有为本次组件迁移重复全套 WE/几何/弹道回归。构建、回归由 root 统一执行，本组件代理没有另开 shared build、提交或推送。

后续仍需 M3 其余公共后端编排与配置整理、参数/三项偏好/多 context 的菜单和真实设备响应验收。模型匹配、实际来源与全载具扩展仍按任务书分别验收。
