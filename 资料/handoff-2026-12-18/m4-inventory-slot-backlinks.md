# M4：有界成员与槽位双向关系

日期：2026-12-18。基线`f3c9898`。本项以[当前producer静态核查](m4-active-member-producer-audit.md)和既有`.15`slot消费者绑定为依据，补成员诊断的关系证明，不解锁多炮AIM。

## 来源边界

原先最多4个成员的inventory已校验gun vtable、owner、group、slot范围与muzzle header，但没有证明`slots[member.slot].gun == member`。新诊断在固定存储中读取每个回链，拒绝重复slot和不匹配，再将回链与原根/组/成员字段一起放入最终guard。最后复核失败或发布超时不保留verified关系。

仍沿同一Memory/owner，保持3ms、8批、80请求、4096字节上限；预算不足即拒绝，不扩大采集预算。单成员生产分支保持原有路径。新增slot关系只描述受guard保护的成员/槽位，不证明native producer的过滤集合、资源代表、组聚合姿态、物理炮口或完整发射组。

`active_member_verified`、`complete_firing_group_verified`与world轴发布仍为false，外层继续`multi_gun_cache_source_unbound`。不会把多成员元数据、资源指针、slot序号或clock取模升级为输入授权。

## 验证状态

MSVC Release产品与gun-selection目标构建通过；`gun_selection263_regression`通过（0.03秒）。既有`.9`/`.15`合成样本扩充了2/3/4成员正确双向链、错误初采回链、最终guard回链变化和重复slot，检查全部false能力边界与原读取预算。不重复全量回归或已确定的WE算法检查。

当前没有多成员实机正样本；T-55AM-1已采场景只有1个成员，不能替代该项实机验收。原始memory/身份和游戏文件不提交。普通4成员路径为8批/73请求；需要更多remote/alternate守卫的变体如超预算仍拒绝，未放宽上限。
