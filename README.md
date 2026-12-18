# WT-DMA 交接资料

这个仓库是我给后面接手 WT-DMA 的人整理的公开资料。

我不想把一堆零散的聊天记录、旧版本地址和“看起来已经完成”的功能扔给别人，所以把现在能确认的东西、还没确认的东西、怎么开始编译和怎么安全读取，都放在这里。

先说结论：现在这套 DMA 已经有一条能工作的 `.15` 只读来源链，BTR-82AT 的 selected projectile/world 也拿到过完整正样本。但这还不是“全载具全武器 AIM”，更不是可以直接接管控制的完整系统。控制、物理炮口、desired 轴、屏幕对齐、飞机/舰炮、真正的本车导弹锁定，都还需要继续做。

## 我建议从这里开始

1. 先看[从零开始](docs/从零开始.md)，了解项目怎么读游戏、为什么要保留 proof 和 lease。
2. 再看[当前状态](docs/当前状态.md)，不要从旧 handoff 猜最新版。
3. 要编译、打包、启动时看[维护流程](docs/维护流程.md)。
4. 想追源码和原始证据，看[资料索引](docs/资料索引.md)。

当前实现和完整任务书仍在主仓库：

- [driver-source-review-history](https://github.com/Sitty1211/driver-source-review-history)
- [M0～M7 任务书](https://github.com/Sitty1211/driver-source-review-history/blob/main/wt-dma/docs/plans/2026-12-18-project-reorganization.md)
- [当前 STATUS](https://github.com/Sitty1211/driver-source-review-history/blob/main/wt-dma/docs/STATUS.md)
- [支持矩阵](https://github.com/Sitty1211/driver-source-review-history/blob/main/wt-dma/docs/SUPPORT.md)

## 这里没有什么

我没有把 DMA runtime、内核镜像、KMBox 配置、设备地址、账号凭据、模型、原始游戏文件、玩家身份、原始采集 JSON 或编译出来的二进制放进来。这些东西需要接手者自己准备，或者通过安全渠道交接。

这个仓库只放公开的说明、路线、结果摘要和资料索引。它不会代替主仓库的代码，也不会把一次实机结果包装成全功能支持。

## 当前交接点

- 游戏版本：`aces-2.63.0.15`
- 当前主仓库远端：以 `git ls-remote origin refs/heads/main` 为准
- 最新公开发布包：`wt-product-20261218-139433e`
- 默认运行方式：Observe，只读
- 最近一次专用来源实读：20.049 秒，526 个有效帧、3 个无效帧、0 输入、0 重连、0 绘制错误
- 67 次 selected source poll，20 个 projectile/world 完整，20 个 bundle admitted，19 个 bundle 实际发布

这些数字只能说明读取链在那个窗口里闭合，不能说明控制、命中或全载具支持已经完成。

## 我希望接手者先做什么

先把只读构建和一次有界 Observe 跑通，确认自己的游戏版本、profile、runtime 和唯一 DMA owner 都没有问题。之后一次只选一个缺口继续，别同时改来源、求解、控制和菜单。

比较合适的下一步是严格接入 selected bundle 的只读 preview consumer，或者补同 slot 的 actual/desired motor 来源。无论选哪一个，都先保留当前的同帧、身份、时间、租约和最终复核。
# 公开资料归档

资料快照放在[资料](资料/README.md)：包括主仓库当前文档和 2026-12-18 的 markdown handoff。

这次上传的是公开可交接的文档数据，不是完整运行环境。原始 DMA 采集、runtime、设备参数、模型、凭据、游戏文件和二进制都没有上传。
