# 当前产品构建、打包与启动

当前默认游戏绑定：`aces-2.63.0.15`。能力与实机范围以 [STATUS](STATUS.md) 和 [SUPPORT](SUPPORT.md) 为准；发布包身份不等于新增载具验收。

## 构建与发布包

在仓库根目录使用 x64 MSVC：

```powershell
cmake -S wt-dma -B D:/CodexWork/wt-product-build -G "Visual Studio 17 2022" -A x64 -DWT_ENABLE_AIM=ON -DBUILD_TESTING=OFF
pwsh -File wt-dma/tools/Package-Product.ps1 -Build D:/CodexWork/wt-product-build -Output D:/CodexWork/releases/wt-product-20261218
```

只有 Windows PowerShell 时以 `powershell` 代替 `pwsh`。输出目录及同名 ZIP 必须不存在；脚本不覆盖旧包。脚本要求受版本控制的源码干净，配置并构建 `wt_live`，不自动重复测试。只从源码白名单和确定的构建目标生成产品包，不复制旧运行目录。

`release-manifest.json` 记录内嵌构建身份、源码提交、编译器、AIM开关、EXE/profile及各文件哈希。`WT-DMA.exe --build-info` 在创建窗口、采集owner、工作线程或加载运行库前退出。构建身份在每次产品构建前刷新，缺少Git证据时标记unknown/dirty；打包拒绝身份不符或dirty程序。已完成的验收链接与仍待实机范围分别保留。

`cmake --install` 的裸调用仍是标记为 `WTLegacy` 的历史兼容安装，包含历史配置和工具；当前产品分发仍使用上述白名单脚本。显式的 `WTProduct` 组件只安装当前产品白名单文件和 `bin/WT-DMA.exe`，不包含 `runtime/`、`local/`、`evidence/` 或 WE 研究 CLI。`WTReference` 单独安装离线研究 CLI 和说明。WE离线CLI的 `package_we_*.py` 属于研究工具，不当作WT运行包。

### 产品、回归与 WE 参考工具的构建边界

`wt_product` 是 `wt_live` 的聚合入口，两者仅构建产品及其依赖，不构建回归程序或 WE 参考 CLI。现有产品打包脚本继续指定 `wt_live`。`BUILD_TESTING=ON` 仍将原有回归程序加入默认 `ALL`，保留所有 CTest 名称与命令；构建本身不会运行测试，`ctest` 也不会自动补编缺失的测试程序。

WE 参考 CLI 从默认 `ALL` 排除，用 `wt_reference` 显式构建。AIM 开启时包括 Source、Hold、Context、Projectile、Dispatch、General、History、Naval、Replay 和 Missile；AIM 关闭时只包括 Missile。参考库中产品实际复用的部分继续按产品依赖构建，离线专用 `wt_we_replay` 仅由参考 CLI 或回归目标拉起。

```powershell
cmake --build D:/CodexWork/wt-product-build --config Release --target wt_product
cmake --build D:/CodexWork/wt-product-build --config Release --target wt_reference
# 也可按原名称只构建需要的工具，输出目录与文件名保持不变：
cmake --build D:/CodexWork/wt-product-build --config Release --target wt_we_source wt_we_replay_cli wt_we_missile_cli
```

`tools/package_we_source.py`（含其模式参数）和 `package_we_missile.py` 只复制已有参考 EXE，不负责先构建。使用前必须显式构建对应原目标或 `wt_reference`；这些脚本生成的独立源码包 CMake 不受本仓库默认构建边界影响。原离线验证脚本继续使用原 EXE 路径。

本次将安装内容按组件分开，同时保留历史菜单/ReplayInspect，以及 Capture、Inspect、MapBuild 和预览等辅助目标的原默认构建行为。裸 `cmake --install` 仍递归安装历史 `config/assets` 并带旧说明和工具，等价于 `WTLegacy`；它不等于产品白名单发布。产品组件使用新构建树中已经生成的 `wt_live`：

```powershell
cmake --build D:/CodexWork/wt-product-build --config Release --target wt_product
cmake --install D:/CodexWork/wt-product-build --config Release --component WTProduct --prefix D:/CodexWork/wt-product-stage
powershell -File wt-dma/tools/Verify-InstallComponents.ps1 -Build D:/CodexWork/wt-product-build -Output D:/CodexWork/wt-product-stage-check
```

`WTProduct` 的 CMake 组件不猜测私有场景 codec DLL 或生成的 `release-manifest.json`；这两类文件仍由 `tools/Package-Product.ps1` 的显式白名单和哈希校验处理。参考工具先显式构建 `wt_reference`，再用 `--component WTReference` 安装到独立前缀。只构建 `wt_product` 仍不会生成历史安装所需的全部辅助目标。

## 启动

解包到独立目录，提供本机已有运行库；先检查最终路径：

```powershell
./Start.ps1 -Runtime D:/CodexWork/wt-dma/runtime -CheckOnly
./Start.ps1 -Runtime D:/CodexWork/wt-dma/runtime
./Start.ps1 -Mode Live -Runtime D:/CodexWork/wt-dma/runtime -MenuConfig D:/private/menu.json -KmboxConfig D:/private/kmbox.ini
./Start.ps1 -Mode Observe -LaunchDiagnostics Group -Duration 20 -Runtime D:/CodexWork/wt-dma/runtime
```

`Start.cmd` 和 `Start-263.cmd` 均委托同一入口并转发参数。默认 Observe 强制只读；Live 仍由主程序执行连接、物理按键、总开关、身份/时效、模型和最终preflight门槛。启动器不代替用户开启总开关或发出标定动作。自动准备偏好继续以明确的本机菜单配置为准。

`-LaunchDiagnostics None|Schedule|Group` 统一控制显式只读来源诊断，默认关闭。
Schedule 观察 producer 时钟/门控，Group 串联真实组集合、完整成员资格/资源、
原生候选时选和代表所属组的普通局部炮口姿态；
两者均只允许 Observe 且要求启用 AIM 的构建，不授予输入或新增武器支持。
CheckOnly 也显示该选择，不打开设备。原始采样仍保留在包的私有 evidence 目录。

CheckOnly 读取包与构建身份并核对EXE/profile哈希，显示最终菜单、设备和派生模型路径；不创建本机文件、不加载DMA运行库。默认私有文件在包内 `local/`；新包不会自动寻找或导入其他旧包的配置。缺省菜单首次启动才从当前example创建；显式指定的菜单文件不存在则报错。

DMA运行库DLL、设备地址/凭据、私有菜单和模型、host Home映像、evidence与原始游戏文件都不打进产品包。当前工具链动态链接的场景压缩依赖`zstd.dll`和`liblzma.dll`按明确白名单与许可文件随产品提供，其哈希列在manifest；不扫描或复制任意DLL。更新时保留旧包，在新目录通过明确参数复用私有配置。程序内部唯一owner仍为权威；启动器的已知进程检查只是额外提示，不能识别所有重命名或外部采集工具。

Home/F6 的冷发现现在属于独立准备阶段，仍在同一个 DMA owner 上执行；连续采集只采样和续约已通过验证的按键来源。首次准备最多运行约5秒的合作预算，同步运行库调用本身不能被抢占；准备期间撤回新鲜帧，完成后重新核对游戏身份再采集。来源失败或未在预算内完成时，不在每帧/每5秒自动重扫；如需重新准备，使用菜单“连接 / 重连 DMA”或重新启动。F9 仍可在副机打开菜单。若已有匹配的本机 kernel 文件，显式传入 `-HostHomeImages PATH`；程序仍核对在线头和代码/会话证据，文件存在本身不表示来源可信，也不自动搜索其他目录。
