# M1/M2：精确目标点范围原因

日期：2026-12-18。源码基线：`813f326`。本增量仅离线修改选择失败诊断及契约检查，不连接DMA/KMBox、不发送输入。

此前`no_enemy_in_range`仅覆盖单位origin超出`max_range + 100m`粗界限的情形。origin处于该壳层内时，即使真实模型点已成功解析且由原有精确距离检查拒绝，最终仍会报`no_enemy_in_fov`。这会把明确的范围拒绝误解为准星或FOV问题。

`select_target`现在分别累计粗距离拒绝和精确点距离拒绝。只有全部合格敌人都已由其中一种距离检查排除，才返回`no_enemy_in_range`；附近仍有无法解析的模型点时继续报告`requested_target_point_unavailable`，范围内点被FOV拒绝时仍报告`no_enemy_in_fov`。选中结果、排序、精确范围、100m偏移上限、身份和原始租约均保持原样。

`predict`、`preview_direct`和`Status::json`的现有`plan.reason`/`plan.stages.selection`直接保留该原因，无新增字段或原始对象输出。M1的target-point missing计数仍表示当前没有可用的已选目标点，不能单独解释为模型读取失败；需结合选择阶段原因及采集几何拒绝计数判断。

验证：MSVC Release构建point、pipeline和typed prediction三个相关测试目标；定向CTest 3/3通过（0.23秒）。point保留103项检查/36组精确点对照，typed prediction保留3408项来源检查/137组计划对照；pipeline为132项，新增6项覆盖精确点超范围、held范围拒绝、粗/精确混合拒绝、近处缺点优先级、范围内FOV拒绝，以及Plan/状态接口原因传播。

此项不能代替M1近处持续可见场景、关闭绘制后模型点对齐、真实模型匹配或跟随响应验收。未采集新实机证据。
