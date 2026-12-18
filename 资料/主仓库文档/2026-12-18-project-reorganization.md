# WT-DMA 项目整理与全载具 AIM 扩展计划书

版本：v1.0　日期：2026-12-18（Asia/Shanghai）

执行范围（用户再次确认）：**整份任务书 M0～M7**。M1 是当前诊断里程碑，不是总目标的完成条件；接口迁移、控制与配置拆分、炮类、飞机／直升机／舰炮、特殊武器和最终发布验收均继续包含在任务内。各阶段必须分别给出实现、测试、实时来源和实机验收证据；不能用离线算法或单车验证替代全范围完成。WE 不适合 WT 的部分按模块重写，保留有效基线与 KMBox。

审查基线：`be06e744f38a66bf15b185c54befe2d9c3cefde1`。本计划依据现有源码、构建定义和实机交接记录编写。本次交付为审查与计划，没有修改运行逻辑、设备状态、菜单参数或启动正在运行的新程序。

## 1. 决策摘要

建议采用**保留可用基线、逐层替换**的方式整理项目。先统一当前状态和接口，恢复稳定、可解释的单武器跟随，再以通用武器来源和控制方式扩展载具覆盖。

主路线是：**游戏逆向确认来源 → 实时采集形成标准快照 → 按武器类别求解 → 按控制方式跟随**。WE 提供已经恢复的算法和参考结果，Pure/NB 提供已确认的功能与呈现依据。三者都不能替代当前游戏字段和实机验证。

首个里程碑不是“全载具完成”，而是交付一个能清楚回答以下问题的版本：当前使用什么武器、缺什么来源、哪个阶段暂停、为什么慢，以及哪些载具和武器已经验证。之后逐类增加能力。

本计划保持用户原优先级：AIM 为主，导弹预警限定经验证以本车为目标；掩体和完整场景碰撞后续处理。全载具、全武器是完整扩展目标，不能用“先支持炮弹”替代整个目标。

## 2. 当前问题与证据

### 2.1 已有成果值得保留

- `.15` 有独立 x64 构建绑定，核心、炮口、选枪、准星、前台状态和 Rocket 来源均有各自代码核对及运行门槛。
- T-55AM-1 已产生真实 WE 预判计划并经 KMBox 发送。用户已确认有 AIM 功能，最新反馈是炮口移动慢；传输确认不等于命中或良好手感。
- WE 的来源、求解、快照、目标历史、跟踪、标定和导弹纯计算已经有大量原结果对照；其中一部分接入生产，一部分仍只接受准备好的离线数据。
- 按住保持完整目标身份、松键停止、逐次发送确认、过期撤回和未知字段不启用，已有代码和回归覆盖。
- ESP、模型绘制、菜单、速度、轨迹、历史版本来源及几何证据均有可追溯成果。

### 2.2 混乱集中在哪里

| 问题 | 本次审查证据 | 影响 | 优先级 |
| --- | --- | --- | --- |
| 当前入口与历史记录混在一起 | 根 README 仍将 R14.5 放在最新维护位置；WT README 仍描述当前控制只读 | 接手时容易启动旧入口、误判功能是否接通 | P0 |
| 一个服务承担多个控制后端 | `service.cpp` 同时管理旧角度控制、WE 像素控制、连接、标定、保存、保持和发送 | 修改速度、状态或来源时容易影响无关分支 | P1 |
| 配置结构混合不同单位 | `assist::Settings` 同时含 radians/count 路径参数、WE 速度/平滑和绘制参数；菜单已按后端显示，但序列化和校验仍共用 | 用户和维护者难以确认哪个参数实际生效 | P1 |
| 算法、宿主适配和研究工具混放 | `src/assist` 共56个 C++源/头文件，其中41个以 `we_` 开头，包含纯计算、CLI、JSON和运行适配 | “编进库”容易被误记为“实时功能已启用” | P1 |
| 来源采集与应用编排过大 | `session.cpp` 1770行、`main.cpp` 1129行、`launch.cpp` 1169行、`service.cpp` 794行 | 单次修改跨采集、显示、输入和日志多种职责 | P1 |
| AIM 的模型中心依赖绘制几何 | `selection.cpp` 调用 `model_box_corners`，其实现归属 render，要求当前 parts 和有效姿态 | 没有模型中心时不能继续控制；绘制与控制数据需求耦合 | P1 |
| “已开启”与“能输出”表达不充分 | 已出现 master开启，但当前视图没有匹配profile或目标点缺失 | 看起来在工作，实际可能不断暂停 | P0 |
| 当前生产仍为单炮口 | `prediction.cpp` 设置 `expected_muzzles=1`；选枪仍拒绝未绑定的多枪缓存 | 算法支持 multiple 不等于多武器实机接通 | P1 |
| 构建数据分散 | BuildLayout、WeaponLayout、多个reader及JSON均含版本信息和独立锚点 | 版本升级需要改多个位置，容易遗漏 | P1 |
| 验收记录不等于支持清单 | `.15` 实机当前明确跑通的本车是T-55AM-1；其他类别多为部分来源或离线模块 | 无法给出可靠的全载具、全武器承诺 | P0 |
| 全套测试基线还不干净 | 最近50项首轮48通过；DLL路径已修复并复测通过，旧 `geometry` 缓存批次数断言仍失败 | 后续重构需要先区分既有失败与新增回归 | P0 |

文件规模按审查基线统计，只用于定位职责集中处，不能据此认定代码需要全部重写。来源见[当前实机记录](../../../handoff/2026-12-17/aces-2.63.0.15-source-restoration.md)、[WE生产接入矩阵](../../../handoff/2026-12-17/wt-we-production-composition.md)和[历史AIM分层记录](../../AIM-REFACTOR.md)。

### 2.3 先修正对“慢”的判断方法

当前配置曾为速度80、平滑65、单步6 count；旧角度分支的220 count/s参数不能当作WE分支实际输出速度。最近检查的64条跟随记录只有1条达到6 count，尚不能将步长上限判定为主要瓶颈。

需要分别测量：来源有效率、目标点有效率、模型匹配率、实际发送间隔、受限/拒绝原因、准星误差变化、设定方向与实际炮管的差值。先定位持续小输出、数据间断、控制响应和炮塔机械滞后中的哪一类，再调整速度。当前没有证据支持直接放宽时效或不断拉大步长。

## 3. 目标和覆盖口径

“支持一类载具/武器”必须同时注明：本车控制方式、当前武器/弹药、第三人称或瞄具视图、可用的直接/预判模式、来源版本和验证范围。

以下四个结果分别记录：

1. **能枚举**：读到武器或弹药，不代表已选中或可发射。
2. **能预测**：当前炮口、弹药模型和目标状态足够求解，不代表能够操纵载具。
3. **能跟随**：有匹配的控制反馈和输入响应，可以按住跟随、松开停止。
4. **已验证**：完成规定场景的方向、连续性、响应及必要的弹着对照。

同样分开“驾驶飞机可AIM”和“坦克允许选飞机为目标”；分开“目标参考点”“预判补偿结果”“模拟弹道终点”“部分几何接触估计”和“经验证的实际碰撞落点”。

| 扩展类别 | 需要补齐的主要来源 | 求解与控制交付 | 当前状态 |
| --- | --- | --- | --- |
| 坦克主炮、机枪、防空炮 | 通用武器组/弹药选择，炮口、实际/设定轴，继承速度 | 统一炮弹求解；炮塔/瞄具反馈 | T-55AM-1有真实跟随；更多车型与弹种待覆盖 |
| 飞机机炮 | 固定挂载、机体轴、姿态、瞄具、多个发射口 | 按当前操控模式引导机体/瞄准；适配多炮口 | WE相关计算已恢复，生产来源未完整接通 |
| 直升机武器 | 炮塔与固定挂载区分，挂载身份和瞄准模式 | 炮塔或机体控制分别处理 | 待来源和控制适配 |
| 舰炮 | 选中炮组、各炮塔/炮口、弹药、射界及本船运动 | 分炮组求解与控制，处理共同瞄准指令 | naval计算有离线对照，完整实机链未完成 |
| 无制导火箭 | 武器选择、初始状态、发动机/飞行阶段与有效模型 | 专用轨迹和瞄准修正 | 不能仅凭Rocket枚举视为发射AIM已支持 |
| 制导导弹 | 制导方式、选中武器、瞄准/指示与锁定来源 | 分别提供视线保持、指示跟随、发射条件提示 | 不套用普通炮弹的固定落点控制 |
| 炸弹、制导炸弹 | 投放挂载、运动与武器状态、所需制导来源 | 投放解算、指示或标记；自动投放不纳入本轮现有输入范围 | 待独立算法和控制定义 |
| 鱼雷 | 水面运动、发射平台/挂载、鱼雷速度与约束 | 水平拦截/投放方向及对应控制 | 待专项来源和求解 |
| 无人机等其他平台 | 按实际挂载和操控方式识别 | 复用已验证类型的适配器 | 不按未知对象类别默认套用坦克逻辑 |

最终覆盖按**武器与控制类别**扩展，避免为每个车名复制一套AIM。每类仍需有代表性的实机验证，不能由一辆样车推定整个类别全部通过。

## 4. 建议架构

先建立接口和构建边界，保留旧路径作为迁移对照；物理搬目录在接口稳定之后进行。

```mermaid
flowchart TD
    B[版本绑定与字段证据] --> A[唯一采集Owner]
    A --> S[带身份和原时间的标准快照]
    S --> W[当前武器解析与能力判断]
    S --> T[目标选择与目标点]
    W --> P[武器类别求解器]
    T --> P
    P --> C[载具控制适配器]
    S --> C
    C --> D[KMBox等设备后端]
    D --> F[发送结果与真实反馈]
    F --> C
    S --> M[独立导弹预警]
    S --> V[ESP与界面呈现]
    P --> V
    C --> V
    M --> V
```

### 4.1 模块职责与依赖

| 目标模块 | 负责什么 | 迁移起点 |
| --- | --- | --- |
| `domain` | 身份、单位、观察时刻、有效期、能力及结果类型 | 拆分现有 `types.hpp`、`assist.hpp` 的领域结构 |
| `game` / `bindings` | 当前构建的代码锚点、字段、枚举和来源验证 | `build_layout.hpp`、`weapon_layout.hpp`、reader与版本JSON |
| `acquisition` | 统一安排核心、武器、几何和导弹采样，发布不可变快照 | `app/session.cpp` 与现有reader；继续使用唯一Memory/owner |
| `aim/source` | 枚举武器、解析当前发射来源和炮口集合 | launch、selected gun、WE source的宿主绑定 |
| `aim/selection` | 选目标、保持身份、提供明确的目标点 | `selection.cpp`、模型边界来源 |
| `aim/prediction` | 按武器能力选择求解器，产出带来源的预测结果 | `prediction.cpp`、已恢复WE求解与dispatch |
| `aim/control` | 视图/模型匹配、误差、响应和按键状态 | `we_runtime.cpp`、旧控制分支及TargetLatch |
| `devices` | 连接、物理按键观察、发送和确认 | 现有KMBox协议与Device接口 |
| `missiles` | 目标关系、运动估计、告警状态与展示数据 | `native_rocket_reader`、`missile_warning`、WE规则适配 |
| `presentation` | ESP、轨迹、菜单和状态文本 | render、annotations、menu；不执行采集或输入 |
| `reference/we`与离线工具 | 原算法数值与状态对照、CLI和证据 | 保留现有回归结果，逐步从宿主逻辑中分离 |

纯计算层不依赖DMA、Win32窗口、文件存储或KMBox传输。运行编排层连接各接口。JSON用于配置、日志和工具边界，核心求解和控制使用类型化输入输出。通用投影/边界数学从渲染依赖中拆出，AIM不需要依赖D3D才能选择目标。

### 4.2 先统一数据契约

以下是拟定接口，不代表已经实现：

- `Observed<T>`：值、生产者原时间、有效期、epoch/generation、完整来源身份和验证状态。重新发布不能刷新生产时间。
- `WeaponKey`：本车、武器组、具体武器、弹药及炮口集合身份；不能只用槽位号或车名。
- `WeaponSnapshot`：当前选择、武器类别、可用炮口及其变换、实际/设定方向、弹药模型、继承速度，各字段保留独立来源。
- `AimContext`：选定本车/武器、目标、相机/准星、所需几何及原采样时间，组装时验证配对；不追求所有慢来源强行共享一个时间戳。
- `AimSolution`：求解模式、参考目标点、所需瞄准修正、飞行时间、模拟轨迹和有效期；碰撞证明为单独字段。
- `ControlContext`：输入设备、控制方式、视图、响应模型、按住状态和来源代次。
- `CapabilityReport`：枚举/预测/跟随/已验证分别说明，带缺项原因和版本。

WE的原始不透明字段、model_class和当前游戏字段通过显式适配映射；未验证映射保持缺失，不能填零补齐。保留当前身份、同帧配对、样本年龄和最终发送前复核，不能借重构扩大租约。

### 4.3 将目标点从绘制任务中独立出来

建立 `AimPointProvider`，输出目标点、完整身份、来源、原时间和失败原因。静态模型局部边界可按资源身份/版本缓存；动态目标姿态必须新鲜。只有来源语义证明成立，才能用新鲜姿态变换已验证的静态局部边界；不能沿用旧世界坐标或把旧炮塔姿态当作当前值。

先验证当前模型中心失败来自何处：模型未加载、姿态失效、部分几何、数据队列还是目标不在候选范围。源缺失时明确暂停。用户选择模型中心时，不静默退回容易落在履带附近的单位原点。

### 4.4 将控制方式与武器弹道分开

同一种弹药可以来自炮塔或固定机炮；同一载具也可能切换火炮、机枪或导弹。求解器只计算需要的修正，控制适配器决定怎样通过当前瞄具、炮塔或机体反馈实现它。

保留已恢复的WE算术与确认状态机。改进跟随速度时，以测得的误差、响应、来源连续性和载具转速判断；大误差追赶、接近目标减速属于控制策略，不能伪装成提升炮塔机械极限。不同弹道的多个炮口不直接平均成一个假想落点；先定义当前炮组和共同瞄准指令能够实现的目标。

## 5. 现有内容的处置清单

| 内容 | 处置 | 执行条件 |
| --- | --- | --- |
| 当前`.15`和既有`.9`绑定、可运行版本 | 保留，建立清晰发布基线 | 能定位源码提交、构建配置和实机记录 |
| KMBox协议、连接、物理按键与确认 | 保留复用，收拢到设备接口 | 不因架构调整重写已验证协议 |
| WE纯计算与原结果向量 | 保留，建立独立reference目标和调用矩阵 | 修改宿主适配不改变原参考期望值 |
| WE CLI、逆向探针、JSON适配 | 移入开发工具构建选项 | 日常产品构建不必生成所有研究CLI；回归仍可独立构建 |
| 旧角度控制后端 | 先隔离为legacy，停止增加功能 | 像素主线替换其当前用途并通过相同契约检查后，才删除生产入口和死代码 |
| 启用后端的菜单开关 | 过渡期放开发设置；稳定后产品只显示可用控制方式 | 不能在仍需对照时直接删除回退依据 |
| 多份版本偏移与锚点 | 收拢到每版本的明确binding bundle | 先比较生产读取请求和语义，保留独立子模块代码门槛 |
| 多个readers的独立来源检查 | 保留其验证职责，合并可复用的读取/统计机制 | 不是简单删除重复检查；不同观察者可能验证不同证据 |
| 真实轨迹、补偿曲线、碰撞估计 | 保留独立结果和标记语义 | 不合并为一个含糊的“落点”字段 |
| 掩体、地形、建筑预览和历史`.44/.71`代码 | 归档状态和单独构建/能力分支，按用户要求暂缓 | 当前版本无来源时不启用，不无依据全删 |
| 内部零件、方框和其他已用ESP功能 | 保留用户开关与现有行为 | 整理AIM不应让绘制回退 |
| 旧README、R系列交接 | 保留历史，新增当前索引并标注适用版本 | 历史记录不再承担当前支持矩阵 |
| 私有运行配置、原镜像、DMA、模型和二进制 | 继续放本机受忽略目录 | 不为“整理”搬入源码或提交 |

“不用了就删”不能只靠文件名判断。每次删除提交附旧入口、替代入口、调用检查和所需回归；被其他工具或原对照调用的代码不算死代码。无需保留的新旧实现并行期应有明确退出条件。

## 6. 实施阶段与交付物

实施以可验收提交为单位，不按“重命名了多少文件”计算完成度。下列时间顺序表示依赖，不承诺无实机场景时也能完成来源验证。

| 阶段 | 具体工作 | 可审查交付物 | 完成条件 |
| --- | --- | --- | --- |
| M0：建立可信基线 | 当前状态/支持矩阵/启动入口；确认旧geometry失败原因；区分产品、reference和诊断目标 | `docs/STATUS.md`、`docs/SUPPORT.md`、发布清单、测试基线与原因记录 | 一处入口能回答当前版本、可用功能和缺口；既有失败有可复现原因，未靠删断言变绿 |
| M1：先解决慢和间断的定位 | 采样来源有效性、目标点可用性、模型匹配原因、发送节奏、设定/实际方向误差；按层拆状态 | 有界统计、短场景对照报告、明确的首个修复 | 用户固定视图场景可解释每次停顿；能区分控制器小输出、数据暂停和机械滞后 |
| M2：建立通用契约 | WeaponSnapshot、AimContext、CapabilityReport；目标点提供器；旧Frame通过适配器接入 | 新接口、单一路径适配、针对性组合检查 | 不增加读取连接；当前T-55路径行为和单位保持；绘制选项不决定是否采集AIM必需目标点 |
| M3：拆分控制和配置 | 连接/恢复/标定分开；像素主线与legacy隔离；统一状态；模型仓库支持多个视图context | 独立control/device/profile组件，配置迁移和界面 | 调参只影响当前后端；能说明具体不匹配项；匹配旧模型自动复用且不自动开启总开关 |
| M4：炮类通用化 | 武器组、主副武器、弹药、炮口集合；地面炮与机炮类别；来源切换 | 实时武器解析器、炮类能力表、样车验证 | 主炮→机枪→恢复全部、换弹/换车不混用旧模型；缺失成员不伪装成完整多炮口 |
| M5：飞机/直升机与舰炮 | 机体/固定武器、炮塔、不同操控模式、舰船炮组及姿态/射界 | 各控制适配器及各自回放/实机用例 | 每个适配器都有独立来源与响应验证；共享算法不要求复制车型分支 |
| M6：特殊武器 | 无制导火箭、不同制导导弹、炸弹/制导炸弹、鱼雷等 | 分类求解与能力报告、对应UI | 按每类有效物理/制导来源验证；不能工作的武器给出缺项，不套错误算法 |
| M7：收尾发布 | 移除已替代legacy、统一打包/启动、支持矩阵与说明、按需恢复场景任务 | 可运行发布包、对应源码与验收报告 | 能从发布清单追到来源与算法版本；发布内容可重建、可回退 |

### 6.1 第一批具体提交

建议下一轮先做以下四个小提交，不同时扩车型、调控制器和搬目录：

1. **状态和基线提交**：整理当前入口，生成能力清单，复现geometry失败并判断是实现回归还是过时契约；修复时依据应有行为，不能只修改批次数让测试通过。
2. **观测提交**：记录模型匹配失败的具体字段，source切换原因，以及目标点/来源/控制的拒绝计数。热路径维护有界计数，状态输出在诊断节奏下复制，避免频繁打印和全帧序列化影响实时采集。
3. **当前手感提交**：在固定武器、目标和倍率条件下，根据观测结果修复首要间断或输出瓶颈；重新验证大误差追赶、接近收敛与释放。
4. **接口提交**：先用现有T-55数据填标准WeaponSnapshot和AimContext，让现有生产链通过适配器运行；此时不启用尚未实读的字段。

每个实现增量先完成计算/来源检查与必要构建，再提交、推送并核验远端。每一步留可恢复的前一源码提交与本机可运行包，不在验证过程中反复要求无原因重标定。

### 6.2 WE、游戏逆向与实时计算的分工

- **WE继续研究**：只针对本阶段缺少的算法语义、调度和状态流程；成果进入reference库，附原结果对照与WT接入条件。每次推送登记“恢复了什么、生产用了什么、还缺什么”。
- **游戏逆向优先**：补通用武器枚举、当前选择、发射/机体/炮塔来源、弹药模型类别、视图反馈和特殊武器状态。版本变更单独适配，不用相邻版本猜值。
- **实时计算主线**：消费标准快照自动匹配求解器和控制适配器，不按车型写默认弹速，不使用过期数据续算后继续输出。

现在需要的不是把WE每个已恢复函数都调用一次。只有当前来源和所需语义齐全的分支才进入实时能力表；缺失源保留为研究或准备输入能力，不能缩成“已经全部接入”。

### 6.3 远端 `8bbb543` 导弹缓存增量的接入位置

远端 `8bbb543`（父提交 `661950a`）已经把导弹采集的生命周期和来源绑定推进到 WT 的现有采集 owner，但它属于**独立导弹预警输入层**，不属于 AIM 的 WeaponSnapshot。接入 M1/M6 时按以下边界处理：

- `NativeRocketReader` 的 registry header、slot、完整 `EntityKey`、控制块、独立 army 和前后 guard 读取作为来源有效性证据；`Collector` 只消费同一轮 `Batch`，不新建 DMA owner，也不把分页缺失当作消失。
- `Collector` 的 epoch/generation、对象 token、150 ms 原始样本有效期和显式 withdrawal 作为导弹缓存的生命周期契约；缓存不得刷新原始 `sampled_ns`。这组计数接入 M1 的 `source_validity` 诊断，但不与 AIM 的 proposal cadence 混算。
- WE source binding 只在两次独立观察后建立；同阵营、异阵营和 `source_self` 是关系证据，冲突会撤回该记录。它们不能直接变成“本车被锁定”，目标锁定仍等待已确认的 WT 唯一 target 来源。
- 当前可直接接入产品的是只读展示、来源状态和撤回逻辑；`raw_we_read_counts_synthesized=false`、`unique_target_published=false` 等状态必须继续保留。没有真实本车目标回放或实机正样本前，不开启唯一目标告警。
- M1 诊断应把该层列为独立分母：`rocket_batches_ready/unavailable`、`rocket_samples_seen/accepted/rejected`、`source_bound/same_team/opposing/conflict/withdrawn/expired`。不能用导弹缓存的“已缓存”数量证明 AIM 或导弹警报已经完成。

因此本增量先纳入计划和状态索引，生产启用顺序为：采集来源有效性 → 生命周期/关系状态 → 只读展示 → 已验证本车目标 → 单独的告警策略；不把导弹字段塞进通用炮类 `WeaponSnapshot`，也不因接入 WE 算法而放宽 AIM 的来源、身份和发送门槛。

### 6.4 M2 首个适配层的实际边界

M2 的第一步是纯只读适配：`wt/aim_context.hpp` 提供 `WeaponSnapshot`、`AimTargetSnapshot`、`AimContext` 和 `CapabilityReport`，`make_weapon_snapshot` / `make_aim_context` / `make_capability_report` 从不可变 `Frame`、已完成的 `Selection` 和调用方明确提供的状态事实组装字段。这些构造函数不读取 DMA、不连接 KMBox、不做目标选择或弹道积分。后续 Service 已接入有界摘要和能力报告，生产预测也开始消费其中共享的 `weapon.launch_source`；这不表示整个 typed context 已经替代旧接口。

适配层只发布当前已验证的本车位置/类别、目标类别、单选中炮口、实际轴、设定轴、原始采样时间、弹药物理字段、继承速度、环境、目标身份/点和相机/准星。每个字段带独立 `sampled_ns`/`valid_until_ns` 和来源文字；`EntityKey` 仍与 epoch/telemetry generation 分开保存。类别字段是 Unit 的游戏类别，不等同于武器类别或 WE model class。多炮口、武器类别和 WE model class 没有 WT 来源时保持缺失。直接模式只要求直接来源，预判模式才要求弹道字段和目标速度。

该适配层的验收是同输入来源值不变、构造不刷新租约、实际/设定轴不混用、缺弹道仍可构造直接上下文、跨 epoch/换 owner/重复目标/过期/replay 均拒绝。完成旁路对照后，生产 `solve_prediction` 已改签为 `Plan + AimContext + Settings + now + PredictionMemory`，内部不再读取 Frame 或 Selection；原公开 Frame 入口负责选目标及构造上下文，native request、控制器、profile 和 KMBox 仍在原门槛下执行。旧内核保留为测试专用冻结参照，137 组有效输入比较数值、时效、状态、轨迹和历史快照。这一步不扩展未经实读的载具或武器，也不把未知 weapon family 当成已映射。

### 6.5 M3/M4 迁移边界

共享选中发射来源现在由 `observe_selected_launch` 统一构造，轨迹预览、目标保持准备、typed snapshot 和预测都消费同一套来源租约和 20 ms skew 门槛；绘制开关不会再决定该来源是否被采集。像素/legacy 控制的单位、连接代次、profile 匹配和物理输入事实通过 report-only `ControlContext` 输出，发送前的原有门槛仍在 Service 内独立执行。

武器扩展先交付能力契约，不把离线 WE 结果冒充实时来源：`PayloadFamily` 与 `ControlFamily` 必须分别有当前版本的独立映射；`MuzzleSet` 当前只有已验证 selected muzzle，`muzzle_count==0` 仍表示默认炮口变换，不是零成员组。完整炮组要求完整 population、唯一身份、同一租约和包含 selected member，满足前不进入 WE multiple、控制器或能力报告的已支持状态。飞机、直升机、舰炮、导弹和炸弹仍保持缺项，直到对应实时来源实读并验收。

M1 的 Service 接入已使用 `assist::DiagnosticsCounter`，在当前 backend 更新后采样实际消费的不可变帧；旧计数输出改为同一统计源的兼容投影。该计数器把 source time、profile binding、WE pause、tracking/calibration cadence、preflight reject、ACK/uncertain 和轴样本分开。它的 `observational_only` 契约不允许改变控制门槛。

### 6.6 本轮完成情况与下一步

当前实现按以下状态验收，不把接口完成记成全载具已支持：

| 项目 | 已完成 | 仍待完成 |
| --- | --- | --- |
| M0 基线 | 几何测试按实际最终 guard 注入竞态，保留独立刷新；两项几何回归通过 | 新可运行包的实机验收与发布清单 |
| M1 观测 | 唯一观察计数与自动30秒时间窗；来源/暂停时长、提案与实际发送节奏分位、API调用耗时、像素误差/炮管方向误差；未知资格不冒充95%验收 | 有效载具固定场景的实机归因、明确刺激下的收敛/过冲；求解/渲染等分层性能分布 |
| M2 契约 | WeaponSnapshot/AimContext/CapabilityReport；生产预测改用标准上下文；目标点提供器/纯几何库独立，36组点计算精确对照，AIM几何需求不再由绘制开关决定 | 直接模式/控制反馈的进一步标准适配与family dispatch扩展、实机关闭绘制后的来源和对齐验收 |
| M3/M4 准备 | 分后端控制参数进入实际生产调用，非当前后端调参不再解除当前跟随；武器类别能力契约；有界多成员/多炮口诊断枚举 | 完整控制组件/配置拆分、实时选中成员/武器类别/完整炮组绑定与样车验收 |
| `8bbb543` 导弹层 | 已按 6.3 纳入计划，沿用唯一采集 owner 的缓存/关系状态 | 独立完整统计与真实本车唯一目标证据；不计入 AIM 武器支持 |

完整 Release 构建和 59 项 CTest 已通过。详细依据见 [M1 接入验收](../../../handoff/2026-12-18/m1-diagnostics-acceptance.md)、[30秒窗口](../../../handoff/2026-12-18/m1-window-service.md)、[生产预测迁移](../../../handoff/2026-12-18/m3-typed-prediction-kernel.md)、[目标点与控制参数边界](../../../handoff/2026-12-18/m2-point-m3-control-boundaries.md)、[几何基线核对](../../../handoff/2026-12-18/geometry-baseline-contract-audit.md) 和 [AimSolution 契约](../../../handoff/2026-12-18/aim-solution-contract.md)。这组回归使用合成内存/设备和已有离线对照，不新增实机控制验收；实际只读来源检查单独记录，不充当跟随场景。

后续先采集 M1 有效载具固定视图基线，再依实际首要瓶颈修改控制或来源；独立推进目标点/控制接口分离和当前版本武器来源绑定。30秒窗口的自动采样只证明窗口内观察事实，外部可见性资格仍为unknown；不能用按键或已读到来源反推“理应95%可用”。已恢复的 WE 模块按当前来源完整度接入，效果或语义不适合 WT 的部分单独重写。

### 6.7 整份任务书验收台账

有准确分母的新实读20.090秒、520有效/3无效、0输入/重连/绘制错误：64次selected poll，24次projectile动态尝试均未完整，world动态0次，bundle0，35次body真实发布，记账异常0。当前548对象场景与先前低负载窗口不同，普通BTR physical来源和实际炮管preview已另行有效但mechanical model仍false。显式Observe/Group现改用原250ms专用只读轮次直接从原core Frame采来源，普通AIM留其它轮次；不放宽8ms/3ms/原lease，失败不清旧普通帧、actual publication独立计量。Release链接与独立审查完成，新来源实读/preview消费仍待后续。见[计数实读](../../../handoff/2026-12-18/m4-counted-live-source-window.md)和[专用轮次](../../../handoff/2026-12-18/m4-source-only-diagnostic-turns.md)。

专用只读轮次实读已闭合来源预算问题：20.049秒、526有效/3无效、0输入/重连/绘制错误；67次selected poll中projectile/world各20次complete，20个bundle admitted，最终实际发布62个body/enriched与19个bundle，记账异常0。仍是diagnostic-only，`latest_preview`尚未消费该bundle，physical muzzle/desired/对齐/控制/命中均未因此通过。见[专用实读](../../../handoff/2026-12-18/m4-source-only-live.md)。

M4最新只读诊断调度在同一绝对8ms预算内轮换selected/producer首位，普通AIM仍先发布；两类enriched Frame复制后都再次核对current/deadline，selected发布提前到JSON格式化前。真实poll/child准备与动态分母、guarded/complete/admitted和实际发布已分开，38项新exact-event检查通过（1/1，0.07秒）及Release链接，受影响实机待验。上一几何版20.133秒仍在末parent触及aggregate截止，末次摘要不等于整段零成功。下一控制来源需真实actual/desired与UI私有配对，不以group reference冒充physical muzzle。见[调度](../../../handoff/2026-12-18/m4-readonly-probe-order.md)、[计数](../../../handoff/2026-12-18/m4-selected-source-event-counts.md)、[来源接线](../../../handoff/2026-12-18/m4-selected-control-next.md)。M6本轮进一步证明mode8未持久化独立key，单胜者写key后控制失败仍可tracking保持且不回滚；G+104仅控制失败诊断、未发现key原成功时间，不能启用本车目标发布。

后续M4实读20.102秒、1940有效/4无效、0输入/重连/绘制错误，projectile2.4846ms完整，world进到parent_after但原绝对预算仍过期，未发布bundle。下一几何合批增量已通过world367/source211（2/2，0.09秒）与Release链接：admit后六个原span同批、显式炮口另批，原依赖/保守窗口/首末guard不变，默认单代表11批、source合成峰39批/517请求/9532B，待新实读。M3仅修正模型菜单计数/持久性和不匹配维度，既有三偏好/多context/分后端参数生产接线已核查。M6单胜者与聚合selector静态分支已闭合，仍缺本轮接受事件与原时间。见[实读](../../../handoff/2026-12-18/m4-world-resource-reuse-live.md)、[几何合批](../../../handoff/2026-12-18/m4-world-geometry-header-batch.md)、[菜单](../../../handoff/2026-12-18/m3-menu-config-next.md)和[selector](../../../handoff/2026-12-18/m6-selector-branch-closure.md)。

M4 selected world的代表资源链已复用exact私有projectile parent，新增同module-base来源校验和原资源时间，保留native成员资格/其他成员/全部几何及首末完整parent复核。Release及受影响三套回归通过（projectile1457/world341/source211，0.17秒），单代表不超过12批次，source合成峰40批/517请求/9532B。未扩大预算或控制许可；动态同窗bundle仍待本轮只读验证。见[world资源复用](../../../handoff/2026-12-18/m4-world-parent-resource-reuse.md)。

总目标持续覆盖 M0～M7，下面的“已有证据”表示阶段内增量，并不把阶段整体标成完成。

最新M3/M6生产增量的Release产品链接及7项相关回归通过（41.54秒）：像素准备/姿态/master状态已抽为`PixelTrackingComponent`，55项定向检查，原Service最终preflight/物理按住/唯一发送和确认保留。导弹Batch携带Collector每批与累计采样分母，cache/关系及撤回/过期独立；重复绘制和缓存页不增加accepted，partial空扫描与冲突来源不会报完整安全结论。本车唯一目标警报门槛不变，实机响应/本车锁定验收仍待完成。见[像素组件](../../../handoff/2026-12-18/m3-pixel-tracking-component.md)与[导弹覆盖统计](../../../handoff/2026-12-18/m6-warning-coverage-diagnostics.md)。

| 阶段 | 已有证据 | 阶段完成前仍需闭合 |
| --- | --- | --- |
| M0 | 当前状态/支持矩阵/架构入口，几何基线与合成回归；统一`.15`启动和Observe/Live模式、内嵌构建身份及产品白名单打包；`813f326`产品包已实机Observe启动、核心与来源/模型提交核对 | 包内画面对齐/Live范围验收；历史install与reference目标的后续组件整理 |
| M1 | 来源/目标/模型/暂停/命令/炮管计数及30秒时间窗；T-55AM-1真实来源和零候选范围归因；远距离缺几何误报修正；Home冷发现长阻塞已定位并从连续采集隔离 | 近处目标固定场景测量，剩余间断/慢跟随首因归因与修复，响应/收敛/过冲和分层性能验收 |
| M2 | 生产typed预测、直接预览和原生反馈求解内核；通用武器/上下文/解算结果、独立目标点与纯几何库；普通炮/特殊武器的报告型 family dispatch；直接56组、原生反馈75组旧结果精确对照 | 余下模块依赖整理；目标点独立采集的实机对照；不把选中单炮口契约视为全武器来源；dispatch 仍未接入完整实时来源 |
| M3 | 后端参数类型及生产消费、模型匹配诊断；连接/恢复/测量偏好与schema迁移、8-context原子仓库；PixelSetup与pixel_preflight；独立pixel/legacy参数和步长schema、纯LegacyAngleBackend；生产DeviceSession统一连接/监听/单次发送及不确定锁；ControlProposal统一宿主提案记录，20项纯检查 | 其余配置schema整理、三项偏好/多context/参数迁移菜单与真实设备响应验收；更完整的公共后端状态机仍待整理 |
| M4 | 选中单炮口/双向slot guard、typed inventory；ordinary producer完整成员/资源/时选/姿态及非ordinary selected-getter独立context/projectile/world私有来源；真实弹速/质量口径阻力/环境/继承速度；逐float世界计算42检查；同Memory/8ms预算及原Frame租约；两类bundle进入实际轨迹与ActualBarrel只读WE补偿，保留历史不续租，7项相关回归通过 | 动态同窗来源与实机正样本；真实设定轴/控制反馈及完整类别/物理炮口绑定；主副武器/弹种/样车验证；新组来源仍仅Observe/Group，不把计算或cache评估冒充native执行或输入许可 |
| M5 | WE飞机/舰炮离线算法与来源审计；cache body快照及独立selected-context私有body观察（无新增DMA读取），Observe/Group单独发布，弹药/world缺失仍保留原proof/租约；190项source及38项solution回归通过；平台/挂载能力契约 | 飞机/直升机/舰船各自实读来源/轴语义、控制模式/射界、独立响应与实机/回放用例；新body观察不能视作机体轴或控制来源已启用 |
| M6 | 导弹采集缓存/关系证据及部分WE纯算法；`.15`火箭只读来源与制导guard实读1样本、异阵营关系和local-target未发布证据；特殊武器分类契约 | 各特殊武器发射/物理/制导来源、分类求解和控制、真正本车目标告警、complete扫描及逐类实机验收 |
| M7 | 已测试增量提交和状态记录；`74ca16d` 已将 CMake 安装拆为 `WTProduct`、`WTReference`、历史 `WTLegacy`，23/11/76 项 staging 与最新产品 ZIP 均已核对；README旧R标签已改为历史索引并保留兼容脚本 | 替代路径验收后删旧代码、统一打包/启动/配置的最终实机报告、全范围支持矩阵验收；旧入口仍需按退出条件清理 |

目标重新开启后的M1/M4增量：采集冷却事件以原调度机会计数并保留触发/skip/恢复原时刻，75项纯检查通过；没有修改20ms阈值、100ms冷却或来源租约。BTR-82AT只读窗口已到state0/controltrue，首要拒绝转为selector prebranch；已按现有`.15`getter/selector锚点恢复direct-mode下真实state/type23/override/fallback组选择，新依赖纳入终检和私有proof，769项context及197项组合检查通过，产品Release链接。新分支仍只Observe来源，控制反馈不凭这一步开启。见[冷却事件](../../../handoff/2026-12-18/m1-acquisition-cooldown-events.md)、[BTR原始结论](../../../handoff/2026-12-18/m4-btr-selector-readonly-observation.md)和[selector实现](../../../handoff/2026-12-18/m4-selector-prebranch-source.md)。
随后针对BTR动态窗口的预算饿死问题，selected collector改为跨poll准备projectile/world immutable code，再进入真实payload；不增加owner、租约或预算，不将代码metadata当guarded source。新增source组合回归共211项通过，峰值IO不变；仍需新包同场景读取确认world/弹药动态闭合。在同一Capture内又合并两组已知依赖读取，selected projectile 1426项、source 211项回归通过；不跨Frame保存partial，不改变proof/lease/3ms/8ms门槛。
进一步同poll合并bank固定头的可选预取与已知physics/velocity读取，保留unused/consumed边界和全部final guard；projectile1457/source211/M1诊断96检查全过（3/3，0.11秒），fixture峰值分别20/41批，source预取额外1请求8B。projectile失败phase与M1冷却触发11阶段的原时刻/同owner IO保留，未开启新输入或跨Frame partial来源。
该构建实读20.087秒、1906有效/4无效、0输入重连错误，BTR独立projectile首次完整guard正样本：30mm/970mps/0.4kg/drag0.25687及环境/继承速度有效，17批2.6166ms。world动态仍超时，未发布bundle/控制；下一来源瓶颈转到world同poll读取。

某类载具或来源暂缺时，继续其余可独立工作；缺项单列，不把离线函数、读取成功、ACK或单车验收升级为全载具完成。只有任务书各阶段的所有明确交付物与验收条件都有当前证据，才可结束总目标。

### 6.8 M3 准备流程与模型仓库

`Settings::automatic_setup` 分为 `connect`、`restore_profiles`、`calibrate`，各自默认关闭。配置写入 `aim_v2.automatic_setup`（schema 1）；明确的新对象优先，缺省项关闭。旧 `we_auto_setup=true` 只迁移连接/恢复偏好，**不自动开启测量**，需要单独启用自动标定。只恢复模型遇到缺失、不匹配、歧义或损坏时只报告原因，不发送测量脉冲；自动标定也不隐含连接或恢复。三项偏好不改变跟随参数，活动自动标定中的偏好变化会终止并暂停自动流程，保留响应尾部和不确定发送账本；手动标定仍独立。

本机模型文件保持原路径，支持最多 8 个 context、按保存顺序淘汰。旧单模型文件可读，成功原子保存后才迁移；损坏文件不覆盖。保存替换所有直接匹配项，不对 0.5% scale 关系作传递归并；磁盘恢复与运行控制均拒绝多匹配，不按首项猜测。该增量不新增游戏来源或设备动作授权，不构成 M3 整阶段、手感或全载具验收。依据见 [准备流程与模型仓库](../../../handoff/2026-12-18/m3-setup-profile-repository.md)。

准备流程与本机模型IO现由`PixelSetup`单独拥有，Service不再持有各视图尝试账本/自动暂停/文件路径与保存ID。最终像素发送检查进入纯`pixel_preflight`，只消费调用方提供的物理状态、帧、身份、视图、按住和时刻，不访问设备、文件、时钟或锁；Service继续负责最终轮询、同步最新帧、发送瞬间再次检查过期及唯一一次发送/确认。控制追踪新增具体preflight原因，未放宽门槛。该组件增量见 [M3宿主与发送边界](../../../handoff/2026-12-18/m3-pixel-host-preflight.md)。

后端控制参数现规范为独立`Settings::pixel`与`Settings::legacy_angle`，各自单步上限；配置写入`aim_v2.control` schema1。缺少新对象时旧共用max_step迁到两后端，存在新对象时缺项采用独立默认、不继承旧顶层值。菜单、比较与生产适配器均使用当前后端参数，非活动后端调参不解除当前会话。

`LegacyAngleBackend`现拥有角度模型/多视图缓存、TrackingController及六脉冲标定状态，不包含设备、时钟读取、文件、线程或锁；通过类型化proposal/observation交回Service。Service保留原物理按住、主开关、最新帧、最终preflight、唯一发送和确认。不确定发送取消原会话，proposal必须由显式ACK推进等待状态，最后一pulse先记录真实采样再报告fit成功/失败。该增量仍不使M3整阶段完成，也不替代新车型/手感实机验收。见[独立控制配置](../../../handoff/2026-12-18/m3-control-settings-units.md)与[角度后端](../../../handoff/2026-12-18/m3-legacy-angle-backend.md)。

M5新增纯`platform_capability`契约，按平台与挂载区分地面炮塔、飞机固定/机体、直升机固定/炮塔和舰炮组，枚举/预测/跟随/已验证各自判定；过期来源、缺机体轴、缺炮组/资源/射界或缺共同控制均明确拒绝。12项合成检查通过，未接入实时来源，不扩大支持矩阵。见[平台能力契约](../../../handoff/2026-12-18/m5-platform-capability-contract.md)。

M6新增纯`special_weapon_contract`契约，分别要求火箭发射模型/运动、制导导弹状态/轴、炸弹投放几何、鱼雷水域约束；控制反馈和实机验证仍独立。8项合成检查通过，不改变现有导弹采集、预警或AIM门槛。见[特殊武器契约](../../../handoff/2026-12-18/m6-special-weapon-contract.md)。

本次Release产品构建和七项相关CTest通过（7/7，64.31秒）：legacy240、menu205、context47、Service269、session48、controller129、WE runtime175项合成检查；未重复无关算法/绘制/DMA回归，未操作实机/设备。参数菜单迁移、多context和实际响应仍单列待验收，设备编排与余下配置继续整理。

### 6.9 M0/M7 当前运行包入口

`Start.ps1`、`Start.cmd` 与 `Start-263` 别名统一使用当前 `.15`，默认 Observe；显式 Live 仍由原有控制门槛决定输出。启动自检读取程序内嵌的源码提交/dirty/版本/编译器/AIM身份，校验发布manifest的EXE和profile哈希，明确显示私有菜单、设备与模型路径。`--build-info` 在窗口、运行库和owner初始化前退出。

`tools/Package-Product.ps1` 仅在tracked源码干净且程序内嵌身份匹配时创建新目录/ZIP，显式白名单复制产品、当前配置和必要文档，不复制旧运行目录/私有文件。构建仅指定`wt_live`，不自动运行全套测试或打包WE研究CLI；发布清单的实机验收状态保留pending。M7补充了明确的`WTProduct`、`WTReference`和历史`WTLegacy`安装组件；产品组件的23项当前白名单由独立脚本逐文件检查，私有codec和manifest仍由Package-Product处理。具体操作见 [当前启动说明](../LAUNCH.md) 和 [M7组件交接](../../../handoff/2026-12-18/m7-install-components.md)。

干净来源`5bc3d2e`的产品包已通过包内EXE身份、统一Start CheckOnly和26文件ZIP成员检查，未连接设备/创建私有文件；动态场景codec按明确工具链来源与许可白名单提供。该结果只闭合构建/打包自检，不代替实际进入战局和全任务书的支持矩阵验收。

更新后的`97d3359`产品包也通过同一白名单、身份、CheckOnly和26文件ZIP检查；该发布包包含最新M4调度与M5 body观察代码，但live acceptance仍标pending。

M6火箭只读证据提交`f3489a5`也完成了重打包和无私有文件CheckOnly；发布包可重建，但特殊武器逐类控制、实机全范围和最终发布验收仍未完成。

支持矩阵更新后的产品包再次通过身份、白名单和CheckOnly；manifest保留具体提交与哈希，发布验收仍待实机范围闭合。

构建边界已在`a599ed6`分开：`wt_product`显式依赖产品，`wt_reference`聚合原名WE CLI；研究CLI不再进入默认ALL，测试仍由BUILD_TESTING独立管理。三种配置构建图、两个既有source/replay测试和十个CLI输入路径已核对；M7安装组件审计保留历史install payload并将当前产品与研究工具拆为显式白名单。见[构建边界](../../../handoff/2026-12-18/m0-m7-build-boundaries.md)和[M7组件交接](../../../handoff/2026-12-18/m7-install-components.md)。

`813f326`产品包已通过实际统一Start入口在`.15` T-55AM-1上只读运行38.08秒：17项核心锚点通过、1252有效帧、无绘制错误或输入发送；完整30秒窗口已保留，场景资格仍unknown且没有范围内目标。另一段显式匹配kernel候选的20.11秒运行恢复Home真实读取。实采同时定位未匹配候选时Home冷发现反复同步查询module，最长465.91ms，拖延下一帧；已实现单owner冷准备/运行期采样分离，失败不再自动热路径重扫。185项新增契约和Release构建通过；匹配/缺失候选各18秒实采中，运行期Home最大0.816/0.0032ms、无大于20ms调用，均0输入。其他采集长延迟仍在，不能写成整体慢跟随已修复。见[实机产品与Home证据](../../../handoff/2026-12-18/m0-product-live-home-latency.md)。

### 6.10 M4 原生多成员来源语义

对用户提供且hash精确匹配的`.15` PE复核发现：实际producer为`0xe86fa0`，其时选段是`0xe872c6..0xe872ed`；旧`.9`的`e86e36`注释不能作为`.15`来源。producer可能汇入多组，先按原生条件过滤、按资源属性排序并作近值去重；只有指定分支才按真实clock/可变interleave interval选临时列表项。该项是弹药资源/组计算的代表，不是唯一物理炮口证明；`control+0x2850`存资源指针，后续pose还可能由整组聚合。

因此后续绑定以真实参与集合、资源与组姿态语义为准，不凭“active member”旧字段名要求一个原生并未提供的唯一炮管指针；也不把资源指针或`time % selected_group_count`当作唯一身份。完整物理炮口组、可预测来源与实际控制验收条件继续保留。下一实读需包括每成员slot回链和producer实际分支，静态代码/默认interval并非实机值。具体证据见 [producer核查](../../../handoff/2026-12-18/m4-active-member-producer-audit.md)。

后续静态核对已补成员owner/visual谓词、descriptor整数门槛、资源排序值过滤和组归约：贡献样本数来自每gun实际炮口，default分支贡献1；组姿态按总炮口样本数平均并重建基向量，不能按枪数平均或替换cross顺序。默认样本还绕过当前选中炮口的显式fallback变换；每样本base/mount/机制依赖继续逐分支恢复。

实时准备增加显式只读`LaunchScheduleReader`，在唯一owner、普通来源发布后使用剩余可选预算采集`.15`interval/clock/cache关系，未求值first-entry gate或成员集合前不发布ordinal/active/control能力。M5新增原本车physics pose快照保留原guard/time且不增加读取，仍未确认airframe轴或启用fallback。见 [调度与body观察](../../../handoff/2026-12-18/m4-schedule-m5-body-observation.md)。

该诊断已在T-55AM-1两段只读实采通过63次及35次guard检查（0拒绝），当前interval为0.5秒、分支alternate_root，不能用disk默认-1替代；保留观察明确不是current输入。原本车body快照也在同源通过。前台inactive/场景unknown、first-entry/ordinal/完整集合与每样本来源仍欠缺，故本次不结束M1/M4/M5或开启多炮/机体控制。

后续已恢复完整`.15` first-entry predicate及独立120字节模式表hash，动态分支全部按原宽度进入末guard，报告首项/需时选策略。独立`launch_group`计算覆盖普通局部变换、按实际炮口样本数归约、原序插入及前驱5%过滤、float时间与signed32/unsigned余数；仍不接缺少真实成员来源的生产解算。Release产品和170/64项定向回归通过（2/2，0.07秒），未重复既有无关检查。18.08秒实机只读窗口通过四块在线代码，但当前OwnerUnavailable，未尝试动态门控，0设备/输入；不能写成动态正样本已验收。见[first-entry证据](../../../handoff/2026-12-18/m4-first-entry-gate.md)和[组计算](../../../handoff/2026-12-18/m4-launch-group-kernel.md)。

M4本轮增量已接入唯一owner的显式只读诊断，成员与普通局部炮口组各自保留原始身份、同帧和租约；不接入生产求解/输入。普通singleton补上最终slot回链guard并提供独立membership，避免只能从多成员场景观察资源。Release定向检查259成员/227组姿态/246选中枪及产品链接通过，未重复无关历史测试。20.04秒成员版实采5/5代码通过、1830有效帧，但仍inactive/OwnerUnavailable、0动态正样本、0输入；后续需真实可驾驶来源再验收。见 [组来源集成](../../../handoff/2026-12-18/m4-group-source-integration.md)。

清洁提交`447f439`产品包已通过身份、CheckOnly及ZIP核验；18.13秒新增组姿态代码门实采中5/5成员和16/16姿态锚点通过、1610有效帧、0输入，但仍无动态正样本。统一Start增加`-LaunchDiagnostics None|Schedule|Group`且仅Observe允许；263转发与Live错误组合已做无设备检查。

后续最小真实来源增量已加入`LaunchProducerGroupsReader`：不依赖launch缓存，独立把candidate Unit与本车/registry双向绑定，按原生control byte/manager signed selector观察单组、1/0、1/2/0及明确空集合。3组/每组4成员/总12成员按完整集合guard，超限不截断；原Frame租约保留，独立6块代码锚点，无producer已执行/实际代表/物理炮口权限。与成员/局部姿态在同一owner、原8ms绝对可选截止内交替；纯JSON格式化已从Session抽离。Release产品及211/244项定向检查通过（2/2，0.10秒）。局部basis增加退化/抵消/非单位/非正交可用性区分，不改原生纯计算或handedness。见 [producer组来源](../../../handoff/2026-12-18/m4-producer-groups-source.md)。完整helper资格/资源集合与时选/世界炮口/实机正样本仍待闭合。

`719a68f`清洁产品包通过实际统一Start的Observe/Group运行20.058秒、1736有效帧、无重连/绘制错误/输入。独立6/6 producer代码锚点通过，但源上下文gate非零，诊断在group前正确返回`producer_alternate_context_unsupported`；launch仍OwnerUnavailable、activation inactive、0动态membership正样本。已正常退出且无已知owner残留；保留包/原始私有采样，等待来源或场景改变后再采，不为同一未就绪场景重复测试。此结果不结束M4或全任务书。

## 7. 菜单与运行体验

有效组来源已进入WeaponSnapshot/AimContext及ActualBarrel只读WE补偿：group不制造physical key/selected muzzle/设定角，GunAxis从真实组轴选目标；sameFrame新bundle强制重算，跨Frame同完整effectivekey按WE节奏保留原snapshotbundle/原expiry，资源key变化重置。7项相关Release套件通过：selectedsource143、typedprediction3408与137旧结果精确比较、context57、Service269、legacy1942、pipeline132、ordinarybundle132；产品链接成功。group Desired/pixel控制未启，Plan.solution_valid不等于移动请求。见[预判接入](../../../handoff/2026-12-18/m4-effective-group-prediction.md)及[真实组合检查](../../../handoff/2026-12-18/m4-effective-group-prediction-tests.md)。

selected三段来源已由SelectedLaunchSourceReader统一封存为NativeSelectedGroupReference：只消费exact双child/world联合proof，保持worldlocal历史窗、Frame原lease和20ms动态skew，复用NativeCachedPreview48环境/轨迹消费者；不再重复解reference或制造selectedfeedback。共享70项真实组合与actual_shot检查通过（含4成员16炮口），产品链接成功，synthetic峰44批次/532请求/9660字节；仍待可操控实机场景。见[selected collector](../../../handoff/2026-12-18/m4-selected-launch-composite-source.md)。

selected18000弹药及实际组world已接入只读主程序：descriptor ordinal的早期special排除与element0实际参数分开、尺度1/真实环境/独立继承速度、e95f80实际贡献组与已恢复world数学。共享1426弹药/299world/132普通bundle检查通过，NativeCachedPreview48域明确不冒充实体96。20.143秒实采519有效/4无效、0重连/绘制错误/输入，4/13/26锚通过；本车state2且control predicate false，未取得动态来源。独立selected bundle组合随后接入；不为非就绪场景重复采样。见[selected projectile](../../../handoff/2026-12-18/m4-selected-projectile-source.md)、[world](../../../handoff/2026-12-18/m4-selected-launch-world-source.md)及[48域](../../../handoff/2026-12-18/m4-selected-preview48-audit.md)。

selected18000已补独立上下文读取器：不再要求成功LaunchReport/cache，直接核对唯一original-local/registry、已证simple getter、actual group完整成员/slot回链和physics原pose；617项定向检查及共享产品链接通过。Observe/Group在原绝对剩余预算采集，其准备不依赖ordinary来源通过。实机4/4代码通过，后续场景local_identity_unavailable，动态context/弹药/world组合仍未验收。见[selected context](../../../handoff/2026-12-18/m4-selected-launch-context.md)。

M4已把独立来源推进到实际轨迹消费：私有不可变bundle绑定完整两child/实际组身份，在同一8ms窗口末重验弹药覆盖world payload；Observe/Group可发布同Frame增强数据并真实调用既有native flight，不伪造GunFollowIdentity，不借selected碰撞。核心96批次、六reader扩展128批次，时间/请求/字节上限不变。组合及轨迹132检查、owner626及6项相关套件通过；控制/目标预判仍保持selected来源，后续单独迁移。20.115秒实采451有效/4无效、0重连/绘制错误/输入，partial证据确认当前mask为0x18000；正按真实selected-getter路径补独立来源，未解锁ordinary门槛。见[bundle](../../../handoff/2026-12-18/m4-admitted-launch-bundle.md)、[轨迹消费](../../../handoff/2026-12-18/m4-admitted-trajectory-consumer.md)及[owner证据](../../../handoff/2026-12-18/m4-owner-branch-observation.md)。

后续纠正原alternate-context提前阻断：静态writer证明该字节关联机库/载入，影响原生caller更新cache，却不是独立C/U/group表达式的必需执行条件。现在保留两个原宽度场景字节、保守场景标签及完整final guard继续独立读取；cache执行资格始终false，普通launch/activation/KMBox不放宽。共享4项受影响套件与产品通过，新增scene契约371检查；30.075秒实采2858有效/6无效帧、0重连/绘制错误/输入，新弹药9/9及世界4/4+局部16/16代码通过，当前进到ordinary-owner分支未支持，动态正样本仍缺。见[场景增量](../../../handoff/2026-12-18/m4-independent-scene-context.md)。

M4独立弹药/世界组来源已加入同一owner的可选诊断：弹速从真实descriptor元素与本车scale或明确native300分支读取，另保留质量/口径/阻力、环境与独立继承速度；世界参考先合成ownerWorld×groupLocal，再按quaternion恢复原生+X方向。514弹药及29世界来源定向检查通过，原始租约、私有parent与同一绝对预算不变；可选超时撤回新扩展，保留已验历史core。世界残差浮点次序仍欠指令级对照，两个独立proof也尚未组成供生产求解消费的同窗bundle，因此未开启新AIM能力。新授权实采30.062秒、2820有效/5无效帧、0重连/绘制错误/输入，仍inactive/OwnerUnavailable及alternate-context阻断，动态正样本继续待就绪场景。见[弹药来源](../../../handoff/2026-12-18/m4-independent-projectile-source.md)、[世界来源](../../../handoff/2026-12-18/m4-independent-world-source.md)及[生产接入顺序](../../../handoff/2026-12-18/m4-independent-launch-production-next.md)。M0～M7总目标未完成。

补查弹药全参数时已纠正字段语义：此前M4将resource+8写成speed，实际由原生copy与独立阻力consumer闭合为口径对应字段；目前统一命名`resource_order_value`并删除m/s单位。读地址、原生排序/5%过滤和组比较数值均未改变，过去合成fixture数值并非真实初速。真实初速来自另一descriptor元素+20及本车缩放/300默认分支，后续独立绑定，不能把排序值直接送给弹道。证据见[独立弹药参数](../../../handoff/2026-12-18/m4-independent-projectile-fields-next.md)。

最新M4已经把来源接成单一路径：真实producer组集合 → 全部成员资格/资源 → 原生插入排序与前驱5%过滤 → typed首项/时钟选择 → 代表actual group局部炮口归约。普通selected来源兼容，不伪造inventory/launch时间；Unknown不被当排除，空/全排除不制造候选。同一私有Memory wrapper和原optional绝对8ms截止覆盖全部reader，原Frame100ms租约及parent opaque证明不续。Session不再轮流指定候选，只调度统一组件；报告明确过去相干窗口、非finish瞬间冻结且无输入权限。Release产品和331成员/309姿态/285时钟/68组计算定向检查通过；新增真正组合78项通过（0.08秒），覆盖同modulo跨ordinal、共同窗口内来源变化、晚到读取及实际组选择。此前未就绪实机场景未重复采样，新组合仍待实机正样本。见 [串联实现](../../../handoff/2026-12-18/m4-producer-source-pipeline.md)及[组合验收](../../../handoff/2026-12-18/m4-producer-source-pipeline-tests.md)。

采用一个产品界面，提供“精简”“完整”“自定义”三种呈现预设，共享同一套设置和功能实现。

| 页面/层级 | 用户看到的内容 |
| --- | --- |
| 总览 | 当前本车/武器、数据可用性、直接/预判是否可用、输入是否开启、正在等待什么 |
| AIM常用 | 直接/预判、FOV与中心来源、目标点、速度/平滑、按住键、总开关 |
| 连接与模型 | 连接、断开、恢复匹配模型；只有确实缺模型或用户改变灵敏度时进入测量流程 |
| 绘制 | 精简/完整预设、内部零件、方框、文字、轨迹及标记的自定义开关 |
| 导弹预警 | 本车锁定限定开关和来源状态；没有唯一目标证据时明确待确认 |
| 高级/诊断 | 来源与字段证据、延迟/年龄、暂停原因、legacy后端和研究模块；默认收起 |

总开关开启只表示用户允许输出；界面另显示“等待按键 / 正在跟随 / 数据暂缺 / 模型不匹配 / 等待释放”。不再让“已开启”“已标定”“正常跟随”共用一个模糊状态。

自动连接、自动恢复模型和自动开始测量拆成不同设置，避免用户只想恢复模型却进入标定。模型仓库可以保存多个武器/视图context，先解释不匹配的维度；是否跨倍率共用模型必须以测得关系验证，不能直接缩放旧增益。延迟和时间常数是实测还是上游回退也要单独记录。

## 8. 验证策略

不为纯搬文件编写镜像实现的测试。测试围绕接口契约、来源组合和实际行为，原WE对照向量继续保留。

### 8.1 三组验证

1. **纯计算/reference**：WE原数值与状态对照，坐标轴/单位、弹道分派、速度选择、快照保留、已确认输出账本。必要时验证新的宿主接口没有改变语义。
2. **宿主组合**：用明确标注的合成或去身份回放验证来源绑定、目标选择、视图匹配、模型恢复、源切换、重复/过期/不确定发送结果、缺失即暂停及释放。不能把这些样本标成实机。
3. **实机验收**：固定本车/武器/倍率和可观察目标，验证画面、方向、连续性、响应及适用时的弹着。先使用用户已有载具，缺车型用本地回放/静态来源推进，未取得操控证据的类别仍标待验收。

### 8.2 本轮建议的验收指标

以下是待实现统计后的**初始验收目标**，不是现有程序的测量结果或承诺。首轮先记录基线；目标不适合某控制类型时，给出依据后单独调整，不能为了通过而改变口径。

| 场景 | 指标与判定 |
| --- | --- |
| 固定倍率、固定武器、目标明确在圈内 | 每段30秒、至少3段；来源/目标点/模型匹配分别统计，目标持续可见且数据理应可用时可用率目标≥95% |
| 大误差追赶与近点稳定 | 记录t50/t90、过冲、稳态误差及机械滞后；先相对当前基线改善，不凭空给所有载具统一毫秒上限 |
| 松开/取消/总开关关闭 | 原事件发生后不产生新的移动发送；此前已发送的设备动作和炮塔惯性单独统计 |
| 过期、缺目标、换车/换武器、倍率变化 | 不发送旧目标或旧context指令；需要释放重建的情况给出具体原因 |
| 输出确认 | 每条提案可追到至多一次实际发送和确认；未确认/拒绝/不确定不重放；确认不写成命中证明 |
| 速度提升 | 无来源放宽、无跳目标、无超限突发，以更短收敛时间和可接受过冲证明，而不是只看指令次数增加 |
| 性能 | 分别报告采集、求解、反馈和渲染的p50/p95/最大值及有效样本数；确认本轮没有新增采集owner |
| 弹着 | 条件可复现时比较停稳/移动、近中远距离和不同弹种；误差随距离记录，具体容限按武器类别定义 |
| 导弹预警 | 真正本车目标、其他目标、转移、脱锁、消失、换本车；未知目标不发本车锁定警报，也不作安全结论 |

拒绝计数必须包含统计分母和采样方式。每约两秒的status抽样不能充当每帧可用率；控制trace的64条环形记录也不能直接计算整局平均吞吐率。

## 9. 构建、文档和发布整理

### 9.1 建议文档入口

```text
README.md                  当前入口，历史说明下移
wt-dma/docs/
  STATUS.md                当前运行版本、已知问题、最近验证结果
  SUPPORT.md               载具/武器/视图/模式的能力与验收矩阵
  ARCHITECTURE.md           模块和数据流
  plans/                   计划与里程碑
  decisions/               保留必要的架构取舍
handoff/YYYY-MM-DD/         当天增量与证据；历史不覆盖
```

STATUS和SUPPORT是当前状态入口，handoff是依据；不再从几十份追加历史中推断“最新版到底是什么”。计划完成一项就更新当前状态并链接对应证据。

### 9.2 构建和配置

- 产品、测试、研究CLI分别有明确的CMake目标/预设；不为每个源码变更生成全部离线工具。CI或本机完整验证仍可构建全部reference。
- 划分 `app`、`aim`、`render`、`device`、`diagnostics` 配置，保留旧设置一次性迁移；schema带版本，旧字段不能静默重解释单位。
- 每个build bundle列出核心和可选模块的身份、来源及能力；共同生成可派生常量，语义未确认的字段仍不能自动生成成“已验证”。
- 发布清单记录源码commit、主程序hash、构建开关、所带profile、测试结果和实机验收范围。发布版本号不能代替游戏构建号。
- 私有设备参数、模型、原始文件、采集输出与构建产物继续隔离；源码迁移不覆盖用户配置和其他工作目录。

## 10. 风险、依赖与退回方式

| 风险/依赖 | 应对 |
| --- | --- |
| 用户暂时没有其他载具可验证 | 继续可独立进行的静态语义、合成/回放和接口工作，支持矩阵如实标待验证；不反复让用户执行无用步骤 |
| 游戏更新使来源失效 | 新版本先做独立绑定；保留当前发布包，不自动放宽构建校验 |
| 重构时失去已验证行为 | 单层迁移、同输入对照、每个提交可回退；不一次改数据、算法、控制和菜单 |
| WE研究继续推送 | fetch后安全同步，按模块登记依赖；不覆盖其他工作、不把新库默认启用 |
| 缓存增加导致时间混用 | 缓存静态数据与动态观察分开；保留原时间、资源版本及完整身份 |
| 控制变快但误差更大 | 同场景比较收敛、过冲和响应；先恢复前一参数/实现，保留本机模型 |
| 导弹目标和完整碰撞仍缺证据 | 单独任务跟踪，不阻塞炮类架构整理，也不宣称已完成 |

每阶段保留已测试源码提交、可运行包和私有配置备份；回退发生在待确认指令已处理、总开关关闭、无按住/标定的状态。换版本不能恢复旧的待发送命令或自动打开总开关。

## 11. 开工顺序与当前结论

建议从 **M0 → M1** 开始：先把“当前是什么、支持什么、为什么暂停、为什么慢”做清楚，再做标准武器快照和多载具扩展。无需等待WE全部逆向完成，也不需要先改写整个绘制和DMA底层。

本计划完成后的预期是：产品只有一条清楚的当前主线；来源、求解、控制和绘制可以独立维护；换载具和武器通过统一来源及能力适配扩展；无法工作的场景有具体缺项。是否达到“全载具、全武器”，以逐类支持和实机验收矩阵为准。

初始计划提交只建立文档入口；后续实现进展以 6.6 和当前 STATUS 为准。当前这组离线验收没有调整速度参数、重新标定或发送实际设备输入。
