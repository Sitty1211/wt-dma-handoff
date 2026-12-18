# M6：`.15` 火箭／导弹只读来源采样

日期：2026-12-18。来源提交：`15f26c6`（产品包由`97d3359`生成）。本轮使用同一DMA acquisition owner，`--observe-only --aim-telemetry --projectiles-on`，未连接KMBox、未开AIM总开关、未发送鼠标或游戏输入。

## 实读结果

15.15秒窗口识别本车T-55AM-1，`.15` exact binding通过。Native Rocket reader：

- source ready，原生anchors 12/12；guidance anchors 32/32；读取失败和guard拒绝均为0。
- 最终样本1条，名称 `su_30sm2^su_r_77_1.blk`；row/object EID、chunk/row、motion guard、source owner/registry guard均通过。
- source generation 2，velocity bound=true；collector缓存1条，原时间未刷新，未发生撤回/过期。
- WE source binding 1条，关系为 opposing_team=1、same_team=0、self_source=0、conflicts=0。
- guidance tracking_verified=1，但 tracking_true=0；selected-target probe observed=1、local_matches=0、`publishes_target=false`、`unique_target_verified=false`。
- batch/rocket source 仍标 `partial_enumeration=true`，不是全场“无导弹”证明；通用 `projectile_reader` 因没有显式 ECS projectile profile 保持 `profile_not_configured`，不影响这次Native Rocket只读来源。

## 产品门槛

当前导弹预警只接受真正 guarded native target reference 等于本车的记录。该样本只有异阵营来源关系，且没有唯一本车目标引用，因此 UI 明确保持“本车锁定关系尚未确认”，不显示本车锁定警报、不生成WE到达时间，也不进入AIM控制。接近、追踪、关联或一个候选信号均不会替代唯一目标关系。

## 缺口

这证明`.15`火箭／制导读取、来源绑定和撤回门槛在当前场景工作，不证明所有导弹、制导模式、全量扫描、真正本车锁定、弹着或控制。仍需本车目标正样本、其他武器类别及partial转complete/消失/换车场景；在这些证据前，M6能力矩阵保持部分接通和待验收。原始status/session和私有配置留在本机ignored目录。
