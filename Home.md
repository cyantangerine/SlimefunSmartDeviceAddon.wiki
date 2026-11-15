# SlimefunSmartDeviceAddon · 智能存储

> 把「精妙背包」的随身容器手感，和「精致存储」的统一网络终端，一起带进 Slimefun。
>
> 一个 Slimefun4 附属插件 · 随身智能容器 + 统一存储网络终端。

本 Wiki 收录插件内 7 个物品的用法说明。这些页面同时也是游戏内 Slimefun 指南物品 Wiki 按钮的跳转目标。

## 物品一览

| 物品 | 类型 | 简介 |
| --- | --- | --- |
| [智能小冰柜](Smart-Cooler) | 随身容器 | 54 格，只装 Slimefun 果汁，饱和度低时自动饮用 |
| [智能背包](Smart-Backpack) | 随身容器 | 54 格，批量装载原版容器与网络 |
| [智能存储连接器](Storage-Connector) | 网络方块 | 沿 6 面泛洪组网，聚合最多 32 个容器 |
| [智能存储交互终端](Storage-Interface) | 网络方块 | 统一分页 GUI，排序 / 搜索 / 权限 / 整理 |
| [智能存储背包卸载终端](Unload-Terminal) | 自动化方块 | 把背包物品搬进网络容器 |
| [智能存储背包加载终端](Load-Terminal) | 自动化方块 | 把网络物品搬进背包 |
| [智能存储无线交互终端](Wireless-Terminal) | 手持物品 | 随时随地打开已绑定的网络界面 |

## 快速上手

1. 合成 1 个**[交互终端](Storage-Interface)**和若干**[连接器](Storage-Connector)**（一次合成 8 个）。
2. 在交互终端旁放一个连接器，再向外延伸，把箱子 / 木桶贴着连接器摆好。
3. 右键交互终端打开统一存储界面。**第一个打开它的玩家自动成为管理员**。
4. 合成**[智能背包](Smart-Backpack)**，首次使用输入名称；之后手持右键箱子即可整箱装载。
5. 想自动搬运：在网络旁放**[卸载 / 加载终端](Unload-Terminal)**，设好过滤后手持背包右键终端执行。
6. 想随身访问网络：合成**[无线交互终端](Wireless-Terminal)**，右键交互终端输入名称完成绑定。

> 右键任意一个连接器可开关整条链的红色粒子可视化，用来确认网络连到了哪里。

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 服务端 | Canvas / Folia（推荐）/ Paper / Spigot |
| 前置 | **Slimefun**（硬依赖） |
| Slimefun 版本 | 支持 Folia 的较新 DEV / RC-36+（需 `PlayerBackpack#getAsync(ItemStack)`） |
| Java | 21 |

所有 7 个物品都在 Slimefun 指南的 **「智能设备」** 分组里，配方均为**增强工作台 3×3 有序合成**。

## 下载与反馈

- [下载最新版本（Releases）](https://github.com/cyantangerine/SlimefunSmartDeviceAddon/releases)
- [反馈 Bug / 提建议（Issues）](https://github.com/cyantangerine/SlimefunSmartDeviceAddon/issues)
- [源码仓库](https://github.com/cyantangerine/SlimefunSmartDeviceAddon)
