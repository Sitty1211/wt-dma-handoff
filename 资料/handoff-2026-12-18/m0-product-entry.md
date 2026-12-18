# M0/M7：当前产品入口与构建身份

日期：2026-12-18。基线：`81c534c`。M0～M7总目标仍在进行；本项闭合旧启动器默认`.9`/`.71`及运行程序缺少共同身份的问题。

- 统一Start与263别名，默认`.15`和Observe，显式Live；不自动打开总开关。历史R入口保留原适用版本。
- 明确菜单/设备/派生模型绝对路径；新默认菜单才复制新example，不覆盖已有私有配置。CheckOnly不创建目录或配置、不连接设备。
- 产品每次构建前刷新内嵌源码commit、tracked dirty、版本、MSVC、x64和AIM开关。`--build-info` 在设备/窗口/worker初始化前退出。MSBuild可能丢弃空的注入Git配置环境变量，因此只读来源查询使用明确Git路径并不依赖注入的传输配置，不改Git文件配置。
- 产品脚本要求tracked源码干净，构建`wt_live`并核验EXE内嵌身份，白名单复制当前EXE/profile/示例/字体/文档到新目录，再生成manifest与ZIP。manifest包括文件hash/bytes，默认Observe，live acceptance pending。
- 未复制本机设备配置、模型、DMA运行库DLL、采集记录或游戏文件。历史`cmake --install`尚未完成组件整理；新产品脚本不调用该入口，不包含研究CLI。当前动态场景codec依赖`zstd.dll`/`liblzma.dll`必须按明确白名单连同许可文件提供，不能误当DMA运行库一并省略。

## 检查与缺口

Release构建及无设备build-info查询已通过；PS1语法和新example已审查。首个干净来源`4e74a18`生成了目录/ZIP，但新目录CheckOnly暴露缺少两项动态codec（退出`0xc0000135`），该包不作为可运行结果。打包脚本随后补齐明确工具链来源的两项codec及许可白名单；最终新目录自检结果另行记录。遵照用户指令不重复既有全量回归。

最终新目录/ZIP来自干净提交`5bc3d2e7e1ad33939e37b4a6d8f2159af4a007cb`。打包器已在复制后直接查询包内EXE身份，随后统一Start CheckOnly通过；`.15`、Observe、`source_dirty=false`、`device_opened=false`，未创建local/evidence。目录与ZIP均26个文件。ZIP SHA256：`91833b9bf752c0b3e995628b4cb72d70ea2d6d51bce1b5d14902139780fa00fd`。本机目录为`D:/CodexWork/releases/wt-product-20261218-5bc3d2e`，ZIP同名加`.zip`；产物未提交源码库。此后只补文档结果，不为文档重复构建或全量测试。

最新来源`97d3359a6865e214a90ecc38a15ed6b1f6c35fbd`已重新生成产品目录/ZIP并通过同样的包内身份与Start CheckOnly：默认Observe、`.15`、dirty=false、device_opened=false，无local/evidence创建，目录和ZIP均26个文件。ZIP SHA256：`19d2fe471e6f67f434ee780e27856d2f0d02c313c33b8ba523d3131a73c808ef`；目录`D:/CodexWork/releases/wt-product-20261218-97d3359`，ZIP同名加`.zip`。产品包实机验收仍为pending。

M6文档提交`f3489a558a5ab2737cb233477bdd47b288360e4a`再次生成目录/ZIP并通过身份、Observe、CheckOnly和无private runtime文件检查；两者均26个文件。ZIP SHA256：`19860ef64aaa2f6bd4f512c74213d3ed7c0633e5a054786a6cba6feeddfbdf02`；目录`D:/CodexWork/releases/wt-product-20261218-f3489a5`，ZIP同名加`.zip`。这仍是可重建发布包自检，不是全载具/全武器实机验收。

支持矩阵提交后的再次打包也通过同样的26文件、嵌入身份、Observe和CheckOnly检查，具体源码提交、文件哈希和ZIP哈希以该包内`release-manifest.json`为准；未创建local/evidence，实机验收仍pending。

本项不连接DMA/KMBox，不验证AIM速度/弹着或新载具。M1有效场景诊断、M3组件拆分、多武器/飞机/舰船/特殊武器来源和实机验收继续保留。
