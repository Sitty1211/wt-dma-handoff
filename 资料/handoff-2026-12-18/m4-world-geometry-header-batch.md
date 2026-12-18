# M4 selected world：资格通过后的 header 与固定几何同批

日期：2026-12-18。接续 `487a932`。范围仅 `src/transport/selected_launch_world.cpp`、既有world回归及本交接；未改已通过的parent资源复用、source collector、Session、header类型或diagnostic summary。root独占构建、实机与提交；本代理未构建、执行测试、访问DMA/设备或提交。

## 实读依据与最小重排

root报告487a932只读窗口：projectile完整通过、2.4846ms、17 batches / 122 requests / 1114B；world在末parent_after时达到父绝对预算，记录12 batches / 214 requests / 2602B、world elapsed2.2849ms、末parent3批约0.6961ms。source总37批。所有输入/错误为0。该记录未等同完整world正样本。

原world对每个已通过 native descriptor integer、resource/order threshold、disabled+755/+760的成员，先读muzzle header；接着另批读固定computed geometry、mount与roll。后者地址并不依赖header返回值，只有explicit muzzle数组地址/长度依赖它。

本增量把下列**原有六个exact span**在同一批读取，位置仍在所有native成员资格判断之后：

| 字段 | exact span |
| --- | --- |
| muzzle header | gun+0x200 / 20B |
| stored pointer | gun+0x260 / 8B |
| mechanism pointer | gun+0x4c0 / 8B |
| A/B/Y/D/P原矩阵块 | gun+0x98 / 240B |
| mount M | gun+0x1d0 / 48B |
| slot roll | 已绑定slot+0x10c / 4B |

header返回后仍按原顺序拒绝stored-default、muzzle count超界、explicit mechanism、无效Q指针/范围。只有真正支持的explicit数组才另批读取；default count0不产生空IO批次。没有增加任何新跨度、字段、请求或字节，也没有对尚未admit或已排除的成员预取header/TM/roll。unsupported header可能与固定geometry同批取得原始字节，但不会通过guard/proof或进入numeric；原header拒绝原因保持。

原六个依赖均保留最终 `c.guard()`，首尾 `c.parent(projectile)`、same-base/same-Memory/private parent、原Frame与lease、child3ms/parent8ms均不变。没有重写或削减上一轮已通过的代表资源链复用，也没有推测desired/control语义。

## local_sampled_ns 的语义

保留其在members初读前的原时间：它是**整个native local资格与姿态计算窗口的保守起点**，同时由source composition用作 evaluation_started / pose_sampled。改为更晚的geometry dispatch时刻会掩盖前面资格字段的年龄与source-skew，因此本次未推进该时间，也未续原lease。

固定geometry实际读取仍发生在该窗口内；测试记录实际Memory batch dispatch时刻，检查local_sampled <= members dispatch <= header/geometry dispatch <= mandatory guard finish，并继续精确检查原 `Frame.started_ns+100ms`。诊断的ResourceGeometry phase对应本次同批读取；explicit Q仍为Muzzles phase。

## 定向测试已写，待root执行

- 单代表default路径精确11批，保留资源原链首尾parent两次；six-span dispatch内容/顺序精确匹配原跨度，六span各仅payload与final guard两次。
- 记录真实batch/request/byte数并与observation计数逐项相等，验证没有隐形新增IO；explicit一个48B Q比default只多1批、2个实际请求、96B（payload+guard）。
- 对disabled755、descriptor integer0、resource低于阈值、disabled760成员，明确无header/TM/mount/roll请求。
- unsupported header四个原原因仍拒绝、无Q解引用；原missing geometry、header/pose最终guard竞态与borrowed parent资源在geometry期间变更后parent_after拒绝继续保留。
- 慢固定TM仍超过绝对3ms并撤回，预期真实失败phase为ResourceGeometry、1批/6请求/328B；按重排后的真实dispatch加强断言，没有删除超时或改大预算。

本代理diff空白检查通过，没有运行测试。上述11批与exact计数是新增回归的待验证断言，不能当本轮实机结果；root完成共享构建/回归后再记录实际计数和唯一owner只读复验。M4/M5控制、发射来源完整动态验收与支持矩阵不因这个IO重排自动通过。

root已完成统一Release产品链接及world/source定向CTest：2/2，0.09秒。world367项通过，峰18批/334请求/7128B；source211项通过，峰39批/517请求/9532B，原source测试未修改。上述default11批、六span同批、原guard与排除/拒绝/时间断言均实际通过。仅重排相关两套回归，未重跑既有projectile/M1/控制全套。新实读仍待进行。
